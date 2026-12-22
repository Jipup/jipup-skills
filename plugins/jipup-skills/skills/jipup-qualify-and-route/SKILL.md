---
name: jipup-qualify-and-route
description: "Qualify contacts with Jipup against the user's personas and ICP segments, then act on the verdicts in the CRM: write a fit property (jipup_fit, jipup_fit_reason), give the qualified ones an owner without taking a lead from anyone, add a first-contact task, leave a note on the doubtful ones. Source: the contacts created in the CRM (contact.created events) or a segment the user names. Load it for: \"qualify my new contacts\", \"route my inbound leads\", \"score this list against our ICP\", \"which of these contacts fit our persona\", \"qualifie mes nouveaux contacts\", \"route les leads entrants\", \"qui correspond à notre ICP dans ce segment\", \"attribue les leads qualifiés\". For a whole segment or the existing stock in batches, load jipup-backfill as well."
license: MIT
metadata:
  version: "0.14.0"
  homepage: https://github.com/Jipup/jipup-skills
---

# Qualify and route contacts

Jipup judges each contact twice: the person (job title) against the user's personas, the company against the user's ICP segments. **Jipup judges, you write**: the judgements write nothing, and every CRM write goes through a write tool, journaled, in a dry run first.

Read the [entry skill](../jipup/SKILL.md) first if it is not loaded: its section 1 (key and workspace) runs before anything here.

## The discipline, in five lines

1. Count for free first (events, segment size, balance), then a trial on 1 to 3 contacts, the only paid call before an approval.
2. Ask with the number of contacts, the credits estimated from the trial and the balance; above 20 contacts, a step of 20, then one approval with a credit cap.
3. Every write in `dryRun` first, shown as a table, then the same calls with the same `idempotencyKey`, in a run opened with `start_run`.
4. Never rewrite a verdict: write what Jipup answered, and report a doubtful one with `report_issue`.
5. Recap every paid pass with the credits Jipup billed (`get_credit_balance` difference, `get_credit_usage`), never your own sum.

The full rules: [discipline](../jipup/references/discipline.md). Prices: [prices](../jipup/references/prices.md).

## What it needs

- **Scopes**: Enrichment (the judgements and their completion) and CRM write (every output). Read is always there. Without CRM write, say so and stop before judging: verdicts the user cannot store are paid for nothing (unless they only want the table).
- **CRM**: HubSpot for everything. On ActiveCampaign: a segment as the source, the fit properties, notes and tasks work; there is no owner and no `contact.created` event.
- **New contacts as the source**: Jipup records `contact.created` only for a workspace that has an active webhook listing that event (`list_webhooks`, Agents scope). Without one, `list_events` finds nothing: use `search_crm_records` with `createdate` `after` instead, and say why.
- **Cost**: billed at real cost, usually 0.19 to 0.37 credit per contact (0.06 to 0.15 for the person, 0.13 to 0.22 for the company: give this range, never one price), 2 credits at most; each record's `cost` says what it cost. A company already judged in the same call is copied for free (`copyOf`), so is a job title already judged in the same call. Every write is free. A replay with the same key is free.

## 1. The criteria

Read the company context first, with `get_company_context` (free): the personas and ICP segments the workspace wrote once in Jipup, on the Context page. **When it has personas and segments, do not ask for them again**: show them back in plain words, ask which ones this task uses (all of them by default), and judge with no `criteria`. `qualify_person` without `criteria` nor `fromAgentId` reads every persona of the context, `qualify_company` its segments of priority A and B; `fromContext: { personas: ["<key>"] }` or `{ segments: ["<key>"] }` keeps only those the user picked (any priority). The answer's `criteriaSource.context.version` says which version was read: give it in the recap.

When the context lacks personas or segments, offer to add them to it (`update_company_context`, a dry run first, then applied on the user's go-ahead) so that the next tasks, agents and flows read them; else ask for them for this task only:

- **Persona** (for `qualify_person`): a name, `departments` and `levels` (codes from `get_qualification_taxonomy`, only those with `usableInPersona`), the `titles` that qualify at once, and `exclusions`. Up to 5 personas, optional `titleExclusions`.
- **ICP segment** (for `qualify_company`): `name`, `industries`, `countries`, `exclusions`, `sizeMin`, `sizeMax` (`null` for no bound), `notes`. Every field is required. Up to 5 segments.
- **Or** `fromAgentId`: the id of a job change agent of the workspace (`list_agents`, mission job change), whose saved personas and segments become the criteria. Send one of `criteria`, `fromAgentId` and `fromContext` at most: none reads the company context.

Show the criteria back in plain words before the trial ("qualified = a sales leader, at a B2B software company in France of 50 to 1,000 people, not public sector"). They go unchanged into every call of the task, trial included.

## 2. The source and the count (free)

- **New contacts**: `list_events` with `type: "contact.created"`, `since` the start of the window, `order: "asc"`, following `nextCursor`. Keep the events whose `data.source` is not `jipup` (contacts Jipup created itself) and whose `data.record` is not `null` (deleted since). The contact id is `object.crmId`; `data.record.jobTitle`, `companyName` and `ownerId` come with it. One event per contact: a contact seen twice (a replay) is judged once.
- **A segment**: `list_crm_segments`, then `search_crm_records` with its `segmentId`, `limit: 100`, and only `firstname`, `lastname`, `jobtitle`, `company` (plus the output properties, see section 5). Never rebuild a segment with filters. Above about 20 contacts, follow [`jipup-backfill`](../jipup-backfill/SKILL.md) for the batches.

Then say: how many contacts, how many without a job title (they cannot be judged as people: leave them out and list them), the cost (usually 0.19 to 0.37 credit per contact, 2 at most), the balance.

## 3. Judge

For each group of contacts, two calls:

- `qualify_person` with `records: [{ record: { object: "contact", id } }]` (Jipup reads the job title) or `{ jobTitle }` when the event carries it;
- `qualify_company` with `records: [{ record: { object: "contact", id } }]`: the contact's **primary company**, judged on what the CRM holds.

Rules:

- **At most 20 records per call.** A company verdict is about 3,000 characters: a larger call gives a result too big to read. Sort the contacts by company before cutting the calls, so that colleagues share one call and their company is billed once (`copyOf`).
- One record answers at once; several answer `pending`: read the run with `get_run` about 30 seconds later, until `status` is `completed`.
- **Key per call**, from what the call holds: `<task>:person:<first contact id>-<last contact id>-<count>` (and `:company:`). The same records sent again with that key replay the first run for free; a different set needs another key, or it is refused (`idempotency_conflict`).
- **New contacts judged one per call** (one `contact.created` event each): start every key of that contact with the event id instead, `<event id>:person` and `<event id>:company`, as the writes of section 5 do. A replay of the event then pays and writes nothing twice, and `trace_crm_record` finds the whole passage with `keyPrefix: "<event id>:"`.
- **The company first, then the person.** A call refused with `400 invalid_request` names the record (`records[2]: ...`: no primary company, a company with no name nor domain, no job title) and bills nothing. Take that record out, send the rest with a new key, and judge the people only for the contacts whose company went through: a contact with half a verdict is paid for and cannot be written. List the contacts left out and why; they cost nothing.
- A record `failed` is not billed: retry it once with a new key (`...:2`). A `judged` record with a `notice` is an incomplete verdict, not billed: keep it `unknown`, say it.

### The combined fit

| Person | Company | Fit written |
|---|---|---|
| `qualified` | `qualified` | `qualified` |
| `not_qualified` | anything | `not_qualified` |
| anything | `not_qualified` | `not_qualified` |
| otherwise (`unknown` on either side) | | `unknown` |

The reason written is the two reasons of Jipup, person then company, as they came, cut to 500 characters at a word. Never a reason of your own, never a softened or "fixed" verdict.

## 4. Companies `unknown` for lack of facts: propose to complete them

A company judged `unknown` whose `missing` is not empty (`size`, `country`, `industries`) was judged on a thin CRM record. Nothing is completed by default. After the judgements, **propose**, for those companies only, a new `qualify_company` with `completeMissingFacts: true`: Jipup finds and reads the company's LinkedIn page (the one the CRM holds first), adds only the facts the company lacks, and judges it again in the same call.

- Send the same records as the first judgement (`{ record: { object: "contact", id } }`), only the contacts of those companies, the same criteria, and a new key (`<task>:company-complete:<first contact id>-<last contact id>-<count>`, or `<event id>:company-complete` for a contact judged alone).
- Cost: a company completed pays its LinkedIn page (1 credit to read it, plus 1 when Jipup found it) and its second judgement at real cost; a company Jipup could not complete (page not found or unreadable, no missing fact on it) pays the judgement only. 3 credits per company are held when the call starts, what is not spent is given back. Say it before asking: "4 companies to complete, at most 3 credits each, so 12 credits at most; balance B".
- It answers `202` more often: read the run with `get_run` about every 15 seconds until `status` is `completed`.
- `factsCompleted: true`: the new verdict replaces the first one for those contacts. `false`: the first verdict stays, the `notice` says why; say it, and propose what the user can do (add the company's domain or LinkedIn URL to the CRM record).
- `completedFacts` holds what the page added (`headcount`, `industry`, `companyCountry`, `domain`). Write them to the company's empty fields only if the user asks, after a dry run like any write.

The approval covers this call and nothing else. Never chain `scrape_linkedin_company` and a second judgement by hand, and never try other paid tools on your own (`find_linkedin_company`, `enrich_legal`, `find_company_domain`) to make up for a company not completed: that is a new paid plan, to propose and wait for.

### Segments that depend on a fact from the web

A segment note the CRM cannot answer, such as "uses HubSpot", "raised funds in the last 12 months" or "is hiring salespeople", stays `unknown` on the CRM's facts. When the segments the task uses hold such a note, **propose** `webFacts` on `qualify_company`, with only the facts those notes need: `crm` (the CRM the company uses internally), `funding` (a primary round in the last 12 months), `sales_hiring` (sales roles open in the last 3 months).

- Jipup searches each fact on the web as the web research of Jipup does (the same checks of every quote, the same engines, the workspace's cache), then judges the company with the facts **found**; an estimate never counts, and a fact `unknown` leaves the note `unknown`. The facts come back in `verdict.facts.crm`, `.funding`, `.salesHiring`, with their evidence and the engine that answered (`engineLabel`: Exa, or a Google search as the fallback).
- Cost: each search at the price of a web research, usually 0.80 to 1.34 credit, on top of the judgement, free from the cache. Say it before asking: "120 companies, 2 facts each: usually 1.6 to 2.7 credits per company on top of the judgement, about 190 to 320 credits in all; at today's prices 6 credits per company are held while the call runs (1 for the judgement, 5 for the two searches), the rest given back".
- Send it in the first judgement when the user agrees, not as a second pass: the search and the judgement are one call.
- A fact is written to the CRM only if the user asks, only when `status` is `found`, after a dry run like any write, with the engine and the source page (`evidence[0].url`) in the `reason`.

## 5. The outputs, as the user chooses

Ask which outputs they want; propose the first one by default.

| Output | Tool | When |
|---|---|---|
| Fit property `jipup_fit` (select) and `jipup_fit_reason` (textarea) | `create_crm_property` once each, then `update_crm_record` with both values in one call | every judged contact |
| Owner | `assign_crm_owner` with `onlyIfUnassigned: true`, and `ownerPool` + `poolKey` for turns | qualified contacts, HubSpot |
| First-contact task | `create_crm_task`, for the owner after the assignment | qualified contacts |
| Note "to check" | `add_crm_note` with the two reasons and what is missing | `unknown` contacts |

- **Properties**: `jipup_fit` as `select` with the values `qualified`, `not_qualified`, `unknown` (labels in the user's language), `jipup_fit_reason` as `textarea`. Create them in the dry run plan like any write. `created: false` means they exist already with that type: normal, use them. `property_conflict` (another type, other values): stop and ask, never create a look-alike name on your own. The user may name other properties: same rules.
- **Owner**: by rules the user gives (country, company size), then `ownerId`; or in turns among the owners they name, then `ownerPool` (2 to 20 ids or emails from `list_crm_owners`, in the order of the turns) and `poolKey` (the rotation's name, the same on every run, `inbound` for example). Jipup keeps the counter, skips a deactivated owner (`rotation.notice` says so) and gives the same owner again for the same `idempotencyKey`: never count turns yourself, never pick the next owner by hand. `get_owner_rotation` shows the order and whose turn is next. `onlyIfUnassigned: true` always, unless the user asks to reassign: a contact that has an owner answers `unchangedReason: "already_assigned"`, keeps it, and takes no turn.
- **The dry run of a turn takes nothing**: it answers the owner whose turn it is with `rotation.turnTaken: false`. The real call takes the turn and can give another owner if something else used the rotation in between. Say so in the table, and take the owner of the task from the real call's answer.
- **Task**: "First contact: <first name> <last name>" (in the user's language), due the next working day at 9:00 in the user's time zone, `ownerId` the owner the contact has after the assignment (the one it kept when it was already assigned), the two reasons in the body.
- **Note**: starts with "To check." (in the user's language), then the person's reason, the company's reason, and what is missing.
- Every write: the `runId` of the task's run, a short `reason` that quotes the verdict, an `idempotencyKey` `<task>:contact:<id>:fit` (`:owner`, `:task`, `:note`, `:property` for a property). For a new contact, start the key with its event id instead: `<event id>:fit`, `:owner`, `:task`, `:note`. `triggerAgents: false` on the fit property writes when more than a few contacts are written, unless the user wants their realtime agents to run.

## 6. The run, step by step

1. Entry checks (key, workspace), criteria, source and count, the outputs chosen.
2. `get_credit_balance`, noted for the recap.
3. **Trial on 1 to 3 contacts**: the two judgements, then a run with `start_run` ("Qualification of new contacts, 25/11") and every write of these contacts in `dryRun`.
4. Show one table, then **stop and wait for the user's answer**: asking to write the verdicts is not an approval of these writes, even for three contacts. The table: contact, job title, person fit and how it was decided (`source`, `match`), company and its fit, what is missing, the writes planned (value before, value after), credits billed. Then the approval message of the discipline: what is left, the estimate from the trial, the balance, the choices. Propose the completion of section 4 here when it applies.
5. After the approval: the same writes without `dryRun`, with the same keys; then the remaining contacts the same way (judge, dry run, write), in a step of 20 and then batches under the cap when there are more than 20 (see [`jipup-backfill`](../jipup-backfill/SKILL.md)).
6. Recap: credits billed and balance left (from Jipup), the split of verdicts, the writes made and those left unchanged (`changed: false`, `already_assigned`), the owners given and the turn of each, the contacts not judged and why, what looks doubtful and what you reported, the `runId`, where to see it (History, source API; `trace_crm_record` on a contact, with `keyPrefix` for one event).

## 7. A verdict that looks wrong

Keep it, and write it as it came. Say it in the recap with the evidence (the field and the value that contradict it), and call `report_issue` with `kind: "wrong_verdict"`, the tool, the `runId` of the judgement, the record (object and CRM id) and, in `observed` and `expected`, the field and the proof. Ids only, never the contact's values. Never judge again with an input you changed (a cleaned job title, edited facts) to get another verdict, even when the user says "go": its result would be your verdict, not Jipup's, and it is never written. What you may offer: leave the record out of the writes, or let the user correct the record in the CRM (or the persona's exclusions) and then judge it again by its id. The only new judgement you propose yourself is the one of section 4, on facts Jipup read.

## 8. Why did this contact get this result?

When the user asks why a contact got its verdict, its owner, a task or a note (now or after a flow ran on it), call `trace_crm_record` before answering: free, it reads what Jipup recorded, the judgements with their reasons, the writes with before and after, the attribution with its rotation turn. Pass `keyPrefix: "<event id>:"` for one passage of a flow. For an owner given in turns, `get_owner_rotation` shows the order and whose turn came. Explain from those entries, quoting them; never deduce the cause from the record's current values, and never judge again to find out. A verdict that is still wrong goes to section 7.

## 9. To run it on every new contact

This skill runs in a conversation. To run on every new contact without one, point the user to the n8n version of the same flow: https://docs.jipup.com/recipes/qualify-new-contacts (a webhook on `contact.created`, the same calls, the same keys). Do not promise that Jipup runs it for them.

## Pitfalls

- A page of `list_events` or `search_crm_records` with many properties is large: ask for the few listed above.
- The company of an event (`data.record.companyName`) can be empty while the contact has a primary company: judge by `record`, not by the event's name.
- The first verdicts can take 10 to 40 seconds each; a call of 20 often a minute. Say it, do not call again in a loop: read the run with `get_run`.
- `assign_crm_owner` refuses an unknown or deactivated owner (`unknown_owner`, `inactive_owner`) in the dry run already: fix the plan before the approval.
- A key holds forever: a second conversation on the same contacts with the same keys judges and writes nothing again (`replayed: true`). That is the point; say it when it happens.

## Tools and scopes

| Tool | Scope |
|---|---|
| `get_api_key` | Read |
| `get_workspace_overview` | Read |
| `get_credit_balance` | Read |
| `get_credit_usage` | Read |
| `get_qualification_taxonomy` | Read |
| `list_agents` | Read |
| `list_events` | Read |
| `list_webhooks` | Agents |
| `list_crm_segments` | Read |
| `search_crm_records` | Read |
| `list_crm_owners` | Read |
| `get_crm_record` | Read |
| `list_crm_record_actions` | Read |
| `get_run` | Read |
| `get_company_context` | Read |
| `report_issue` | Read |
| `trace_crm_record` | Read |
| `get_owner_rotation` | Read |
| `qualify_person` | Enrichment |
| `qualify_company` | Enrichment |
| `scrape_linkedin_company` | Enrichment |
| `find_linkedin_company` | Enrichment |
| `enrich_legal` | Enrichment |
| `find_company_domain` | Enrichment |
| `start_run` | CRM write |
| `create_crm_property` | CRM write |
| `update_crm_record` | CRM write |
| `assign_crm_owner` | CRM write |
| `create_crm_task` | CRM write |
| `add_crm_note` | CRM write |
| `update_company_context` | CRM write |
