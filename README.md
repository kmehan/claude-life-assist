<div align="center">

# 🧘 claude-life-assist

**A small, polite AI that does your life admin while you sleep.**

Reads Gmail in the morning · files action items into Jira · mirrors deadlines onto Calendar · verifies things online before recommending them · *never moves anything to Done — you stay in charge.*

</div>

---

## ✨ The pitch

Most "AI assistant" projects either do nothing useful or have terrifying
permissions. This one tries to land between the two: **enough autonomy
to save you ~30 minutes a day, with so little reach that the worst thing
it can plausibly do is create a junk Jira ticket.**

It runs as **three scheduled prompts inside Claude Routines**. Each
prompt is paired with a fixed, short list of MCP tools — declared up
front, frozen for the run, no surprise capability expansion mid-job.
That constraint is the whole safety story.

Compared to a fully agentic setup like **OpenClaw**, this hits roughly
**80% of the value at ~5% of the risk**. You give up some power and get
back peace of mind.

---

## 🏗️ Architecture

```
         ┌────────────────────────────────────────────────────────────┐
         │                          YOU                               │
         │   read tickets · move to Done · add manual issues          │
         └─────┬──────────────────────────────────────────┬───────────┘
               │                                          │
               ▼                                          ▼
   ┌────────────────────────┐                   ┌───────────────────────┐
   │   📋  Jira (KAN)       │ ◄──── sync ────►  │   📅  Google Calendar │
   │                        │                   │   mirror of due dates │
   │   Backlog · To Do ·    │                   │                       │
   │   In Progress ·        │                   └───────────────────────┘
   │   Under Review · Done  │
   └─────▲────┬─────────────┘
         │    │
         │    └────── reads ──┐
         │                    ▼
   ┌─────┴────────────────────────────────────────────────────────┐
   │            ⚙️   CLAUDE ROUTINES  (scheduled, isolated)       │
   ├──────────────────────────────────────────────────────────────┤
   │  06:05  📥  ingest      Gmail   →  Jira + Calendar           │
   │  18:00  🔄  reconcile   Jira    ↔  Calendar  ·  manual pickup│
   │  19:00  🔍  research    Web     →  Jira comment              │
   └────┬───────────────────┬────────────────────┬────────────────┘
        │                   │                    │
        ▼                   ▼                    ▼
   ┌──────────┐      ┌─────────────────┐    ┌──────────────────────┐
   │ 📧 Gmail │      │ 🌐 web_search   │    │ 🗂  Google Drive     │
   │read-only │      │     + web_fetch │    │   rules.md           │
   └──────────┘      └─────────────────┘    │   providers.md       │
                                            └──────────────────────┘
                                                     ▲
                                                     │
                                          the "brain": you tune it,
                                          the bots read it every run
```

Two source-of-truth files in your Drive folder are the **brain**:

- **`rules.md`** — what to ignore, who is loud, what counts as a bill,
  classification rules, priorities, lead times.
- **`providers.md`** — your vetted address book; the research job reads
  it before searching the web and updates it with new finds.

Tune those, and behaviour changes on the **next run**. No deploy. No code.

---

## 🛠️ MCP tools per job

| Job | Trigger | MCP tools | Reach per run |
|---|---|---|---|
| **📥 ingest** | 06:05 daily | Gmail (read), Drive (read), Jira (read + write), Calendar (read + create) | last 24h of mail, ≤30 messages |
| **🔄 reconcile** | 18:00 daily | Drive (read), Jira (read + write), Calendar (read + write + delete) | tickets touched in 24h, next 30d of calendar |
| **🔍 research** | 19:00 daily | Drive (read + write), Jira (read + comment + transition), web_search, web_fetch | 2 oldest research tickets |
| **🧰 setup helper** | one-time, in chat | same as the three above, but **dry-run only** | last ~20 emails, no writes |

What you'll notice is **missing**: no shell, no filesystem, no Slack /
SMS / outbound mail, no banking, no Amazon, no code execution. By design.

---

## 🚦 Why the blast radius is so small

Each Routine declares its tools up front and **cannot expand them
mid-run**. The worst plausible failure mode is a junk Jira ticket or a
duplicate calendar event — both 5 seconds to undo.

| Concern | What stops it |
|---|---|
| Sends mail on your behalf | Gmail scope is **read-only**. No send capability wired up. |
| Spends money | No banking / shop / payment connectors at all. |
| Replies to a recruiter at 3 a.m. | Can't. Read-only Gmail. No Slack. No SMS. |
| Deletes your tickets | The bot never transitions anything to **Done**. It only deletes calendar events it created itself, matched by Jira key in the description. |
| Reads your whole Drive | The Drive connector is scoped to one folder. |
| Silently fails one day | Every job writes one heartbeat line to your `LOG` Jira ticket. You see breakage the next morning. |
| Burns through your inbox | Hard cap of 30 messages / run, dedup by Gmail message-ID label, 24h lookback only. |

---

## 🚀 Quick start (the 30-minute version)

You should be comfortable copy-pasting things and editing a Markdown
file. You do **not** need to write code.

### What you need

- A **Claude.ai paid plan** with Routines / scheduled prompts
- A **Google account** with Gmail and Calendar
- A **Jira Cloud** workspace (free tier is fine)
- A **Google Drive** folder to hold two config files
- ~30 minutes for first-time setup

### Step by step

#### 1. Create the Jira project
1. Sign up at [atlassian.com](https://www.atlassian.com/software/jira) (free).
2. Create a project. Note the **project key** (e.g. `KAN`, `LIFE`, `ADMIN`).
3. Confirm these statuses exist on the board: `Backlog`, `To Do`, `In Progress`, `Under Review`, `Done`.
4. Create one ticket called `LOG`. Note its key (e.g. `KAN-1`) — this is where the bot writes its daily heartbeat.

#### 2. Create the Drive folder
1. In Google Drive, make a folder called `claude-life-assist`.
2. Copy `config/rules.md` and `config/providers.md` from this repo into that folder.
3. Open `rules.md` in Drive and fill in the `[FILL IN]` blocks at the top (your name, email, timezone, Jira site, project key). Skip the rest for now — tune later.

#### 3. Connect Claude to your tools
In Claude.ai, open Settings → Connectors and connect:
- **Gmail** — read-only is enough
- **Google Calendar** — read + write on primary
- **Google Drive** — read + write, scoped to the `claude-life-assist` folder
- **Jira** — read + write on your project
- **Web search / fetch** (built-in)

Grant the **narrowest** scopes the connector lets you.

#### 4. Add the three Routines
For each prompt in `prompts/` (`ingest.md`, `research.md`, `reconcile.md`):
1. In Claude.ai, create a new Routine / scheduled prompt.
2. Paste the prompt body in.
3. Set the trigger to the time at the top of each prompt.
4. Save.

#### 5. Run the setup helper once
Paste `prompts/setup.md` into a normal Claude chat (not a Routine). It
walks you through:
- sanity-checking your `rules.md`
- localising the prompts to your country / language / providers
- a **dry run** on real Gmail so you can see what would happen, with
  nothing actually being created

#### 6. Watch the first day
Run **ingest** manually once. If the proposals look sane, let the
schedule take over. If it does something weird, edit `rules.md` (skip
rules, label rules, priorities) and re-run. Most tuning happens in
`rules.md`, not in the prompts.

---

## 🎛️ Tuning

`rules.md` is where you make this yours. The prompts read it on every
run, so changes take effect immediately.

Common things to tune:

- **Identity** — name, email, timezone, address(es), languages
- **Loud vs quiet senders** — who always gets a ticket, who never does
- **Skip rules** — what counts as "auto-paid receipt, ignore" in your inbox
- **Priorities** — what is `Highest`, what is `Low`
- **Special deadlines** — country-specific things like
  `Sonderkündigungsrecht` (DE), IRS notices (US), HMRC self-assessment (UK)
- **Research lead times** — how far ahead the bot puts a "do the work"
  prep event on your calendar

`providers.md` is your personal vetted address book. The research job
reads it before searching the web, so it stops re-suggesting places you
have already vetted (or rejected).

---

## 📁 Repo layout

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

## ❓ FAQ

<details>
<summary><b>Does this work outside Germany?</b></summary>

Yes. The defaults reference German tax / insurance terms because that's
where it was built, but they're just strings in `rules.md`. Replace them
with your local equivalents (IRS, HMRC, NHS, your insurer, etc.).
</details>

<details>
<summary><b>Will it spam my inbox or calendar?</b></summary>

Every create has a dedup check. Ingest matches Gmail message IDs;
calendar matches the Jira key inside the event description. Hard caps:
30 messages / run, 2 research tickets / run, 24h lookback only.
</details>

<details>
<summary><b>What if I'm on holiday?</b></summary>

Set `HOLIDAY MODE: ON` at the top of `rules.md`. Every job sees it on
the next run, writes one line to the LOG ticket, and exits without
touching Jira, Calendar, or Gmail. Flip it back when you return.
</details>

<details>
<summary><b>Can I add a fourth job?</b></summary>

Yes — that's the natural extension. Keep the same shape: read
`rules.md` first, do one specific thing, write a heartbeat line to the
LOG ticket, never move to Done.
</details>

<details>
<summary><b>Is my data leaving anywhere weird?</b></summary>

Only to Anthropic (Claude) and the connectors you explicitly authorise.
Read each connector's data policy when you turn it on.
</details>

<details>
<summary><b>Why not just use Zapier / IFTTT / a Python script?</b></summary>

You absolutely could, and for some of this it would be simpler.
What you'd lose is the **judgement layer**: classifying messy emails,
extracting saga keys, verifying physical places are still open,
recognising the difference between a receipt and a bill. That's the
part where an LLM earns its keep, and the part that no rule-engine
quite cracks.
</details>

---

<div align="center">

*Built quietly, runs quietly, gets out of your way.*

</div>
