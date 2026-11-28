# Writing a flow

What a flow file holds, what Jipup refuses, every block, the expressions, batch mode, and the refusals you will meet. The full reference is on https://docs.jipup.com/flow-kit and the pages it links.

## The file

```ts
import { defineFlow, onCrmEvent } from "@jipup/flows";

const TERRITORIES = [
  { si: "c.company.country == 'France'", owner: "julie@acme.com" },
  { si: "c.company.industry in ['Software', 'Fintech']", owner: "marc@acme.com" },
];

export default defineFlow({
  name: "Route new contacts",
  description: "Judge each new contact, route the qualified ones, warn their owner.",
  trigger: onCrmEvent("contact.created"),
  creditsPerRunMax: 500,
  run(c, j, ev) {
    if (!c.linkedinUrl && c.lastName && c.companyName) j.findLinkedinProfile("linkedin url", c);
    if (c.linkedinUrl && !c.jobTitle) j.scrapeLinkedinProfile("profile", c);
    if (!c.jobTitle) return;
    const fit = j.qualifyPerson("qualification", c, { fromAgentId: "AGENT_ID" });
    if (!fit.qualified) {
      j.updateRecord("set aside", c, { values: { jipup_fit: "not_qualified", jipup_fit_reason: "{{fit.reason}}" } });
      return;
    }
    const owner = j.route("routing", c, { rules: TERRITORIES, fallback: { pool: ["julie@acme.com", "marc@acme.com"], key: "inbound" }, onlyIfUnassigned: true });
    j.createTask("call", c, { ownerEmail: "{{owner.email}}", subject: "Call {{c.firstName}} {{c.lastName}}", dueAt: "{{inDays(1)}}" });
    j.slack("warn", { to: "{{owner.email}}", text: "New lead: {{c.firstName}} {{c.lastName}} ({{c.companyName}})", onError: "continue" });
  },
});
```

The file holds only:

- **one import**, by name, from `"@jipup/flows"`: `defineFlow`, the triggers, and the expression functions you call in an `if`;
- **constants** of literals (texts, numbers, booleans, `null`, lists and objects of them). A rule table is a constant;
- **one `export default defineFlow({...})`**.

### `defineFlow`

| Field | |
|---|---|
| `name` | Required, 1 to 120 characters, unique among the workspace's flows |
| `description` | Optional, up to 1,000 characters |
| `trigger` or `triggers` | One trigger, or a list of up to 10 |
| `creditsPerRunMax` | Required: the most a run may spend; the run stops before going over |
| `maxRecordsPerDay` | Optional: records per day on its event triggers, 200 by default |
| `domains` | The only hosts `j.http` may call, each one called by a step |
| `properties` | Up to 20 CRM properties the flow writes: listed at approval, **not created by Jipup**: create each one once with `create_crm_property` before activating |
| `run(c, j, ev)` | The work on each record |

### Triggers

| Trigger | Starts the flow |
|---|---|
| `onCrmEvent("contact.created")` | On a change in the CRM (HubSpot only): `contact.created`, `contact.updated`, `company.created`... |
| `onEvent("job_change.detected", { where: "ev.data.kind == 'departure'" })` | On a Jipup event, filtered on the envelope `ev` |
| `onSchedule("0 8 * * 1", { timezone: "Europe/Paris", select: { segmentId: "105" } })` | On a schedule (cron), over the records of a segment |
| `onManual()` | Only by hand (`launch_agent_run`) |

Event triggers run by micro-batches of 60 seconds, at most `maxRecordsPerDay` records a day. A write of the flow itself never starts it again.

## In `run`: steps, outputs, control

- A step is `j.block("name", c, { settings })`, or `j.block("name", { settings })` for `slack` and `http`. Its name is unique in the flow.
- `const x = j.block(...)` binds its output for later steps, in TypeScript's block scope.
- `if` / `else if` / `else`, and `return;` to end the record as done.
- `c` is the working record: `c.email`, `c.firstName`, `c.lastName`, `c.fullName`, `c.jobTitle`, `c.linkedinUrl`, `c.mobilePhone`, `c.companyName`, `c.ownerId`, `c.ownerEmail`, `c.createdAt`, `c.company.name`, `.domain`, `.country`, `.region`, `.industry`, `.employees`, any CRM property as `c.crm.<name>` and `c.company.crm.<name>`. Every CRM value is a text, empty when missing.
- An enrichment fills `c` in memory for the next steps; nothing reaches the CRM without a write block.
- `ev` is the event that started the run (`ev.type`, `ev.data`), absent on a schedule.
- `onError: "continue"` in a step's settings lets the record go on past that step's failure.

## Refused

Loops (`for`, `while`, `.map`, `.forEach`), functions (declared or arrow), `await`, `let` and assignments, `try` / `catch`, classes, any import other than the kit, `import()`, `require`, `process`, `globalThis`, `fetch`, `eval`, `Function`, JavaScript methods on values (`.toLowerCase()`), template literals with `${}` (write `{{ }}` in a plain string), `?.`, `a ? b : c`, computed keys, a block inside a condition, a step name used twice, `in` in code (write `contains(list, x)`), a domain called but not declared or declared but never called, a secret outside `j.http`, a write in `prepare`. Each refusal comes with its line and what to write instead.

## Blocks

| Block | Does | Paid | Needs on `c` | Returns |
|---|---|---|---|---|
| `reverseEmail` | Finds the person behind the email | yes | `email` | `{ found }`, fills the name, job title, URL, company |
| `findLinkedinProfile` | Finds the LinkedIn URL | yes | names, company | `{ found, url }`, fills `linkedinUrl` |
| `scrapeLinkedinProfile` | Reads the profile | yes | `linkedinUrl` or names and company | `{ found, jobTitle, companyName }` |
| `enrichContact` | Professional email and mobile (`type`: `email`, `phone`, `both`) | yes | names | `{ email, mobile }`, fills them |
| `qualifyPerson` | Judges the job title (`criteria` or `fromAgentId`) | yes | `jobTitle` | `{ fit, qualified, reason, persona, level, department }` |
| `qualifyCompany` | Judges the company (`criteria` or `fromAgentId`, `completeMissingFacts`) | yes | company name or domain | `{ fit, qualified, reason, segment }` |
| `runPrompt` | A structured answer from a model (`model`, `instructions`, `context`, `outputSchema`) | yes | | the answer |
| `score` | Adds the points of the rules that hold, picks a tier (`rules`, `tiers`) | no | | `{ points, tier, explanation }` |
| `route` | Picks the owner: `rules`, `accountFirst`, `fallback` (`pool` and `key`, or `owner`), `onlyIfUnassigned`, `assign` | no | | `{ id, email, name, source, rule, assigned }` |
| `updateRecord` | Writes `values` | no | | nothing |
| `assignOwner` | Sets the owner (`ownerId`, `ownerEmail`, or `ownerPool` and `poolKey`) | no | | nothing |
| `addNote` | A note (`text`) | no | | nothing |
| `createTask` | A task (`subject`, `dueAt`, `body`, `ownerEmail` or `ownerId`; the record's owner by default) | no | | nothing |
| `deleteRecord` | Deletes the contact (`reason`); refused with a deal or recent activity | no | | nothing |
| `slack` | A message to an owner (`to`, their email), a `channel`, or the default channel | no | | nothing |
| `http` | Calls a declared domain in https, secrets as `{{secret:NAME}}` | no | | `{ status, body }` |

Guard each paid block with an `if` on what it needs: a record without it fails the step, nothing billed. Owners are written by email or by their CRM id from `list_crm_owners`; a round robin takes 2 to 20 owners and a `key` (the rotation's name, Jipup keeps the counter).

## Expressions and templates

- Conditions: `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, `+ - * / %`. A number and a number written as text are equal.
- `in` is for the rule strings only: `{ si: "c.company.country in ['France', 'Belgium']", owner: "..." }` and `where: "ev.data.kind in ['promotion', 'company_change']"`.
- Functions: `daysSince`, `lower`, `contains`, `startsWith`, `coalesce`, `round`, `now`, `today`, `inDays`, and for lists `count`, `join`, `pluck`, `groupBy`. Import the ones you call in code.
- Templates: `"Call {{c.firstName}} before {{inDays(2)}}"`; `{{secret:NAME}}` only in `j.http`.

## Batch mode

For a set of records at once, sorted and capped: `mode: "batch"`, started by `onSchedule` or by hand, over a `select` (a `segmentId`, or `filters` of `{ property, operator, value }`), 10,000 records at most a run, in four parts:

```ts
import { defineFlow, onSchedule } from "@jipup/flows";

export default defineFlow({
  name: "Weekly Tier 1 push",
  trigger: onSchedule("0 8 * * 1", { timezone: "Europe/Paris" }),
  mode: "batch",
  select: { filters: [{ property: "jipup_tier", operator: "eq", value: "Tier 1" }, { property: "hubspot_owner_id", operator: "is_empty" }] },
  creditsPerRunMax: 300,
  prepare(c, j) {
    const owner = j.route("pick", c, { fallback: { pool: ["ana@acme.com", "bob@acme.com"], key: "weekly" }, assign: false });
  },
  keep: { sortBy: [{ by: "c.crm.jipup_score", order: "desc" }], limitPer: { key: "p.owner.email", n: 10 } },
  run(c, j, p) {
    j.assignOwner("assign", c, { ownerEmail: "{{p.owner.email}}" });
  },
  then(lot, j) {
    j.slack("summary", { forEach: "groupBy(lot.kept, 'p.owner.email')", to: "{{group.key}}", text: "{{count(group.items)}} leads for you: {{join(pluck(group.items, 'c.fullName'), ', ')}}" });
  },
});
```

- `prepare(c, j)` reads and judges each record, **never writes** (a write there is refused). `j.route` there takes `assign: false`: it picks the owner without assigning; a round robin gives each record the turn of its place in the batch.
- `keep` decides once, declaratively: `sortBy` (by expressions on `c` and `p`), `limitPer` (`key`, `n`).
- `run(c, j, p)` acts only on the records kept; `p` holds what `prepare` bound (`p.owner.email`).
- `then(lot, j)` acts once on the whole lot: `lot.kept`; `j.slack` with `forEach` sends one message per group, `group.key` and `group.items` in its texts.

## Limits

50 steps per flow, 5 minutes per record (its waits included), 3 runs of flows at once in a workspace (a dry run included), 10 records per dry run, 200 records per day on event triggers unless `maxRecordsPerDay` says otherwise, 10,000 records per batch run, and the credit cap of each run.

## Refusals and failures you will meet

| You see | It means | Do |
|---|---|---|
| `flows_disabled` | Flows are not open to this workspace | Say so; propose an agent or a recipe |
| `insufficient_scope` with `missingScopes` | The key lacks a scope of the manifest | The entry skill's stop: a new key with that box |
| `flow_exists` with `agentId` | A flow has that name | Deploy with that `agentId`, or rename |
| `invalid_transition` on activation | The version is not approved yet | Wait for the approval in Jipup |
| `too_many_flow_runs` | 3 runs of flows already going | Wait and try again |
| `missing_input` on a step | The record lacks what the block needs | Guard the step with an `if` |
| `invalid_owner` | An owner email or id is not an active owner | Check with `list_crm_owners` |
| `secret_not_linked` | The secret is not linked to that domain | An owner or admin links it on the secrets page |
| A step failed past the credit cap or the 5 minutes | The run stopped there | Estimate and launch again with `resumeRunId`: the steps that succeeded are not paid again |
