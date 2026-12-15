# Flow patterns

The recipes the users of flows ask for most, each written as a flow you can adapt. Read [writing.md](writing.md) first for the rules of the file; these recipes only add what is particular to each pattern: the facts to read, the flow, what the user approves, and the pitfalls measured.

## 1. Find, then create what is missing

**When:** "for each target account, find the decision makers and add the missing ones to HubSpot", "prospecte ces sociétés", "trouve les décideurs et crée-les dans le CRM". A flow on companies: its record `c` is the company. **It needs a `company.*` trigger**: with `onManual()` alone, a flow runs on contacts. When the user wants to launch it by hand only, keep `onManual()` and add `company.updated` with a `where` on the Target Account checkbox (below), and say so in the plan: it is the way to pick companies, in Jipup or by ticking.

**Read first, for free:** the company property that starts it, a **standard** one (`hs_is_target_account`, Target Account, is the usual checkbox): `company.updated` and `contact.updated` carry the changes of standard properties (the list is on the event's page, docs.jipup.com/events/company-updated) and of the custom properties an active flow names in its `where`; the personas the user wants (titles in French and English, masculine and feminine: titles are matched word by word and never translated), the owner who gets the message (`list_crm_owners`), and whether a property should keep the provider's certainty about the email (`emailCertainty`, optional).

```ts
import { defineFlow, onCrmEvent, onManual, count } from "@jipup/flows";

const PERSONAS = [
  { name: "Leadership", titles: ["CEO", "Founder", "Co-founder", "Directeur général", "Directrice générale"], maxContacts: 2 },
  { name: "Sales", titles: ["Head of Sales", "VP Sales", "Directeur commercial", "Directrice commerciale"], maxContacts: 1 },
];

// Who is worth an email: the levels and departments are codes of get_qualification_taxonomy.
// Each persona writes its five keys, an unused list empty: validate_flow refuses a persona without one.
const TARGET = {
  personas: [
    { name: "Leadership", departments: [], levels: ["direction_generale"], titles: ["CEO", "Founder", "Directeur général"], exclusions: ["Assistant", "Intern"] },
    { name: "Sales leaders", departments: ["commerce_ventes"], levels: ["directeurs", "responsables"], titles: [], exclusions: ["Assistant", "Intern"] },
  ],
};

export default defineFlow({
  name: "Account prospecting",
  triggers: [
    onCrmEvent("company.updated", { where: "contains(ev.data.changes.properties, 'hs_is_target_account') && ev.data.changes.values.hs_is_target_account == 'true'" }),
    onManual(),
  ],
  creditsPerRunMax: 150,
  maxRecordsPerDay: 5,
  maxCreatesPerDay: 20,
  run(c, j) {
    if (!c.crm.linkedin_company_page) {
      const page = j.findLinkedinCompany("company page", c, { onError: "continue" });
      if (page.found) j.updateRecord("write the page", c, { values: { linkedin_company_page: "{{page.url}}" } });
    }
    const people = j.findPeople("decision makers", c, {
      personas: PERSONAS,
      companyLinkedinUrl: "{{coalesce(c.company.linkedinUrl, c.crm.linkedin_company_page)}}",
    });
    if (count(people.results) == 0) return;
    // Judge each person before paying for an email: only the qualified ones go on.
    const fits = j.qualifyPerson("the right people", c, { forEach: "people.results", jobTitle: "{{item.jobTitle}}", criteria: TARGET });
    const emails = j.enrichContact("their emails", c, {
      forEach: "fits",
      where: "item.qualified",
      type: "email",
      firstName: "{{item.firstName}}",
      lastName: "{{item.lastName}}",
      linkedinProfileUrl: "{{item.linkedinUrl}}",
      companyName: "{{c.company.name}}",
      domain: "{{c.company.domain}}",
    });
    const made = j.createRecord("create the missing contacts", c, {
      forEach: "emails",
      where: "item.qualified && item.email != ''",
      object: "contact",
      fromPerson: "{{item}}",
      onFound: "fill",
      companyId: "{{c.company.id}}",
      triggerAgents: false,
    });
    j.addNote("note on each contact", c, { forEach: "made", on: { object: "contact", id: "{{item.id}}" }, text: "Found by the prospecting of {{c.company.name}}." });
    j.slack("tell the owner", { to: "{{c.ownerEmail}}", text: "{{count(people.results)}} decision makers at {{c.company.name}}, created or found in the CRM.", onError: "continue" });
  },
});
```

How it works:

- **The chain goes through one list.** `j.findPeople` gives people without email; `j.qualifyPerson` with `forEach` gives each of them back with its verdict (`qualified`, `persona`, `reason`); `j.enrichContact` with `forEach` and `where: "item.qualified"` gives the qualified ones back with `email` and `emailCertainty` (the others come back as they were, not billed); `j.createRecord` with `forEach` makes them.
- **The email found is taken as valid.** No `j.verifyEmail` after `j.enrichContact`: Jipup keeps what its data provider gives out. `emailCertainty` says what the provider said of it (`verified`, `probable`, `unknown`), free, and can be written to a property the user creates. A check of its own (`j.verifyEmail`, 1 credit an email) only when the user asks for one. Each step reads the list of the step before, never `c` (a `forEach` on an enrichment without `item` in its settings is refused).
- **Judge before paying.** `j.findPeople` matches titles word by word: it brings back assistants and namesakes. `j.qualifyPerson` with `forEach` reads each title as a whole against `TARGET`, for the price of a judgement, and the paid steps after it keep `where: "item.qualified"`. It goes through 12 people at most (each judgement takes about 10 seconds, in the record's 5 minutes), so the `maxContacts` of `j.findPeople` must add up to 12 at most (3 per persona by default, so 4 personas pass as they are): past that, `validate_flow` refuses the step.
- **Everything known goes in the CRM.** `fromPerson: "{{item}}"` writes the person as the chain left it: first and last name, email, job title, LinkedIn URL and mobile (to the properties the workspace chose), city, country, company name. `values` adds what the person does not carry (`values: { email_certainty: "{{item.emailCertainty}}" }` for a property the user created) and wins for the same property. A contact created with its email and name only escapes the next checks: a search on `jobtitle` misses it, a job change cannot be checked without its LinkedIn URL. On ActiveCampaign, the job title, company, city and country are not written (`unmapped` lists them).
- **A contact already there is completed, never overwritten.** `onFound: "fill"` writes the values into the empty properties of a record found (`filled` lists them), never over what a person typed. Leave it out to touch nothing on a record found; to replace a value, `j.updateRecord` with `on:` the record found.
- **Never a duplicate.** `j.createRecord` looks for the record first (email, LinkedIn URL, then first and last name at the company): one already there comes back `found: true` with its id, is not created, and does not count in the cap. `j.search` is not needed for that.
- **A company HubSpot creates by itself.** When the portal's setting « Create and associate companies with contacts » is on, a contact whose email is not at its company's domain makes HubSpot create a company of that domain, outside the flow. Create the contact with `companyId: "{{c.company.id}}"`, or tell the user they can turn the setting off in HubSpot.
- **A relaunch does not pay the search again.** The same `j.findPeople` (same company, same settings) the same flow made in the last 30 days is served again for free; past 30 days, or with other settings, it is billed again.
- **Only the people worth creating: `where`.** A `forEach` step takes no `if`, but `where: "<expression>"` keeps the elements where it holds, `item` in it: above, a person not qualified or without email is not created (no call, no credit, no write, `null` in the output, counted as skipped in the trace). Never guard the step with `if (emails[0].email != "")`: that reads the first element only.
- **Writing on what was created.** `on: { object: "contact", id: "{{item.id}}" }` with `forEach: "made"`: a note, a task, an owner on each record created or found.

**What the user approves, on top of the usual moments.** A creation goes into a flow only when the user asked for new records in their own words, like a deletion. In the plan, before writing the file, say:

- that the flow **creates up to N contacts a day** (`maxCreatesPerDay`, 200 when left out: propose a low number for a start, such as 20), looked for first so as never to create a duplicate;
- that new contacts may count on their HubSpot bill (marketing contacts), and that a creation by a flow listening to `contact.created` does not start it again;
- which steps write on other records than the flow's (`on:`);
- the worst cost per company: the page (1), the people (1 each, the sum of the `maxContacts` held), a judgement each, an email (5) and a check (1) for each qualified one.

The manifest says it again (`creates`: steps, objects, `perDay`; `otherRecords`; `forEach`), and the approval screen shows it in red, like a deletion: "Creates up to N contacts a day, looked for first so as never to create a duplicate".

**The dry run.** Find People, the emails and the checks run for real and **are billed**; nothing is created (`outcome: would_create`, no id), and a write `on:` such a record has nothing to simulate and goes on. Try it on one company the user names, then two or three.

**Pitfalls measured:**

- **5 minutes per company**, the elements one after the other: an email lookup takes seconds to a minute. Keep the sum of the `maxContacts` at 3 or 4 when every person is enriched; more people means a batch flow, or a first flow that only finds and a second one on `contact.created`.
- **A relaunch pays Find People again** (1 credit per person found), even for people already in the CRM; it creates no duplicate.
- **Job titles come as LinkedIn has them**, sometimes with the headline after them ("Co-Founder & CTO - Helping brands..."): a flow cannot cut a text. Say it before writing `jobtitle`, or keep the title in the note only.
- **HubSpot may create a company by itself** from the domain of a new contact's email, when that domain differs from the company's (a setting of the portal). Say it if the user sees an unexpected company.
- **HubSpot contact creation switched off on Jipup** fails the step with `creation_disabled`; companies are still created.
- **Past the cap**, the step fails with `creation_cap`, the elements after it are not tried, and the run says how many were not made.

## 2. Account view

**When:** "when a contact is created, check whether we already work with their company", "préviens le propriétaire du client quand un nouveau contact arrive chez lui", "if a decision maker is already qualified at this account". A flow sees one record at a time; `j.search` gives it the rest of the account.

**Read first, for free:** try the search itself with `search_crm_records` and the same filters on a real company of the user: it shows what the flow's step will return, and that the properties exist. On HubSpot, the other contacts of a company are those associated with it: `{ property: "associations.company", operator: "eq", value: "{{c.company.id}}" }` (`associations.contact` gives the companies of a contact, `associations.deal` the contacts or companies of a deal). `eq` and a record id only; it combines with the other conditions. Do not search by email domain (`hs_email_domain`): it misses a contact whose email has another domain than the company's (`doctolib.com` for `doctolib.fr`).

```ts
import { defineFlow, onCrmEvent, count } from "@jipup/flows";

export default defineFlow({
  name: "Account view: a customer at this account",
  trigger: onCrmEvent("contact.created"),
  creditsPerRunMax: 0,
  run(c, j) {
    if (!c.company.id) return;
    const customers = j.search("customers of the account", {
      object: "contact",
      filters: [
        { property: "associations.company", operator: "eq", value: "{{c.company.id}}" },
        { property: "lifecyclestage", operator: "eq", value: "customer" },
        { property: "hs_object_id", operator: "neq", value: "{{c.id}}" },
      ],
      properties: ["firstname", "lastname", "hubspot_owner_id"],
      limit: 5,
    });
    if (count(customers.results) == 0) return;
    j.setLifecycleStage("customer stage", c, { stage: "customer", reason: "Account already a customer" });
    j.addNote("note", c, { text: "Account already a customer: {{customers.total}} customer contact(s), {{customers.results[0].name}} among them." });
    j.createTask("task for the customer's owner", c, {
      on: { object: "contact", id: "{{customers.results[0].id}}" },
      subject: "New contact at your customer: {{c.fullName}}",
      dueAt: "{{inDays(1)}}",
    });
  },
});
```

How it works:

- **One page, no cursor:** 25 results by default, 100 at most (`limit`). `total` says how many match when the CRM says it. For every match, write a batch flow instead.
- **3 searches at most per record**, all branches counted: a fourth is refused at `validate_flow`. Ask more of one search (`filterGroups`, more `properties`).
- **Free**, in a run as in a dry run. The flows of a workspace take 2 of the 5 searches a second HubSpot allows a portal: a search waits for the next second when they are taken.
- **Decide on the results** with the list functions: `count(found.results)`, `pluck(found.results, 'properties.hubspot_owner_id')`, `join(pluck(found.results, 'name'), ', ')`, `contains(pluck(found.results, 'properties.lifecyclestage'), 'customer')`. An `if` reads them like any output.
- **Act on a result** with `on:`: `found.results[0].id`, or each result with `forEach: "found.results"` and `id: "{{item.id}}"`. Only a record the run obtained may be a target; an id written by hand or read from a CRM property is refused.
- **ActiveCampaign:** a search is a segment or one exact email only; the account view by domain is not possible there.

**What the user approves:** the plan says which records the flow writes on besides its own (`on:`), and the flow's page in Jipup shows "Also writes to other records than the flow's". The dry run needs a contact whose company really has a customer: ask the user for one, or prepare a pair of test records with them.

**When a deal is won, every contact of the account:** "quand une affaire est gagnée, pour chaque contact du compte", "check the customer's contacts when the deal closes". No search needed: the trigger runs on the company's contacts itself, deal or not, one run each.

```ts
import { defineFlow, onCrmEvent } from "@jipup/flows";

export default defineFlow({
  name: "Won deal: check the account's contacts",
  triggers: [
    onCrmEvent("deal.updated", { where: "ev.data.deal.stage.won && !ev.data.previousStage.won", for: "companyContacts" }),
    onCrmEvent("deal.created", { where: "ev.data.deal.stage.won", for: "companyContacts" }),
  ],
  creditsPerRunMax: 30,
  run(c, j, ev) {
    const job = j.detectJobChange("job change", c, { onError: "continue" });
    if (job.jobChange == "departure") {
      j.addNote("note", c, { text: "Left {{c.company.name}} before {{ev.data.deal.name}} was won." });
    }
    // One task per deal, whichever contact gets there first.
    const once = j.remember("once per deal", c, { key: "deal:{{ev.data.deal.id}}", value: "{{c.id}}", onlyIfAbsent: true });
    if (once.written) {
      j.createTask("kick-off task", c, { on: { object: "deal", id: "{{ev.data.deal.id}}" }, subject: "Kick off {{ev.data.deal.name}}", dueAt: "{{inDays(1)}}" });
    }
  },
});
```

- 20 contacts at most per deal, the most recently created; each counts in `maxRecordsPerDay` (200 by default). `list_flow_triggers` says how many were left out (`company_contacts_limit`).
- A contact on the deal but not associated with its company is not taken; a company without contacts starts nothing (`company_without_contacts`).

## 3. Wait, then act: `j.wait`

**When:** "follow up in 3 days if nobody took this contact", "relance-le dans une semaine s'il n'a pas répondu", "remind the owner two days before the meeting". `j.wait` pauses the record from 1 hour to 90 days, in Jipup, without occupying a run; `unless` ends it early.

**Read first, for free:** the owners who share the work and the manager (`list_crm_owners`), and the property that says the thing happened (an owner, a reply, a stage).

```ts
import { defineFlow, onCrmEvent } from "@jipup/flows";

const SALES = ["ana@acme.com", "bob@acme.com"];

export default defineFlow({
  name: "Contacts still without an owner",
  trigger: onCrmEvent("contact.created"),
  creditsPerRunMax: 0,
  run(c, j) {
    const waited = j.wait("three days for an owner", c, { days: 3, unless: "c.ownerId" });
    if (waited.waited == "condition") return;
    const owner = j.route("round robin", c, { fallback: { pool: SALES, key: "no-owner" }, onlyIfUnassigned: true });
    j.slack("warn the manager", { to: "manager@acme.com", text: "{{c.fullName}} had no owner after 3 days: given to {{owner.email}}.", onError: "continue" });
  },
});
```

How it works:

- **`unless` tests a value.** An empty CRM field reads `""`: `unless: "c.ownerId"` holds once there is an owner; `"c.ownerId != null"` already holds without one, and the record would never wait (measured on 30/11/2026). It is checked on arrival and once a day.
- **`waited`** says why the record went on: `"condition"`, `"elapsed"`, or `"date_passed"` for an `until` already past.
- **The record is read again** when it wakes: the steps after the wait see the CRM of that day. Values found before the wait without being written stay in those steps' outputs only.
- **One event per record.** While a record waits, a new event on it is ignored (`already_waiting`): a record changed five times is not started five times.

**What the user approves:** the plan says how long the record waits, what ends the wait early, and what happens after; that a flow turned off cancels the waits, and that a flow paused in Jipup drops the waits that end during the pause. The dry run does not wait: it shows what would follow.

## 4. Ask a person first: `j.approve`

**When:** "ask the account's owner before creating the contacts", "demande validation au manager avant de supprimer", "let the team decide in #sales". The record pauses until a person answers, then follows the answer.

**Read first, for free:** whether Slack is connected (`get_workspace_overview`): without it, the request waits in Jipup only. Who answers: the record's owner (`"{{c.ownerEmail}}"`), one email, or a channel id (`channel: "C0123ABCD"`, and `approvers` to say who in it may answer).

```ts
import { defineFlow, onCrmEvent, onManual, count } from "@jipup/flows";

export default defineFlow({
  name: "Decision makers created after the owner's approval",
  triggers: [
    onCrmEvent("company.updated", { where: "contains(ev.data.changes.properties, 'hs_is_target_account') && ev.data.changes.values.hs_is_target_account == 'true'" }),
    onManual(),
  ],
  creditsPerRunMax: 100,
  maxRecordsPerDay: 5,
  maxCreatesPerDay: 20,
  run(c, j) {
    if (!c.ownerEmail) return;
    // Find People searches from the company's LinkedIn page, domain or website: without any, nothing to search on.
    if (!c.company.linkedinUrl && !c.company.domain && !c.company.website) return;
    const people = j.findPeople("decision makers", c, { personas: [{ name: "Leadership", titles: ["CEO", "Founder", "Directeur général", "Directrice générale"], maxContacts: 2 }] });
    if (count(people.results) == 0) return;
    const emails = j.enrichContact("their emails", c, { forEach: "people.results", type: "email", firstName: "{{item.firstName}}", lastName: "{{item.lastName}}", linkedinProfileUrl: "{{item.linkedinUrl}}", domain: "{{c.company.domain}}" });
    const ok = j.approve("owner's approval", c, {
      to: "{{c.ownerEmail}}",
      text: "{{count(people.results)}} decision makers found at {{c.company.name}}: {{join(pluck(people.results, 'fullName'), ', ')}}. Create the missing ones?",
      choices: ["Create", "Ignore"],
      expiresInDays: 5,
    });
    if (ok.choice == "Create") {
      j.createRecord("create the decision makers", c, { forEach: "emails", object: "contact", fromPerson: "{{item}}", companyId: "{{c.company.id}}", reason: "Approved by {{ok.by}}", triggerAgents: false });
    }
  },
});
```

How it works:

- **The answer is a branch.** `ok.choice` is the label clicked, or `"expired"` after `expiresInDays`. Put what the answer decides inside `if (ok.choice == "...")`: an expiry then takes no branch, and nothing happens.
- **The company fields of the question.** On a flow of companies, the name is `{{c.company.name}}`: a field the record does not have is refused at `validate_flow` (`{{c.name}}` gave an empty text before).
- **Paid before, never again.** The lookups before the request are paid once; the wait and the answer cost nothing, and the record never pays them again when it wakes.
- **The first answer wins**, from Slack, Jipup or the API; the Slack message is rewritten with it.

**What the user approves:** in the plan, whom the flow asks, the question, each answer and what it does, the expiry and what an expiry does; with a creation or a deletion behind the answer, the same words as any creation (its daily cap) or deletion, plus « after the approval of ... ». Try both branches in the dry run (`answers: { "owner's approval": "Ignore" }`). Once it runs, the requests are the user's to answer: never `resolve_review` without their answer for that request.

## 5. Remember: once per account

**When:** "warn the owner once a month per account", "une seule alerte par compte", "count how many times this company came back", "don't send it twice". The flow's memory keeps keys outside the CRM, for the flow alone, every version together.

```ts
import { defineFlow, onEvent } from "@jipup/flows";

export default defineFlow({
  name: "One job change alert per account and per month",
  trigger: onEvent("job_change.detected", { where: "ev.data.kind in ['company_change', 'promotion']" }),
  creditsPerRunMax: 0,
  run(c, j, ev) {
    if (!c.company.id || !c.ownerEmail) return;
    const month = j.remember("reserve this month's alert", c, { key: "alert-month:{{c.company.id}}", value: "{{c.fullName}}", onlyIfAbsent: true, ttlDays: 30 });
    if (!month.written) {
      j.remember("count the change held back", c, { key: "held:{{c.company.id}}", increment: 1, ttlDays: 90 });
      return;
    }
    const held = j.recall("changes held back", c, { key: "held:{{c.company.id}}" });
    j.slack("warn the owner", { to: "{{c.ownerEmail}}", text: "Job change at {{c.company.name}}: {{c.fullName}} is now {{ev.data.after.jobTitle}}. Other changes held back: {{coalesce(held.value, 0)}}.", onError: "continue" });
    j.remember("reset the count", c, { key: "held:{{c.company.id}}", value: 0, ttlDays: 90 });
  },
});
```

How it works:

- **Reserve, never recall then act.** A run works on several records at once: two contacts of one account would both find nothing with `j.recall`, and both act. `onlyIfAbsent: true` writes under a lock, and one record only gets `written: true`.
- **The period is the key's life**: `ttlDays` from the write. An expired key is not found, and the next record reserves it again.
- **`increment`** counts from 0, under the same lock, once even on a resume.
- **The key names the scope**: `{{c.company.id}}` for an account, `{{c.ownerEmail}}` for a rep, a date for a day (`"{{today()}}"`).

**What the user approves:** what the flow remembers and for how long, in words ("one alert per account every 30 days at most"). Emptying the memory (`clear_flow_memory`) makes the flow act again as if it had never noted anything: only on the user's word.

## 6. Past 90 days, or a date the CRM shows

**When:** a follow-up in 6 months, or a date the reps should see on the record. Two flows, with a date property as the memory (type `datetime`, created once with `create_crm_property`).

**Flow A writes the date.** In the flow that decides the follow-up, write a datetime property the user creates once (`create_crm_property`, type `datetime`):

```ts
j.updateRecord("follow up in 30 days", c, { values: { follow_up_on: "{{inDays(30)}}" }, reason: "Follow-up planned" });
```

**Flow B acts on the day.** A batch flow every morning takes the records that have a date, and acts only on those whose date has come:

```ts
import { defineFlow, onSchedule, daysSince } from "@jipup/flows";

export default defineFlow({
  name: "Follow-ups due today",
  trigger: onSchedule("0 8 * * 1-5", { timezone: "Europe/Paris" }),
  mode: "batch",
  select: { filters: [{ property: "follow_up_on", operator: "is_not_empty" }] },
  creditsPerRunMax: 0,
  properties: [{ object: "contact", name: "follow_up_on", type: "datetime", label: "Follow up on" }],
  run(c, j) {
    if (daysSince(c.crm.follow_up_on) < 0) return;
    j.createTask("follow-up task", c, { subject: "Follow up with {{c.fullName}}", dueAt: "{{inDays(0)}}" });
    j.updateRecord("clear the date", c, { values: { follow_up_on: null }, reason: "Follow-up done", triggerAgents: false });
  },
});
```

How it works:

- **The select takes only literal values**, so it cannot say "before today": it takes every record with a date, and the `if` on `daysSince` leaves the ones not due yet without any step (a read of the CRM, free). A date in the future gives a negative `daysSince`.
- **Clearing the date is the memory:** a record done leaves the select the next day. A write of `null` empties the property.
- **A batch run reads 10,000 records at most.** With more pending dates, propose an active list of the CRM ("follow up on is before today") and a record flow on a schedule over that list (`onSchedule(cron, { select: { segmentId } })`) instead of the batch.
- Flow B may also judge, enrich or send a Slack message on the due records: same rules as any flow, its credit cap included.

**What the user approves:** both flows, each with its plan, dry run, deployment and activation (after the approval in Jipup, where the workspace requires one); say that flow B runs by itself every day once active, and what it writes. The dry run of flow B shows the records it would act on today among its first 10.

## 7. A buying signal: note, task and Slack to the owner

**When:** "when one of our target companies raises, tell the account owner", "alerte-moi quand une société lève des fonds", "créer une tâche au propriétaire quand un compte suivi recrute". Jipup buying signals (docs.jipup.com/buying-signals) deliver each lead as a `buying_signal.detected` event on the **company** record: a flow on companies.

**Read first, for free:** whether the workspace has an active subscription (`list_signal_subscriptions`): without one the flow never starts, and `validate_flow` warns about it. If the tools `list_signal_types` and the others are missing, the key cannot see them: check it with `get_api_key`. The kinds and their price per lead (`list_signal_types`). Whether Slack is connected (`get_workspace_overview`), and the owners (`list_crm_owners`).

```ts
import { defineFlow, onEvent } from "@jipup/flows";

export default defineFlow({
  name: "Funding round: note, task and Slack to the owner",
  trigger: onEvent("buying_signal.detected", { where: "ev.data.kind == 'fundraising'" }),
  creditsPerRunMax: 0,
  run(c, j, ev) {
    j.addNote("log the round", c, {
      text: "Funding round ({{coalesce(ev.data.details.stage, 'round')}}) announced on {{ev.data.occurredOn}}: {{coalesce(ev.data.details.summary, '')}} Source: {{coalesce(ev.data.sourceUrl, '-')}}",
      reason: "Buying signal: fundraising",
    });
    if (!c.ownerEmail) {
      j.slack("warn the team", { text: "{{c.company.name}} just raised, and has no owner in the CRM. {{coalesce(ev.data.sourceUrl, '')}}", onError: "continue" });
      return;
    }
    j.createTask("reach out", c, {
      subject: "{{c.company.name}} just raised: reach out",
      body: "Decision maker named by the signal: {{coalesce(ev.data.contact.firstName, '')}} {{coalesce(ev.data.contact.lastName, '')}}, {{coalesce(ev.data.contact.jobTitle, '-')}}.",
      dueAt: "{{inDays(2)}}",
      reason: "Buying signal: fundraising",
    });
    j.slack("warn the owner", {
      to: "{{c.ownerEmail}}",
      text: "{{c.company.name}} just raised ({{coalesce(ev.data.details.stage, 'round')}}). A task is waiting for you in the CRM.",
      onError: "continue",
    });
  },
});
```

How it works:

- **Only leads on a record start it.** A lead is billed and delivered whether the CRM holds its company or not, but only a lead on a company record starts a flow. On a `fundraising` subscription, a company the CRM does not know reaches the webhooks and `list_signal_leads` only, unless the subscription was created with `createRecords: true` (HubSpot, a key with the CRM write scope): Jipup then creates the company, and the person the signal names attached to it, after searching for both; a company found by its name only is neither reused nor created. An `account_watch` watches the companies of a segment, already in the CRM: every lead starts the flow.
- **The signal is `ev`.** `ev.data.kind` (`fundraising`, `acquisition`, `hiring`, `job_offer`, `new_decision_maker`, `public_tender`, `company_news`), `ev.data.details` (the round, the amount, the investors, the job...), `ev.data.contact` (the decision maker, or `null`), `ev.data.sourceUrl`. A fact the signal does not give is `null`: wrap it in `coalesce` in a text. Filter the kinds in the trigger's `where`, never with an `if` after a paid step.
- **The company's name is `{{c.company.name}}`** on a flow of companies, and its owner `c.ownerEmail`. Without an owner, the task would go to nobody: the recipe warns the default Slack channel instead.
- **Free.** The note, the task and the Slack message cost nothing (`creditsPerRunMax: 0`); the leads are billed by the subscription, once each, whether a flow runs or not.
- To find the right people at a company that raised with no decision maker named, add `j.findPeople` (recipe 1) under a daily cap.

**What the user approves:** the flow, as any flow, and separately the subscription: its kind, its filters, its daily cap of leads and what it may cost a day (`create_signal_subscription` gives the estimate), and `createRecords` when they want flows on every lead. An owner or an admin activates the subscription (`activate_signal_subscription`), never without their go-ahead on the cost. The dry run: `test_flow` on 1 to 3 companies (no paid step); the event's fields are empty there, so check the texts once a real lead arrives (`list_signal_leads`, then `trace_crm_record` on its company).

## Where the examples live

The example flows of Jipup (account prospecting, account view, wait for an owner, create after an approval, once a month per account, follow-up on a date, email hygiene, inbound by phone) are on https://docs.jipup.com/flow-patterns, complete, ready to adapt.
