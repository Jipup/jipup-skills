# Jipup skills

Agent skills that let Claude Code, Codex, Cursor and other AI agents work on your CRM with [Jipup](https://www.jipup.com): find and check emails, phones, LinkedIn profiles and company data, qualify contacts and companies against your personas and ICP, route them to owners, and run Jipup's CRM agents. They work on HubSpot and ActiveCampaign, through the [Jipup MCP server](https://docs.jipup.com/mcp-server).

The skills tell the agent how to use Jipup safely:

- it checks what your API key may do before anything else, and stops when a task needs a scope the key lacks;
- it counts for free, tries on 1 to 3 real records, and asks you once, with the number of records, the credits it expects to spend and your balance;
- above 20 records it runs a step of 20 first, then asks for a credit cap for the rest, and reports after every batch;
- it shows every CRM write as a dry run first, then writes with the same idempotency keys, in a named run you can find in Jipup;
- its recaps use the credits Jipup billed, never its own sum.

## What is inside

| Skill | What it does |
|---|---|
| `jipup` | The entry skill: connection checks, routing, and the rules every Jipup task follows. |
| `jipup-job-changes` | Find who changed jobs, got promoted or left: on a list in the conversation, or every week with a Jipup job change agent. |
| `jipup-duplicates` | Find and merge duplicates with a Jipup duplicates agent, with manual review first and every merge approved by you. |
| `jipup-complete-records` | Fill empty fields (email, LinkedIn URL, job title, company page, website, SIREN), never over a value already there without your go-ahead. |
| `jipup-health` | A free, read-only check of agents, runs, reviews, webhooks and credits, and an alert in Slack when an agent run fails. |
| `jipup-qualify-and-route` | Qualifies new contacts or a segment against your personas and ICP, then writes a fit property, assigns owners without taking a lead from anyone, adds tasks and notes. |
| `jipup-backfill` | Runs a recipe over a whole segment in batches of 100, under one credit cap, and resumes in a new conversation without paying twice. |
| `jipup-flows` | Writes your own automation as a Jipup flow (one TypeScript file with the kit `@jipup/flows`), checks it, tries it on real records without writing anything, deploys it, then switches it on with your go-ahead (after an owner or an admin approved it in Jipup, where your workspace requires it): on new contacts, job changes, a schedule, or each week over a segment. |

## Install

You need a Jipup API key, created by a workspace owner or admin on the [API page](https://app.jipup.com/api-config). Tick the scopes the agent needs: **Enrichment** for paid lookups, **Agents** to drive CRM agents, **CRM write** to write to your CRM. The key spends your workspace credits: keep it in an environment variable, never in a shared file.

Use one channel per agent: the plugin or `npx skills add`, not both, or every skill is listed twice.

### Claude Code (plugin, with the MCP server)

```bash
export JIPUP_API_KEY="jipup_..."
```

Then, in Claude Code:

```
/plugin marketplace add Jipup/jipup-skills
/plugin install jipup@jipup-skills
```

The plugin adds the skills and connects the Jipup MCP server with `JIPUP_API_KEY`. Start Claude Code from a shell where the variable is set, then check with `/mcp` that `jipup` is connected.

If you connected Jipup before, with `claude mcp add` or a Jipup connector, remove that one (`claude mcp remove jipup`): Claude Code keeps a single server per address, and it may keep the old one, with its old key.

Update with `/plugin marketplace update jipup-skills`, then `/plugin update jipup@jipup-skills`.

### Cursor, Windsurf, Copilot and others (skills.sh)

```bash
npx skills add Jipup/jipup-skills
```

Then connect the Jipup MCP server as the [MCP server page](https://docs.jipup.com/mcp-server) shows for your client.

### Codex

```bash
export JIPUP_API_KEY="jipup_..."
codex plugin marketplace add Jipup/jipup-skills
codex plugin add jipup@jipup-skills
```

The plugin adds the skills and connects the Jipup MCP server with `JIPUP_API_KEY`: start Codex from a shell where the variable is set, then check with `/mcp` in Codex that `jipup` is `connected`.

Codex opens its MCP connections from a background server that keeps the environment it started with. If `/mcp` shows `jipup` as `failed (0 tools)` after you set or changed the key, quit Codex and, in your terminal (not in Codex), restart that server from the shell where the key is set:

```bash
codex app-server daemon stop
codex
``` If you added a `jipup` server to `~/.codex/config.toml` before, remove it (`codex mcp remove jipup`): it takes the place of the plugin's.

Update with `codex plugin marketplace upgrade jipup-skills`.

## Try it

Ask your agent:

- "What can Jipup do on my CRM?"
- "Qualify the contacts of my list Webinar November against my personas."
- « Trouve qui a changé de poste parmi mes clients. »

The agent answers in your language and writes to your CRM in it.

## Other environments

`JIPUP_MCP_URL` points the plugin at another Jipup server address. Leave it unset to use `https://app.jipup.com/api/mcp`.

## Links

- [Jipup documentation](https://docs.jipup.com)
- [Credits](https://docs.jipup.com/credits) and [scopes](https://docs.jipup.com/scopes)
- [Changelog](CHANGELOG.md)

## License

MIT, see [LICENSE](LICENSE).
