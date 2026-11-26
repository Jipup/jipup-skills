# Spend and write discipline

Mandatory for every Jipup task that spends credits or writes to the CRM. A task that skips the trial, the approval, the dry run or the recap misuses Jipup: these steps are what let the user say yes without reading every call.

The order never changes:

```
COUNT      free: how many records, how many credits left
TRIAL      1 to 3 real records, exact settings, result shown as it came
APPROVAL   records, credits estimated from the trial, balance, three choices
STEP OF 20 only above 20 records, then one approval with a credit cap
BATCHES    of 100, a recap after each, no new question while under the cap
DRY RUN    before every CRM write, shown as a table, then the same keys for real
RECAP      after every paid pass: credits billed by Jipup, results, the run
```

## 1. Count first, for free

Before quoting anything, size the pool and the balance. All of these are free:

- a named segment: `list_crm_segments` (its `size`), or the first page of `search_crm_records` with `segmentId` (`segment.size`);
- a search: `search_crm_records` with the filters, followed page by page with `nextCursor` and few properties, counting as you go;
- the workspace: `get_workspace_overview` (CRM volumes, balance, agents);
- the balance: `get_credit_balance`. Note it before the first paid call: the recap needs it.

Never pay to find out how many records there are.

## 2. The trial: 1 to 3 real records

Run the exact settings on 1 to 3 records of the real pool: the same tool, the same options, the same idempotency key pattern. One record proves the settings work; three show whether the results look right.

- The trial is the only paid call allowed before an approval. Say in one line what it will cost before running it.
- Never a mobile phone lookup in a trial, unless the user asked for phones.
- Show the result as it came: a short table of the records with what Jipup answered (verdict, reason, value found, or nothing found), and the credits it cost.
- A trial that finds nothing or looks wrong is a finding: say it, do not move on to the batch.

## 3. The approval message

After the trial, ask, and wait. The message has four parts, always; if one is missing, do not run anything paid.

```
ASSUMPTIONS
  What each judgement call means, in operational words ("qualified =
  fit `qualified` for the persona Sales leaders"), the records left out
  and why, the tool chosen and why.

TRIAL RESULT
  Records run, credits billed, credits per record, success rate,
  and the rows as they came.

RECORDS, CREDITS, BALANCE
  N records left, about X credits (observed price per record x N),
  balance B. If X is above B, say it now.

CHOICES
  1. Run all of it, within a cap of C credits (recommended when it fits).
  2. Reduce the scope (propose how: a smaller segment, only the records
     missing the value, only one country).
  3. Stop here.
```

- The estimate uses the price observed on the trial, not the catalog: records Jipup finds nothing for cost nothing, so the observed price is usually lower. Give the catalog price too when the trial is too small to tell (one record).
- The approval of the trial is not an approval of the batch. Ask again, with the numbers.
- An answer like "ok" or "go" approves exactly what the last message proposed, nothing more. A tool the message did not name is not approved, even a free-looking one: when the approved tool finds nothing, stop and report, do not reach for another paid tool.

## 4. Above 20 records: a step of 20, then one cap

1. Trial on 1 to 3 records, then an approval for a step of 20.
2. Run the step of 20, recap it.
3. Ask **once** for the rest, with an explicit credit cap: "the 412 records left, at most 450 credits". This is the last question while the run stays under the cap.
4. Run the rest in batches of 100 (one page of `search_crm_records`), with a short recap after each batch. Do not ask again between batches.
5. Stop and ask before the cap would be passed, when the balance does not cover the next batch, or when the results drift from the trial (many more misses, or verdicts that look wrong).

Keep the cursor of the last page read. If the conversation stops, a new one re-reads the segment (free) and skips the records whose output is already there, rather than trusting an old cursor.

## 5. CRM writes: dry run, then the same keys

Writes are free, but they change the user's CRM. No real write without an approval, even a single one. **The request to write is not the approval**: even when the user asked for exactly these writes ("add a note on them", "qualify and write the verdicts"), show the dry run and end your message there; write for real only after their next message says yes to that plan.

1. Open a run with `start_run`, named after what the writes are for and the date ("Routing new contacts 25/11"), and pass its `runId` to every write.
2. Call each write with `dryRun: true` **and its `idempotencyKey`**, the very key the real write will use. Jipup reads the current values and says what it would write; nothing is sent to the CRM, nothing is billed, and the key is not taken, so the real call can use it. A dry run without its key proves nothing about the write that follows.
3. Show the plan as a table: record, property, value before, value after, reason. Say how many records would change and how many stay as they are.
4. After the approval, in a later message of the user, call the same writes with `dryRun: false` and **the same `idempotencyKey`** each. A key already used returns the first result (`replayed: true`) and writes nothing again, so a retry after an error is safe.
5. Writes can start the workspace's realtime agents, which spend credits: say it in the approval. For a bulk backfill, pass `triggerAgents: false` unless the user wants them.

Build each key from what makes the write unique: `<task>-<date>:<object>:<id>:<tool>`, for example `routing-2026-11-25:contact:123:owner`. Never reuse a key for another write: it holds forever.

## 6. The recap after every paid pass

After the trial, the step of 20, each batch of 100 and the end, report:

1. **Credits billed and balance left**, read from Jipup: the difference of `get_credit_balance` before and after the pass, cross-checked with `get_credit_usage` (source API). Never add up prices yourself. If the two differ, or the balance moved more than the pass could cost, something else spent on the workspace meanwhile (an agent, another key): then the figure of this pass is the sum of the `creditsSpent` of its own runs, as `get_run` returns them once completed (a run answered with `replayed: true` counts 0). That is Jipup's billing run by run, not a sum of prices. Give it, and say the balance moved more because of other activity.
2. **Results**: how many records processed, found, not found, failed; the split of verdicts (`qualified`, `not_qualified`, `unknown`); per field when a tool returns several.
3. **What looks doubtful**, with the evidence, and what you reported with `report_issue` (see the entry skill, section 5). Never correct a verdict yourself.
4. **Estimate against actual**, only when they differ, with the reason.
5. **Where to see it**: the `runId`, the History in Jipup (source API), and the record history (`list_crm_record_actions`).

## 7. Spending rules

- Jipup bills a record only on success. A miss costs nothing, but do not re-run a record that found nothing with other tools hoping for a different answer: the gaps are in the data, not in the call.
- The mobile phone is the guarded lever: an order of magnitude above an email (see [prices](prices.md)). Never in a default plan; only on an explicit request, on records the user qualified.
- `find_enriched_contact` before any email or phone lookup: a person already enriched in the workspace is free to read again.
- Judge several records in one call when they share a company: the company is judged and billed once (`copyOf`).
- A CRM agent run is priced by `estimate_agent_run` (its `estimateId` expires after a few minutes) and launched with `launch_agent_run`; until one run has finished, the agent stops at a few records. Show the estimate and wait for the approval, like any paid call.

## 8. Context

Never load a large result into the conversation: ask for the properties you need, count as you page, keep samples of a few rows and the recaps. A page of 100 records with every default property does not fit in one tool result.
