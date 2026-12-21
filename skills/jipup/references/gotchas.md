# Limits and pitfalls

What the Jipup tools do that is easy to miss. Measured on real workspaces; the numbers of the first section are checked against the Jipup code by the CI.

## Limits

| Limit | Value | When it is reached |
|---|---|---|
| Calls per workspace | 120 calls per minute, 60 of them agent actions and CRM writes | `rate_limited` with the seconds to wait |
| CRM writes per API key | 1,000 CRM writes per key per day, all write tools together (Paris day) | `rate_limited` until the next day |
| New CRM properties | 100 properties per workspace per day, contacts, companies and deals together | `rate_limited` until the next day |
| Judgements | 10,000 judgements per workspace per day, `qualify_person` and `qualify_company` together | `rate_limited` until the next day |
| First run of a new agent | 10 records, until one run of the agent has finished | the estimate says so |
| Problem reports | 20 reports per API key per day (`report_issue`) | `rate_limited`: carry on without reporting |

On `rate_limited`, wait the seconds the answer gives, then send the same call again with the same `idempotencyKey`. A dry run counts in none of these limits. Each page of `search_crm_records` is one call.

## Reading

- A page of 100 records with the default properties is about 67,000 characters, more than a tool result holds. Ask for the few properties the task needs.
- The tools that look records up take up to 25 records per call. With one record the answer usually comes at once; with more, or a slow lookup, you get a run id: read it with `get_run`.
- A cursor is opaque: pass it back as it came, with the same object and the same segment or filters.
- Deals (HubSpot only): `search_crm_records` with `object: "deal"`, by filters (`stage.won`, `stage.closed`, a pipeline or a stage by its name) or by `segmentId` for a deal list (`list_crm_segments` with `object: "deal"`). `list_crm_pipelines` gives the pipelines and stages, with their ids, names and won or closed. A contact or company list whose filters read deals is read like any other. To count or add up deals (the pipeline by stage, the deals won by owner or by month of closing), call `aggregate_crm_deals` with the same filters and a `groupBy`: never page through `search_crm_records` to sum amounts. It reads 10,000 deals at most per call (`capped`), in the account's currency (`otherCurrencies` apart, never converted), months in the account's time zone. `hubspot_deals_scope_missing` on a deal read, a deal list or such a list means the HubSpot connection predates Jipup's access to deals: tell the user to reconnect HubSpot, never conclude there is no deal.
- Reading the owners needs a HubSpot permission that older connections lack: `crm_forbidden`, the user reconnects HubSpot from the Integrations page.

## ActiveCampaign

ActiveCampaign does less than HubSpot, and the tools say so with `not_supported_on_crm` rather than guess:

- no owner on contacts (`assign_crm_owner`, `list_crm_owners`), no lifecycle stage (`set_crm_lifecycle_stage`);
- search by segment (lists and saved segments, contacts only) or by one exact email; any other filter, and any search on accounts, is refused;
- a task goes on a contact only; a contact has one company, and attaching another removes the old one;
- properties are created on contacts only, without the `number` and `bool` types;
- a saved segment is computed when it is read: a page can come back empty with `pending: true` and a `nextCursor` (call again a few seconds later), and a cursor on a computation ActiveCampaign no longer serves answers `cursor_expired` (start over without the cursor).

## Writing

- Every write needs a `reason`. On HubSpot the owner, the lifecycle stage, unsubscription and the marketing status are protected: `update_crm_record` refuses them (`protected_property`), and unsubscription and the marketing status have no tool at all.
- `assign_crm_owner` refuses an unknown or deactivated owner before writing. A record that already has the owner answers `changed: false`; with `onlyIfUnassigned: true`, a record that has any owner answers `changed: false` and `unchangedReason: "already_assigned"`.
- `set_crm_lifecycle_stage` refuses a move back (`backward_stage`) unless `allowBackward: true`.
- The writes of one conversation go to one run; a run left an hour without a write is over and the next write opens another. Name the run with `start_run` to keep a task together.
- HubSpot agents see a write a few minutes after it is made.
- Errors on the MCP server: `crm_disconnected` (no CRM connected), `crm_forbidden` (the connection may not do it), `crm_unavailable` (the CRM does not answer: retry in a moment, same key).

## Replays and failures

- An idempotency key holds forever. A call sent again with its key returns the first result with `replayed: true`. For a judgement, `creditsSpent` still shows what the first call cost: read `replayed` to know whether this call was billed.
- A judgement that failed is not billed, but its key returns the same failed run: retry with a new key (`...:2`).
- The same key sent to another tool, or with another body, is refused (`idempotency_conflict`).
- A write refused by the CRM gives its key back: the same call can be retried with the same key.

## Agents

- `create_agent` creates an agent inactive. `set_agent_active` turns on its automatic runs only once a run has finished, except for a realtime agent.
- `launch_agent_run` runs exactly what `estimate_agent_run` priced: estimate again when the `estimateId` is too old.
- A merge approved with `resolve_reviews` cannot be undone in the CRM: show a sample and get an explicit approval first.

## Keys and servers

- Every key can do everything, and any member of the workspace creates one on the API page. A refusal for a missing scope means a new key (see the entry skill, section 1).
- If the Jipup tools appear twice, or `get_api_key` names a key the user did not expect, another Jipup server is connected in this client (one added by hand, or a Jipup connector). Ask the user to keep one: with two servers on the same URL, Claude Code keeps only one, not always the plugin's. If every Jipup skill is listed twice (`jipup:` and `jipup-skills:`), both Jipup plugins are installed: ask the user to keep one, `jipup-skills` when the server was connected by the command of the Jipup app.
