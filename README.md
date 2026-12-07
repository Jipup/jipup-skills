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

You need a Jipup API key, created by a workspace owner or admin on the [API page](https://app.jipup.com/api-config). Tick the scopes the agent needs: **Enrichment** for paid lookups, **Agents** to drive CRM agents, **CRM write** to write to your CRM. The key spends your workspace credits: never put it in a shared file.

### Which plugin

The marketplace has two plugins with the same skills. Install one of them, never both, or every skill is listed twice.

| Plugin | What it adds | For |
|---|---|---|
| `jipup-skills` | The skills only. | A Claude Code or a Codex connected to Jipup by the command the Jipup app gives (Integrations, then AI tools, or the card that hands a flow to Claude Code or Codex). The key is written in the tool's own settings, so its desktop app sees it too. **Recommended.** |
| `jipup` | The skills and the Jipup MCP server, connected with the key in `JIPUP_API_KEY`. | Keeping the key out of the tool's settings, in an environment variable of the shell you start the tool from. |

Use one channel per agent as well: a plugin or `npx skills add`, not both.

### Claude Code (recommended: the skills only)

In Jipup, **Integrations**, then **AI tools**, then **Claude Code** gives this block with your key in it. Paste it in your terminal, then quit and reopen Claude Code:

```bash
claude mcp remove --scope user jipup 2>/dev/null
claude mcp add --transport http --scope user jipup https://app.jipup.com/api/mcp --header "Authorization: Bearer jipup_..."
claude plugin uninstall jipup@jipup-skills 2>/dev/null
claude plugin marketplace add Jipup/jipup-skills
claude plugin marketplace update jipup-skills
claude plugin install jipup-skills@jipup-skills
```

It connects Jipup for every project (`--scope user`), replacing a `jipup` server added before with another key, and installs the skills, removing the `jipup` plugin if you had it. Check with `/mcp` that `jipup` is connected and with `/plugin` that `jipup-skills` is enabled.

Update with `claude plugin marketplace update jipup-skills`, then `claude plugin update jipup-skills@jipup-skills`.

### Claude Code (the plugin with the MCP server)

```bash
export JIPUP_API_KEY="jipup_..."
claude plugin marketplace add Jipup/jipup-skills
claude plugin install jipup@jipup-skills
```

Start Claude Code from a shell where the variable is set, then check with `/mcp` that `jipup` is connected. If you connected Jipup before with `claude mcp add`, remove that server (`claude mcp remove jipup`), and uninstall `jipup-skills@jipup-skills` if you had it: Claude Code keeps one server per address, and it may keep the old one, with its old key.

Update with `claude plugin marketplace update jipup-skills`, then `claude plugin update jipup@jipup-skills`.

### Codex (recommended: the skills only)

In Jipup, **Integrations**, then **AI tools**, then **Codex** gives this block with your key in it. Paste it in your terminal, then quit and reopen Codex:

```bash
codex mcp remove jipup >/dev/null 2>&1
mkdir -p ~/.codex && cat >> ~/.codex/config.toml <<'EOF'

[mcp_servers.jipup]
url = "https://app.jipup.com/api/mcp"
http_headers = { Authorization = "Bearer jipup_..." }
EOF
codex plugin remove jipup@jipup-skills >/dev/null 2>&1
codex plugin marketplace add Jipup/jipup-skills
codex plugin marketplace upgrade jipup-skills
codex plugin add jipup-skills@jipup-skills
```

It writes the Jipup server in `~/.codex/config.toml`, which the Codex CLI and the desktop app read, replacing a `jipup` server added before, and installs the skills, removing the `jipup` plugin if you had it. Check with `/mcp` in Codex that `jipup` is connected.

Update with `codex plugin marketplace upgrade jipup-skills`.

### Codex (the plugin with the MCP server)

```bash
export JIPUP_API_KEY="jipup_..."
codex plugin marketplace add Jipup/jipup-skills
codex plugin add jipup@jipup-skills
```

Start Codex from a shell where the variable is set, then check with `/mcp` in Codex that `jipup` is `connected`. If you added a `jipup` server to `~/.codex/config.toml` before, remove it (`codex mcp remove jipup`): it takes the place of the plugin's.

Codex opens its MCP connections from a background server that keeps the environment it started with. If `/mcp` shows `jipup` as `failed (0 tools)` after you set or changed the key, quit Codex and, in your terminal (not in Codex), restart that server from the shell where the key is set:

```bash
codex app-server daemon stop
codex
```

Update with `codex plugin marketplace upgrade jipup-skills`.

### Cursor, Windsurf, Copilot and others (skills.sh)

```bash
npx skills add Jipup/jipup-skills
```

Then connect the Jipup MCP server as the [MCP server page](https://docs.jipup.com/mcp-server) shows for your client.

## Try it

Ask your agent:

- "What can Jipup do on my CRM?"
- "Qualify the contacts of my list Webinar November against my personas."
- « Trouve qui a changé de poste parmi mes clients. »

The agent answers in your language and writes to your CRM in it.

## Other environments

`JIPUP_MCP_URL` points the `jipup` plugin at another Jipup server address. Leave it unset to use `https://app.jipup.com/api/mcp`.

## Links

- [Jipup documentation](https://docs.jipup.com)
- [Credits](https://docs.jipup.com/credits) and [scopes](https://docs.jipup.com/scopes)
- [Changelog](CHANGELOG.md)

## License

MIT, see [LICENSE](LICENSE).
