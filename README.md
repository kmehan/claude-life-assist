# claude-life-assist

A small, opinionated set of prompts that turn Claude into a quiet life-admin
assistant. It reads your Gmail in the morning, opens Jira tickets for things
that need action, mirrors them onto your Google Calendar, and does light
research for you in the evening.

It is built for **Claude Routines** — the scheduling feature inside
Claude.ai that lets a prompt run on a timer with a fixed, limited set of
MCP tools. That constraint is the whole point: the assistant can only touch
the systems you wire up, with the permissions you grant. Compared to a
fully-agentic setup like OpenClaw, the **blast radius here is tiny**. No
shell, no filesystem, no arbitrary code, no surprise spending. You give up
some power and get back peace of mind. For a personal life-admin assistant
this hits roughly **80% of the value with ~5% of the risk**.

---

## What it does

Three small jobs run on a schedule:

| Job | When | What it does |
|---|---|---|
| **ingest** | Every morning | Reads new Gmail, files action items into Jira, mirrors them onto your calendar |
| **research** | Every evening | Picks up `research`-labelled tickets, does web lookups, posts verified options as a comment |
| **reconcile** | Once a day | Keeps Jira and Calendar in sync, picks up tickets you created by hand, flags stale ones |

You stay in charge. The bot **never moves anything to Done** — that is your
signal that the thing actually got handled. It also never spends money,
never replies to humans, never sends anything outward.

---

## What you need

You should be comfortable copy-pasting things and editing a Markdown file.
You do **not** need to write code.

- A **Claude.ai paid plan** with Routines / scheduled prompts
- A **Google account** with Gmail and Calendar
- A **Jira Cloud** account (the free tier is fine — go to atlassian.com,
  make a workspace, create one project, note the project key like `KAN`)
- A **Google Drive** folder to hold two config files (`rules.md`,
  `providers.md`)
- ~30 minutes for first-time setup

---

## Setup, step by step

### 1. Create the Jira project

1. Sign up at [atlassian.com](https://www.atlassian.com/software/jira) (free).
2. Create a project. Note the **project key** (e.g. `KAN`, `LIFE`, `ADMIN`).
3. Make sure these statuses exist on the board: `Backlog`, `To Do`,
   `In Progress`, `Under Review`, `Done`. (Most templates already have
   most of these.)
4. Create one ticket called `LOG` (or similar). Note its key
   (e.g. `KAN-1`). This is where the bot writes its daily heartbeat. The
   examples below call it **KAN-LOG** — replace with your real key.

### 2. Create the Drive folder

1. In Google Drive, make a folder called `claude-life-assist`.
2. Copy the two files from this repo's `config/` folder
   (`rules.md` and `providers.md`) into that Drive folder.
3. Open `rules.md` in Drive and fill in the `[FILL IN]` blocks at the top
   (your name, email, timezone, Jira site, project key). Leave the rest
   alone for the first run — you can tune it later.

### 3. Connect Claude to your tools

In Claude.ai, open Settings → Connectors (or "MCP servers", depending on
the UI) and connect:

- **Gmail** — read-only is enough
- **Google Calendar** — read + write on your primary calendar
- **Google Drive** — read + write, scoped to the `claude-life-assist` folder
- **Jira** — read + write on the one project you created
- **Web search / fetch** (built-in)

Grant the **narrowest** scopes the connector lets you. The prompts only
need what is listed above.

### 4. Add the three Routines

For each of the three prompts in this repo's `prompts/` folder
(`ingest.md`, `research.md`, `reconcile.md`):

1. In Claude.ai, create a new Routine / scheduled prompt.
2. Paste the prompt body in.
3. Set the trigger to the time at the top of each prompt (you can change
   these — just keep ingest in the morning, research in the evening,
   reconcile after research).
4. Save.

### 5. Run the setup helper once

Open `prompts/setup.md` in this repo and paste it into a normal Claude
chat (not a Routine). It walks you through:

- sanity-checking your `rules.md`
- adapting the prompts to your country / language / providers
- a dry run on a handful of recent emails so you can see what would happen
  without anything actually being created

### 6. Watch the first day

Run **ingest** manually once. Read what it wants to do. If it looks sane,
let the schedule take over. If it does something weird, edit `rules.md`
(skip rules, label rules, priorities) and re-run. The prompts are
**driven by `rules.md` on purpose** — most tuning happens there, not in
the prompts themselves.

---

## How it stays safe (the blast radius bit)

Each Routine runs with **only the MCP tools you wire up**, and inside
Claude Routines those tools are **declared up front and cannot be
expanded mid-run**. That means:

- **No shell, no filesystem, no code execution.** The assistant cannot
  install a package, run a script, or touch anything outside the listed
  connectors.
- **No outbound communication.** Gmail is read-only. There is no Slack,
  no SMS, no reply-to-sender path.
- **No money movement.** No banking, no payment, no Amazon. Bills become
  reminders, not transactions.
- **No deletions of your work.** The bot never moves issues to Done and
  only deletes calendar events it created itself (matched by the Jira
  key in the description).
- **Scoped Drive.** The Drive connector can be scoped to a single folder,
  so even read access is limited to your two config files.
- **Daily heartbeat.** Every job writes one line to KAN-LOG. If something
  silently fails, you see it the next morning.

The worst realistic failure mode is "creates a junk Jira ticket" or
"makes a duplicate calendar event". Both are 5 seconds to undo. Compared
to giving an agent shell access, this is a different category of risk.

---

## Customising

`rules.md` is where you make this yours. The prompts read it on every
run, so changes take effect immediately — no redeploy, no edit to the
Routines.

Things people usually tune:

- **Identity** — name, email, timezone, address(es), languages
- **Loud vs quiet senders** — which senders should always become tickets,
  which should always be skipped
- **Skip rules** — what counts as "auto-paid receipt, ignore" in your inbox
- **Priorities** — what is `Highest`, what is `Low`
- **Special deadlines** — country-specific things like
  `Sonderkündigungsrecht` in Germany, IRS notices in the US, HMRC in the
  UK. Add or remove as relevant.
- **Research lead times** — how far ahead the bot should put a "do the
  research" event on your calendar

`providers.md` is your personal address book of doctors / restaurants /
service providers. The research job reads it before searching the web, so
it stops re-suggesting places you have already vetted (or rejected).

---

## Repo layout

```
claude-life-assist/
├── README.md                  (this file)
├── prompts/
│   ├── setup.md               (one-time helper, run in a chat)
│   ├── ingest.md              (Routine — morning)
│   ├── research.md            (Routine — evening)
│   └── reconcile.md           (Routine — afternoon)
└── config/
    ├── rules.md               (copy to Drive, edit there)
    └── providers.md           (copy to Drive, edit there)
```

---

## FAQ

**Does this work outside Germany?**
Yes. The defaults reference German tax/insurance terms because that's
where it was built, but they're just strings in `rules.md`. Replace them
with your local equivalents (IRS, HMRC, NHS, your insurer, etc.).

**Will it spam my inbox / calendar?**
Every create has a dedup check. Ingest matches Gmail message IDs;
calendar matches the Jira key inside the event description. First-day
caps: it only handles the last 24h of mail and at most 2 research
tickets per run.

**What if I'm on holiday?**
Set `HOLIDAY MODE: ON` at the top of `rules.md`. Every job sees it on
the next run, writes one line to KAN-LOG, and exits without touching
anything. Flip it back when you return.

**Can I add a fourth job?**
Yes — that's the natural extension. Keep the same shape: read `rules.md`
first, do one specific thing, write a heartbeat line to KAN-LOG, never
move to Done.

**Is my data leaving anywhere weird?**
Only to Anthropic (Claude) and the connectors you explicitly authorise.
Read each connector's data policy when you turn it on.
