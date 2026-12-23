# Writing a flow

What a flow file holds, what Jipup refuses, every block, the lists (`j.search`, `forEach`, `on:`), waiting, asking a person and remembering (`j.wait`, `j.approve`, `j.recall`, `j.remember`), the expressions, batch mode, and the refusals you will meet. The recipes of common flows (find then create, account view, wait, ask, remember): [patterns.md](patterns.md). The full reference is on https://docs.jipup.com/flow-kit and the pages it links.

## The file

```ts
import { defineFlow, onCrmEvent } from "@jipup/flows";

const TERRITORIES = [
  { si: "contains(lower(c.company.country), 'france')", owner: "julie@acme.com" },
  { si: "c.company.industry in ['Software', 'Fintech']", owner: "marc@acme.com" },
];

export default defineFlow({
  name: "Route new contacts",
  description: "Judge each new contact, route the qualified ones, warn their owner.",
  trigger: onCrmEvent("contact.created"),
  creditsPerRunMax: 500,
  run(c, j, ev) {
    if (!c.linkedinUrl && c.lastName && c.companyName) j.findLinkedinProfile("linkedin url", c);
    if (c.linkedinUrl && !c.jobTitle) j.scrapeLinkedinProfile("profile", c);
    if (!c.jobTitle) return;
    const fit = j.qualifyPerson("qualification", c);
    if (!fit.qualified) {
      j.updateRecord("set aside", c, { values: { jipup_fit: "not_qualified", jipup_fit_reason: "{{fit.reason}}" } });
      return;
    }
    const owner = j.route("routing", c, { rules: TERRITORIES, fallback: { pool: ["julie@acme.com", "marc@acme.com"], key: "inbound" }, onlyIfUnassigned: true });
    j.createTask("call", c, { ownerEmail: "{{owner.email}}", subject: "Call {{c.firstName}} {{c.lastName}}", dueAt: "{{inDays(1)}}" });
    j.slack("warn", { to: "{{owner.email}}", text: "New lead: {{c.firstName}} {{c.lastName}} ({{c.companyName}})", onError: "continue" });
  },
});
```

The file holds only:

- **one import**, by name, from `"@jipup/flows"`: `defineFlow`, the triggers, and the expression functions you call in an `if`;
- **constants** of literals (texts, numbers, booleans, `null`, lists and objects of them). A rule table is a constant;
- **one `export default defineFlow({...})`**.

### `defineFlow`

| Field | |
|---|---|
| `name` | Required, 1 to 120 characters, unique among the workspace's flows |
| `description` | Optional, up to 1,000 characters |
| `trigger` or `triggers` | One trigger, or a list of up to 10 |
| `creditsPerRunMax` | Required: the most a run may spend; the run stops before going over |
| `maxRecordsPerDay` | Optional: records per day on its event triggers, 200 by default |
| `maxCreatesPerDay` | Optional: records `j.createRecord` may create a day (Paris time), 200 by default, 1 to 10,000; a record found does not count |
| `domains` | The only hosts `j.http` may call, each one called by a step |
| `properties` | Up to 20 CRM properties the flow writes (`object`: `contact`, `company`, or `deal` on HubSpot): listed at approval, **created by Jipup at activation** when the CRM lacks them (`validate_flow` says which; one there with another type refuses the activation: pick another name) |
| `run(c, j, ev)` | The work on each record |

### Triggers

| Trigger | Starts the flow |
|---|---|
| `onCrmEvent("contact.created")` | On a change in the CRM (HubSpot only): `contact.created`, `contact.updated`, `company.created`... |
| `onCrmEvent("deal.updated", { where, for: "contacts" })` | On a HubSpot deal created or changed (`deal.created`, `deal.updated`), on its contacts, its company, or its company's contacts |
| `onEvent("job_change.detected", { where: "ev.data.kind == 'departure'" })` | On a Jipup event, filtered on the envelope `ev` |
| `onSchedule("0 8 * * 1", { timezone: "Europe/Paris", select: { segmentId: "105" } })` | On a schedule (cron), over the records of a segment |
| `onManual()` | Only by hand (`launch_agent_run`) |

`contact.updated` and `company.updated` carry the changes of the CRM's standard properties (the list is on each event's page of the docs) and of the custom properties an active flow names in its `where`: name the property in clear (`contains(ev.data.changes.properties, 'rdv_pris')`), `validate_flow` checks it exists on the portal. Jipup starts watching a custom property when the flow is turned on: a change in the first 3 minutes may not start it. Each property also comes with the value it had before (`ev.data.changes.before.x`, null when it was empty or could not be read): when the user says "when X becomes Y", "passe à", "is checked", write the move, not only the new value (`ev.data.changes.values.rdv_pris == 'true' && ev.data.changes.before.rdv_pris != 'true'`): a case unchecked then checked again within seconds comes in one event with the same value before and after, and starts nothing. Say where it comes from when the user does ("from lead to SQL": `ev.data.changes.before.lifecyclestage == 'lead'`). Rewriting the value a property already holds sends no event at all. Event triggers run by micro-batches of 20 seconds, at most `maxRecordsPerDay` records a day; a flow usually starts one to two minutes after the change in HubSpot (up to about three when HubSpot is busy): say it to the user before they try it, so that a change made a minute ago is not taken for a flow that does not start. A write of the flow itself never starts it again.

**Deals.** When the user says "when a deal is won / created / moves to Demo / goes over 50k", the trigger is a deal event, and the flow still runs on contacts or a company: `for: "contacts"` (one run per contact of the deal, each counted in `maxRecordsPerDay`), `for: "company"` (its primary company) or `for: "companyContacts"` (one run per contact of its primary company, deal or not), always written. `for: "contacts"` means the contacts associated with **the deal**, never the other contacts of its company: 20 at most, those with the highest HubSpot ids (the contacts created last, not the ones associated last), the others left out and said in the trace. A deal with no contact (with `for: "company"`, no primary company) starts no run at all: say it in the plan, since the user often expects the contacts of the company. When the user thinks of the account's contacts ("for each contact of the customer", "the contacts of the company that just signed"), write `for: "companyContacts"`: one run per contact associated with the deal's primary company, whether or not it is on the deal, 20 at most, the most recently created, each counted in `maxRecordsPerDay` (10 deals won at accounts of 20 contacts reach the default 200: say it in the plan, raise it if needed). A deal without contacts of its own still starts it; a deal without a primary company, or a company without contacts, starts nothing (`list_flow_triggers` says `deal_without_record`, `company_without_contacts`). A contact created seconds before the deal moved may be missed (HubSpot's search lags). Filter the contacts inside the flow (`if (c.jobTitle ...)`): a run that does nothing costs nothing. Every trigger of one deal event type has the same `for` (`validate_flow` refuses two). `c` is that contact or company, every block works as usual; the deal is in `ev.data.deal`: `id`, `name`, `amount`, `currency`, `closeDate`, `ownerId`, `pipeline.id` / `.label`, `stage.id` / `.label` / `.won` / `.closed` / `.probability` (`stage` is null for a deal created by the API without a stage), `url`, `contactIds`, `companyId`. On `deal.updated`, `ev.data.previousStage` is the stage before, null when the stage did not change. Write "moves to won" with the stage before: `ev.data.deal.stage.won && !ev.data.previousStage.won` (never `stage.won` alone: editing the amount of a won deal is a `deal.updated` too). **A deal created directly at won is a `deal.created`, never a `deal.updated`**: whenever the user says "when a deal is won" (or reaches a stage), add `deal.created` with the stage alone, and say in the plan that both are covered:

```ts
triggers: [
  onCrmEvent("deal.updated", { where: "ev.data.deal.stage.won && !ev.data.previousStage.won", for: "contacts" }),
  onCrmEvent("deal.created", { where: "ev.data.deal.stage.won", for: "contacts" }),
],
```

A given stage: `ev.data.deal.stage.id == 'presentationscheduled'`, with the id, never the label; read the portal's stage ids with `validate_flow`, which refuses an unknown id and gives the closest. `deal.updated` needs a `where` naming the change (`stage`, `previousStage`, `amount`, `ownerId`, `closeDate`, or a property in clear through `ev.data.changes`); it starts only on a change of what it names. A flow runs on one kind of record: `for` agrees with its other triggers. If `validate_flow` answers that HubSpot must be reconnected for deals, tell the user to reconnect HubSpot in Jipup (Integrations, HubSpot card), then validate again.

**Writing on the deal.** `j.updateRecord`, `j.addNote`, `j.createTask` (a task associated with the deal, to the deal's owner by default) and `j.getRecord` act on the deal of the event with `on: { object: "deal", id: "{{ev.data.deal.id}}" }`, that id and no other, and only in a flow whose every trigger is `deal.created` or `deal.updated` (no `onManual()`, no schedule, no contact event next to them). `j.updateRecord` on a deal takes HubSpot's own names (`dealstage`, `amount`, `description`, a custom deal property), never a Jipup field, never `hubspot_owner_id`. `j.getRecord` on the deal returns `{ id, name, url, properties }` and leaves `c` as it is. With `for: "contacts"` a step on the deal runs once per contact: when the user wants one note or one task per deal, put those steps under `if (c.id == ev.data.deal.contactIds[0])`, the first contact speaking for the deal, and count the contacts with `count(ev.data.deal.contactIds)`. With `for: "companyContacts"` that guard does not hold (the deal's first contact may not be one of its company's): reserve the deal in the flow's memory and act only when the reservation is yours, `const once = j.remember("once per deal", c, { key: "deal:{{ev.data.deal.id}}", value: "{{c.id}}", onlyIfAbsent: true }); if (once.written) { ... }`. `test_flow` has no event: a step on the deal fails in a test with a message that says so; tell the user, the real run on a deal does it.

## In `run`: steps, outputs, control

- A step is `j.block("name", c, { settings })`, or `j.block("name", { settings })` for `slack`, `http` and `search`. Its name is unique in the flow.
- `const x = j.block(...)` binds its output for later steps, in TypeScript's block scope.
- `if` / `else if` / `else`, and `return;` to end the record as done.
- `c` is the working record: `c.id`, `c.email`, `c.firstName`, `c.lastName`, `c.fullName`, `c.jobTitle`, `c.linkedinUrl`, `c.mobilePhone`, `c.companyName`, `c.ownerId`, `c.ownerEmail`, `c.createdAt`, `c.company.id`, `.name`, `.domain`, `.country`, `.region`, `.industry`, `.employees`, any CRM property as `c.crm.<name>` and `c.company.crm.<name>`. Every CRM value is a text, empty when missing. `c.companyName` is the contact's company: its text property, else the name of its main company. To know whether the record's own property is filled before writing it, read `c.crm.company`. A main company without a name in the CRM is still `c.company`: its `id` and `domain` are filled, its `name` is empty. **A flow runs on companies only when one of its triggers is `onCrmEvent("company.created")`, `onCrmEvent("company.updated")` or a deal trigger with `for: "company"`**; any other flow, `onManual()` alone included, runs on contacts, and a company id given to `test_flow` or a run is looked up among contacts. For a flow of companies launched by hand, add a `company.updated` trigger with a `where` on a standard property the user ticks, such as `hs_is_target_account`, next to `onManual()`. On a flow of companies, `c` is the company: its properties are under `c.crm`, and `c.company.id` is its own id.
- **A country read from the CRM is free text.** `c.company.country` (and `c.crm.country`, `c.company.crm.country`) is the CRM's value as it is: « France », « FR », or a whole place written by an import (« Montbonnot-Saint-Martin, Auvergne-Rhône-Alpes, France », seen on a real portal). Jipup never cleans it: `j.qualifyCompany` with `completeMissingFacts` fills `c.company.country` only when it is empty. In a rule or an `if`, test a piece of it: `contains(lower(c.company.country), 'france')`, never `c.company.country == 'France'`, which misses the other forms. Before writing the rule, read the values the CRM holds with `search_crm_records` on the property (`country`), and add the codes it shows (`|| lower(c.company.country) == 'fr'`). Write a country back to the CRM only from a source that gives the country alone, never by copying this value.
- The company enrichments fill fields the CRM read never gives, empty until a step fills them: `c.company.linkedinUrl`, `.website`, `.headcount` (LinkedIn's, next to `.employees`, the CRM's), `.address`, `.zip`, `.city`, `.siren`, `.siret`, `.ape`, `.legalForm`. A value the CRM keeps in a property of its own is read under `c.company.crm` (or `c.crm` on a company), for example `c.crm.linkedin_company_page`.
- An enrichment fills `c` in memory for the next steps; nothing reaches the CRM without a write block.
- `ev` is the event that started the run (`ev.type`, `ev.data`), absent on a schedule.
- `onError: "continue"` in a step's settings lets the record go on past that step's failure.

## Refused

Loops (`for`, `while`, `.map`, `.forEach`: repeat a step with the `forEach` setting instead, below), functions (declared or arrow), `await`, `let` and assignments, `try` / `catch`, classes, any import other than the kit, `import()`, `require`, `process`, `globalThis`, `fetch`, `eval`, `Function`, JavaScript methods on values (`.toLowerCase()`), template literals with `${}` (write `{{ }}` in a plain string), `?.`, `a ? b : c`, computed keys, a block inside a condition, a step name used twice, `in` in code (write `contains(list, x)`), a domain called but not declared or declared but never called, a secret outside `j.http`, a write in `prepare`, a 4th `j.search` in a record, a `forEach` inside a `forEach` or one whose list comes from `item`, a condition in a `forEach` step other than `where`, an `if` that reads `item`, a `where` without `forEach`, a `forEach` on an enrichment without `item` in its settings, an `on:` target the run did not obtain. Each refusal comes with its line and what to write instead.

## Blocks

| Block | Does | Paid | Needs on `c` | Returns |
|---|---|---|---|---|
| `getRecord` | Reads the record again with more `properties`; with `on: { object: "deal", id }`, a deal: the deal of the event (`"{{ev.data.deal.id}}"`) or one a deal search found | no | | the record; on a deal `{ id, name, url, properties }` |
| `search` | Searches records of the CRM: `object` (`contact`, `company`, or `deal` on HubSpot), `segmentId` or `filters` / `filterGroups`, `properties`, `limit` (25, 100 at most); 3 per record | no | | `{ results, total, truncated }`, each result `{ id, name, url, properties }`; a deal in the shape of `ev.data.deal` |
| `aggregateDeals` | Counts and adds up HubSpot deals: deal-search `filters` / `filterGroups`, `groupBy`, `metrics`; 1 per record | no | | `{ currency, timeZone, groups, total, otherCurrencies, scanned, matched, capped }`, each group `{ key, label, ...metrics }` |
| `reverseEmail` | Finds the person behind the email | yes | `email` | `{ found }`, fills the name, job title, URL, company |
| `reversePhone` | Finds the person behind the number (`phone`, `country` to give another one) | yes | `c.mobilePhone`, or the `phone` setting | `{ found }`, fills the name, job title, URL, company |
| `findLinkedinProfile` | Finds the LinkedIn URL | yes | names, company | `{ found, url }`, fills `linkedinUrl` |
| `scrapeLinkedinProfile` | Reads the profile | yes | `linkedinUrl` or names and company | `{ found, jobTitle, companyName }`; also fills `c.company.linkedinUrl` and `c.company.domain` of the current employer when they are empty (never `c.company.name`: read `c.companyName`) |
| `enrichContact` | Professional email and mobile (`type`: `email`, `phone`, `both`); with `forEach`, of each person of a list | yes | names, and company, domain or URL | `{ email, mobile, emailCertainty }`, fills `email` and `mobile`, and `c.company.domain` from a work email when it is empty (never from gmail.com and the like, never `c.company.name`); with `forEach`, each element completed. The email is taken as valid: no `verifyEmail` after it unless the user asks; `emailCertainty` (`verified`, `probable`, `unknown`, `""` without an email) is what the provider said of it |
| `verifyEmail` | Checks the email can receive mail, sends nothing (`email` to give another one); with `forEach`, each email of a list | yes | `c.email`, or the `email` setting | `{ emailStatus, emailFlags, verifiedAt }`; with `forEach`, each element completed |
| `findLinkedinCompany` | Finds the company's LinkedIn page | yes | company name, domain or website | `{ found, url }`, fills `company.linkedinUrl` |
| `scrapeLinkedinCompany` | Reads the company's LinkedIn page | yes | `company.linkedinUrl`, or its name or domain | `{ found, industry, headcount, domain, website, description }`, fills `company.*` |
| `enrichLegal` | French legal data (`siren` or `siret` to give them); several matches: `needsReview` and `candidates`, nothing billed | yes | company name, or a SIREN or SIRET | `{ found, needsReview, siren, siret, ape, legalForm, ... }`, fills `company.siren`... |
| `findCompanyDomain` | Finds the company's website and domain from its name | yes | company name | `{ found, domain, website, scope, evidence }`, fills `company.domain`, `company.website` |
| `detectJobChange` | Compares the CRM's company and title with the profile today; emits no event | yes | names, company | `{ found, jobChange, newCompany, newJobTitle, previousCompany, previousJobTitle }` |
| `findPeople` | The people of the record's company, persona by persona (`personas`: 1 to 4, `titles` or `booleanQuery`, `maxContacts` 1 to 10, 1 by default; `mode`, `countries`, `companyLinkedinUrl`, `domain`) | yes, 1 per person found | company page, domain or website | `{ results, total, companyLinkedinUrl }`, each person without email nor phone |
| `qualifyPerson` | Judges the job title against the personas of the company context (all of them without settings; `fromContext: { personas: [...] }` for some), or `criteria`, or `fromAgentId`; `jobTitle` to give another one; with `forEach`, each person of a list, 12 at most | yes | `jobTitle` | `{ fit, qualified, reason, persona, level, department, criteriaSource }`; with `forEach`, each element completed |
| `qualifyCompany` | Judges the company against the segments of the company context (priority A and B without settings; `fromContext: { segments: [...] }` for some, any priority), or `criteria`, or `fromAgentId`; `completeMissingFacts`; `webFacts` (`crm`, `funding`, `sales_hiring`: searched on the web first, as `webResearch` does, each at its price) | yes | company name or domain | `{ fit, qualified, reason, segment, completion, completedFrom, criteriaSource, facts }`; `facts.crm`, `facts.funding`, `facts.salesHiring` with `webFacts` only (`status` `found`, `unknown` or `unavailable`; only `found` was judged on); sends what `c.company` knows, its LinkedIn page included, which `completeMissingFacts` reads instead of looking one up. `completion` says why a company stays `unknown` (`page_not_found`, `page_unreadable`, `nothing_new`, `rejudge_failed`; `completed` when a fact was added; `""` when none was tried), `completedFrom` the page read. A company known by its name alone completes poorly: `j.findLinkedinCompany` or `j.findCompanyDomain` first when `c.company` has neither |
| `webResearch` | One question about the company of `c` answered from the web, with evidence Jipup checked in the pages: `question` a measured template (`business_model`, `target`, `crm`, `funding`, `sales_hiring`, `fleet`) or `{ text, outputSchema }`; `sinceMonths` for a dated one; `fresh: true` to search again | yes, at real cost: usually 0.80 to 1.34 credit a question | company name or domain | `{ status, found, answer, value, evidence, reasoning, engine, engineLabel, asOf, fromCache, notice }`; `status` `found`, `estimated` or `unknown` (`value` `null`); fills nothing |
| `google.search` | One search of Google via Serper, its raw results 10 per page: `query` (a template, 400 characters at most), `page` (1 to 10), `country` and `language` (2-letter codes, `fr` by default), `timeRange` (`day`, `week`, `month`, `year`) | yes, at real cost: 0.15 credit a search | | `{ engine, engineLabel, query, page, results }`, each result `{ position, title, url, snippet, date }`; fills nothing |
| `exa.answer` | One question to Exa: `query` (a template, 500 characters at most) | yes, at real cost: about 0.75 credit a question | | `{ engine, engineLabel, query, answer, sources }`, each source `{ url, title, quote, publishedAt, verified }`; fills nothing |
| `runPrompt` | A structured answer from a model (`model`, `instructions`, `context`, `outputSchema`) | yes | | the answer |
| `score` | Adds the points of the rules that hold, picks a tier (`rules`, `tiers`); a rule with `decay: { since, halfLifeDays, maxDays }` ages by half-life, `cluster` adds a bonus for close signals | no | | `{ points, tier, explanation, recent }` |
| `combine` | `fit` × `signal` / `scale` (100) into a value and a tier (`tiers`), a mark empty counting 0 | no | | `{ value, tier, fit, signal, explanation }` |
| `tierChange` | Whether the record just entered a watched tier (`tier`, `watch`, `cooldownDays` 30, `previous`), from the flow's memory; not in `prepare` | no | | `{ entered, left, previous, current, lastEnteredAt, held }` |
| `route` | Picks the owner: `rules`, `accountFirst`, `fallback` (`pool` and `key`, or `owner`), `onlyIfUnassigned`, `assign` | no | | `{ id, email, name, source, rule, assigned }` |
| `updateRecord` | Writes `values` (`null` empties a property) | no | | nothing |
| `assignOwner` | Sets the owner (`ownerId`, `ownerEmail`, or `ownerPool` and `poolKey`) | no | | nothing |
| `addNote` | A note (`text`) | no | | nothing |
| `createTask` | A task (`subject`, `dueAt`, `body`, `ownerEmail` or `ownerId`; the record's owner by default) | no | | nothing |
| `setLifecycleStage` | Moves to a `stage` (value or label), forward only unless `allowBackward`; HubSpot | no | | `{ stage, previousStage, changed }` |
| `attachCompany` | Makes `companyId` the contact's primary company; `c.company` becomes it | no | a contact | `{ company, previousCompany, alreadyAttached }` |
| `createRecord` | Creates a contact or a company (`object`, `values`, `fromPerson` for a person of `findPeople`, `companyId` for a contact's company) unless it is there already; `onFound: "fill"` completes a record found | no | a value that is not empty, or a `fromPerson` | `{ id, created, found, outcome, matchedBy, name, url, filled?, unmapped? }` |
| `deleteRecord` | Deletes the contact (`reason`); refused with a deal or recent activity | no | | nothing |
| `slack` | A message to an owner (`to`, their email), a `channel`, or the default channel | no | | nothing |
| `http` | Calls a declared domain in https, secrets as `{{secret:NAME}}` | no | | `{ status, body }` |
| `wait` | Pauses the record: `days`, `hours` (1 hour to 90 days), or `until` a date; `unless` a condition checked once a day | no | | `{ waited }`: `"elapsed"`, `"condition"`, `"date_passed"` |
| `approve` | Pauses the record until a person answers: `to` (an email, private message) or `channel` (a Slack id, `approvers` to restrict), `text`, `choices` (2 or 3), `expiresInDays` (7, 30 at most) | no | | `{ choice, by, at }`, `choice` the label or `"expired"` |
| `recall` | Reads a `key` of the flow's memory; allowed in `prepare` | no | | `{ found, value, at }` |
| `remember` | Writes a `key`: `value`, or `increment: 1`; `onlyIfAbsent` to reserve; `ttlDays` (365, 730 at most) | no | | `{ written, value, at, expiresAt }` |

**Web research is a fact only when it is `found`.** `j.webResearch` asks the web one question about the company of `c` (its name, else `c.companyName`, and its domain: send a company with a domain when you can, it avoids namesakes). Write a value to the CRM behind `if (x.found)` only: `estimated` is never a fact (it comes only from a mode a flow does not use today, but guard it all the same), and `unknown` has `value: null`. Name the source in the write's `reason` or the note: `{{x.engineLabel}}` (Exa by default, a Google search as the fallback and for a workspace that keeps AI in Europe) and `{{x.evidence[0].url}}`. The values per template: `crm` a name (`"HubSpot"`); `funding` `{ raised, kind, amountEur, month }`, a primary round only when `raised` is true (`kind` tells a secondary, an acquisition, a debt); `sales_hiring` `{ hiring, roles }`; `fleet` `{ vehicles, year }`; `business_model` `"B2B"`, `"B2C"` or `"mixed"`; `target` a sentence. A free question is not measured by Jipup: say so to the user. Price: the real cost of the search on the same meter as `runPrompt`, usually 0.80 (Exa answered) to 1.34 credit a question, billed when the engine found nothing too, free from the workspace's cache (90 days for `business_model` and `target`, 30 for `crm` and `fleet`, 7 otherwise) and when Jipup's checks turned the answer `unknown`. Each question is a step and a search: ask only what the flow uses. It holds 2 credits under `creditsPerRunMax` while it runs. When the fact must decide a segment (a note "uses HubSpot"), pass it to the judgement instead: `j.qualifyCompany(..., { webFacts: ["crm"] })` searches it the same way, at the same price, judges with it when it is found, and returns it in `facts.crm` (2 more credits held per fact under `creditsPerRunMax`).

**A named engine, only when the user wants to choose it.** `j.google.search("name", c, { query })` and `j.exa.answer("name", c, { query })` call one engine by its name, as `model` does in `j.runPrompt`. Take them when the user wants their own engine and model (Google results read by `j.runPrompt`, recipe 10 of [patterns.md](patterns.md)), or Exa's own answer to judge in the flow; otherwise `j.webResearch`, which routes, falls back and checks. `query` is a template: name the company and its domain (`"{{c.company.name}} {{c.company.domain}} levée de fonds"`). No fallback: an engine turned off or down fails the step with `engine_unavailable`, nothing billed; `onError: "continue"` gives `null` and lets the flow ask the other engine. `j.exa.answer` is refused for a workspace that keeps AI in Europe (`engine_outside_eu`); `j.google.search` is not (only the query is sent). Nothing is checked like `j.webResearch`: the Google snippets are raw, and Exa's answer is never corrected; its `sources[i].verified` says whether Jipup found the quote in the page. Guard a write on it, and name the engine and the page in the write's `reason` or the note. Billed per call at real cost, the empty result included, no cache; the step holds 1 credit (Google) or 2 (Exa) under `creditsPerRunMax`. A list in a template gives its JSON: `context: { results: "{{s.results}}" }` hands the results to the model.

**The company context.** The personas, ICP segments and exclusions written once in Jipup, on the Context page (`get_company_context` reads them, free). `qualifyPerson` and `qualifyCompany` without `criteria` nor `fromAgentId` judge against it, its excluded titles, domains and companies included; `fromContext` names some cards by key (one of `criteria`, `fromAgentId`, `fromContext` at most). `criteriaSource` in the output says what was read: `{ context: { version } }`, kept in the step's trace. A card is read in an expression with `j.context.persona("<key>")` or `j.context.segment("<key>")`: its fields (`name`, `titles`, `levels`, `departments`, `exclusions`, `role`; for a segment `industries`, `countries`, `sizeMin`, `sizeMax`, `notes`, `priority`) and `body`, its text. Write it where it is used (`titles: j.context.persona("revops").titles`, `"{{j.context.segment('saas-fr').name}}"`), in a step's settings or an `if`: never bound with `const`, never in a trigger, `select`, `keep` or a constant. Keys are written as they are: `validate_flow` checks them against the workspace's context (`unknown_context_key`, with the key and its line) and refuses a judgement without settings when the context has no persona, or no segment of priority A or B (`missing_criteria`). A card removed after the deployment fails the record that reads it, with a message that names it; the run goes on.

`criteria` of `qualifyPerson` and `qualifyCompany` takes the same shape as the judgement tools, every key written, an unused list empty: a persona is `{ name, departments, levels, titles, exclusions }` (levels and departments are codes of the qualification taxonomy, a persona with titles needs a level), a segment `{ name, industries, countries, exclusions, sizeMin, sizeMax, notes }` (`null` sizes, `""` notes). `validate_flow` refuses a criteria written as literals (in the step or a constant) that the brick would refuse at every call, with the path of what is missing (`criteria.personas[0].titles: Required`); one built with `{{ }}` is checked at the run.

Guard each paid block with an `if` on what it needs: a record without it fails the step (`missing_input`), nothing billed. `validate_flow` and `deploy_flow` warn about such a step with no guard (no `if` citing one of the fields it needs, no earlier step filling one, no `onError: "continue"`): what each block needs is in its warning. A warning, never a refusal; fix it all the same. Owners are written by email or by their CRM id from `list_crm_owners`; a round robin takes 2 to 20 owners and a `key` (the rotation's name, Jipup keeps the counter). An enrichment fills `c` **in memory only**: write what it found with `j.updateRecord`, or it is lost at the end of the record. A list in a template (`"{{item.emailFlags}}"`) renders as text, `[]` when empty: write `"{{join(item.emailFlags, ', ')}}"`, or leave it out. An email or mobile lookup on a person nothing confirms (no profile found) may return someone else with the same name: write a found value over an existing one only after a step that confirms the person, such as `j.detectJobChange` with `jobChange: "unchanged"` or a profile read.

`j.createRecord` looks for the record before creating it (a contact by email, LinkedIn URL, then first and last name at the company; a company by domain, LinkedIn page, name): one already there comes back `found: true` with its id, never twice. It respects the workspace's switch for HubSpot contact creation (`creation_disabled`), and the flow's daily cap (`creation_cap`).

**Write everything known about the person**, not only the email and the name. A contact created without its job title, its LinkedIn URL or its company escapes the next searches and checks (a `j.search` on `jobtitle` no longer finds it, a job change cannot be checked without its LinkedIn URL). For a person of `j.findPeople` (each element, kept through `enrichContact`), write `fromPerson: "{{item}}"`: Jipup writes its first and last name, email, job title, LinkedIn URL and mobile (to the properties the workspace maps, never a guessed one), city, country and company name. `values` comes on top, for what the person does not carry or to replace one of its values (`values: { jobtitle: "Head of Marketing" }` for a long title), and wins for the same property. A field the CRM does not take is left out and listed in `unmapped` (ActiveCampaign: job title, company, city, country); a value that comes out empty is left out.

**A record found takes nothing by default.** `onFound: "fill"` writes the values into its empty properties, in one update, never over a value (`filled` lists them, the dry run says what it would fill). The workspace's write rules per field do not apply: the flow does what its code says. The approval screen shows « Fills the empty fields of a record already in the CRM, never overwriting a value »: say it in the plan. To replace a value, `j.updateRecord` with `on: { object: "contact", id: "{{made.id}}" }`.

## Lists: `j.search`, `forEach`, `on:`

- **`j.search`** returns one page of records: 25 by default, 100 at most, no cursor (for every match, a batch flow). **3 per record** at most, all branches counted, free. On HubSpot, the contacts of a company are searched by association: `{ property: "associations.company", operator: "eq", value: "{{c.company.id}}" }` (also `associations.contact` on companies, `associations.deal` on both; `eq` and an id only), never by email domain, which misses the contacts with another domain. On ActiveCampaign, a segment or one exact email only.
- **Deals (HubSpot): `object: "deal"`**, in any flow. Each result has the shape of `ev.data.deal` (`id`, `name`, `amount` a number, `currency`, `closeDate`, `createdAt`, `ownerId`, `pipeline.label`, `stage.label` / `.won` / `.closed` / `.probability`, `url`, `companyId`, `contactIds`) plus `properties` as text. Filter on deal properties (`amount`, `closedate`, `notes_last_updated`, `hubspot_owner_id`...), on `stage.won` / `stage.closed` (`eq`, `"true"` or `"false"`), on `pipeline` / `dealstage` by id **or by exact label** (write the label or `stage.won`, never an id read elsewhere: `validate_flow` refuses an unknown stage and gives the closest), and on `associations.company` (`"{{c.id}}"` on a company flow, `"{{c.company.id}}"` on a contact flow) or `associations.contact` (`"{{c.id}}"`). No `segmentId` of deals yet. A deal found is a target of `updateRecord`, `addNote`, `createTask`, `getRecord` (below). If `validate_flow` says HubSpot must be reconnected for deals, tell the user to reconnect HubSpot in Jipup (Integrations, HubSpot card), then validate again. Recipe 11 of [patterns.md](patterns.md).
- **`filters` or `filterGroups`**, never both. `filters` is one list of conditions, all required (AND). `filterGroups` is for an OR: **a list of lists of conditions**, a record matches when it meets every condition of one inner list:

  ```ts
  filterGroups: [
    [{ property: "associations.company", operator: "eq", value: "{{c.company.id}}" }, { property: "jobtitle", operator: "contains", value: "marketing" }],
    [{ property: "associations.company", operator: "eq", value: "{{c.company.id}}" }, { property: "jobtitle", operator: "contains", value: "CMO" }],
  ],
  ```

  Never objects: `[{ filters: [...] }]` is refused. HubSpot's limits: **5 groups, 5 conditions per group, 18 conditions plus groups in all** (the example counts 4 conditions plus 2 groups, 6). A condition shared by every group is written in each. `contains` looks for a whole word of the text (`marketing` finds « Head of Marketing », not « Marketingdirector »). `in` takes `values: [...]` and matches **exact values only**: several `eq` on one property go in one `in` (a stage, a country, a dropdown), but it is useless on a job title, which is never written the same way twice; for titles, one `contains` per group.
- **`forEach: "<list>"`** repeats a step once per element, `item` in its settings and texts, **40 elements at most** (past them the first 40, said in the trace). It takes a list as an expression string: `"found.results"`, `"people.results"`, or the output of an earlier `forEach` step (`"emails"`). It returns one output per element (`null` for an element that failed). Blocks that take it: `updateRecord`, `assignOwner`, `addNote`, `createTask`, `setLifecycleStage`, `attachCompany`, `createRecord`, `runPrompt`, `slack`, `http`, and `enrichContact`, `verifyEmail` and `qualifyPerson` with `item` in their settings (each element comes back completed: `email`, `mobile` and `emailCertainty`, `emailStatus` and `emailFlags`, or the verdict `fit`, `qualified`, `reason`, `persona`, `level`, `department`, `persona` then being the judgement's, not the search's). **`qualifyPerson` goes through 12 people at most**, and Jipup must know before the run that the list holds no more: the results of a `j.findPeople` whose `maxContacts` add up to 12 at most (1 per persona by default), of a `j.search` with `limit: 12` or less, or the output of a `forEach` step over them; any other list is refused. One level. **`where: "<expression>"`** keeps only the elements where it holds, `item` in it (`where: "item.email != ''"`): the others are skipped, with no call, no credit and no write, `null` in the output (an enrichment gives them back as they are), counted as skipped in the trace. No `if` in the step nor around it reading `item`, and never a guard on the first element (`if (emails[0].email != "")`), which decides for the whole list; each element has its own idempotency key and credit hold; a resume replays only the elements not done.
- **`j.aggregateDeals`** counts and adds up HubSpot deals with the filters of a deal search (`stage.won`, `pipeline`, `associations.company` with `{{c.company.id}}`...), `groupBy` (`owner`, `stage`, `pipeline`, `closeMonth`, `createMonth`, `company`, or none) and `metrics` (`count`, `sumAmount`, `avgAmount`, `avgDaysToClose`): `won.total.sumAmount`, `won.groups[0].label`. Read-only and free, **1 per record** and 1 in `then`, 40 seconds of reading at most (`capped`): narrow it to the record when the flow runs on records. Amounts in the account's currency (`currency`), the others in `otherCurrencies`, never converted.
- **`on: { object, id }`** sends a write to another record than `c`: `updateRecord`, `assignOwner`, `addNote`, `createTask`, `setLifecycleStage`, `attachCompany`. The id must name a record the run obtained: a `j.search` result (`"{{found.results[0].id}}"`, or `"{{item.id}}"` with `forEach: "found.results"`), a record `j.createRecord` created or found (`"{{made.id}}"`, or `"{{item.id}}"` with `forEach: "made"`), or the company of `c` (`"{{c.company.id}}"`, `object: "company"`). `updateRecord`, `addNote`, `createTask` and `getRecord` also take `object: "deal"`: a deal a `j.search` of deals found (`"{{item.id}}"` with `forEach: "deals.results"`, or `"{{deals.results[0].id}}"`), in any flow, or in a flow started by a deal the deal of the event (`"{{ev.data.deal.id}}"`). Anything else is refused. The deals written count in `maxRecordsPerDay`, once each a day. The approval screen says the flow "also writes to other records than the flow's".
- The list functions work on these lists in record mode too: `count`, `pluck`, `join`, `groupBy`, `min`, `max` (`"{{min(pluck(won.results, 'closeDate'))}}"`: the first signature). There is no filter function: filter a search in its `filters`, any other list (`people.results`, the output of a `forEach`) with `where` on the step that goes through it.

## Wait, ask, remember

`j.wait` and `j.approve` **pause** the record: it waits in Jipup's database, not in a running machine, and picks up at the next step. A run whose records are all done or paused is `waiting` and does not count in the 3 runs at once.

- **Where**: in `run` of a record flow only. Refused in a `forEach`, in `prepare`, in `then` and in a batch flow. **5 pauses at most per flow**, `j.wait` and `j.approve` together.
- **When the record wakes**, it is read again from the CRM and its values win; what earlier steps found without writing stays in their outputs. The steps before are never run nor paid again, and the `if` before the pause keep the branch they took. A record deleted meanwhile ends « introuvable ».
- **`unless`** is checked once a day on the record read again, and on arrival (already true: no wait). An empty CRM field reads `""`, not `null`: write `unless: "c.ownerId"`, never `"c.ownerId != null"`, which already holds on a record without an owner. `until` takes a template (`"{{c.crm.next_meeting}}"`, `"{{inDays(3)}}"`); a past or empty date does not wait, a date more than 90 days ahead fails the step (`wait_too_long`).
- **`j.approve`** creates a card in Jipup (the flow's « À valider » tab) and, when Slack is connected, a message with one button per choice. `to` is an email (`"{{c.ownerEmail}}"` for the record's owner): only that person answers on Slack. `channel` is a Slack channel id written as it is (`"C0123ABCD"`): any member answers, unless `approvers` lists the emails allowed. Neither: Jipup only. In Jipup an owner or an admin answers, through the API a key with Agents (`resolve_review` with `choice`). The first answer wins. `choices` are labels written as they are (`["Valider", "Refuser"]` by default), never `"expired"`. Test the answer with `if (ok.choice == "Créer")`: with no `if`, nothing changes, and an expiry (`"expired"`) takes no branch, the safe default. 50 Slack requests a day per person; past them the card waits in Jipup only.
- **A creation or deletion inside an `if` on the answer** is shown « after the approval of ... » on the flow's page and in `deploy_flow`: say it in the plan the same way.
- **The memory** belongs to the flow, every version together; two flows share nothing. Keys are texts with `{{ }}` (200 characters once rendered), values up to 2 KB, kept `ttlDays` from each write. `j.remember` is a write: refused in `prepare`. **To do something once per key (once a month per account), reserve it**: `j.remember` with `onlyIfAbsent: true`, then act only `if (claim.written)`. Two records of a run read by `j.recall` at the same moment both find nothing and both act; `onlyIfAbsent` gives `written: true` to one only. Keep `j.recall` to read what the flow noted (a count, a date). `increment` counts under a lock and a resume never counts twice. 100,000 keys per flow (`memory_full` past them).
- **A paused flow** (« Mettre en pause » in Jipup) keeps its records waiting; a `j.wait` that ends during the pause is cancelled, a request answered or expired during the pause keeps its answer for the resume. Retiring the active version or stopping the run cancels waits and requests.
- **Free**: waiting, asking and remembering cost no credit.

## Expressions and templates

- Conditions: `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, `+ - * / %`. A number and a number written as text are equal.
- `in` is for the rule strings only: `{ si: "c.company.industry in ['Software', 'Fintech']", owner: "..." }` and `where: "ev.data.kind in ['promotion', 'company_change']"`. It matches exact values: keep it for values the CRM writes one way (a dropdown, a stage, an event kind). A country is free text: test it with `contains`, as in [The file](#the-file).
- Functions: `daysSince`, `hoursSince`, `daysUntil` (calendar days to a date, negative once passed), `lower`, `upper`, `trim`, `replace(x, 'old', 'new')` (plain text, every occurrence), `split(x, ';')` (pieces trimmed, empty ones left out), `contains`, `startsWith`, `coalesce`, `round`, `pow`, `now`, `today`, `inDays`, `domainOf` (of an email or a website: `'acme.fr'`), `phoneE164(x, 'FR')` (`null` when unsure: a national number needs its country), and for lists `count`, `join`, `pluck`, `groupBy`, `min`, `max` (numbers, else texts: the earliest or latest ISO date), `sum`. Import the ones you call in code. No regular expression, no `**`, no method (`.trim()`, `.replace()`): the function instead.
- **Clean for free before paying a model.** A domain, a phone in E.164, a list in a text, a value with stray spaces or the wrong case: these functions do it at no cost. Keep `j.runPrompt` for what they cannot read (a free-text title, a country written ten ways). Personal mailboxes: `contains(PERSONAL, domainOf(c.email))` with a constant list, never a chain of `contains(c.email, ...)`. A score that fades by half every 30 days: `round(points * pow(0.5, daysSince(c.crm.last_signal_at) / 30))`.
- **A signal score ages, a priority combines.** For buying signals, never cut a signal into steps of 30 days with precomputed points: one rule per signal with `decay: { since: "c.company.crm.jipup_signal_fundraising_on", halfLifeDays, maxDays }` (`c.crm.` on a flow of companies; Jipup writes one date per kind of signal subscribed to, `jipup_signal_<kind>_on`) (the explanation gives each age), `cluster` for signals that come together, then `j.combine` with the fit (`fit` × `signal` / 100) and the tiers, written there only: the `if` and the texts read `priority.tier`, never a threshold of their own. The alert on entry is `j.tierChange` with `previous` on the CRM tier property, never a `j.remember` key nor a read of the old tier before writing.
- **A word in a text is a whole word.** `contains` on a text finds any piece of it: `contains(lower(c.jobTitle), 'intern')` holds for « International Sales Director », and `'cto'` for « Director ». In a `j.score` rule, an `if` or an exclusion, pad the text and the word with spaces: `contains(' ' + lower(c.jobTitle) + ' ', ' intern ')` holds for « Sales Intern » and not for « International ». The expressions have no other word boundary: a word glued to punctuation (« Intern, Marketing », « Intern/Stagiaire ») is missed, so add the forms the CRM shows (`' intern,'`, `' intern/'`), read with `search_crm_records` on the property. A whole word still says nothing of its role in the title: « assistant » is a whole word in « Assistant Director ». To judge a role or a level from a title, use `j.qualifyPerson` (paid per record, it reads the title as a whole), and keep word rules for words that cannot mislead.
- Templates: `"Call {{c.firstName}} before {{inDays(2)}}"`; `{{secret:NAME}}` only in `j.http`.

## Batch mode

For a set of records at once, sorted and capped: `mode: "batch"`, started by `onSchedule` or by hand, over a `select` (a `segmentId`, or `filters` of `{ property, operator, value }`), 10,000 records at most a run, in four parts:

```ts
import { defineFlow, onSchedule } from "@jipup/flows";

export default defineFlow({
  name: "Weekly Tier 1 push",
  trigger: onSchedule("0 8 * * 1", { timezone: "Europe/Paris" }),
  mode: "batch",
  select: { filters: [{ property: "jipup_tier", operator: "eq", value: "Tier 1" }, { property: "hubspot_owner_id", operator: "is_empty" }] },
  creditsPerRunMax: 300,
  prepare(c, j) {
    const owner = j.route("pick", c, { fallback: { pool: ["ana@acme.com", "bob@acme.com"], key: "weekly" }, assign: false });
  },
  keep: { sortBy: [{ by: "c.crm.jipup_score", order: "desc" }], limitPer: { key: "p.owner.email", n: 10 } },
  run(c, j, p) {
    j.assignOwner("assign", c, { ownerEmail: "{{p.owner.email}}" });
  },
  then(lot, j) {
    j.slack("summary", { forEach: "groupBy(lot.kept, 'p.owner.email')", to: "{{group.key}}", text: "{{count(group.items)}} leads for you: {{join(pluck(group.items, 'c.fullName'), ', ')}}" });
  },
});
```

- `prepare(c, j)` reads and judges each record, **never writes** (a write there is refused). `j.route` there takes `assign: false`: it picks the owner without assigning; a round robin gives each record the turn of its place in the batch.
- `keep` decides once, declaratively: `sortBy` (by expressions on `c` and `p`), `limitPer` (`key`, `n`).
- `run(c, j, p)` acts only on the records kept; `p` holds what `prepare` bound (`p.owner.email`).
- `then(lot, j)` acts once on the whole lot: `lot.kept`; `j.slack` with `forEach` sends one message per group, `group.key` and `group.items` in its texts.

## Limits

50 steps per flow, 5 minutes per record (the waits for its bricks included, not a pause of `j.wait` or `j.approve`; the elements of a `forEach` one after the other), 3 runs of flows at once in a workspace (a dry run included), 10 records per dry run, 200 records per day on event triggers unless `maxRecordsPerDay` says otherwise, 3 `j.search` per record, 5 groups of 5 conditions and 18 conditions plus groups per search, 40 elements per `forEach` (12 for `j.qualifyPerson`), 200 creations a day per flow unless `maxCreatesPerDay` says otherwise, 4 personas per `j.findPeople`, 10,000 records per batch run, 5 pauses per flow, 10,000 records waiting at once per flow, 100,000 memory keys per flow, and the credit cap of each run.

## Refusals and failures you will meet

| You see | It means | Do |
|---|---|---|
| `flows_disabled` | Flows are not open to this workspace | Say so; propose an agent or a recipe |
| `insufficient_scope` with `missingScopes` | Should not happen: every key can do everything | The entry skill's stop: a new key |
| `flow_exists` with `agentId` | A flow has that name | Deploy with that `agentId`, or rename |
| `invalid_transition` on activation of a draft | The workspace requires an approval and the version is not approved yet | Wait for an owner or an admin to approve it in Jipup |
| `too_many_flow_runs` | 3 runs of flows already going | Wait and try again |
| `missing_input` on a step | The record lacks what the block needs | Guard the step with an `if` |
| `invalid_owner` | An owner email or id is not an active owner | Check with `list_crm_owners` |
| `secret_not_linked` | The secret is not linked to that domain | An owner or admin links it on the secrets page |
| A step failed past the credit cap or the 5 minutes | The run stopped there | Estimate and launch again with `resumeRunId` (plus `recordIds` to take only some records): the steps that succeeded are not paid again |
| `creation_cap` on a `createRecord` step | The flow created its `maxCreatesPerDay` today | The rest waits for tomorrow; raise the cap only on the user's word, in a new version |
| `creation_disabled` | HubSpot contact creation is switched off on Jipup | Say so; companies are still created |
| A 4th `j.search` refused | 3 searches per record | Ask more of one search (`filterGroups`, `properties`) |
| `on:` refused | The id does not come from the run | Target a `j.search` result, a `j.createRecord` output, or `c.company.id`; a deal: a result of a `j.search` with `object: "deal"` |
| `on.object "deal" without a deal trigger` | `"{{ev.data.deal.id}}"` in a flow that also starts otherwise | Keep only `deal.created` / `deal.updated` triggers, or search the deals with `j.search` (`object: "deal"`) and write on the deals found |
| `forEach` refused on an enrichment | It names no `item`: it would pay the lookup of `c` again | Give its input from `item` (`email: "{{item.email}}"`, `jobTitle: "{{item.jobTitle}}"`) |
| `unknown_context_key: persona "<key>"` (or segment) | The key is not a card of the company context (a typo, a card renamed or removed) | Take the key from `get_company_context`, or add the card with the user (`update_company_context`) |
| `missing_criteria: j.qualifyPerson(...) reads the company context` | A judgement without settings, and the context has no persona (or no segment of priority A or B for `j.qualifyCompany`) | Fill the context with the user, or name segments of any priority with `fromContext` |
| `forEach of j.qualifyPerson` refused | The list may hold more than 12 people, or its length is not known before the run | Lower the `maxContacts` of `j.findPeople` (their sum), `limit: 12` on `j.search`, or go through one of those lists |
| A record stops at a `forEach` past the 5 minutes | Too many elements, each enriched | Fewer `maxContacts`, or a batch flow |
| A pause refused at `validate_flow` | `j.wait` or `j.approve` in a `forEach`, `prepare`, `then`, a batch flow, or a 6th pause | Move it to `run` of a record flow; a batch that waits is a scheduled flow |
| `wait_too_long` on a `j.wait` step | The date of `until` is more than 90 days ahead | `onError: "continue"` to go on without waiting, or a date on the record and a batch flow ([patterns.md](patterns.md)) |
| `pause_cap` | 10,000 records already wait in this flow | Say how many wait (`get_agent_run`); shorter waits, or a tighter `where` |
| `already_waiting` in a run | A new event for a record that waits in the flow: ignored | Nothing to do: the record goes on when it wakes |
| `409 records_waiting` on `retire_flow_version` | Records wait in the flow (`j.wait`, `j.approve`) | Say how many; `cancelWaiting: true` only on the user's word |
| `409 review_closed` on `resolve_review` | Someone answered first, or the request no longer waits (expired, cancelled) | Read the card again (`list_agent_reviews`) and say who answered |
| `memory_full` | 100,000 keys in the flow's memory | Shorter `ttlDays`, fewer keys, or `clear_flow_memory` on the user's word |
