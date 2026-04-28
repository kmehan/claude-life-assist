# Life Admin Rules

This file is the **brain** of claude-life-assist. The three Routine
prompts read it on every run, so editing here changes behaviour
immediately. No code, no redeploy.

> Replace every `[FILL IN]` block with your own values. Anything in
> `<angle brackets>` is a placeholder you should swap for your real
> setup (e.g. `<PROJECT_KEY>` → `KAN`).

Last updated: [FILL IN — today's date]

---

## Kill switch

HOLIDAY MODE: OFF

When set to `ON`, every job logs one line to the LOG issue and exits
without touching Jira, Calendar, or Gmail. Flip back to `OFF` when you
return.

---

## Identity

- Name: [FILL IN]
- Email: [FILL IN — your primary Gmail address]
- Inbox alias for the bot: [FILL IN — e.g. `you+claude-inbox@gmail.com`
  or `claude-inbox@yourdomain.com`. Mail addressed here, or sent from
  your own primary address, bypasses the skip rules and is filed
  directly. Leave blank if you don't use an alias.]
- Timezone: [FILL IN — e.g. Europe/Berlin, America/New_York]
- City / region: [FILL IN]
- Languages I read fluently: [FILL IN — e.g. English, German]
- Anyone / anything else recurring in life-admin context (kids, pets,
  business): [FILL IN — e.g. "dog: Rex", "side business: Acme LLC"]

---

## Jira

- Site: [FILL IN — e.g. yourname.atlassian.net]
- Project key: [FILL IN — e.g. KAN]
- LOG issue key: [FILL IN — e.g. KAN-1] (this is where heartbeats go)
- Statuses in use: Backlog, To Do, In Progress, Under Review, Done
- Labels in use: bill, appointment, tracking, research, tax, task, auto, manual

### Priorities

- **Highest** — tax authority, health emergencies, anything from your
  insurer with a deadline. [FILL IN your real "drop everything" senders.]
- **High** — bills above your threshold (default €100), employer HR,
  important counterparties. [FILL IN.]
- **Medium** — normal bills, normal appointments
- **Low** — tracking-only items

---

## Calendar

- Calendar: primary
- Timezone: same as Identity above
- Every Jira issue with a due date gets a mirrored event
- Event description must contain the Jira key on its own line, e.g.
  `<PROJECT_KEY>-123`
- Browse URL format: `https://<your-site>.atlassian.net/browse/<PROJECT_KEY>-123`

---

## Status rules for the bot

- New actionable item from Gmail → create in **To Do**
- Direct-debit bills, far-future tracking → **Backlog**
- Research starts → **In Progress**
- Research finishes → **Under Review** with options as a comment
- Bot **never** moves to **Done** — only you do
- When you move to Done, the next reconcile run deletes the calendar event

---

## Loud vs quiet (for prioritisation and skip rules)

- **Loud** — always becomes a ticket, never auto-skipped:
  [FILL IN — your tax authority, employer HR, primary doctor, landlord,
  family, anything with legal weight]
- **Quiet** — usually skipped:
  newsletters, marketing, package tracking unless arriving today,
  social-network notifications

---

## Skip rules (ingest)

Skip the email — do **not** create a ticket — when:

- It's a newsletter / marketing / social-network notification
- It's a security alert ("new sign-in" type) with no action requested
- It's package tracking and the package is **not** arriving today
- It's an auto-renew receipt for a subscription on auto-pay (Apple,
  Google Play, Spotify, Netflix, etc.) AND there is no price change AND
  no action language ("update payment", "card declined", "verify")
  — [FILL IN your own subscription list]
- It's a "payment received" / "thank you for your payment" / receipt /
  Beleg / Quittung / Zahlung erhalten on an already-paid order with no
  follow-up ask
- It's a calendar / drive / doc share notification with no body ask
- It's a certification or credential delivery with no further deadline
- It's a receipt for a past-complete transaction (delivery completed,
  class attended, booking honoured) with no outstanding action

Bills are **never** skipped if any hold:
- payment is not yet complete
- a follow-up is requested
- amount ≥ €100 (or local equivalent)

---

## Special deadlines (override the >30-day Backlog rule)

These always go to **To Do**, regardless of how far away the date is:

- [FILL IN — examples: Sonderkündigungsrecht (DE), IRS notices (US),
  HMRC self-assessment (UK), insurance opt-out windows]
- "You have N days to respond" notices from any government / tax /
  insurance source: due date = notice date + N
- Anything from your tax authority

---

## Label classification (ingest applies in order, first match wins)

1. Bill / invoice / receipt with payment owed → `bill`
2. Appointment confirmation from a provider (doctor, dentist, vet,
   salon, mechanic, etc.) → `appointment`
3. From a tax authority or government → `tax`
4. Specific action with no decision needed (KYC, fill form, sign,
   click verification, write a review, vote a proxy when loud) → `task`
5. Decide / find / choose / book something **and** the decision isn't
   made → `research`
6. Status update on something I'm waiting on → `tracking`
7. Otherwise → SKIP

Always also add `auto`. Research detection cues: find, book, plan,
organise, research, choose, pick, decide, figure out, arrange, rent,
reserve.

---

## Research lead times

How far before a deadline the bot creates the **prep** calendar event
for `research`-labelled tickets. The prep event is when the **work**
happens, not when the deadline is.

- Venue / restaurant booking: 7 days before
- Event planning (birthday, party, trip): 14 days before
- Provider search (doctor, dentist, accountant): 21 days before
- Product purchase / rental / single booking: 3 days before
- Default: 7 days before

[FILL IN — adjust if your life moves faster or slower than this.]

---

## Provider freshness

- Entries in `providers.md` have a `Last verified` field (YYYY-MM-DD).
- Fresh = ≤ 90 days. Stale entries must be re-verified before reuse.
- Entries in `## Closed / Rejected` are never suggested.

---

## Research refinement protocol

When a research ticket is moved from Under Review back to To Do:

1. Read the last 5 comments first.
2. The latest user comment is a refinement directive — extract
   constraints, exclusions, focus asks.
3. Never repeat names already suggested unless the user explicitly
   re-requests.
4. Never suggest Closed / Rejected names.
5. If 0 verified candidates remain after two passes, post that and move
   back to Under Review. Never fabricate.

---

## Verification (physical places)

Every candidate that is a physical place (restaurant, clinic, shop,
venue) must be verified open before posting:

- One targeted closure search
- One Google Maps fetch to scan for "Permanently closed" /
  "Dauerhaft geschlossen"
- Drop on closure evidence
- Confirmed-closed entries move to `providers.md` → `## Closed / Rejected`

---

## Idempotency

- Never create duplicate Jira issues. Always search first by Gmail
  message ID label (`msg-<id>`).
- Never create duplicate calendar events. Always search event
  descriptions for the Jira key first.
- If a job cannot complete, append a line to the LOG issue with the
  reason and exit.
