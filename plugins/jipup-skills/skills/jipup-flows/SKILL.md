---
name: jipup-flows
description: "Write, check, try, deploy and switch on a Jipup flow: one TypeScript file, written with the kit @jipup/flows, that Jipup reads without running it and then runs on its own on CRM events, Jipup events (job changes), a schedule, or a whole segment in batch mode (select, prepare, keep, run, then). Covers validate_flow, a dry run with test_flow, deploy_flow, activate_flow (approved in Jipup first only where required), and following, changing or turning off a flow. Load it when the user wants a custom automation on their CRM that no prebuilt agent does, with their own conditions, branches, steps or schedule: \"every new contact, enrich it, qualify it and route it\", \"each Monday push my Tier 1 leads into a sequence\", \"when a champion leaves, create a task for the owner\", \"find the decision makers of my target accounts and add the missing ones\", \"write a flow\", \"chaque lundi, envoie à chaque commercial\", \"quand un contact est créé, alors\", \"relance-le dans 3 jours\", \"demande au commercial avant de créer\"."
license: MIT
metadata:
  version: "0.16.0"
  homepage: https://github.com/Jipup/jipup-skills
---

# Jipup flows

A flow is **one TypeScript file** written with the kit `@jipup/flows`. Jipup reads it with the TypeScript parser and never runs it: the file becomes a schema of steps, and the schema is what runs, in Jipup, on its triggers, under its credit cap. You write the file in the user's project, check it, try it on real records without writing anything, deploy it as a draft, then switch it on with `activate_flow` on the user's explicit go-ahead. Only where the workspace requires it, an owner or an admin approves the version in Jipup first.

Read the [entry skill](../jipup/SKILL.md) first if it is not loaded: its section 1 (key and workspace) runs before anything here, and its rules hold here.

Every reply here, the plan, the manifest, the results of a dry run, is written without a long dash (U+2014) or an en dash (U+2013), headings and labels included: "How it starts: read this first", never with a dash between the two parts. Use a comma, a colon, parentheses or two sentences. Reread each reply for them before sending it.

## 0. Is a flow the right tool

- **A prebuilt agent does it** (job changes, duplicates, filling empty fields, enrichment, contacts without a company): propose the agent first (`list_agent_catalog`), it needs no code. The other Jipup skills set them up.
- **Once, in this conversation**: the tools are enough (the other skills).
- **A flow** when the user wants their own logic to run by itself: their conditions, several steps, branches, an event or a schedule, a weekly batch sorted and capped per owner, a call to another tool with a key, the people of a company found and created in the CRM, a look at the rest of the account before deciding, a follow-up days later, a person asked before acting, something done once per account.

These requests come back often; each has its recipe in [references/patterns.md](references/patterns.md), read it when the request is one of them:

1. **Find, then create what is missing**: the decision makers of a company (`j.findPeople`), their emails found, created in the CRM attached to the company (`j.createRecord` with `forEach`).
2. **Account view**: the other records of the account (`j.search`), then a decision on them, and writes on those records (`on:`).
3. **Wait**: `j.wait` pauses the record 1 hour to 90 days, `unless` ends it early ("follow up in 3 days if no owner came"). Past 90 days, or for a date the CRM should show, a date on the record and a batch flow every day.
4. **Ask a person first**: `j.approve` asks the owner (or a channel) on Slack and in Jipup, and the flow follows the answer ("ask the rep before creating the contacts").
5. **Remember**: the flow's memory (`j.remember`, `j.recall`) keeps what it did between runs, outside the CRM ("one alert a month per account", "count how often this company came back").
6. **A buying signal**: a company that raises, hires or changes leaders (`onEvent("buying_signal.detected")`, a flow on companies): a task and a Slack message to its owner. It needs an active signal subscription (`list_signal_subscriptions`). Jipup itself writes the signal on the company (the `jipup_signal_*` properties and a note): the flow reads them, never writes them.
7. **A new contact, completed and qualified**: on `contact.created`, complete what is missing, judge the persona then the company, write a verdict in every case (qualified, out of target, to check by hand) and warn about the qualified ones. Each paid step under the guard of what it needs.
8. **An event from the user's own tools**: a demo request from the site, a reply to a campaign, a product alert, sent to an inbound source (`create_inbound_source`) and matched to the contact or the company (`onEvent("inbound_event.received", { where: "ev.data.source == '<name>'" })`, `for: "company"` for a company flow): a task, a property, a note. Recipes 11 and 12.

## 0b. A plan prepared in Jipup

The Agents assistant in Jipup prepares a flow's plan with the user and gives them a request to paste here. It ends with **`Plan Jipup : <id>`** (in English, `Jipup plan: <id>`). When a request cites a plan:

1. Call `get_flow_plan` with that id first. Its steps (the `j.*` brick in `block`, the settings that set its price, the step in words, its `condition`), its trigger and the volume the assistant counted are what the user agreed to in Jipup: write the flow from them, not from the pasted text alone, which may be cut or edited.
2. The plan was agreed in Jipup: say it back in a few lines, gather the facts it names (section 2), and write. Ask again only where the file must differ from the plan (a brick that cannot do it, a setting the plan left open, a daily cap of creations): say what changes and why.
3. Pass the same `planId` to **every** `test_flow` and `deploy_flow` of this flow, later versions included. The user's conversation in Jipup then shows "Written, dry run done", then "Deployed" with a link to the flow's page.
4. `plan_not_found` means the id is not one of this workspace's plans (another workspace's key, a typo): say so, check the key with `get_api_key`, and if the user agrees, write from the request alone, without `planId`.

## 1. What it needs

- **Flows open to the workspace.** The flow tools (`validate_flow` and the others below) are listed only for a workspace in the flows pilot. If they are missing while the key has the Agents scope, say that flows are not open to this workspace yet and that the user can write to the Jipup team to take part; propose an agent or a recipe of the other skills meanwhile. Never write a flow you cannot validate.
- **Key.** Every key can deploy and activate any flow. An `insufficient_scope` gets the entry skill's stop: a new key.
- **CRM.** HubSpot for everything. On ActiveCampaign there are no CRM change events (`onCrmEvent`): a flow starts by its schedule, a Jipup event or by hand, and there is no owner, so no `j.route` nor `j.assignOwner`.

## 2. Gather the facts, for free

Before writing a line, read what the flow will name, so that nothing in it is guessed:

| The flow needs | Read it with |
|---|---|
| Owners (rules, round robins, tasks, Slack) | `list_crm_owners`: ids and emails; `get_owner_rotation` for an existing rotation |
| The personas and ICP segments (their keys, titles, priorities, exclusions) | `get_company_context`, free: the company context written once in Jipup. Empty, fill it with the user first (`update_company_context`, a dry run) |
| A segment for `select` or a schedule | `list_crm_segments` |
| The CRM properties it reads or writes | `list_crm_properties`, `get_crm_fields` |
| A secret for `j.http` | `list_flow_secrets`: names and linked domains, never a value |
| A model for `runPrompt` | `list_llm_models` |
| Slack, the CRM, the balance | `get_workspace_overview`, `get_credit_balance` |
| Event types and what their data holds | `list_event_types` |
| What a `j.search` of the flow will return | `search_crm_records` with the same filters, on a real company of the user |
| A company to try a flow of companies on | `search_crm_records` with `object: "company"` |

Then say back the flow in plain words, step by step, with its trigger, what it writes, what it creates, what it deletes, what it sends, the other records it writes on, and its credit cap, and get the user's agreement on that plan before writing the file. When it creates records, the plan says the daily cap in words, "up to 20 new contacts a day", never only as `maxCreatesPerDay`: the user agrees to a number of records a day, not to a setting. When it waits, the plan says how long and what ends the wait early; when it asks a person, whom (the record's owner, an email, a channel and who in it may answer), the question, the answers, what each one does, and what happens with no answer by the expiry; when it remembers, what it keeps and for how long. The plan, like every reply, has no long dash or en dash.

For a request to a person, read `get_workspace_overview` first: without Slack connected, the requests wait in Jipup only (the « À valider » tab of the flow), and the plan says so.

## 3. Write the file

Write `flows/<name>.flow.ts` in the user's project (or where they say). The shape, the rules and every block: [references/writing.md](references/writing.md). Read it before the first draft. In short:

- one import from `"@jipup/flows"`, constants of literals, one `export default defineFlow({...})`;
- `name`, `trigger` (or `triggers`), `creditsPerRunMax` (required), and `run(c, j, ev)` with only `j.*` steps, `const x = j.block(...)`, `if` / `else`, `return`;
- every step has a unique name, in the user's language: it is what the trace and the flow's page in Jipup show;
- texts the flow writes into the CRM or sends on Slack are in the user's language, plain, without long dashes, en dashes or emoji, and never name a data provider;
- an enrichment fills `c` in memory only: what the user wants kept in the CRM is written by `j.updateRecord`;
- complete before judging the company: `j.scrapeLinkedinProfile` gives an empty `c.company.linkedinUrl` and `c.company.domain` those of the current employer, `j.enrichContact` gives an empty `c.company.domain` the work email's domain, and `j.qualifyCompany` reads them. A company known by its name alone completes poorly: `j.findLinkedinCompany` or `j.findCompanyDomain` first. With `completeMissingFacts`, its `completion` says why a company stays `unknown` (`page_not_found`, `page_unreadable`, `nothing_new`, `rejudge_failed`; `""` when none was tried): branch on it for a reason the user can act on. `c.company.name` stays the CRM's; `c.companyName` is the contact's company (its text property, else the name of its main company), so `{{c.companyName}}` in a message is never empty when a company is attached;
- an email `j.enrichContact` finds is taken as valid: never add `j.verifyEmail` after it on your own, nor propose it. `emailCertainty` (`verified`, `probable`, `unknown`, `""` without an email) says what the data provider said of it, for free; `j.verifyEmail` after an enrichment only when the user asks for a check (1 credit an email);
- before writing a dropdown property, read its options with `list_crm_properties` (`search` on its name): it takes only their internal values. A value an enrichment returns is rarely one of them (LinkedIn's industry « Software Development » is not HubSpot's `COMPUTER_SOFTWARE`), and HubSpot refuses it at the run, which a dry run does not catch: pick the option with `if`, or write the raw value to a text property;
- a word looked for in a text (a `j.score` rule, an `if`, an exclusion) is a whole word: `contains` alone finds `intern` in « International » (see « A word in a text is a whole word » in the reference);
- lists come from `j.search` and `j.findPeople`; a step repeats over a list with `forEach` (40 elements, one level, no `if` per element: keep some elements with `where: "item.email != ''"`). Qualify the people found before paying for them: `j.qualifyPerson` with `forEach` and `jobTitle: "{{item.jobTitle}}"` (12 people at most, a list bounded before the run), then `where: "item.qualified"` on the enrichment and the creation, and writes on a record the run obtained with `on:`. Never a guard on the first element (`if (x[0].email != "")`): it decides for the whole list;
- `j.search` takes `filters` (AND) or `filterGroups` (OR), a **list of lists** of conditions, never objects: 5 groups of 5 conditions, 18 conditions plus groups in all, 3 searches per record; `in` matches exact values only, so a job title takes `contains`;
- `j.createRecord` of a person found by `j.findPeople` takes `fromPerson: "{{item}}"`: Jipup writes everything known (name, email, job title, LinkedIn URL and mobile where the workspace maps them, city, country, company), `values` only for what it lacks or should replace; a contact created with its email and name only escapes the next checks. `onFound: "fill"` also completes a record found, in its empty properties only, never over a value: say it in the plan, the approval screen shows it;
- "when a deal is won" (or reaches a stage) is two triggers: `deal.updated` for the move and `deal.created` for a deal created at that stage. `for: "contacts"` runs on the contacts of **the deal** (20 at most, the most recently created), not of its company, and a deal without contacts starts nothing: say both in the plan. When the user means the contacts of the account ("each contact of the customer"), write `for: "companyContacts"`: the contacts of the deal's company, deal or not, 20 at most, the most recently created;
- an event trigger usually starts the flow one to two minutes after the change in HubSpot.
- judge against the company context: `j.qualifyPerson("persona", c)` without settings reads every persona of it, `j.qualifyCompany("company", c)` its segments of priority A and B; `fromContext: { personas: ["<key>"] }` (or `segments`) keeps some, by the keys of `get_company_context`. Never copy the context into `criteria`: the user changes it once in Jipup and the flow follows. A card's fields are read where they are used with `j.context.persona("<key>")` or `j.context.segment("<key>")`, for example `titles: j.context.persona("revops").titles` in `j.findPeople`, or `"{{j.context.persona('revops').name}}"` in a text (never bound with `const`, never in a trigger). `validate_flow` refuses a key the context does not hold (`unknown_context_key`, with its line) and a judgement without settings on a context that gives it nothing (`missing_criteria`);
- a fact from the web (`j.webResearch`: the CRM a company uses, a recent funding round, open sales roles) is written only when it is `found`: an estimate or an `unknown` never reaches the CRM as a fact. Name the engine and the source in the write (`{{x.engineLabel}}`, `{{x.evidence[0].url}}`). Each question is a paid search, at real cost (usually 0.80 to 1.34 credit): ask only what the flow uses (recipe 9 of [patterns.md](references/patterns.md));
- `j.webResearch` is the default for a fact from the web: routed, measured, its evidence checked. Take a named engine only when the user wants to choose the engine or the model: `j.google.search` (the raw results of one search of Google via Serper, 0.15 credit) read by `j.runPrompt` with the model they pick, or `j.exa.answer` (Exa's own answer and its sources, each with `verified`, about 0.75 credit; refused for a workspace that keeps AI in Europe). Neither falls back nor is checked by Jipup like `j.webResearch`: an engine down fails the step (`engine_unavailable`), and the flow judges the answer itself (recipe 10 of [patterns.md](references/patterns.md));
- to **judge** on such a fact (a segment note "uses HubSpot", "raised in the last 12 months"), give it to the judgement: `j.qualifyCompany("company", c, { webFacts: ["crm", "funding"] })` searches each fact as `j.webResearch` does, judges with the facts found (an estimate never counts), and returns them in `fit.facts.crm`, `fit.facts.funding`, `fit.facts.salesHiring` (`QualifyWebFactAnswer`: `found`, `value`, `evidence`, `engineLabel`). One step instead of a search plus a judgement that cannot read it; the same price per search. Write a fact behind `fit.facts.crm.found` only, like a `j.webResearch` answer;
- ICP criteria the judge can check: headcount, countries, industries. A subjective `notes` ("uses emailing") is judged from the company's website and falls to `unknown` when the site does not answer. Put the user's competitors in `exclusions`: ask for them when the user gives an ICP;
- a flow on `contact.created` writes a verdict in every case (qualified, out of target, to check by hand), so that no record is left without a trace of the flow (section 8 of [patterns.md](references/patterns.md));

The package `@jipup/flows` gives the editor the types (`npm install --save-dev @jipup/flows` where it is published). Jipup does not need it: `validate_flow` is the reference.

## 4. Validate, until it is valid

Call `validate_flow` with the whole file on every draft. It is free and runs nothing.

- `valid: false`: fix each refusal at its line, with what it says to write instead, and call again. Never work around a refusal with another construction that hides the same thing.
- What it checks before any run: the shape of `j.search`'s `filters` and `filterGroups`, and the CRM properties and values of `j.search`, `j.updateRecord` and `j.createRecord` written as they are (an unknown or read-only property, a dropdown option that does not exist, a value of the wrong type). A name or a value built with `{{ }}` is checked only when the flow runs: `test_flow` is still the test of those.
- `warnings` may name a step that needs a value of `c` with no guard (`"qualify the persona" (j.qualifyPerson) needs c.jobTitle`): a record without it would stop the run on that step. Fix it before deploying, whatever the trigger: an `if` on the field around the step (or `if (!c.jobTitle) return;` before it, after writing a verdict that says why), a step before it that fills the field, or `onError: "continue"` when the flow must go on without that step's output. Choose with the user's intent: a new contact known by its email alone is common on `contact.created`. Never leave the warning to make the flow fail on purpose without saying so in the plan.
- `warnings` may say that a `deal.updated` trigger on the stage has no `deal.created` next to it: a deal created directly at that stage would not start the flow. Add the `deal.created` trigger unless the user only wants the deals that move.
- `valid: true`: read the `manifest` and say it in plain words: triggers, bricks and their scopes, what it writes, deletes and sends, outgoing calls and their secrets, the credit cap; and when present, `creates` (the steps that create, the objects, `perDay`), `otherRecords` (steps that write on other records), `searches`, and `forEach` (the steps repeated, 40 elements at most, 12 for `j.qualifyPerson`). `pendingBricks` lists blocks Jipup cannot run yet: the flow validates but will not run; say so.

## 5. Try it: the dry run

`test_flow` runs the flow on up to 10 real records (with the `planId` of a plan prepared in Jipup, section 0b): judgements, lookups, `runPrompt`, `webResearch`, `google.search` and `exa.answer` run for real and **are billed** (under `creditsPerRunMax`); every write, deletion and Slack message is simulated (`simulated: true`); nothing is written, deleted, sent, or emitted as an event. No event comes in either: `ev` is empty in a dry run, so a text built on `ev.data` shows blanks there; say so to the user rather than reading it as a defect.

1. Say what it may cost, as a range, never one price (the paid blocks times the records, [prices](../jipup/references/prices.md); a `forEach` step times its elements, `j.findPeople` the sum of its `maxContacts`; at real cost `j.qualifyPerson` usually 0.06 to 0.15 credit, `j.qualifyCompany` 0.13 to 0.22, `j.webResearch` 0.80 to 1.34 a question, `j.google.search` 0.15, `j.exa.answer` about 0.75; once deployed, `estimate_agent_run` gives `perRecord` and `credits.usual`) and get a go-ahead.
2. Start on 1 to 3 records the user picks (`recordIds`), or a small segment; then up to 10.
3. It waits up to 45 seconds; `status: running` is read again with `get_flow_test`.
4. Show per record each step and what it would have done, as a short table, and the credits billed. A step that failed says why: fix the file, validate, try again.

Find People, the email lookups and the email checks (`j.verifyEmail`) are real in a dry run; `j.createRecord` creates nothing (`outcome: would_create`, no id), and a write `on:` such a record has nothing to simulate. `j.search` reads for real, free. A dry run of a deployed flow is served the `j.findPeople` searches its real runs made in the last 30 days, for free; the dry run of a file not deployed yet pays its searches. A flow of companies is tried on company ids.

A dry run never pauses: `j.wait` says how long the record would have waited and goes on (`unless` evaluated once, on the record as it is); `j.approve` asks nobody, creates no card and follows the first choice. To try another branch, pass `answers` with the step's name: `{ "owner's approval": "Ignore" }` (or `"expired"`). Try each branch the user cares about, the one that creates or deletes included.

A branch the records do not reach (nobody changed jobs, nobody qualifies) is tried with `overrides`: by step name, the output a read, a judge or an enrichment gives instead of calling its brick, `{ "job change": { "jobChange": "changed", "newCompany": "Globex", "newJobTitle": "CMO" } }`. Only `detectJobChange`, `qualifyPerson`, `qualifyCompany`, `enrichContact`, `verifyEmail`, `findPeople`, `runPrompt`, `webResearch` (give its `engine`, `"exa"` or `"google"`), `getRecord`, `search`; what is left out is empty (`""`, `false`, `[]`); a `forEach` step takes one element's output, given to each element. That step is not called nor billed (`overridden: true`), the steps after it run on it, writes simulated. Never switch a flow on whose main branch has not run once: the branch that writes and notifies, not only records that stop before it. Pick a record that reaches it, else force it, and say to the user which outputs were forced. `j.recall` reads the real memory; `j.remember` writes nothing and says what it would have written.

A batch flow tried without `recordIds` nor `segmentId` takes the first 10 records of its `select` and runs its four parts on them, `then` included under `lot`. A round robin with `assign: false` gives each record the turn of its position in the batch: the dry run shows the owners the real run gives those records.

## 6. Deploy a draft

Show the manifest once more, then `deploy_flow` with the file (and the `planId` of a plan prepared in Jipup, section 0b). It creates the flow (an inactive agent) the first time, then a new draft version on each deployment; nothing runs, nothing is billed.

- `flow_exists`: a flow of that name exists; pass its `agentId` to add a version.
- `created: false`: the same schema as the latest version, nothing new.
- Read `triggers` in the answer: what activation will arm, what it leaves out and why (`notArmed`), and `limits` (the records per day on its events, 200 by default).
- Read `approvals`: each `j.approve`, whom it asks, on what, its answers, its expiry, and the steps that run only after its answer (`decides`). Say its `summary` to the user. `warnings` (also in `validate_flow` and `activate_flow`) says when Slack is not connected: a `j.slack` would fail and send nothing (connect Slack before switching the flow on), a request would wait in Jipup only. A `j.slack` with `to:` reaches a person by email: it must be the email of a HubSpot owner and of a member of the connected Slack, else the message goes to the default channel. Tell the user.

## 7. An approval in Jipup, only where the workspace requires it

By default there is no approval in Jipup: `deploy_flow` answers `approvalRequired: false`, and the draft is activated straight away with `activate_flow` (section 8), on the user's go-ahead. Its `next` says which applies; `get_flow` says it too.

Where an owner or an admin turned the approval on (`approvalRequired: true`), **an owner or an admin approves the version in Jipup**, on the flow's page (Agents, then the flow): they read the steps in plain words, the difference with the active version, the manifest and the latest dry run. You cannot approve, and you never ask the user to let you: give them the page, say what to check, and wait until they say it is done. `get_flow` then shows the version `approved`.

## 8. Switch it on

The properties the flow declares (`properties`) are created by `activate_flow` itself, those the CRM lacks only: never create them by hand first. Say in the go-ahead which ones it will create (the dry run's `properties.createdAtActivation`). The answer's `properties` lists those `created` and those `existing`. All or nothing: `property_conflict` (one is there with another type or other options, in `conflicts`) or `property_cap` (more than what is left of the day's 100) refuses the activation and creates nothing; for a conflict, rename the property in the flow, deploy again and activate. If HubSpot refuses a creation (`crm_forbidden`), relay the message: the flow is not active, `properties.missing` says what is left, activate again once the user reconnected HubSpot.

`activate_flow` makes the version the active one (the draft you deployed, or the approved one where an approval is required), retires the one active before, and arms its triggers: from then on it **spends credits on its own**. Before calling it, say and get an explicit go-ahead on:

- the triggers (events and their `where`, schedules with their segment and next run);
- the credit cap per run, and the records per day on its events;
- what it writes, deletes and sends.

Where the approval is required, a draft is refused (`invalid_transition`) until it is approved. A schedule's first run is at its next tick. To run it now, on chosen records (`recordIds`, or a `segmentId`; a batch flow on its own `select`), use `estimate_agent_run` then `launch_agent_run`, with the user's go-ahead on the estimate. A run that stopped (the credit cap, a brick down) resumes with `resumeRunId`: every record starts again at the step that stopped it, the steps that succeeded are never paid again.

## 9. Follow, explain, change, stop

- A flow that did not start: `list_flow_triggers` lists the events it received, started or ignored with why (`notable: true` for the ones to read: `deal_without_record` when a deal has no contact, `daily_cap`...). No event at all: no change matched its triggers, or it was off.
- Runs: `list_agent_runs`, then `get_agent_run`: its `flow` gives each record's steps, the failed ones first, and for a batch run the place of each record in the lot (`batch`: kept or left out by `keep`, and why) and the steps of `then` once for the whole lot (`lot`).
- One record: `trace_crm_record` shows the flow's steps on it, and on a `j.route` step why it went to that owner. Explain from the trace, never from a guess (entry skill, section 6b).
- Records that wait: a run whose records are all done or paused is `waiting`; it ends when its last record does. `get_agent_run` gives the records waiting and when they wake; `trace_crm_record` shows the wait and, for a request, the answer and who gave it.
- Requests to a person: `list_agent_reviews` on the flow's agent lists the cards waiting for an answer. **You never answer one in the user's place**: `resolve_review` with `choice` only when the user tells you which answer to give, in this conversation, for that request. The first answer wins (Slack, Jipup or the API): `409 review_closed` says someone answered first.
- Memory: `get_flow` gives the number of keys (`memory.keys`). `clear_flow_memory` empties one key or all of them, only on the user's word: the flow then acts again as if it had never noted anything (an alert sent again, a count from zero).
- Change: `get_flow` with the active `version` gives back its TypeScript; start from it, edit, validate, try, then `deploy_flow` with the `agentId`, then `activate_flow` (after the approval in Jipup, where it is required). Records waiting finish on the version they started on.
- Stop a run: `stop_agent_run` (it also cancels the waits and requests of its records). Turn the flow off: `retire_flow_version` on the active version, only after the user says so; its history stays. With records waiting, it answers `409 records_waiting` and how many: say it, and call it again with `cancelWaiting: true` only on the user's word, since their waits and requests are then cancelled.

## What the user approves, in order

| Moment | What they agree to |
|---|---|
| Before writing | The plan in plain words: trigger, steps, writes, creations and their daily cap, deletions, messages, other records written on, credit cap |
| Before `test_flow` | The credits the dry run may bill, and the records it runs on |
| Before `deploy_flow` | The manifest of the version |
| In Jipup, only where the workspace requires it | The version itself, approved by an owner or an admin (never by you) |
| Before `activate_flow` | That it runs on its own: triggers, caps, writes, deletions, messages |
| Before `launch_agent_run` | The estimate of a run by hand |
| Before `resolve_review` | The answer to give to that request, in their words |
| Before `clear_flow_memory` | Forgetting what the flow noted: one key, or all |
| Before `retire_flow_version` | Turning the flow off, and with records waiting, cancelling their waits and requests (`cancelWaiting`) |

A deletion (`j.deleteRecord`) goes into a flow only when the user asked for deletions in their own words; Jipup refuses to delete a contact with a deal or a recent sales activity.

A creation (`j.createRecord`) is approved like a deletion: it goes into a flow only when the user asked for new records in their own words. Before writing it, say in the plan, in those words, that the flow **creates up to N records a day** (`maxCreatesPerDay`: propose a low number for a start, 200 when left out), that each one is looked for first so as never to be a duplicate, that new contacts may count on their HubSpot bill (marketing contacts), and which company they are attached to. If the portal's HubSpot setting « Create and associate companies with contacts » is on, a contact whose email is not at its company's domain makes HubSpot create a company by itself: create the contact with `companyId`, or tell the user they can turn the setting off. The file carries the cap the plan said: if you write another number, even a lower one, say it and get the user's agreement again before `deploy_flow`. Raise the cap only on their word, in a new version. The approval screen shows it in red, like a deletion. A secret is entered by an owner or an admin on the flow secrets page in Jipup (`list_flow_secrets` says how): never ask for a key in the conversation, and never write one in the file.

## Tools and scopes

| Tool | Scope |
|---|---|
| `get_api_key` | Read |
| `get_workspace_overview` | Read |
| `get_credit_balance` | Read |
| `list_agent_catalog` | Read |
| `list_agents` | Read |
| `list_crm_owners` | Read |
| `get_owner_rotation` | Read |
| `list_crm_segments` | Read |
| `list_crm_properties` | Read |
| `get_crm_fields` | Read |
| `list_event_types` | Read |
| `list_llm_models` | Read |
| `list_agent_runs` | Read |
| `get_agent_run` | Read |
| `trace_crm_record` | Read |
| `get_company_context` | Read |
| `get_flow_plan` | Agents |
| `validate_flow` | Agents |
| `test_flow` | Agents |
| `get_flow_test` | Agents |
| `deploy_flow` | Agents |
| `get_flow` | Agents |
| `list_flow_triggers` | Agents |
| `activate_flow` | Agents |
| `retire_flow_version` | Agents |
| `list_flow_secrets` | Agents |
| `estimate_agent_run` | Agents |
| `launch_agent_run` | Agents |
| `stop_agent_run` | Agents |
| `list_agent_reviews` | Read |
| `resolve_review` | Agents |
| `clear_flow_memory` | Agents |
| `list_signal_types` | Agents |
| `list_signal_subscriptions` | Agents |
| `create_signal_subscription` | Agents |
| `activate_signal_subscription` | Agents |
| `list_signal_leads` | Agents |
| `get_signal_crm_settings` | Agents |
| `set_signal_crm_settings` | Agents |
| `list_inbound_sources` | Agents |
| `create_inbound_source` | Agents |
| `update_inbound_source` | Agents |
| `test_inbound_source` | Agents |
| `rotate_inbound_source_url` | Agents |
| `list_events` | Read |
| `create_crm_property` | CRM write |
| `update_company_context` | CRM write |
| `search_crm_records` | Read |
