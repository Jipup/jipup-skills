# Changelog

Every version is the same in the Claude Code and Codex manifests and in each skill.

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
