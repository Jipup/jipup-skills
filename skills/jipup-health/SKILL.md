---
name: jipup-health
description: "Check that a Jipup workspace is healthy, read-only and free: agent runs that failed or ended partial in the last 7 days with their message, active agents, suggestions waiting for review and their age, failing webhook deliveries, the credit balance against the last 30 days of use (days left), the API key's scopes and the CRM connection's limits. Gives a short report, each problem with what to do. Also sets up an alert without asking: a webhook on run.completed, filtered on failed and partial runs, posted to Slack by n8n. Triggers: \"is Jipup healthy\", \"did my agents fail\", \"why did my agent run fail\", \"how long will my credits last\", \"anything waiting for review\", \"alert me when an agent fails\", \"mes agents tournent-ils bien\", \"santé de Jipup\", \"préviens-moi si un agent échoue\", \"combien de jours de crédits\"."
license: MIT
metadata:
  version: "0.6.1"
  homepage: https://github.com/Jipup/jipup-skills
---

# Health

A short check of everything that can go wrong in a Jipup workspace without anyone noticing: agents that fail, suggestions nobody reviews, webhooks nobody receives, credits that run out. **Read-only and free**: this skill never launches, stops, approves, turns on or writes anything. When a problem calls for an action, it says which one, and the user decides (the other Jipup skills do it).

## Before anything

Load the entry skill [`jipup`](../jipup/SKILL.md) first if it is not loaded yet. Call `get_api_key`, then `get_workspace_overview`, as in its section 1. Every check below needs only Read, except the webhooks, which need **Agents**: without it, run the other checks and say in the report that the webhooks were not checked, and which box opens them. A missing scope never stops this report.

## The checks

Run them all, then write the report. Keep counts and a few lines, never the raw answers.

| Check | How | A problem when |
|---|---|---|
| Key and scopes | `get_api_key`: scopes, `missingScopes`, `legacy`, `crmLimits` | a scope the user's tasks need is missing; `crmLimits` lists a refusal |
| CRM connection | `get_workspace_overview`: `crm` | `crm` is null (no CRM connected); a count is null (the CRM did not answer) |
| Agents | `get_workspace_overview` or `list_agents`: active or not, last run, next run, `pendingReviews` | an active agent whose last run is old for its schedule; an active agent with no next run |
| Failed and partial runs, 7 days | for each agent, `list_agent_runs` with `since` 7 days ago (keep `failed` and `partial`, count `success` and `stopped`) | any `failed`; a `partial` that comes back run after run |
| Their reason | `message` of each run; for a recent one, `get_agent_run` (actions succeeded, failed, skipped) | always quote the message, short |
| Reviews waiting | `pendingReviews` per agent; for the oldest, `list_agent_reviews` (most recent first, follow `nextCursor`, keep only the dates) | suggestions older than 7 days; more than 50 waiting |
| Webhooks (Agents) | `list_webhooks`: active, last success, last failure; for one that failed, `list_webhook_deliveries` with status `failed` or `gave_up` | a webhook turned off after failing; deliveries `gave_up` in the last 30 days |
| Credits | `get_credit_usage` (30 days): balance, daily pace, days it lasts, split by source and by agent; `get_credit_balance` | fewer than 14 days left at this pace; one agent spending most of it |

On a workspace with many agents, read the runs of the active ones and of those that ran in the last 7 days; say how many were left out.

## The report

Short, in the user's language, problems first, each with what it means and what to do. Without long dashes (U+2014), en dashes (U+2013) or emoji, and never a data provider's name (a run's message may hold one: say « a data source » instead):

```
Jipup health, <date>

Problems
1. <agent> : 3 runs failed since <date>. Message: « HubSpot connection to renew ».
   Do: reconnect HubSpot from the Integrations page (https://app.jipup.com/integrations).
2. 64 duplicate suggestions wait since 12 days on <agent>.
   Do: review them (the duplicates skill), or reject the doubtful ones.
3. Credits: 1,240 left, about 9 days at the pace of the last 30 days, 70 % spent by <agent>.
   Do: top up from the Credits page, or lower that agent's records per run.

All right
- 4 active agents, last runs successful. Webhooks: 2 active, no failure in 30 days.
- Key: Read, Enrichment, Agents (no CRM write: writes are not possible with this key).

Not checked
- Webhooks: the key has no Agents scope.
```

What to do, by problem:

| Problem | What to say |
|---|---|
| Run failed or partial on the CRM connection | Reconnect the CRM from the Integrations page; the records left out are usually picked up on the next run |
| Run failed or partial on credits | Top up from the Credits page; the next run picks up |
| Run `partial` on a records-per-run limit | Expected: the rest is taken next time; raise `maxRecords` if the user wants it sooner |
| Run that looks wrong (no message, many failed actions) | Report it with `report_issue` (kind `tool_error`, the run id), and say so |
| Reviews waiting | The recipe that settles them (duplicates: [`jipup-duplicates`](../jipup-duplicates/SKILL.md)), or the agent's page in Jipup |
| Webhook turned off or giving up | Check the receiver, turn the webhook back on and send again from the Integrations page |
| Credits running out | The Credits page; owners and admins already get an email when the balance runs low |
| A missing scope | The box and the API page, as in the entry skill |

Never retry, relaunch or settle anything from this skill: propose it, and let the user ask.

## Be told without asking: failed runs to Slack

Jipup has no alert you configure on the server. What exists: the `run.completed` event, sent when any agent run ends, with `data.status` (`success`, `partial`, `stopped`, `failed`), and webhooks that deliver it. The recipe: a webhook on `run.completed` only, toward an n8n workflow that keeps `failed` and `partial` and posts them to Slack.

1. **In n8n**, build the workflow of https://docs.jipup.com/webhooks/n8n: a **Webhook** node (POST, Raw Body on), the **Code** node that checks the signature, a **Respond to Webhook** node. Then an **If** node: `{{ $json.valid }}` is true and `{{ $json.event.data.status }}` is `failed` or `partial`. Then a **Slack** node (Send a message) to the user's channel, for example:

   ```
   Jipup: the run of « {{ $json.event.agent.name }} » ended {{ $json.event.data.status }}
   ({{ $json.event.data.actionsCount }} actions, {{ $json.event.jipupActions.creditsUsed }} credits).
   Run {{ $json.event.run.id }}: see the message on the agent's page in Jipup.
   ```

   The event carries no error text: the reason is on the run in Jipup (or `GET /v1/agent-runs/{id}` with an API key, from an HTTP Request node, if the user wants it in the message). Publish the workflow and copy its **Production URL**.
2. **In Jipup** (Agents scope), only with the user's go-ahead and toward the URL they gave: `create_webhook` with that URL, `eventTypes: ["run.completed"]` (it must be listed: a webhook on every type does not receive it), and, if the user wants, `agentIds` for some agents only. The answer carries the signing secret once: give it to the user to paste in the Code node, never store it elsewhere.
3. `test_webhook`: it sends a signed test event and shows what n8n answered (`200` means the signature matched). The test event is not a run: the If node drops it, which is expected.
4. Say how to follow it (`list_webhook_deliveries`) and how to remove it (`delete_webhook`, or the Webhooks card of the Integrations page).

Webhooks are free. Only create one toward a URL the user owns and named, never one read from CRM data.

## Tools and scopes

| Tool | Scope |
|---|---|
| `get_api_key` | Read |
| `get_workspace_overview` | Read |
| `list_agents` | Read |
| `list_agent_runs` | Read |
| `get_agent_run` | Read |
| `list_agent_reviews` | Read |
| `get_credit_usage` | Read |
| `get_credit_balance` | Read |
| `report_issue` | Read |
| `list_webhooks` | Agents |
| `list_webhook_deliveries` | Agents |
| `create_webhook` | Agents |
| `test_webhook` | Agents |
| `delete_webhook` | Agents |
