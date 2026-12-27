---
title: What's next
description: You sent your first brief. Here are the highest-leverage things to do next.
sidebar:
  order: 6
---

<aside class="sb-tldr">
<p class="sb-tldr-label">TL;DR</p>
Five things to do next, in order of leverage: (1) save the brief you just sent as a template, (2) invite your team, (3) add the rest of your clients, (4) tune notifications, (5) put each client on a schedule so its briefs come up when they're due.
</aside>

You sent your first brief. Now compound the value.

## 1. Save the brief as a template

A new workspace starts with one template, **Weekly update**, and the gallery in **Settings → Templates** has more. The brief you just shipped is closer to your house style than any of them.

Open the brief in the editor, click **⋯ More actions** in the top bar and choose **Save as template**. Give it a name like "Monthly performance — house style" and click **Save template**. It shows up in **Settings → Templates** and in the template pickers.

What the template keeps:

- The brief's blocks as they are, text included. Remove anything client-specific afterwards.
- No client and no live values: data fields fill in again for each client and period.

A saved template starts with no fixed period: its **Cadence** reads **Ad hoc** in the template editor and **One-off** in the template list. To use it for a recurring brief, open it from **Settings → Templates**, click **Edit** and set its **Cadence**: **Daily**, **Weekly**, **Biweekly**, **Monthly** or **Quarterly**.

Full guide: [Templating a recurring brief →](/flows/templating-recurring/)

## 2. Invite your team

If you're the only person writing briefs, skip this. If anyone else contributes, even one teammate doing edits, bring them in now.

Open **Team** in the sidebar and click **Invite member**. Enter their email, pick a role and click **Send Invitation**. **Add member** next to it sends the same invitation after checking that the workspace has a free seat.

| Role        | Can                                                                                                                                                            |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Owner**   | Everything, including billing and deleting the workspace. Not offered when inviting: an owner makes someone an owner by changing an existing member's role.    |
| **Manager** | Manage clients, contacts, templates, settings and team members; approve and send briefs. Can't manage billing, change roles or delete the workspace.           |
| **Member**  | Write and edit any brief in the workspace, add updates and create clients. Can't add contacts. Approving and sending are off unless you turn them on for them. |

Teammates add their part to a brief with [Add an update](/flows/add-an-update/). Sections can't be assigned to people, and SendBriefs doesn't remind anyone about a deadline: tell your team what you need from them, and check **Due briefs** for what's due soon or overdue.

[Team →](/app/team/)

## 3. Add the rest of your clients

The first client took you about 10 minutes. The next ones are faster:

1. **Clients → + Add Client**: name, slug, and optionally website, logo and primary contact. About a minute.
2. **Contacts → Manage Contacts**: add anyone else who should receive the brief. **Import CSV** adds several at once.
3. **Data streams** on the client's **Overview** (optional): add the client's Google Analytics metrics or ClickUp list if its briefs should fill in numbers or tasks.

Keep one client as your **smoke-test client**: the simplest setup, with your own address as its only contact. Use it to try new templates before you roll them out to your real clients.

Full guide: [Onboarding a new client →](/flows/client-onboarding/)

## 4. Tune notifications

Once you have teammates, you'll get notified about brief activity. Each teammate chooses their own notifications in **Settings → Notifications** (under **Delivery**), with an **In-app** and an **Email** switch for each event:

- **In-app** is on for every event.
- **Email** is on only for the approval events: a brief submitted for your approval, your brief approved, and changes requested on your brief.

The events are briefs submitted for approval, approved, sent back with changes, and sent; new team members; email delivery failures; and automatic drafts ready for you. In-app notifications land in **Notifications** in the sidebar.

[Settings → Notifications →](/settings/notifications/)

## 5. Put each client on a schedule

The whole point of SendBriefs is to stop assembling the same brief by hand every month.

Schedules live in **Settings → Scheduling**. Each one is for one client: a template, a frequency (**Daily**, **Weekly** or **Monthly**), a day, an hour and a timezone. A scheduled client shows up in [Due briefs](/app/due-briefs/) when its brief is due. By default its draft is made when the first update for that period arrives; turn on **Auto-generate a draft each period** to get a blank draft every period.

A schedule never sends anything. You finish each draft, get it approved if your workspace needs that, and send it yourself.

For a brief every two weeks or every quarter, use [Automatic drafts](/app/clients/#automatic-drafts) in the client's **Settings**: it makes each period's draft a set number of days before the period ends, from the cadence of the client's template, and tells the teammate you pick that it's ready.

[Scheduling →](/settings/scheduling/)

---

## Things that aren't urgent but pay off later

### Set up approval workflows

If your briefs need a second pair of eyes before they go out, turn on **Require approval before sending any brief** in **Settings → Approvals**. A brief then has to be approved by a teammate who can approve before it can be sent. It needs a plan that includes approval workflows.

This is internal team approval. For the workflow where your _client_ approves before send, see the [edits & approvals flow](/flows/edits-and-approvals/).

[Approvals →](/settings/approvals/)

### Link Google Analytics or ClickUp data

If your briefs report numbers from Google Analytics or tasks from ClickUp, let SendBriefs fill them in. Google Analytics connects only for accounts on Google's test list until Google approves the app. Until then, Google also ends each connection after 7 days, so it has to be [made again](/flows/monthly-reporting/#a-connected-account-stops-working). If your account isn't on that list, type the numbers into the brief by hand.

1. **Settings → Connected accounts**: click **Connect** on **Google Analytics** or **ClickUp** and sign in. For Google Analytics, pick the GA4 property there and click **Save**. If your clients have different properties, save the right one there before you add each client's stream.
2. On each client's **Overview**, add a **Data streams** entry for its Google Analytics metrics or ClickUp list.
3. In the brief editor, **Sync** pulls the latest numbers into data fields, and **Import recent work from ClickUp…** turns recent tasks into lines of the brief. For ClickUp, use either a list on the client or the import, not both.

[Connected accounts →](/settings/connected-accounts/)

### Enforce MFA for the whole workspace

If your team handles client data, requiring multi-factor authentication is table stakes. In **Settings → Security**, turn on **Require MFA for all members**. Members get a **7-day grace period** to enrol; after that, anyone without MFA is blocked from the workspace until they set it up.

[Settings → Security →](/settings/security/#require-two-factor-authentication)

### Brand each client

Each client can have its own logo (in the client's **Settings → General**) and its own colours, brand mark, typography and email From name (in the client's **Settings → Branding**). Anything left blank uses your workspace branding from **Settings → Logo and colors**.

[Client settings →](/app/clients/#client-settings)

---

## When you get stuck

- **Read the workflow docs.** Most "how do I…" questions are answered in [Processes & flows](/flows/monthly-reporting/).
- **Email [support@sendbriefs.com](mailto:support@sendbriefs.com).** On every paid plan, you get a first reply within one business day.
- **Help center on the marketing site.** Quick reference at [sendbriefs.com/help](https://sendbriefs.com/help).

You're done with onboarding. The rest of these docs are reference: pull them up when you need them, ignore them otherwise.
