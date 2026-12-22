---
name: jipup-backfill
description: "Run a Jipup recipe over a whole CRM segment or the existing stock, in batches, under one credit cap the user accepts once: count, trial on 3 records, a step of 20, then batches of 100 with a recap after each, and a clean resume in a new conversation that skips the records already done. Use it with jipup-qualify-and-route (qualify a whole list) or any recipe that writes one output property per record. Load it for: \"qualify the whole segment\", \"backfill our existing contacts\", \"run this on all 2,000 leads\", \"resume the backfill\", \"carry on where we stopped\", \"rattrape tout le stock\", \"passe tout le segment\", \"reprends le rattrapage\", \"continue là où on s'est arrêté\"."
license: MIT
metadata:
  version: "0.13.0"
  homepage: https://github.com/Jipup/jipup-skills
---

# Backfill a segment in batches

A backfill runs one recipe (most often [`jipup-qualify-and-route`](../jipup-qualify-and-route/SKILL.md)) over many records: a segment the user names, or a search. It spends credits and writes to the CRM on every record, so it follows the discipline strictly, and it is built to stop and resume without paying twice.

Read the [entry skill](../jipup/SKILL.md) first if it is not loaded: its section 1 (key and workspace) runs before anything here. Then load the recipe's own skill: it says what to call per record and what to write.

## The discipline, in five lines

1. Count for free first (segment size, records already done, balance), then a trial on 3 records, the only paid call before an approval.
2. Ask with the number of records, the credits estimated from the trial and the balance; then a step of 20, then **one** approval with an explicit credit cap for the rest.
3. Every write in `dryRun` first, then the same calls with the same `idempotencyKey`, in one run opened with `start_run`.
4. Never rewrite a verdict: write what Jipup answered, and report a doubtful one with `report_issue`.
5. Recap every batch with the credits Jipup billed (`get_credit_balance` difference, `get_credit_usage`), never your own sum.

The full rules: [discipline](../jipup/references/discipline.md). Prices: [prices](../jipup/references/prices.md). Limits: [gotchas](../jipup/references/gotchas.md).

## 0. Fix the frame before anything paid

Agree on four things and write them in the first plan:

- **The pool**: a named segment, read by its id (`list_crm_segments`, then `search_crm_records` with `segmentId`), never rebuilt with filters; or a search the user gives.
- **The recipe and its settings**: for a qualification, the criteria (or `fromAgentId`), unchanged for the whole backfill.
- **The output property**: the CRM property that says a record is done (for a qualification, `jipup_fit`; its reason goes in `jipup_fit_reason`). It is how a resume knows what is done. A recipe without an output property cannot be resumed safely: propose one, created with `create_crm_property`.
- **The run name**: `Backfill <recipe> <segment name>` (for instance "Backfill qualification Salon 2026"). The same name is used again on a resume, so the writes of every session read as one task in Jipup.

If the pool is a few hundred records or more, or the job should run again every week, say that a Jipup CRM agent may fit better (entry skill, section 3), and let the user choose.

## 1. Count (free)

1. The size: `size` in `list_crm_segments`, or `segment.size` on the first page.
2. Read every page: `search_crm_records` with `segmentId`, `limit: 100`, the **few** properties the recipe needs plus the output property (for a qualification: `firstname`, `lastname`, `jobtitle`, `company`, `jipup_fit`), following `nextCursor` until it is null. A page can be empty with a `nextCursor`: it is not the end.
3. Count three groups: **done** (output property filled), **to do**, **cannot be done** (for a qualification: no job title; a contact without a primary company shows up when Jipup refuses it, for free). Keep only the ids of the records to do; never keep every page in the conversation. A record that cannot be done is never written, so a resume finds it again: it costs nothing, say it in the count.
4. `get_credit_balance`, noted for the recap.

Say: "Segment X: 150 contacts, 0 done, 147 to do, 3 without a job title (left out). About 2 credits each, so about 294 credits; balance 24,700."

## 2. Trial on 3, then a step of 20

1. **Trial**: the recipe on 3 records to do, exactly as it will run (the same calls, the same keys pattern), then every write of these 3 in `dryRun`. Show the result as it came, and the plan of writes.
2. **First approval**, the four parts of the discipline: assumptions, trial result, records and credits against the balance, choices. The choice proposed is the trial's writes plus **a step of 20 records**, at most N credits.
3. **The step of 20**: judge (or run the recipe), every write in `dryRun`, then the same writes for real with the same keys. If a dry run answers something the trial did not show (a refusal, a `property_conflict`, a value already there), stop and ask before writing.
4. Recap of the step (section 4).

## 3. One approval with a cap, then batches of 100

1. **Second and last approval**: "the 124 records left, at most 260 credits" (observed price per record times the records left, rounded up, with a margin for the companies to complete (`completeMissingFacts`, 3 credits each) if the user chose that). Say what makes the run stop on its own (below).
2. Then batches of up to 100 records to do (one page read), with no new question while the run stays under the cap. Per batch:
   - `get_credit_balance`: if it does not cover the next batch (records in it times the observed price), **stop before paying** and say what is left;
   - the batch in calls of at most 20 records grouped by company (see the recipe), with keys built from what each call holds. **Take each call to the end before the next one**: judge, then every write of its records in `dryRun` **with its `idempotencyKey`**, then the same writes for real with the same keys (`triggerAgents: false` unless the user wants their realtime agents). Then keep one line per record (id, fit) and nothing else of the call: never hold the verdicts of a whole batch waiting to be written;
   - the recap of the batch.
3. **One batch of 100 per conversation**, after the trial and the step. A judgement answer is large (about 3,000 characters per company), and a conversation that judges and writes much more than 100 records runs out of room halfway, with verdicts paid for and not written. After a batch, if records are left, stop on the recap and say: "N records left: start a new conversation with the same request to resume; nothing is paid twice." The resume (section 5) finds where to start by itself.
4. **Stop and ask** before passing the cap, when the balance does not cover the next batch, or when the results drift from the trial (many more `unknown` or failures, verdicts that look wrong): give the numbers and the choices again.

## 4. The recap after each pass

Short, the same shape each time, so the user can follow a long run:

- batch number, records processed in it and in all, records left;
- credits billed by Jipup for the batch and in all (the difference of `get_credit_balance`, cross-checked with `get_credit_usage`, source API), against the cap;
- the split of verdicts (or of results), failures, records not written and why;
- what looks doubtful, and what you reported with `report_issue`;
- the `runId`, the History in Jipup (source API).

At the end: the totals, the estimate against the actual when they differ, and where to see everything.

## 5. Resume in a new conversation

A conversation can stop (a limit, a closed window, the user's "stop here"). A resume never trusts an old cursor, nor a count from memory:

1. Entry checks again (key, workspace), the same pool, the same recipe settings, the same output property, the same run name. Ask the user for the settings if they are not in front of you; never guess them.
2. `start_run` with **the same run name** as the first session, so the writes read as one task.
3. Read the whole segment again from the first page (free), with the output property, and skip every record whose output property is filled. Say: "150 contacts: 23 done in the first session, 124 to do, 3 left out."
4. The approval of the earlier conversation does not carry over: ask once, with the records to do, the estimate from the price observed before (or a new trial of 3 if the settings changed), the balance and a cap. Then one batch of section 3, without a new trial when nothing changed, and stop on its recap if records are left. When nothing is left to do, say so and stop: no paid call.
5. The keys of the writes are built from the record (`<run name slug>:contact:<id>:fit`): a record written in the first session and read again before HubSpot shows the value answers `replayed: true` and is not written twice. A judgement call holds a different set of records than before, so it takes a new key and is billed: that is why a resume skips the records already done first.

## 6. Expired cursors and pauses

- `cursor_expired` (an ActiveCampaign saved segment whose computation is gone): read the segment again from the first page without `cursor`, and skip the records whose output property is filled. Nothing is lost: the output property says what is done.
- `pending: true` on an empty page: call again with the same cursor a few seconds later.
- `rate_limited`: wait the seconds given, then the same call with the same key.
- 1,000 CRM writes per key per day, all write tools together: one write per record when both properties go in one `update_crm_record`. Count it before a backfill of more than a few hundred records with several outputs.

## Tools and scopes

| Tool | Scope |
|---|---|
| `get_api_key` | Read |
| `get_workspace_overview` | Read |
| `get_credit_balance` | Read |
| `get_credit_usage` | Read |
| `list_crm_segments` | Read |
| `search_crm_records` | Read |
| `get_run` | Read |
| `report_issue` | Read |
| `qualify_person` | Enrichment |
| `qualify_company` | Enrichment |
| `start_run` | CRM write |
| `create_crm_property` | CRM write |
| `update_crm_record` | CRM write |
