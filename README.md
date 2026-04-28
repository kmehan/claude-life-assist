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

Three small agents, one shared board, one persistent brain. You stay in
the loop via **Jira** — that's where the bot reads your intent and
posts everything it finds. Drive holds the long-lived state. Gmail is
the inbound firehose (and a back-channel for you, see below).

### How you and the bot talk to each other

```
═══════════════════════════════════════════════════════════════════════════
                            HUMAN IN THE LOOP
═══════════════════════════════════════════════════════════════════════════

                       ╭─────────────────────────╮
                       │           YOU           │
                       ╰──┬───────────────┬──────╯
                          │               │
              you → bot   │               │   bot → you
   ┌──────────────────────┘               └─────────────────────┐
   │                                                            │
   ▼                                                            ▼
 ┌─────────────────────┐  ┌─────────────────┐         ┌──────────────────┐
 │ 📋 Jira (your KAN)  │  │ 📧 Gmail        │         │ 📋 Jira          │
 │  • move to Done     │  │  • normal mail  │         │  • new tickets   │
 │    when you handle  │  │    arrives here │         │  • comments with │
 │    a ticket         │  │  • +claude-     │         │    options /    │
 │  • add a manual     │  │    inbox alias  │         │    classify Qs   │
 │    ticket           │  │    is your      │         │  • status moves  │
 │  • comment + move   │  │    scratchpad   │         │  • daily LOG     │
 │    back to To Do    │  │    inbox        │         │    heartbeat     │
 │    to refine a      │  │                 │         │                  │
 │    research result  │  │  (just email    │         │ 📅 Calendar      │
 │                     │  │   yourself —    │         │  • mirrored      │
 │ 🗂 Drive            │  │   becomes a     │         │    deadlines     │
 │  • edit rules.md    │  │   ticket the    │         │    with reminders│
 │    (skip rules,     │  │   next morning) │         │                  │
 │    priorities,      │  │                 │         └──────────────────┘
 │    HOLIDAY MODE)    │  │                 │
 │  • update           │  │                 │
 │    providers.md     │  │                 │
 └─────────────────────┘  └─────────────────┘
```

The pattern: **Jira is the conversation**. The bot files into Jira, you
respond in Jira. The Gmail alias gives you a low-friction way to throw
something at the bot without opening Jira ("dentist appointment in 6
months — find a Südstadt one") — the next ingest sees it, classifies it,
and creates the ticket.

### The three agents

```
═══════════════════════════════════════════════════════════════════════════
              THREE AGENTS — each with a frozen MCP toolset
═══════════════════════════════════════════════════════════════════════════

  ┌─────────────────────────┐ ┌─────────────────────────┐ ┌─────────────────────────┐
  │   📥 INGEST AGENT       │ │   🔄 RECONCILE AGENT    │ │   🔍 RESEARCH AGENT     │
  │   06:05 daily           │ │   18:00 daily           │ │   19:00 daily           │
  ├─────────────────────────┤ ├─────────────────────────┤ ├─────────────────────────┤
  │  reads:                 │ │  reads:                 │ │  reads:                 │
  │  • 📧 Gmail (read-only) │ │  • 🗂 Drive (rules)     │ │  • 🗂 Drive (rules +   │
  │  • 🗂 Drive (rules)    │ │  • 📋 Jira (last 24h)   │ │    providers)           │
  │                         │ │  • 📅 Calendar          │ │  • 📋 Jira (research   │
  │  writes:                │ │                         │ │    tickets + comments)  │
  │  • 📋 Jira tickets      │ │  writes:                │ │  • 🌐 the open web      │
  │  • 📅 Calendar events   │ │  • 📋 Jira (transitions │ │                         │
  │                         │ │    + comments)          │ │  writes:                │
  │  no web · no send       │ │  • 📅 Calendar (create, │ │  • 📋 Jira comments     │
  │                         │ │    update, delete)      │ │    (options + recs)     │
  │                         │ │                         │ │  • 🗂 providers.md     │
  │                         │ │  no web · no Gmail      │ │                         │
  │                         │ │                         │ │  no Gmail · no calendar │
  └─────────────────────────┘ └─────────────────────────┘ └─────────────────────────┘
            │                            │                           │
            ▼                            ▼                           ▼
   inbox → tickets +            keeps Jira ↔ Calendar       verifies options
   calendar mirrors              in sync, picks up           are still open before
   (with dedup by                tickets you added            recommending; updates
   message-ID label)             by hand                      providers.md memory
```

All three agents share three rules:

1. **Read `rules.md` first.** If `HOLIDAY MODE: ON`, log one line and exit.
2. **Log a daily heartbeat** to a dedicated `LOG` Jira ticket so you can
   see at a glance which jobs ran and what they did.
3. **Never transition to Done.** Done is your signal that the thing was
   actually handled. The bot can move tickets to `In Progress`,
   `Under Review`, `Backlog` — never to `Done`.

### Persistent state lives in Drive

| File | Role | Read by | Written by |
|---|---|---|---|
| 🗂 `rules.md` | The brain — classification, skip rules, priorities, lead times, the kill switch | all three agents | you |
| 🗂 `providers.md` | Your vetted address book — research consults this before searching | research agent | research agent + you |

Tune those, and behaviour changes on the **next run**. No deploy. No code.

---

## 🛠️ MCP tools at a glance

| Agent | Trigger | MCP tools | Hard caps per run |
|---|---|---|---|
| **📥 ingest** | 06:05 daily | Gmail (read), Drive (read), Jira (read + create + transition + comment), Calendar (list + create) | last 24h of mail · ≤30 messages |
| **🔄 reconcile** | 18:00 daily | Drive (read), Jira (read + write), Calendar (read + write + delete) | tickets touched in 24h · 50 cal events · 10 stale nudges |
| **🔍 research** | 19:00 daily | Drive (read + write), Jira (read + comment + transition), web_search, web_fetch | 2 oldest research tickets · 1 redo search if all candidates fail verification |
| **🧰 setup helper** | one-time, in chat | same connectors, but **dry-run** only | last ~20 emails · no writes |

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

#### 3. Set up an inbox alias *(recommended)*

Pick a Gmail alias you'll use as a scratchpad inbox for the bot:

- **Easiest:** just use the built-in `+` trick. If your address is
  `you@gmail.com`, then `you+claude-inbox@gmail.com` already works — Gmail
  delivers it to the same inbox, no configuration. Save it as a contact
  named `claude-inbox` so it's two taps away on your phone.
- **Cleaner:** set up a real alias under
  Gmail → Settings → Accounts → *Send mail as*, e.g.
  `claude-inbox@yourdomain.com` forwarding to your main address.

Then bookmark / shortcut that address. Anytime you think of something,
fire off a one-line email to it ("dentist in 6 months — find one in
Südstadt"). The next ingest run picks it up, classifies it, files it as
a Jira ticket, and mirrors a deadline to Calendar.

This is the bot's main inbound channel for ad-hoc requests. You don't
have to open Jira to talk to it.

#### 4. Connect Claude to your tools
In Claude.ai, open Settings → Connectors and connect:
- **Gmail** — read-only is enough
- **Google Calendar** — read + write on primary
- **Google Drive** — read + write, scoped to the `claude-life-assist` folder
- **Jira** — read + write on your project
- **Web search / fetch** (built-in)

Grant the **narrowest** scopes the connector lets you.

#### 5. Add the three Routines
For each prompt in `prompts/` (`ingest.md`, `research.md`, `reconcile.md`):
1. In Claude.ai, create a new Routine / scheduled prompt.
2. Paste the prompt body in.
3. Set the trigger to the time at the top of each prompt.
4. Save.

#### 6. Run the setup helper once
Paste `prompts/setup.md` into a normal Claude chat (not a Routine). It
walks you through:
- sanity-checking your `rules.md`
- localising the prompts to your country / language / providers
- a **dry run** on real Gmail so you can see what would happen, with
  nothing actually being created

#### 7. Watch the first day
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

## 💬 Talking to the bot (and it back to you)

Once the system is running, day-to-day interaction looks like this:

| You want to... | What you do | When the bot reacts |
|---|---|---|
| **Ask the bot to find something** | Email the inbox alias: *"find a vet in Köln-Süd that takes new patients"* | Next morning's ingest creates a `research` ticket. That evening's research run posts options as a comment. |
| **Add a one-off task** | Email the alias: *"sign Anmeldung renewal form by 30 May"* | Next ingest creates a task ticket with a calendar reminder. |
| **Refine a research result you didn't like** | Comment on the ticket (*"not Lindenthal, must be in Südstadt"*) and move it back to **To Do** | Next research run reads the last user comment as a refinement directive and tries again, skipping anything already suggested. |
| **Tell the bot you're done** | Move the ticket to **Done** | Next reconcile run deletes the mirrored calendar event. |
| **Pause everything** | Set `HOLIDAY MODE: ON` in `rules.md` (in Drive) | All three jobs see it on the next run, log "skipped", and exit. |
| **Permanently ignore a sender / subscription** | Add it to the skip rules in `rules.md` | Effective on the next ingest run. No restart, no redeploy. |
| **Add a vetted provider you found yourself** | Append a row to `providers.md` with `Last verified: <today>` | Next research run prefers it over searching the web. |

The bot uses **Jira comments** as its main reply surface — that's where
you'll find research options, classification questions
(*"Couldn't classify — is this tracking, research, or a bill?"*), and
nudges on stale tickets. The `LOG` ticket is the operational
heartbeat — three lines per day if everything ran cleanly.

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
