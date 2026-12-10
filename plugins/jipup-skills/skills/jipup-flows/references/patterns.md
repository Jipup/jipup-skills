# Flow patterns

The recipes the users of flows ask for most, each written as a flow you can adapt. Read [writing.md](writing.md) first for the rules of the file; these recipes only add what is particular to each pattern: the facts to read, the flow, what the user approves, and the pitfalls measured.

## 1. Find, then create what is missing

**When:** "for each target account, find the decision makers and add the missing ones to HubSpot", "prospecte ces sociétés", "trouve les décideurs et crée-les dans le CRM". A flow on companies: its record `c` is the company. **It needs a `company.*` trigger**: with `onManual()` alone, a flow runs on contacts. When the user wants to launch it by hand only, keep `onManual()` and add `company.updated` with a `where` on the Target Account checkbox (below), and say so in the plan: it is the way to pick companies, in Jipup or by ticking.

**Read first, for free:** the company property that starts it, a **standard** one (`hs_is_target_account`, Target Account, is the usual checkbox): `company.updated` and `contact.updated` carry the changes of standard properties (the list is on the event's page, docs.jipup.com/events/company-updated) and of the custom properties an active flow names in its `where`; the personas the user wants (titles in French and English, masculine and feminine: titles are matched word by word and never translated), the owner who gets the message (`list_crm_owners`), and whether a property should keep the email status.

```ts
import { defineFlow, onCrmEvent, onManual, count } from "@jipup/flows";

const PERSONAS = [
  { name: "Leadership", titles: ["CEO", "Founder", "Co-founder", "Directeur général", "Directrice générale"], maxContacts: 2 },
  { name: "Sales", titles: ["Head of Sales", "VP Sales", "Directeur commercial", "Directrice commerciale"], maxContacts: 1 },
];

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
    const emails = j.enrichContact("their emails", c, {
      forEach: "people.results",
      type: "email",
      firstName: "{{item.firstName}}",
      lastName: "{{item.lastName}}",
      linkedinProfileUrl: "{{item.linkedinUrl}}",
      companyName: "{{c.company.name}}",
      domain: "{{c.company.domain}}",
    });
    const checked = j.verifyEmail("check the emails", c, { forEach: "emails", email: "{{item.email}}" });
    const made = j.createRecord("create the missing contacts", c, {
      forEach: "checked",
      object: "contact",
      values: {
        email: "{{item.email}}",
        firstname: "{{item.firstName}}",
        lastname: "{{item.lastName}}",
        jobtitle: "{{item.jobTitle}}",
        "contact.linkedinProfileUrl": "{{item.linkedinUrl}}",
        email_status: "{{item.emailStatus}}",
      },
      companyId: "{{c.company.id}}",
      triggerAgents: false,
    });
    j.addNote("note on each contact", c, { forEach: "made", on: { object: "contact", id: "{{item.id}}" }, text: "Found by the prospecting of {{c.company.name}}." });
    j.slack("tell the owner", { to: "{{c.ownerEmail}}", text: "{{count(people.results)}} decision makers at {{c.company.name}}, created or found in the CRM.", onError: "continue" });
  },
});
```

How it works:

- **The chain goes through one list.** `j.findPeople` gives people without email; `j.enrichContact` with `forEach` gives each of them back with `email`; `j.verifyEmail` with `forEach` gives each back with `emailStatus`; `j.createRecord` with `forEach` makes them. Each step reads the list of the step before, never `c` (a `forEach` on an enrichment without `item` in its settings is refused).
- **Never a duplicate.** `j.createRecord` looks for the record first (email, LinkedIn URL, then first and last name at the company): one already there comes back `found: true` with its id, is not created, and does not count in the cap. `j.search` is not needed for that.
- **A company HubSpot creates by itself.** When the portal's setting « Create and associate companies with contacts » is on, a contact whose email is not at its company's domain makes HubSpot create a company of that domain, outside the flow. Create the contact with `companyId: "{{c.company.id}}"`, or tell the user they can turn the setting off in HubSpot.
- **A relaunch does not pay the search again.** The same `j.findPeople` (same company, same settings) the same flow made in the last 30 days is served again for free; past 30 days, or with other settings, it is billed again.
- **No condition per element.** A `forEach` step takes no `if`: a person whose email is undeliverable is still created, with its status written (`email_status` above, a property the user creates). If the user wants only valid emails in the CRM, say it cannot be filtered per element in this version and propose to write the status, then a segment on it.
- **Writing on what was created.** `on: { object: "contact", id: "{{item.id}}" }` with `forEach: "made"`: a note, a task, an owner on each record created or found.

**What the user approves, on top of the usual moments.** A creation goes into a flow only when the user asked for new records in their own words, like a deletion. In the plan, before writing the file, say:

- that the flow **creates up to N contacts a day** (`maxCreatesPerDay`, 200 when left out: propose a low number for a start, such as 20), looked for first so as never to create a duplicate;
- that new contacts may count on their HubSpot bill (marketing contacts), and that a creation by a flow listening to `contact.created` does not start it again;
- which steps write on other records than the flow's (`on:`);
- the worst cost per company: the page (1), the people (1 each, the sum of the `maxContacts` held), an email each (5), a check each (1).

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

**Read first, for free:** try the search itself with `search_crm_records` and the same filters on a real company of the user: it shows what the flow's step will return, and that the properties exist. On HubSpot, the other contacts of a company are searched by their email domain (`hs_email_domain`): the associated company (`associatedcompanyid`) is a hidden property the search refuses.

```ts
import { defineFlow, onCrmEvent, count } from "@jipup/flows";

export default defineFlow({
  name: "Account view: a customer at this account",
  trigger: onCrmEvent("contact.created"),
  creditsPerRunMax: 0,
  run(c, j) {
    if (!c.company.id || !c.company.domain) return;
    const customers = j.search("customers of the account", {
      object: "contact",
      filters: [
        { property: "hs_email_domain", operator: "eq", value: "{{c.company.domain}}" },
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
      j.createRecord("create the decision makers", c, { forEach: "emails", object: "contact", values: { email: "{{item.email}}", firstname: "{{item.firstName}}", lastname: "{{item.lastName}}" }, companyId: "{{c.company.id}}", reason: "Approved by {{ok.by}}", triggerAgents: false });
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

## Where the examples live

The example flows of Jipup (account prospecting, account view, wait for an owner, create after an approval, once a month per account, follow-up on a date, email hygiene, inbound by phone) are on https://docs.jipup.com/flow-patterns, complete, ready to adapt.
