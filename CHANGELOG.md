# Changelog

Every version is the same in the Claude Code and Codex manifests and in each skill.

## 0.16.0

- `jipup-flows`: Jipup writes a signal score on each HubSpot company, `jipup_signal_score`, updated every night: a priority starts from it (`j.combine`) and a `j.score` of the signals is only for another rule (`references/writing.md`, `references/patterns.md`).
- `jipup-flows`: a change made with `set_signal_crm_settings` (validity, weight, action) applies to the signals already received: every company that had one is recomputed.

## 0.15.0

- `jipup-flows`: Jipup writes each buying signal on its HubSpot company itself (the `jipup_signal_*` properties and a note). The signal recipe reads them instead of writing a note, and a signal score ages on `jipup_signal_<kind>_on` (`references/patterns.md`, `references/writing.md`).
- `jipup-flows`: `get_signal_crm_settings` and `set_signal_crm_settings` read and change what is written, and for each kind of signal how long it is valid, its weight and the recommended action. `validate_flow` accepts the `jipup_signal_*` properties before the portal has them, and warns when nothing fills them.

## 0.14.0

- `create_crm_properties` creates up to 50 properties in one call (a data model), each under the rules of `create_crm_property`: the day's limit checked for the whole batch first (`property_cap`), then each one `created`, `existing`, `conflict` or `failed`; `dryRun` first.
- `jipup-flows`: `activate_flow` creates the properties a flow declares (`properties`) that the CRM lacks, then activates: never create them by hand first. A property there with another type (`property_conflict`) or more than the day's 100 (`property_cap`) refuses the activation and creates nothing; `test_flow` says which ones activation would create (`properties.createdAtActivation`), and `validate_flow` no longer refuses a write into a declared property the portal lacks.

## 0.13.0

- `jipup-flows`: a score of buying signals ages by half-life (`decay` on a `j.score` rule, `cluster` for close signals), and `j.combine` makes the priority fit × signal with its tiers written once (`references/writing.md`).
- `jipup-flows`: `j.tierChange` alerts once when a record enters a tier, resets when it leaves, and waits a cooldown before a new entry counts (`references/writing.md`, `references/patterns.md`).
- `jipup-flows`: ten functions in expressions (`references/writing.md`): `trim`, `upper`, `replace` and `split` on plain text, `domainOf` (of an email or a website), `phoneE164` (a national number needs its country), `hoursSince`, `daysUntil`, `sum` over a list, `pow` (a score that fades by half every 30 days). The skill cleans a value with them before paying a model.

## 0.12.0

- Deals on HubSpot. `search_crm_records` and `get_crm_record` read deals (`object: "deal"`) in the shape of `ev.data.deal`, with the filters `stage.won`, `stage.closed`, and a pipeline or a stage by its name; `list_crm_pipelines` gives the pipelines and stages (won, closed, probability); `list_crm_segments` gives the deal lists, read with `segmentId`. A contact or company list whose filters read deals is no longer refused. A HubSpot connection made before Jipup asked for deals answers `hubspot_deals_scope_missing`: the user reconnects HubSpot in Jipup, never "no deal" (`references/gotchas.md`).
- Counting deals: `aggregate_crm_deals` counts and adds up HubSpot deals by owner, stage, pipeline, month or company, on filters or a deal list (`references/gotchas.md`), and `j.aggregateDeals` does it in a flow (`jipup-flows`, `references/writing.md`).
- `jipup-flows`: `j.search` finds deals in a flow, and a deal it found is a target of `j.updateRecord`, `j.addNote`, `j.createTask` and `j.getRecord` (`on: { object: "deal", id: "{{item.id}}" }`); `min()` and `max()` in expressions (the first signature: `min(pluck(won.results, 'closeDate'))`); recipe 13, deals that sleep (`references/patterns.md`).
- Deal properties: `create_crm_property` and `list_crm_properties` take `object: "deal"`, and a flow lists the deal properties it writes in its `properties`; `validate_flow` warns about one the portal does not have yet.
- The limit of new CRM properties is 100 per workspace per day, all objects together, in place of 20 (`references/gotchas.md`).
- `jipup-flows`: inbound sources (docs.jipup.com/inbound-sources). A flow starts on an event the user's own tools send to Jipup (a demo request from the site, a reply to a campaign, a product alert): `onEvent("inbound_event.received", { where: "ev.data.source == '<name>'" })` on the contact the event names, `for: "company"` for a company flow. The skill creates the source first (`create_inbound_source`), sets where the identity sits in a tool's own JSON (`identityPaths`, `update_inbound_source`), tries it with `test_inbound_source`, and tells the user how to send: a key to send events (an events-only key) or the source's secret URL. Recipes 11 (« demo request ») and 12 (« reply to a campaign ») of `references/patterns.md`.

## 0.11.1

- `jipup-flows`: `j.findPeople` gives 1 person per persona and per company by default, in place of 3 (`references/writing.md`, `references/patterns.md`). A persona that gives its `maxContacts` is unchanged.

## 0.11.0

- `jipup-flows`: to act when target accounts recruit for a role, the skill subscribes to the new buying-signal kind `job_offers_watch` (the job offers of a segment of companies, filtered on the title: only the matching offers are delivered and billed), never to an `account_watch` with `job_offer` and a flow filtering the title, which bills every offer. Recipe 7 of `references/patterns.md` gives the keywords to propose (the role's variants in French and English) and the usual exclusion (`assistant`, `stage`, `alternance`, `intern`).

## 0.10.2

- The prices at real cost no longer quote a margin: a brick at real cost is billed for the tokens, requests and processing fee it really used (`references/prices.md`, `jipup-flows` `references/patterns.md` and `references/writing.md`). No price changes.

## 0.10.1

- Prices at real cost given as a range, never one price (docs/brief-tarification-cout-reel.md, PR 3): `references/prices.md` gives the usual range of each brick at real cost (`qualify_person` 0.06 to 0.15 credit, `qualify_company` 0.13 to 0.22, `web_research` 0.80 to 1.34, `google_search` 0.15, `exa_answer` about 0.75, `run_prompt` per 1,000 tokens), the rule (the real cost) and the link to https://docs.jipup.com/pricing. The entry skill counts before paying with that range and reads `perRecord` and `credits.usual` of `estimate_agent_run` for a flow; `jipup-flows` and `jipup-qualify-and-route` quote the same ranges.

## 0.10.0

- `jipup-flows`: the named engines (kit `@jipup/flows` 0.8.0), `j.google.search` (the raw results of a search of Google via Serper) and `j.exa.answer` (Exa's answer and its sources, each with `verified`). The skill keeps `j.webResearch` as the default and takes a named engine only when the user wants to choose the engine or the model, build their own research, or judge Exa's answer in the flow; it says that a fact found this way was not checked by Jipup, names the engine and the page in the write's `reason`, and handles `engine_unavailable` (no fallback) with `onError: "continue"`.
- `jipup-flows`: recipe 10 of `references/patterns.md`, « Your own web research: Google search, then your model »: a search on a company created, its results read by `j.runPrompt` with the model of the user's choice, a value written only when the model found it, with its source.
- `jipup-qualify-and-route`: when a segment the task uses depends on a fact the CRM cannot answer (« uses HubSpot », « raised in the last 12 months », « hiring salespeople »), the skill proposes `webFacts` on `qualify_company` (`crm`, `funding`, `sales_hiring`, only those the notes need): Jipup searches each fact on the web as `web_research` does, then judges with the facts found (an estimate never counts). The facts come back in `verdict.facts`, with their evidence and the engine that answered. The skill gives the price first (about 0.8 credit per fact with Exa, on top of the judgement) and writes a fact to the CRM only when it is `found` and the user asks.
- `jipup-flows`: `j.qualifyCompany` takes `webFacts` (kit `@jipup/flows` 0.8.0) and returns `facts.crm`, `facts.funding`, `facts.salesHiring` (`QualifyWebFactAnswer`). To judge on a fact from the web, the skill passes it to the judgement instead of a separate `j.webResearch` step the judgement cannot read; recipe 9 of `references/patterns.md` says when.

## 0.9.0

- `jipup-flows`: the block `j.webResearch` (kit `@jipup/flows` 0.7.0) answers one question about the company of a record from the web, with evidence Jipup checked in the pages: the CRM it uses, a funding round in a window, open sales roles, its fleet, who it sells to, or a free question. The skill writes a value to the CRM behind `found` only (an estimate is not a fact, `unknown` has no value), names the engine that answered and the source page in the write's `reason`, and asks only the questions the flow uses: each is a search at real cost, about 0.8 credit with Exa. It runs for real and is billed in a dry run; `overrides` forces its output (with its `engine`).
- `jipup-flows`: recipe 9 of `references/patterns.md`, « Qualify with facts from the web »: on a company created, its CRM and a funding round of the last 12 months searched on the web, written only when found, the company judged against the company context, and a task when it fits and has raised.

## 0.8.3

- `jipup`: before a task that qualifies, looks for people or writes a flow, read the company context with `get_company_context` (free): the personas, ICP segments and exclusions the workspace wrote once in Jipup, on the Context page. Use them instead of asking again; when it is empty, offer to fill it (`update_company_context`, a dry run first). Judgements without `criteria` read it by default; `fromAgentId` only when a job change agent holds what the context lacks.
- `jipup-qualify-and-route`: no longer asks for the personas and segments when the company context has them. It shows them back, asks which ones the task uses, judges without `criteria` (`fromContext` for a part of them) and gives the version read (`criteriaSource.context.version`) in the recap.
- `jipup-flows`: `j.qualifyPerson("persona", c)` and `j.qualifyCompany("company", c)` without settings judge against the company context, `fromContext` keeps some cards by key, and `j.context.persona("<key>")` / `j.context.segment("<key>")` give a card's fields where they are used (the titles of `j.findPeople`, a text). `validate_flow` refuses a key the context does not hold (`unknown_context_key`, with its line) and a judgement without settings on a context that gives it nothing (`missing_criteria`). The recipes « Find, then create what is missing » and « A new contact » read the context instead of writing criteria.
- `jipup-flows`: a country read from the CRM is free text. `c.company.country` holds the CRM's value as it is, sometimes a whole place written by an import (« Montbonnot-Saint-Martin, Auvergne-Rhône-Alpes, France »). The examples now test it with `contains(lower(c.company.country), 'france')` instead of `== 'France'` or `in [...]`, and the skill says to read the values the CRM holds before writing a rule on a country.
- `jipup-flows`: `j.qualifyCompany` says why a company stays `unknown`. Its output adds `completion`, what `completeMissingFacts` did: `completed` (a missing fact found on the company's LinkedIn page, the company judged again), `page_not_found`, `page_unreadable`, `nothing_new` (the page lacks the missing facts) or `rejudge_failed` (the first verdict stands), and `""` when no completion was tried (without `completeMissingFacts`, or a verdict already decided); and `completedFrom`, the page read (`""` when none). A flow can branch on it, for instance run `j.findLinkedinCompany` or `j.findCompanyDomain` before judging when the page was not found. `qualify_company` (MCP and API) returns the same `completion` on each company with `completeMissingFacts`, `null` when none was tried.
- `jipup-flows`: a recipe for a flow on `contact.created` (section 8 of `references/patterns.md`): each completion under the guard of what it needs, the company completed before it is judged (its page found first when it is known by its name alone), the persona judged before the company, and a verdict written in every case (qualified, out of target, to check by hand, with the reason), so that no new contact is left without a trace of the flow.
- `jipup-flows`: ICP criteria that hold. The skill prefers criteria a page can confirm (headcount, countries, industries), says that a subjective note in `notes` falls to `unknown` when the company's website does not answer, and asks for the user's competitors to put in `exclusions` (without them, a competitor that fits the size, the country and the industry comes out qualified).
- `jipup-flows`: before switching a flow on, a dry run on at least one record that reaches the main branch, the one that writes and notifies, not only on records that stop before it; forced with `overrides` when no record reaches it.

## 0.8.2

- `jipup-flows`: a contact's main company without a name in the CRM (HubSpot creates one per email domain, nameless when it cannot name it) is no longer left out: `c.company` keeps its `id` and `domain`, its `name` empty, so the steps that need the company's domain have it and a write `on: c.company.id` is allowed. `get_crm_record` shows it the same way (`company.name` empty). The CRM agents are unchanged.
- `jipup-flows`: `validate_flow` and `deploy_flow` warn about a step that needs a value of `c` and has no guard: `j.qualifyPerson` without `c.jobTitle`, `j.qualifyCompany` without the company's name or domain, `j.enrichContact` without the names and something to search on, and the other enrichments of the record. A record without that value stops the run on the step (`missing_input`): on `contact.created`, many records arrive incomplete. The warning goes away with an `if` that cites one of the fields the step needs (also an earlier `if (!c.jobTitle) return;`), an earlier step that fills one (`j.scrapeLinkedinProfile` before `j.qualifyPerson`), a filter of `select` in a batch, or `onError: "continue"`. A warning, never a refusal: a flow already deployed validates and deploys as before. The skill writes the guard before validating.

## 0.8.1

- `jipup-flows`: the contact's company follows what the flow learns, in memory (nothing is written to the CRM without `j.updateRecord`). `j.enrichContact` fills an empty `c.company.domain` with the domain of the work email it finds (never a personal address such as gmail.com, never for another person than `c`'s). `j.scrapeLinkedinProfile` fills an empty `c.company.linkedinUrl` and `c.company.domain` from the current employer. `j.qualifyCompany` sends the company's LinkedIn page, which `completeMissingFacts` reads instead of looking one up by name. `c.company.name` is never filled (read `c.companyName`). A new contact known by its LinkedIn URL alone no longer ends with its company "unknown". With a group or a takeover, the email's domain may be the parent company's: the email is kept, a domain other than the company's is no proof of error.
- `jipup-flows`: `c.companyName` is the contact's company: its text property, else the name of its main company (it was the text property only, often empty on HubSpot, so a message written with `{{c.companyName}}` could end without a name). To know whether the record's own property is filled before writing it, read `c.crm.company`.

## 0.8.0

- `jipup-flows`: an email `j.enrichContact` finds is taken as valid. The skill no longer adds `j.verifyEmail` after it, nor proposes it (only on the user's request, 1 credit an email), and the prospecting recipe goes from the emails found to `j.createRecord`. `j.enrichContact` returns `emailCertainty`, what the data provider said of the email: `verified`, `probable` or `unknown`, and `""` without an email. It is information, free, not a check by Jipup. Each element of a `forEach` comes back with it.
- `jipup-flows`: `validate_flow` refuses a `criteria` of `j.qualifyPerson` or `j.qualifyCompany` written as literals (in the step or a constant) that the brick would refuse at every call of the run, at the step's line, with the path of what is missing (`criteria.personas[0].titles: Required`) and the shape expected; `deploy_flow` and `test_flow` refuse it too. A refused step that binds a name (`const fits = j.qualifyPerson(...)`) no longer adds an `unknown name "fits"` refusal at each line that reads it: one refusal, the useful one. The prospecting recipe writes its `TARGET` personas whole (each of `departments`, `levels`, `titles`, `exclusions`, empty when unused): as written before, every judgement of its run failed.
- `jipup-flows`: `j.qualifyPerson` takes `forEach`, with `jobTitle: "{{item.jobTitle}}"`: each person `j.findPeople` found comes back completed with its verdict (`fit`, `qualified`, `reason`, `persona`, `level`, `department`), and the paid steps after it keep `where: "item.qualified"`, so that only the qualified people are enriched and created. Same price, per person; a person without a job title is not judged, free. 12 people at most per step (a judgement takes about 10 seconds, in the record's 5 minutes): the list must be bounded before the run (the `maxContacts` of `j.findPeople`, adding up to 12 at most, 4 personas of 3 by default, or `limit: 12` on `j.search`), else `validate_flow` refuses it. The prospecting recipe qualifies before enriching.
- `jipup-flows`: a deal trigger takes `for: "companyContacts"`: one run per contact associated with the deal's primary company, whether or not it is on the deal, 20 at most, the most recently created (each counted in `maxRecordsPerDay`). A deal without contacts of its own now starts the flow on its account. `list_flow_triggers` says when contacts were left out (`company_contacts_limit`, with how many), when the company has none (`company_without_contacts`) and when HubSpot could not be read (`company_contacts_unreadable`). One task or note per deal goes under a `j.remember` with `onlyIfAbsent` on `deal:{{ev.data.deal.id}}`. Two triggers of one deal event type with different `for` are refused.
- `jipup-flows`: `j.createRecord` takes `fromPerson: "{{item}}"`, a person of `j.findPeople` (completed by `j.enrichContact`): Jipup writes its name, email, job title, LinkedIn URL and mobile (to the properties the workspace maps), city, country and company name, `values` on top and winning for the same property; a field the CRM does not take is listed in `unmapped`. `onFound: "fill"` completes a record found in its empty properties only, never over a value (`filled` lists them), shown at approval. The prospecting recipes use both instead of copying each property by hand. Same options on `create_crm_record` (MCP and API).
- `jipup-flows`: `validate_flow` refuses what the dry run would refuse, before anything is billed: the shape of `j.search`'s `filters` and `filterGroups` (HubSpot's `[{ filters: [...] }]` is refused with the form expected), and the CRM properties and values of `j.search`, `j.updateRecord` and `j.createRecord` written in the flow (unknown or read-only property, dropdown option that does not exist, value of the wrong type, more than 18 conditions plus groups). Names and values built with `{{ }}` are still checked at the run. It also warns when a `deal.updated` trigger on the stage has no `deal.created` next to it.
- `jipup-flows`: `test_flow` takes `overrides`, by step name, the output a read, a judge or an enrichment step gives instead of calling its brick (`detectJobChange`, `qualifyPerson`, `qualifyCompany`, `enrichContact`, `verifyEmail`, `findPeople`, `runPrompt`, `getRecord`, `search`): `{ "job change": { "jobChange": "changed", "newCompany": "Globex" } }`. The step is not called nor billed and shows `overridden: true`; the steps after it run on that output. The output is checked against the block's type (what is left out is empty); a write cannot be forced (it is already simulated), nor `j.http`. The skill asks to force the main branch of a flow before switching it on when the test records do not reach it.
- `jipup-flows`: a dry run of a deployed flow is served the `j.findPeople` searches its real runs made in the last 30 days, for free (it searched and paid each time before). A dry run never serves a real run; the dry run of a file not deployed yet still pays.
- `jipup-flows`: `j.search` (and `search_crm_records`) finds the records **associated with a record** on HubSpot: `{ property: "associations.company", operator: "eq", value: "{{c.company.id}}" }` lists the contacts of a company, `associations.contact` the companies of a contact, `associations.deal` the contacts or companies of a deal. `eq` and a record id only, combined with the other conditions. The account view recipe uses it instead of the email domain (`hs_email_domain`), which missed the contacts whose email has another domain than the company's.
- `jipup-flows`: `list_flow_triggers` lists the events a flow received, started or ignored with why (a deal without a contact, the daily cap): the first read when a flow did not start. `validate_flow`, `deploy_flow` and `activate_flow` warn about a `j.slack` while Slack is not connected (it would fail and send nothing), and remind that a `j.slack` to a person goes through the HubSpot owner's email.
- `jipup-flows`, from a field test of 13/12/2026 (a flow built by Claude from a one-sentence request):
  - `j.search`: the shape of `filterGroups` (a list of lists of conditions, never objects, with an example), HubSpot's limits (5 groups, 5 conditions per group, 18 conditions plus groups in all), and `in`, which matches exact values only and is no use on a job title.
  - "When a deal is won" takes `deal.created` next to `deal.updated`: a deal created directly at won is never a `deal.updated`.
  - `for: "contacts"` runs on the contacts of the deal, not of its company: 20 at most, those with the highest HubSpot ids (created last, not associated last); a deal without contacts starts nothing.
  - `j.createRecord` writes the job title, the LinkedIn URL, the city, the country and the company name it knows, in the recipes too: a contact created with its email and name only escapes the next checks.
  - An event trigger usually starts the flow one to two minutes after the change in HubSpot (it said about a minute).
- `jipup-flows`: a `forEach` step keeps only some elements with `where: "<expression>"` (`item` in it): `j.createRecord(..., { forEach: "checked", where: "item.email != '' && item.emailStatus != 'undeliverable'" })`. The elements left out are not called, not billed and write nothing; the trace counts them as skipped. The prospecting recipe uses it, and the skill says never to guard a `forEach` step with its first element (`if (emails[0].email != "")`).

## 0.7.3

- Whether a value already in the CRM is kept or replaced is no longer an agent setting: each field has a write rule for the whole workspace, `fill` (complete if empty, the default) or `replace`, read with `get_crm_write_rules` and set with `set_crm_write_rules` (HubSpot and ActiveCampaign). `jipup-complete-records` and `jipup-job-changes` no longer send `overwrite`; the job change agent's new work email always replaces the old one when `enrichEmail` is on.

## 0.7.2

- `jipup-flows`: a flow started by a deal writes on **the deal itself**: `j.updateRecord`, `j.addNote`, `j.createTask` (a task associated with the deal) and `j.getRecord` take `on: { object: "deal", id: "{{ev.data.deal.id}}" }`, in a flow whose every trigger is a deal event. With `for: "contacts"`, one note or task per deal goes under `if (c.id == ev.data.deal.contactIds[0])`.

## 0.7.1

- Every Jipup API key can do everything (enrichment, agents, CRM writes), and any member of the workspace creates one on the API page. The skills no longer ask for a box to tick or an owner or admin: if a key is ever refused for a missing scope, a new key replaces it.

## 0.7.0

- `jipup-flows`: a flow can start on a HubSpot **deal**: `onCrmEvent("deal.created" | "deal.updated", { where, for })`. `for` is required: `"contacts"` runs the flow on each contact of the deal (20 at most), `"company"` on its primary company; the deal is read in `ev.data.deal` (stage with `won` and `closed`, pipeline, amount, owner, close date) and the stage before in `ev.data.previousStage`. "Moves to won" is written `ev.data.deal.stage.won && !ev.data.previousStage.won`. `deal.updated` needs a `where` naming what changes; `validate_flow` checks the stage and pipeline ids against the portal, and asks to reconnect HubSpot when the connection has no access to deals.

## 0.6.2

- `jipup-flows`: `contact.updated` and `company.updated` carry the value each property had **before** the change, standard and custom properties alike (`ev.data.changes.before.x`, null when it was empty or unknown). A flow that starts when a property moves to a value says so in its `where` (`ev.data.changes.values.rdv_pris == 'true' && ev.data.changes.before.rdv_pris != 'true'`), and can say where it comes from (`ev.data.changes.before.lifecyclestage == 'lead'`).

## 0.6.1

- `jipup-flows`: `contact.updated` and `company.updated` also carry the changes of the **custom properties** an active flow names in its `where`. Name the property in clear (`contains(ev.data.changes.properties, 'rdv_pris')`); `validate_flow` checks it exists on the portal. Jipup starts watching it when the flow is turned on, so a change in the first 3 minutes may not start it. The recipe that started on a standard property only (Target Account) says a custom checkbox works too.
- `jipup-flows`: event triggers run by micro-batches of 20 seconds (60 before); a flow starts about a minute after the change in HubSpot.

## 0.6.0

- A second plugin, `jipup-skills`: the same skills without the MCP server, for a Claude Code or a Codex already connected to Jipup with the command the Jipup app gives (`claude mcp add`, or the `[mcp_servers.jipup]` table of `~/.codex/config.toml`), so the key needs no environment variable and the desktop apps see it. Install one of `jipup` and `jipup-skills`, never both: the skills would be listed twice.
- The skills move to `skills/`. Codex ignored the former `"skills": "./"` and loaded no skill from the `jipup` plugin, only its MCP server: update the plugin to get them.
- The entry skill tells how to connect a Jipup server that is missing both ways (the command of the Jipup app, or `JIPUP_API_KEY` for the `jipup` plugin), and what to do when every skill is listed twice.

## 0.5.1

- `jipup-flows`: a word looked for in a text is a whole word. `contains` on a text finds any piece of it (`intern` holds for « International », `cto` for « Director »): in a `j.score` rule, an `if` or an exclusion, the text and the word are padded with spaces (`contains(' ' + lower(c.jobTitle) + ' ', ' intern ')`), with the forms glued to punctuation the CRM shows. A role or a level read from a title is judged by `j.qualifyPerson`, since a whole word still says nothing of its role (« Assistant Director »).
- `jipup-flows`: before writing a dropdown property, its options are read with `list_crm_properties`. A value an enrichment returns (LinkedIn's industry « Software Development ») is not one of them and HubSpot refuses it at the run, which a dry run does not catch.

## 0.5.0

- `jipup-flows` follows a plan prepared in the Jipup Agents assistant: a request copied from Jipup ends with `Plan Jipup : <id>` (`Jipup plan: <id>` in English). The skill reads it with the new tool `get_flow_plan` (Agents scope) and writes the flow from its steps, then passes the same `planId` to every `test_flow` and `deploy_flow` of the flow, so the user's conversation in Jipup shows the dry run, then the deployed flow with a link to it. `plan_not_found` (an id of another workspace, or a typo) is said, and the flow is written from the request alone only on the user's word.
- The entry skill routes such a request to `jipup-flows`.

## 0.4.1

- `jipup-flows`: a contact a flow creates with an email outside its company's domain can make HubSpot create a company by itself, when the portal's setting « Create and associate companies with contacts » is on. The recipe says how to avoid it (`companyId`) and that the user can turn the setting off.
- `jipup-flows`: a relaunch no longer pays `j.findPeople` again: the same search of the same flow in the last 30 days is served again for free.

## 0.4.0

- `jipup-flows` knows the control blocks: `j.wait` (1 hour to 90 days, `until` a date, `unless` checked once a day, an empty field tested by its value, never `!= null`), `j.approve` (a person asked on Slack and in Jipup, the answer as a branch, `"expired"` taking none) and the flow's memory (`j.recall`, `j.remember` with `onlyIfAbsent` to do something once per key, `increment` to count). Where they go (`run` of a record flow, 5 pauses per flow), what a paused or retired flow does with the records that wait, and the refusals they bring (`wait_too_long`, `pause_cap`, `records_waiting`, `review_closed`, `memory_full`).
- Three recipes in `jipup-flows/references/patterns.md`: wait for an owner (`j.wait` with `unless`), create after the owner's approval (`j.approve` before `j.createRecord`), once a month per account (the memory). The date on the record and the daily batch stay, for a wait past 90 days or a date the CRM shows.
- The entry skill routes "ask the owner before acting" and "once per account" to `jipup-flows`.
- The plan of a flow that waits, asks or remembers says how long, whom, the question and each answer, the expiry, and what it keeps. A dry run tries each answer with `answers`. Requests are the user's to answer: `resolve_review` only with their answer for that request; `clear_flow_memory` and `cancelWaiting` only on their word.
- A dry run has no event: `ev` is empty there, so a text built on `ev.data` shows blanks; the skill says so instead of reading it as a defect.

## 0.3.1

- `jipup-flows`: no approval in Jipup by default any more (since 30/11/2026). A deployed version is switched on with `activate_flow` on the user's explicit go-ahead; only where an owner or an admin turned the approval on (`approvalRequired: true` in `deploy_flow` and `get_flow`) does a draft wait for them to approve it on the flow's page.
- `jipup-flows`: the plan of a flow that creates records says its daily cap in words ("up to 20 new contacts a day"), never only as `maxCreatesPerDay`, and the file carries that same cap: another number, even a lower one, is said and agreed again before `deploy_flow`.
- `jipup-flows` repeats the rule of the entry skill at its top and in the plan: no long dash or en dash in any reply, headings and labels included.

## 0.3.0

- `jipup-flows` knows the whole vocabulary of the flows: the new blocks (`verifyEmail`, `reversePhone`, `findLinkedinCompany`, `scrapeLinkedinCompany`, `enrichLegal`, `findCompanyDomain`, `detectJobChange`, `setLifecycleStage`, `attachCompany`, `findPeople`, `createRecord`), `j.search` on a record (one page, 3 per record, free), `forEach` on a step (40 elements, one level, no condition per element), the `on:` target (a record the run obtained), and the daily cap of creations (`maxCreatesPerDay`).
- Three recipes in `jipup-flows/references/patterns.md`: find the people of a company then create the missing ones, emails checked; the account view (`j.search` of the other records, then a decision); and how to wait days without a wait block (a date written on the record, a batch flow every day on the records whose date has come).
- A flow that creates records is approved like one that deletes them: only when the user asked for new records, with the daily cap said before writing the file, a low cap for a start, and the HubSpot bill of new contacts.
- The entry skill routes the prospecting, account view and follow-up automations to `jipup-flows`.

## 0.2.0

- `jipup-flows`: write a Jipup flow with the kit `@jipup/flows`, from the facts read for free (owners, saved criteria, segments, properties, secrets) and a plan the user agrees to; check it with `validate_flow` until it is valid; try it with `test_flow` on 1 to 3 records then up to 10, its cost approved first, nothing written; deploy a draft with `deploy_flow`, the manifest shown first; leave the approval to an owner or an admin in Jipup; create the properties it writes; switch it on with `activate_flow` after an explicit go-ahead; follow its runs, explain a record with `trace_crm_record`, change, resume or turn it off. Batch mode included (`select`, `prepare`, `keep`, `run`, `then`), with what the user approves at each step.
- The entry skill routes a custom automation that no agent does to `jipup-flows`.

## 0.1.1

- README: with Codex, restart its background server after setting the key (`codex app-server daemon stop`), or `jipup` stays `failed`.

- Codex: the plugin connects the Jipup MCP server by itself, with the API key in `JIPUP_API_KEY`. Codex reads no variable in the address nor in a header, so it now has an MCP file of its own (`.codex-mcp.json`); before, it loaded the Claude Code one and could not connect. Nothing to add to `~/.codex/config.toml` any more.

## 0.1.0

- The `jipup` entry skill: checks the API key and the workspace first, routes the task, and holds the rules every Jipup task follows (count first, try on 1 to 3 records, one approval with a credit cap, dry run before every CRM write, recap with the billed credits, doubtful verdicts reported with `report_issue` and never rewritten).
- References: the spending discipline, the limits and known pitfalls, and the price table generated from the Jipup code.
- `jipup-job-changes`: job changes on a list with the tool, or a recurring job change agent created inactive, its first run of 10 priced and approved.
- `jipup-duplicates`: a duplicates agent with manual review and the highest automatic merge score for its first runs, suggestions read in pages, merges approved only on an explicit go-ahead.
- `jipup-complete-records`: empty fields found for free, what the workspace already has read first, writes into empty fields only, the mobile phone only on request.
- `jipup-health`: a read-only, free report of failed runs, reviews waiting, webhooks and credits, and the recipe of a Slack alert on failed runs through a webhook and n8n.
- The entry skill explains a result with `trace_crm_record` (the record's trace, `keyPrefix` for one passage of a flow) instead of guessing, reads saved criteria with `fromAgentId`, proposes `completeMissingFacts` for companies left `unknown` for lack of facts, routes by round robin with `ownerPool` and `poolKey`, and starts the keys of a flow with the event id.
- `jipup-complete-records` writes the `completedFacts` of a completed judgement instead of paying a page scrape again, and traces a pass with `keyPrefix`.
- `jipup-qualify-and-route`: qualify contacts (new ones from `contact.created`, or a segment) against personas and ICP segments, propose to complete the companies judged unknown for lack of facts (`completeMissingFacts`), and write the outputs the user picks (fit properties, owner, task, note).
- `jipup-qualify-and-route` gives owners in turns with `ownerPool` and `poolKey` (Jipup keeps the counter), starts the keys of a new contact with its event id, and explains a contact's verdict or owner with `trace_crm_record` and `get_owner_rotation`.
- `jipup-backfill`: run a recipe over a segment in batches under one credit cap, with a recap per batch and a resume that skips the records already done.
- The Claude Code plugin `jipup` (marketplace `jipup-skills`), which also connects the Jipup MCP server with `JIPUP_API_KEY`, and the Codex plugin.
