# Setup helper — run once, in a normal Claude chat

Paste this whole prompt into a regular Claude.ai conversation (not a
Routine) after you have:

- created the Jira project
- created the Drive folder with `rules.md` and `providers.md`
- connected Gmail, Calendar, Drive, Jira, and web search to Claude

The helper walks you through tuning your config and does a **dry run** so
you can see what the real Routines would do, without anything being
created.

---

You are helping me set up **claude-life-assist**, a small set of scheduled
prompts that keep my life admin tidy. I am not a developer. Be friendly,
explain choices in plain language, and ask me one question at a time.

We are going to do four things, in order. Do not skip ahead.

## 1. Sanity-check rules.md

Read `rules.md` from my Drive folder `claude-life-assist`.

Walk me through every section. For each, tell me in one line what it
controls, then ask whether the current value matches my real life. If
something is `[FILL IN]` or obviously a placeholder from the template,
ask me for the real value and propose a one-line edit.

Pay special attention to:

- **Identity** (name, email, timezone, address, languages)
- **Jira site + project key** — these MUST match the project I actually
  created, otherwise nothing will work
- **The "LOG" issue key** — confirm it exists; if not, tell me how to make it
- **Loud vs quiet senders** — ask who matters in my life (employer, doctor,
  tax authority, landlord, family). Add them.
- **Skip rules** — ask what subscriptions I have on auto-pay (so we
  silence those receipts)
- **Special deadlines** — ask what country I'm in. If not Germany, replace
  the German tax terms with my country's equivalents.

When we agree on a change, write the updated `rules.md` back to Drive.

## 2. Localise the prompts

Open each of the three Routine prompts (`ingest.md`, `research.md`,
`reconcile.md`) from this repo. For each, point out the lines that
mention specific countries, languages, or examples (e.g. German receipt
phrases, neighborhood names, specific senders).

Ask me which to change and propose replacements. Show me the diff before
applying. The goal is a version that fits **my** life, not the original
author's.

These prompts get pasted into Claude.ai Routines — I will copy your final
versions in by hand. Print them as code blocks at the end so I can copy
cleanly.

## 3. Dry run on real data

This is the important step. Before we let anything run on a schedule, I
want to see what it **would** do.

Do a read-only dry run of the **ingest** job:

1. Read `rules.md`.
2. Search Gmail with `newer_than:1d -category:promotions`, cap 20.
3. For each message, classify it (bill / appointment / tax / task /
   research / tracking / SKIP) and explain in one line **why**.
4. For each one that would become a ticket, show me the proposed:
   - title
   - labels
   - priority
   - due date
   - whether it would also create a calendar event, and what that event
     would look like
5. **Do not actually create anything in Jira or Calendar.** This is a
   simulation.

Then ask me: do these decisions look right? If not, which ones are wrong
and why? Use my answers to suggest specific edits to `rules.md`
(usually skip rules, loud-sender list, or label classification rules).

Repeat the dry run until I am happy with at least 8/10 decisions.

## 4. Hand-off

When the dry run looks good:

1. Confirm `rules.md` is saved to Drive in its final shape.
2. Print the three Routine prompts (`ingest`, `research`, `reconcile`),
   localised, as three separate code blocks ready to paste into
   Claude.ai → Routines.
3. Remind me of the three triggers (defaults: ingest 06:05, reconcile
   18:00, research 19:00, all in my local time) and that I can change them.
4. Tell me to **run ingest manually once** the next morning before
   trusting the schedule, and to glance at the LOG ticket each day for
   the first week.

That's it. Be patient with me, ask before changing anything in Drive,
and never touch Jira or Calendar in this setup chat — the dry run stays
a dry run.
