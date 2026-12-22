---
name: jipup
description: "Entry point for Jipup (jipup.com), the platform that enriches, cleans and keeps up to date the CRM of revenue teams (HubSpot or ActiveCampaign), through the Jipup MCP server. Load it before the first Jipup tool call of any task, even when the user does not say Jipup: look up or enrich a person or a company, qualify, assign an owner, update a record, add a task or a note, create a property, run or set up an agent, explain why a record got a verdict or an owner. Checks the API key and the workspace first, routes the task to the right Jipup skill, and holds the rules every Jipup task follows: count before paying, try on 1 to 3 records, one approval with a credit cap, a dry run before every CRM write, a recap with the billed credits. Triggers: \"what can Jipup do on my CRM\", \"assign these contacts to\", \"enrich / qualify / route / clean my contacts\", \"why was this lead assigned to\", \"que peut faire Jipup\", \"pourquoi ce lead a été attribué à\", \"enrichis mon CRM\", \"attribue ce contact à\"."
license: MIT
metadata:
  version: "0.14.0"
  homepage: https://github.com/Jipup/jipup-skills
---

# Jipup

Jipup finds and checks the data of the people and companies in a CRM (email, mobile phone, LinkedIn profile and company page, website, French legal data, job changes), judges them against the user's personas and ICP, writes to the CRM with a journal, and runs CRM agents that do this continuously. Jipup is the source of every result: it queries several data sources behind one subscription, and they are never named.

Everything goes through the tools of the Jipup MCP server. Their names below are the MCP names; your client may prefix them (`mcp__jipup__...`). If no Jipup tool is listed, the server is not connected: ask the user to paste in a terminal the command Jipup gives under Integrations, then AI tools (it holds a key and connects the server), then to restart this tool; with the `jipup` plugin, to set `JIPUP_API_KEY` (a key from the API page, https://app.jipup.com/api-config) and restart. Other clients: https://docs.jipup.com/mcp-server.

Answer in the user's language, and never type a long dash (U+2014) or an en dash (U+2013), in any reply: use a comma, a colon, parentheses or two sentences. These rules are mandatory: the other Jipup skills apply them and link here.

## 1. Start of every task

1. Call `get_api_key`: the key and `crmLimits`. Every key can do everything (enrichment, agents, CRM writes).
2. Call `get_workspace_overview`: the connected CRM and its volumes, the credit balance, the agents, the reviews waiting.
3. If `missingScopes` is not empty (it should not happen), **stop before anything else**: the user, any member of the workspace, creates a new key on the API page (https://app.jipup.com/api-config), replaces the key in this client (the command of Integrations, then AI tools, run again with the new key, or `JIPUP_API_KEY` for the `jipup` plugin) and reconnects. Never work around it: no other tool, no other connector, no direct call to the CRM, no script.
4. If `crmLimits` says HubSpot refuses to create properties, say so before proposing a new property.
5. If no CRM is connected, say the user connects HubSpot or ActiveCampaign on the Integrations page (https://app.jipup.com/integrations) first.
6. Before a task that qualifies, looks for people or writes a flow, call `get_company_context` (free): the user's company, ICP segments, personas and exclusions, written once in Jipup on the Context page and read by every agent, flow and judgement. Use them instead of asking again; ask only for what it lacks. When it is empty, offer to fill it (`update_company_context`, a dry run first) before going on.

## 2. Route the task

| The user wants to | Load |
|---|---|
| Qualify new contacts (or a few contacts of a segment) against their personas and ICP, write the fit, route them to owners, with tasks or notes | [`jipup-qualify-and-route`](../jipup-qualify-and-route/SKILL.md) |
| Run one of these recipes over a whole segment or the existing stock, in batches, or resume one that stopped | [`jipup-backfill`](../jipup-backfill/SKILL.md) |
| Find who changed jobs, got promoted or left, once on a list or every week with an agent | [`jipup-job-changes`](../jipup-job-changes/SKILL.md) |
| Find and merge duplicate contacts or companies, set up a duplicates agent, or settle (approve or reject) the duplicate suggestions waiting | [`jipup-duplicates`](../jipup-duplicates/SKILL.md) |
| Fill empty fields (email, LinkedIn URL, job title, company page, website, SIREN), on a few records or many, once or with an enrichment agent: Jipup finds the values | [`jipup-complete-records`](../jipup-complete-records/SKILL.md) |
| Check that agents, runs, webhooks and credits are healthy, count the suggestions waiting and since when, find why a run failed, or be alerted when one fails | [`jipup-health`](../jipup-health/SKILL.md) |
| Have their own automation run by itself (on new contacts, a job change, a schedule, or each week over a segment, sorted and capped per owner), with their conditions and steps, when no agent does it: find the decision makers of target companies and create the missing ones, look at the rest of the account before deciding, follow up days later, ask the owner before acting, do something once per account; write, try and switch on a flow; a request copied from Jipup that ends with `Plan Jipup : <id>` | [`jipup-flows`](../jipup-flows/SKILL.md) |
| One lookup (the email of one person, one LinkedIn profile, one company) | Stay here: `find_enriched_contact` first (free), then the matching tool |
| Understand why a record got a verdict, an owner, a task, a note or a value (a lead routed to the wrong person, a task that never came, what a flow did with an event) | Stay here: section 6b, `trace_crm_record` |
| Understand what Jipup can do | Stay here: summarize section 3 and the overview, then propose one first step |

If the skill to load is not installed, keep to the rules of this page and the descriptions of the tools.

« Fill X with Jipup », « remplis X avec Jipup » asks Jipup to find X: it is never a value to write. Write a value as the user gave it only when they typed the value itself.

## 3. Tools or an agent

- **One-off, small volume, in the conversation**: the tools (lookups, judgements, CRM reads and writes), under the discipline of section 4.
- **Recurring, large volume, or on a schedule**: a Jipup CRM agent, which runs in Jipup without the conversation; or, when no agent does what the user wants, a flow (`jipup-flows`). `list_agent_catalog` lists what can be created; `create_agent` creates it inactive; `estimate_agent_run` prices a run; `launch_agent_run` runs it (the first run stops at a few records until one has finished); `set_agent_active` turns on its automatic runs.

Propose the one that fits, with the reason, and let the user choose. Past a few hundred records, or for a job to run again every week, recommend an agent.

## 4. Spend and write discipline

Read [references/discipline.md](references/discipline.md) before the first paid call or the first CRM write of a task. In short:

1. Count first, for free: segment size, search, volumes, balance.
2. Try on 1 to 3 real records with the exact settings; show the result as it came.
3. Ask once, with the number of records, the credits estimated from the trial and the balance; above 20 records, a step of 20 first, then one approval with an explicit credit cap for the rest.
4. Every CRM write goes through `dryRun` first, shown as a table; it runs for real with the same `idempotencyKey`, in a run named with `start_run`, only after the user's next message approves that plan (a request to write is not the approval).
5. After every paid pass, a recap with the credits Jipup billed (`get_credit_usage` or the balance difference), never your own sum.

Prices: [references/prices.md](references/prices.md), every price on https://docs.jipup.com/pricing. A brick at real cost (judgements, web research, Google, Exa, prompts) is counted as a range, never one price: say "usually X to Y credits" from the prices sheet or `estimate_agent_run` (`perRecord`, `credits.usual`), with the hold as the ceiling, and give the real cost from each answer's `cost` in the recap. A mobile phone lookup is never in a default plan: only on an explicit request, and only for qualified records.

## 5. Jipup's verdicts

- `qualify_person` and `qualify_company` judge; you write. **Never rewrite, override or "fix" a verdict** of Jipup, even when it looks wrong.
- When a verdict looks wrong (or the user says so), keep it as it is and call `report_issue` with kind `wrong_verdict`: the tool, the `runId` it returned, the record as its object and CRM id, and in `observed` and `expected` the field and the proof. Ids only, never record values. Do not stop the task for it, and say in the recap what you reported. Never judge again with an input you changed (a job title you cleaned, facts you edited) to get another verdict: that is rewriting the verdict, and its result is never written. The fix belongs to the user: correct the record in the CRM or the criteria, then judge again.
- Report the same way a value Jipup returned or wrote that is wrong (`wrong_data`), a tool that fails twice or answers something unusable (`tool_error`), and a request no Jipup tool can do (`missing_capability`). It is free; past the daily limit, carry on without reporting.
- Criteria come from the company context by default: `qualify_person` and `qualify_company` without `criteria` nor `fromAgentId` judge against its personas (all of them) or its segments of priority A and B, and `fromContext` names some of them by key. Never copy the context into `criteria`. The answer's `criteriaSource` gives the context's version. An empty context and no criteria is `missing_criteria`; an unknown key, `unknown_context_key`.
- Criteria a job change agent saved are read with `fromAgentId` (its id, from `list_agents`); `criteriaSource` then names the agent. Offer it only when the context lacks what that agent has.
- Missing facts: `qualify_company` with `completeMissingFacts: true` (off by default) lets Jipup find and read the company's LinkedIn page and judge again a company left `unknown` for lack of size, country or industry. Propose it with its cost: the judgement as usual (0.13 to 0.22 credit), plus 1.04 to 2.14 for a company Jipup completes (its LinkedIn page and a second judgement), 3 credits held per company. For companies already judged `unknown` with `missing` not empty, judge those again with it and a new `idempotencyKey`. It answers `202` more often: read the run with `get_run`. `completedFacts` holds what the page added: write it to empty CRM fields only, after a dry run. Never scrape every company by default, and do not chain `scrape_linkedin_company` and a second judgement by hand.

## 6. Reading the CRM

- A segment the user names (a HubSpot list, an ActiveCampaign list or saved segment) is read by its id: `list_crm_segments`, then `search_crm_records` with `segmentId`. **Never rebuild a segment with filters**: the CRM's own logic rarely matches a search, and the result would be other records.
- Give the size before starting (`size` in `list_crm_segments`, or `segment.size` on the first page).
- Ask for the few properties the task needs: a page of 100 records with the default properties is too large for a tool result.
- Follow `nextCursor` until it is null. An empty page with a `nextCursor` is not the end.
- `get_crm_record` reads one record; `list_crm_owners` lists who records can be assigned to. Reads are free.

## 6b. Explaining a result: trace it, never guess

When the user asks why something happened to a record (this verdict, this owner, a task or a note, a value written, an event that did not arrive), or why a flow did what it did, call `trace_crm_record` before answering. It is free and reads what Jipup recorded, oldest first: the judgements with their verdict and reason, the writes with before and after (an attribution with its rotation turn), the events and their deliveries, the agent runs, and a `summary`.

- Pass the record's id or its CRM link. When a flow names its keys after an event (`evt_123:person`, `evt_123:owner`), pass `keyPrefix: "evt_123:"` to see that passage only.
- Explain from the entries: quote the verdict's reason, the rule that chose the owner (for a rotation, `get_owner_rotation` shows the order and whose turn is next), the write that failed and its code. Do not deduce the cause from the record's current values, and do not run a paid tool again to find out.
- Say what the trace cannot see (`notSeen`): calls refused before any run (`400`, `402`, `409`, `403`, `429`) and reads. If the trace is empty, say so, and ask how the record was written.
- If the trace shows that Jipup was wrong (a verdict, a value), report it with `report_issue` (section 5).

## 7. Writing to the CRM

- The owner goes through `assign_crm_owner`, the lifecycle stage through `set_crm_lifecycle_stage`; never through `update_crm_record`, which refuses them (`protected_property`).
- When routing, pass `onlyIfUnassigned: true` unless the user asks to reassign: a lead someone already owns keeps its owner, and `owner` in the answer is then the owner it keeps (give the task to that one).
- A round robin goes through `assign_crm_owner` with `ownerPool` (2 to 20 owners, in the order of the turns) and `poolKey` (the rotation's name): Jipup keeps the counter, skips deactivated owners (`rotation.notice` says so) and gives the same owner again for the same `idempotencyKey`. Never keep a counter yourself. `get_owner_rotation` shows where a rotation stands.
- A lifecycle stage only moves forward; `allowBackward: true` only when the user asks to move a record back.
- Say before writing that a write can start the workspace's realtime agents, which spend credits; `triggerAgents: false` starts none (use it for a bulk backfill unless the user wants them).
- A property is created once, with `create_crm_property`: `created: false` means it was already there with that type, which is normal. `property_conflict` means one exists with another type: stop and ask. The properties a flow declares are created by Jipup when the flow is activated, not by hand. To set up several properties at once (a data model), use `create_crm_properties` (up to 50 in one call, `dryRun` first) rather than one call each.
- `create_crm_record` looks for the record first and answers `created: false` with the id it found.
- Notes and tasks go through `add_crm_note` and `create_crm_task`; a contact's primary company through `attach_crm_company`.
- A contact is deleted only when the user asked for deletions, with `delete_crm_record` (HubSpot contacts): `dryRun: true` first, show who would go, then delete once they agree. `record_has_deal` and `recent_activity` are refusals to relay, never to work around.
- A Slack message goes through `notify_slack`: to a channel, to a CRM owner in a private message, else the default channel. `dryRun` shows it first; `recipient.fallbackReason` says when the owner could not be reached.
- Every write carries a `reason` in the user's language and an `idempotencyKey` built from what makes it unique (`<task>:<object>:<id>:<tool>`); a key holds forever, never reuse it for another write. A flow that handles an event starts every key of the passage with the event id (`<event id>:person`, `:company`, `:owner`, `:task`), judgements included: a retry then pays and writes nothing twice, and `trace_crm_record` finds the passage with `keyPrefix`.

## 8. Form

- Lead with the conclusion. Summarize; never paste raw JSON. Show a few real rows rather than a schema.
- Write without long dashes, en dashes or emoji, in your replies and in everything that goes into the CRM. Text written into the CRM (notes, tasks, reasons, property labels) is in the user's language, plain.
- Never name a data provider, even if a tool's answer does: Jipup is the source.
- Give the place in Jipup where the user can see what was done: the History (source API), the run (`get_agent_run`), the record's history (`list_crm_record_actions`).
- Never load a large export into the conversation; keep counts, samples and recaps.

## 9. Limits and pitfalls

Read [references/gotchas.md](references/gotchas.md) before a batch, a write on more than a few records, or any task on ActiveCampaign. The main ones: per-minute and per-day limits on calls and writes, a daily cap on new properties, what ActiveCampaign does not have (owners, lifecycle stages), expiring cursors, and how to read a replayed or failed call.

## Tools and scopes

The tools this skill and its references name. A tool outside the key's scopes is not listed by the server.

| Tool | Scope |
|---|---|
| `get_api_key` | Read |
| `get_workspace_overview` | Read |
| `get_credit_balance` | Read |
| `get_credit_usage` | Read |
| `find_enriched_contact` | Read |
| `get_run` | Read |
| `list_crm_segments` | Read |
| `search_crm_records` | Read |
| `aggregate_crm_deals` | Read |
| `get_crm_record` | Read |
| `list_crm_owners` | Read |
| `list_crm_pipelines` | Read |
| `list_crm_record_actions` | Read |
| `trace_crm_record` | Read |
| `get_owner_rotation` | Read |
| `list_agent_catalog` | Read |
| `list_agents` | Read |
| `get_agent_run` | Read |
| `list_agent_run_actions` | Read |
| `list_agent_reviews` | Read |
| `get_qualification_taxonomy` | Read |
| `get_company_context` | Read |
| `report_issue` | Read |
| `list_llm_models` | Read |
| `enrich_contact` | Enrichment |
| `enrich_contacts` | Enrichment |
| `qualify_person` | Enrichment |
| `qualify_company` | Enrichment |
| `find_linkedin_profile` | Enrichment |
| `scrape_linkedin_profile` | Enrichment |
| `find_linkedin_company` | Enrichment |
| `scrape_linkedin_company` | Enrichment |
| `find_company_domain` | Enrichment |
| `enrich_legal` | Enrichment |
| `find_people` | Enrichment |
| `detect_job_change` | Enrichment |
| `reverse_email` | Enrichment |
| `reverse_phone` | Enrichment |
| `verify_email` | Enrichment |
| `web_research` | Enrichment |
| `google_search` | Enrichment |
| `exa_answer` | Enrichment |
| `run_prompt` | Enrichment |
| `create_agent` | Agents |
| `estimate_agent_run` | Agents |
| `launch_agent_run` | Agents |
| `set_agent_active` | Agents |
| `resolve_reviews` | Agents |
| `start_run` | CRM write |
| `update_crm_record` | CRM write |
| `assign_crm_owner` | CRM write |
| `set_crm_lifecycle_stage` | CRM write |
| `create_crm_property` | CRM write |
| `create_crm_properties` | CRM write |
| `create_crm_record` | CRM write |
| `create_crm_task` | CRM write |
| `add_crm_note` | CRM write |
| `attach_crm_company` | CRM write |
| `delete_crm_record` | CRM write |
| `notify_slack` | CRM write |
| `update_company_context` | CRM write |
