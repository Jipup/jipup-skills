---
name: jipup-job-changes
description: "Find which contacts of a CRM (HubSpot or ActiveCampaign) changed jobs, got promoted or left their company, with Jipup: once on a short list in the conversation, or every week with a Jipup job change agent. Checks a few contacts first, shows every CRM write as a dry run, and for a recurring watch or more than about 100 contacts creates the agent inactive, prices its first run of 10 and turns it on only with the user's go-ahead. Triggers: \"who changed jobs among my customers\", \"track job changes\", \"did my champions leave\", \"watch this list for job moves every week\", \"qui a changé de poste\", \"suis les changements de poste de mes clients\", \"mes contacts ont-ils quitté leur entreprise\", \"détecte les départs\"."
license: MIT
metadata:
  version: "0.6.1"
  homepage: https://github.com/Jipup/jipup-skills
---

# Job changes

A job change is one of the strongest signals a CRM holds: a champion who moved is a warm contact at a new company, a customer contact who left is a renewal risk, an old prospect in a new role may buy now. Jipup compares what the CRM knows (company, job title) with the person's LinkedIn profile today and says whether they changed company or role, left, or stayed.

Two ways, and the user chooses (propose the one that fits, with the reason):

| The job | Use | Why |
|---|---|---|
| A short list, once, in the conversation (up to about 100 contacts) | The tool `detect_job_change`, then CRM writes in dry run | Results come back here, the user reads each one |
| A watch that runs again (every week, every month), or more than about 100 contacts | A Jipup job change agent | It runs in Jipup without the conversation, writes notes and tasks, skips contacts it checked recently |

## Before anything

Load the entry skill [`jipup`](../jipup/SKILL.md) first if it is not loaded yet, and follow its section 1 (key, workspace, scopes). This recipe needs **Enrichment** for the tool, **Agents** for the agent, **CRM write** to write the results. A missing scope stops the task: name the box and the API page, nothing else.

The discipline, in six lines (the whole of it: [discipline](../jipup/references/discipline.md)):

1. Count for free first: the segment's size, the balance.
2. Try on 1 to 3 real contacts, show the result as it came.
3. Ask once with the number of contacts, the credits estimated from the trial and the balance; above 20, a step of 20, then one approval with a credit cap.
4. Every CRM write goes through `dryRun` first; the real write, with the same `idempotencyKey`, waits for the user's next message approving that plan (a request to write is not the approval).
5. Recap with the credits Jipup billed, never your own sum.
6. Write without long dashes (U+2014), en dashes (U+2013) or emoji, in your replies and in the CRM, and never name a data provider: Jipup is the source.

## A. A list, once: the tool

1. **Find the contacts.** A segment the user names: `list_crm_segments`, then `search_crm_records` with its `segmentId`. Never rebuild a segment with filters. Ask only for `firstname`, `lastname`, `company`, `jobtitle` and `contact.linkedinProfileUrl` (on ActiveCampaign, `firstName`, `lastName`, `JOB_TITLE` and `contact.linkedinProfileUrl`; the company comes with the record). Give the count before anything else.
2. **Leave out what cannot be checked.** `detect_job_change` needs a first name, a last name and the company the CRM knows them at. Contacts without a company are left out: say how many. The job title is recommended (without it, a new role in the same company is missed); the LinkedIn URL avoids a search and costs less.
3. **Trial on 1 to 3 contacts**, those with a LinkedIn URL first. Say the cost before the call: 3 credits per contact with a URL, 6 when Jipup has to find the profile. Show the rows as they came:

   | Contact | CRM says | Jipup says | Credits |
   |---|---|---|---|
   | first and last name | company, title | `changed` (new company, new title), `departure` or `unchanged` | 3 or 6 |

4. **Approval** (discipline section 3): contacts left, credits at the observed price (contacts with and without a URL priced apart), balance, three choices. Above 20 contacts, a step of 20 first, then one cap for the rest.
5. **Run in calls of 25.** One call takes up to 25 records; with more than one, the answer is a run id: read it with `get_run` (wait about a minute between reads). Keep counts, not the full answers.
6. **What to write, only if the user wants it in the CRM.** Propose, do not assume:
   - a note on each contact that changed or left (`add_crm_note`): « Changement de poste détecté le 25/11 : X chez Y, auparavant Z chez W » in the user's language;
   - a task for the owner (`create_crm_task`) on the contacts that matter (customers, open deals);
   - the new job title (`update_crm_record`), only where it changed, never on a contact who left.
   Open a run with `start_run` ("Changements de poste du 25/11"), call every write with `dryRun: true`, show the plan as a table (contact, what changes, before, after), end your message there, and only after the user's next message approves it, the same calls with `dryRun: false` and the same keys (`jobchanges-2026-11-25:contact:<id>:note`). Never empty the email or the company of a contact who left without an explicit request: the old email is history the user may need.
7. **Recap** (discipline section 6): credits billed (balance before and after, cross-checked with `get_credit_usage`), contacts checked, `changed` / `departure` / `unchanged`, not found, what was written and where (`runId`, `list_crm_record_actions`). A result that looks wrong (the profile of a namesake, a company that only changed its name) is kept as Jipup gave it and reported with `report_issue` (kind `wrong_data`), with ids only.

## B. A recurring watch, or a large list: the agent

1. **See what exists.** `list_agents`: if a job change agent already watches these contacts, say so and propose to change it (`get_agent`, then `update_agent` with its `etag`) rather than create a second one.
2. **Read the mission.** `list_agent_catalog`, mission `job_change`: its skills and prices, the schedules it accepts, the settings it takes (`settings`). Ask the user only about those.
3. **Propose the settings, in words**, and wait for the go-ahead:
   - target: the segment by its id (`{"type":"segment","segmentId"}`), never filters that imitate it;
   - schedule: weekly or monthly (a job change is rarely urgent);
   - `maxRecords`: a cap per run that bounds the cost;
   - under `skillSettings.job_change`: the notes and the owner task (`actions`); the new work email after a change (`enrichEmail`, billed when found; `overwrite: false` keeps an email already in the CRM); **the mobile (`enrichMobile`) stays off** unless the user asks for it, and then only on qualified contacts (`qualification`); `clearOldEmail` only on request.
4. **Create it inactive** with `create_agent`. Nothing runs and nothing is billed yet. Never create the same agent twice: on an error, read `list_agents` before calling again.
5. **Price the first run** with `estimate_agent_run`. Until one run has finished, it is held to 10 contacts (`firstRunLimit: true`): keep it, it is the trial. Show the range (`credits.billedWithoutResult` to `credits.atMost`) against `credits.balance`, and wait.
6. **Launch it** with `launch_agent_run` and the `estimateId` (valid 10 minutes: estimate again if older). Follow it with `get_agent_run`, then show what it did with `list_agent_run_actions`: a short table of the job changes found and what was written.
7. **Turn on the automatic runs** only after that run, and only on an explicit go-ahead: `estimate_agent_run` with `purpose: "activate"`, show what each run may cost, then `set_agent_active` with `active: true` and that `estimateId`. Say how often it will run, what it spends at most per run, and how to turn it off (`set_agent_active` with `active: false`, or the agent's page in Jipup).
8. **Recap**: the agent's id and page, the first run's credits (`creditsUsed` of the run, cross-checked with `get_credit_usage`), the changes found, the schedule.

## Cost

| What | Credits |
|---|---|
| `detect_job_change`, contact with a LinkedIn URL | 3 |
| `detect_job_change`, Jipup finds the profile | 6 |
| Notes, tasks, field writes | 0 |
| Agent run | priced by `estimate_agent_run`; the scan has its own price in `list_agent_catalog`, plus the work email when found (and the mobile, only if turned on) |

A contact Jipup cannot check (no profile found) costs nothing. Prices: [prices](../jipup/references/prices.md).

## Pitfalls

- A company that changed its name, merged or was bought can read as a change: check the new company against the old one before writing, and say it in the recap.
- `departure` means no current role on the profile: it may be a career break, not a lost contact. Never close or delete a record on it.
- Without a job title in the CRM, a promotion inside the same company is invisible to the check.
- The agent skips contacts it checked recently (`reprocess`): a second run the same week finds fewer contacts, which is expected. `reprocessAll` in the estimate forces them, at their price.
- A job change agent on ActiveCampaign runs, but never in real time.

## Tools and scopes

| Tool | Scope |
|---|---|
| `list_crm_segments` | Read |
| `search_crm_records` | Read |
| `get_run` | Read |
| `get_credit_usage` | Read |
| `list_crm_record_actions` | Read |
| `report_issue` | Read |
| `list_agents` | Read |
| `get_agent` | Read |
| `list_agent_catalog` | Read |
| `get_agent_run` | Read |
| `list_agent_run_actions` | Read |
| `detect_job_change` | Enrichment |
| `create_agent` | Agents |
| `update_agent` | Agents |
| `estimate_agent_run` | Agents |
| `launch_agent_run` | Agents |
| `set_agent_active` | Agents |
| `start_run` | CRM write |
| `add_crm_note` | CRM write |
| `create_crm_task` | CRM write |
| `update_crm_record` | CRM write |
