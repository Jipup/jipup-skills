---
name: jipup-complete-records
description: "Fill the empty fields of CRM contacts and companies (HubSpot or ActiveCampaign) with Jipup: LinkedIn URL, job title and location, work email, company LinkedIn page, industry and headcount, website domain, French legal data (SIREN). Finds the records with empty fields for free, reads what the workspace already paid for first, tries on a few records, writes only into empty fields (never over a filled value without the user's go-ahead) after a dry run, and sets up a Jipup enrichment agent for a recurring job. The mobile phone only on an explicit request, on qualified records. Triggers: \"fill the missing emails\", \"fill the empty job titles with Jipup\", \"complete my contacts\", \"add the LinkedIn URL to my contacts\", \"my companies have no industry\", \"enrich the empty fields\", \"complète mes fiches\", \"il manque les emails\", \"ajoute les SIREN\", \"remplis les champs vides\", \"enrichis les contacts sans poste\"."
license: MIT
metadata:
  version: "0.11.1"
  homepage: https://github.com/Jipup/jipup-skills
---

# Complete records

Most CRMs have holes: contacts without a work email, a LinkedIn URL or a job title, companies without a domain, an industry or a SIREN. Jipup fills them field by field. This recipe fills **empty** fields: a value already in the CRM is the user's, and it is never replaced without their go-ahead on that value.

Two ways, and the user chooses (propose the one that fits, with the reason):

| The job | Use |
|---|---|
| Some records, once, in the conversation (up to a few hundred) | The tools, then `update_crm_record` in dry run |
| Keep the fields filled as records come in, or a whole base | A Jipup enrichment agent, set to fill empty fields only |

## Before anything

Load the entry skill [`jipup`](../jipup/SKILL.md) first if it is not loaded yet, and follow its section 1 (key, workspace).

The discipline, in six lines (the whole of it: [discipline](../jipup/references/discipline.md)):

1. Count for free first: how many records have the field empty, the balance.
2. Try on 1 to 3 real records, show the result as it came.
3. Ask once with the number of records, the credits estimated from the trial and the balance; above 20, a step of 20, then one approval with a credit cap.
4. Every CRM write goes through `dryRun` first; the real write, with the same `idempotencyKey`, waits for the user's next message approving that plan (a request to write is not the approval).
5. Recap with the credits Jipup billed, never your own sum.
6. Write without long dashes (U+2014), en dashes (U+2013) or emoji, in your replies and in the CRM, and never name a data provider: Jipup is the source.

## 1. Find the empty fields, for free

- **From the audit**, when one has run (HubSpot): `get_audit` lists the problems with their counts (`missingEmail`, `missingJobTitle`, `noCompany`, `incompleteCompanies`, `missingPhone`...), and `get_audit_problem` gives sample records and the Jipup mission that fixes each. Start there when the user asks "what is missing?".
- **By search** (HubSpot): `search_crm_records` with a condition `is_empty` on the field, for example `{"property":"jobtitle","operator":"is_empty"}`, or on a Jipup field such as `contact.linkedinProfileUrl` (`get_crm_fields` says which property the workspace uses for it). Inside a segment the user names, read the segment by its `segmentId` and keep the records where the field is empty: never rebuild the segment with filters.
- **On ActiveCampaign** the search takes a segment or one exact email only: read the segment and keep the records where the field is empty.

Ask for the few properties the task needs (the empty field, plus what the lookup needs: name, company, domain, LinkedIn URL). Count as you page, and give the count per field before anything else.

## 2. What fills what

| Empty field | Tool | Needs | Credits |
|---|---|---|---|
| LinkedIn URL of a contact | `find_linkedin_profile` | first name, last name, company | 3 |
| Job title, location, current employer | `scrape_linkedin_profile` | the LinkedIn URL (or name and company) | 1 with the URL, 4 without |
| Work email | `enrich_contact` (one) or `enrich_contacts` (up to 25), `type: "email"` | name and a LinkedIn URL, a company or a domain | 5 |
| LinkedIn page of a company | `find_linkedin_company` | name, domain or website | 1 |
| Industry, headcount, website, location | `scrape_linkedin_company` | the page URL (or name or domain) | 1 with the URL, 2 without |
| Website domain | `find_company_domain` | the company name (a SIREN and a city help) | 2 |
| SIREN and French legal data | `enrich_legal` | the name and a city or zip, or a SIREN | 1 |
| Mobile phone | `enrich_contact` with `type: "phone"` | as for the email | 50 |

- **`find_enriched_contact` first**, for every contact with a LinkedIn URL, before any email lookup: it is free, and a person the workspace already enriched is not paid for twice.
- **Company facts already paid for.** A `qualify_company` call made with `completeMissingFacts: true` (by the user's flow, or in [`jipup-qualify-and-route`](../jipup-qualify-and-route/SKILL.md)) returns, for each company it completed, `completedFrom` (the LinkedIn page) and `completedFacts` (headcount, industry, country, description, domain: only what the company lacked). `get_run` reads them again for free. When the task follows such a judgement, write those values into the empty company fields instead of paying `scrape_linkedin_company` again, and say where they come from. When the user wants both the facts and a verdict, propose `qualify_company` with `completeMissingFacts: true` (1 credit, 3 when Jipup completes the company) rather than a scrape then a judgement.
- Pass the LinkedIn URL whenever the CRM has it: the lookup is then cheaper and surer.
- **The mobile phone is never in the plan by default.** Only when the user asks for phones explicitly, and only on records they qualified (customers, a target persona, a segment they name): 50 credits each, ten times an email. Say the cost before proposing it.
- Several tools take up to 25 records a call; with more than one, the answer is a run id (`get_run`), or a request id for emails and phones (`get_enrichment_result`). Wait about a minute between reads.
- `enrich_legal` answers `needs_review` with candidates when several French companies match, and bills nothing: ask the user which one, then call again with its SIREN. It covers French companies only.

## 3. Trial, approval, batches

1. Trial on 1 to 3 records with the exact tool and options. Show, per record, the field, what the CRM has (empty), what Jipup found, the credits.
2. Approval (discipline section 3): records left per field, credits at the observed price (a lookup that finds nothing costs nothing), balance, three choices. Above 20 records, a step of 20, then one approval with a credit cap for the rest.
3. Run by calls of 25, a short recap per batch of 100.

## 4. Write: empty fields only

1. Open a run with `start_run` ("Complétion des fiches du 25/11").
2. Call `update_crm_record` with `dryRun: true` for each record, with only the fields found. Name a Jipup field by its key (`contact.linkedinProfileUrl`, `contact.mobilePhone`, `company.siren`): it goes where this workspace maps it.
3. **Read the values before in the dry run.** A field that is no longer empty (someone filled it meanwhile, or the search was older) is taken out of the write. Never write over a filled value unless the user approves that record and that field by name: show the value in the CRM and the value Jipup found side by side, and let them choose.
4. Show the plan as a table: record, field, before (empty), after, reason. Say how many records change.
5. End your message with the plan. After the user's next message approves it, the same calls with `dryRun: false` and the same keys (`complete-2026-11-25:contact:<id>:jobtitle`). For a bulk pass, `triggerAgents: false`, unless the user wants their realtime agents to run on the new values (they spend credits).
6. The email, the owner and the lifecycle stage: the email can be written by `update_crm_record` into an empty email field only; the owner and the lifecycle stage have their own tools (entry skill, section 7) and are not part of this recipe.

## 5. Recap

Per field: records looked up, found, not found, written, left out because filled; credits billed (balance before and after, cross-checked with `get_credit_usage`); the run (`runId`) and the record history (`list_crm_record_actions`). Every key of the pass starts with the same prefix (`complete-2026-11-25:`): `trace_crm_record` with that `keyPrefix` shows on one record what the pass wrote, with the value before and after.

When the user asks later why a field holds a value (who wrote it, when, from what), call `trace_crm_record` on the record and answer from its entries; never guess from the current value. A value that looks wrong (the profile of a namesake, the domain of another company) is not written, and is reported with `report_issue` (kind `wrong_data`), with ids only.

## 6. Recurring: an enrichment agent

1. `list_agents`: an enrichment agent may already exist on these records. Change it rather than create a second one (`get_agent`, then `update_agent` with its `etag`).
2. `list_agent_catalog`, mission `enrichment`: the skills for contacts and for companies, their prices, the schedules. Propose the skills that match the empty fields, a target by segment id or filters (records with the field empty), a schedule, and a `maxRecords` per run. Whether a filled field is kept or replaced is not an agent setting: read the workspace's write rules with `get_crm_write_rules` (`fill` by default, so only empty fields are written), and never send `overwrite` in `skillSettings`. Leave the mobile skill out unless the user asked for phones on qualified records.
3. `create_agent` (inactive), then `estimate_agent_run`: the first run is held to 10 records until one has finished (`firstRunLimit: true`). Show the estimate, wait, `launch_agent_run`, then show what it wrote with `list_agent_run_actions`.
4. Turn on its automatic runs only after that, on an explicit go-ahead: `estimate_agent_run` with `purpose: "activate"`, then `set_agent_active`.

## Pitfalls

- A field can look empty in a search and be filled by the time you write: the dry run shows it, always read it.
- A job title read from LinkedIn is the person's own wording. If the CRM title is filled, leave it, even if LinkedIn says something else, unless the user asks.
- A company without a LinkedIn page gets nothing from the page scrape: try the domain or the legal data instead, and say so.
- A field whose write rule is `replace` is overwritten by every agent, and searched and billed at every pass: never call `set_crm_write_rules` without the user asking for it by name, and say it applies to all their agents.
- On HubSpot, writing a LinkedIn URL can start the realtime enrichment agent, which then looks for the email and spends credits.

## Tools and scopes

| Tool | Scope |
|---|---|
| `get_audit` | Read |
| `get_audit_problem` | Read |
| `search_crm_records` | Read |
| `get_crm_fields` | Read |
| `get_crm_write_rules` | Read |
| `find_enriched_contact` | Read |
| `get_run` | Read |
| `get_enrichment_result` | Read |
| `get_credit_usage` | Read |
| `list_crm_record_actions` | Read |
| `trace_crm_record` | Read |
| `report_issue` | Read |
| `list_agents` | Read |
| `get_agent` | Read |
| `list_agent_catalog` | Read |
| `list_agent_run_actions` | Read |
| `find_linkedin_profile` | Enrichment |
| `scrape_linkedin_profile` | Enrichment |
| `enrich_contact` | Enrichment |
| `enrich_contacts` | Enrichment |
| `find_linkedin_company` | Enrichment |
| `scrape_linkedin_company` | Enrichment |
| `find_company_domain` | Enrichment |
| `qualify_company` | Enrichment |
| `enrich_legal` | Enrichment |
| `create_agent` | Agents |
| `update_agent` | Agents |
| `set_crm_write_rules` | Agents |
| `estimate_agent_run` | Agents |
| `launch_agent_run` | Agents |
| `set_agent_active` | Agents |
| `start_run` | CRM write |
| `update_crm_record` | CRM write |
