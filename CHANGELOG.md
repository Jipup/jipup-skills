# Changelog

Every version is the same in the Claude Code and Codex manifests and in each skill.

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
