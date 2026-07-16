# Self-Play Transcript — Lesson 6: Markdown & Directories → Structured Text as Interface

> **⚠️ SIMULATED — self-play QA transcript.** One person plays BOTH roles: the **Instructor** (running the lesson script live, demoing on a sample backlog) and a plausible **Student** driving the hands-on turn on their own real work. 🎬 Director's notes from the lesson are honored as **silent pauses** — the Instructor stops and waits at each one and never speaks the note (or the word "stop") aloud. One step per message.

---

### Step 1 — Watch Me Triage a Backlog

**Instructor:** Watch this. I'll take a messy brain-dump and turn it into a queryable system out of nothing but text files and folders.

```
$ mkdir md-demo

# md-demo/BACKLOG.md  (raw dump)
- fix mobile notif bug
- P0: board demo prep Thursday
- competitor analysis
- write May investor update
- hire senior designer
- migrate analytics to new pipeline
- reply to enterprise lead (overdue)
- refactor onboarding flow
- renew SOC2 audit
- plan offsite
```

Now I triage it — a `Tasks/` dir, one `.md` per item with YAML frontmatter, then I clear BACKLOG.md:

```
md-demo/Tasks/board-demo-prep.md
---
title: Board demo prep
priority: P0
category: exec
status: active
due: Thursday
---
Prep slides + live demo for Thursday board meeting.
```
```
md-demo/Tasks/
├── board-demo-prep.md        (P0, exec)
├── reply-enterprise-lead.md  (P0, sales)
├── mobile-notif-bug.md        (P1, eng)
├── may-investor-update.md     (P1, comms)
├── soc2-renewal.md            (P1, compliance)
├── hire-senior-designer.md    (P2, hiring)
├── analytics-migration.md     (P2, eng)
├── onboarding-refactor.md     (P2, eng)
├── competitor-analysis.md     (P3, research)
└── plan-offsite.md            (P3, ops)
```

Open one file — see that `---` block at the top? Those are queryable fields. Now I query it live: *"What are my P0s and what should I focus on today?"*

> **P0s (2):** Board demo prep (due Thursday) · Reply to enterprise lead (overdue).
> **Today:** the enterprise lead is overdue — clear it first (15 min), then block the afternoon for board demo prep since Thursday is close.

I just read every file in Tasks/, filtered by the priority field, and summarized — that's a database query against a folder of markdown.

> 🎬 *(silent — waiting for the student's reaction)*

**Student:** wait — there was no database. you "queried" by just reading a folder of text files and filtering on the `priority:` line. and the overdue tag is what made it pick the lead first. that's it??

**Instructor:** That's it. No app, no schema, no install. The folder *is* the database and the frontmatter *is* the columns.

---

### Step 2 — Name It (briefly)

**Instructor:** Markdown is the native tongue of LLMs — fewer tokens than JSON, human-readable, structure-preserving. And location IS metadata: moving a file changes its meaning.

```
project/
├── Tasks/      ← "actionable"   (frontmatter = queryable fields)
├── Knowledge/  ← "reference"
├── Archive/    ← "done"         (move here = mark done, no edit)
└── GOALS.md    ← "what matters now"
The NAMES and LOCATIONS are the explanation. Git = version control, free.
```

Markdown + directories + git = a queryable, version-controlled database that needs zero software. This is how Claude Code's own memory works.

> 🎬 *(silent — waiting for the student's response)*

**Student:** so dragging a file from Tasks/ to Archive/ literally means "done" without editing a single character inside it. the *location* carries the status. that's kind of beautiful — and it means git diff would show me exactly what changed.

**Instructor:** Exactly — you just previewed the Super-stretch. Move = mark done; git = the undo button. Let's point it at YOUR real work.

---

### Step 3 — Your Turn

**Instructor:** Now do it to YOUR real work. This is the point where it stops being a demo.

**Important** — dump a real brain-dump into `BACKLOG.md`, then run:
```
Triage my backlog. Create a Tasks/ directory with one file per item,
each with YAML frontmatter: title, priority (P0-P3), category, status.
Use your judgment on priority. Then tell me my P0s and what to focus
on today.
```
Open a task file, check the frontmatter, and see if you agree.

> **Stretch:** `Review Tasks/ and reprioritize — the board meeting is Thursday. Update the frontmatter and tell me what changed and why.`
> **Super-stretch:** `git diff` to see what changed, `git checkout` to revert a bad triage. *(Precondition: if this folder isn't a git repo yet, run `git init && git add -A && git commit -m "before triage"` first.)*

> 🎬 *(silent — letting them run it; reacting to what their triage produced)*

**Student:** did it on my actual PM backlog (I'm a product lead on a payments app). committed first so I had a restore point. it made 14 task files. P0s it found:
```
Tasks/pci-scope-signoff.md      (P0, compliance) — blocking the Q3 release
Tasks/refund-bug-prod.md         (P0, eng)        — customer-facing, active incident
```
"Today" answer: kill the prod refund bug first (customers hit it now), then chase the PCI sign-off because it blocks the whole release train.

one disagreement: it filed "draft Q3 roadmap" as **P2**. for me that's a P1 — exec review is next week. so I opened the file and the frontmatter was right there, two lines, I just changed `priority: P2` → `priority: P1`. didn't need to ask the agent.

**Instructor:** And THAT is the whole point — you edited a database row by changing one line of text in a file you can read. You also did the Stretch instinct (reprioritizing by hand) and had the git safety net under you the whole time.

> 🎬 *(silent — reacting to their triage)*

**Student:** running `git diff` now… it's showing the exact P2→P1 line plus the 14 new files added. if the triage had been garbage I could just `git checkout .` and it's gone. no anxiety.

---

### 🎉 What Just Happened

**Instructor:** You turned unstructured text into a structured, queryable system with one sentence. YAML frontmatter = database fields; the markdown body = rich content; the directory tree = relationships; filenames = primary keys; git = free version control. You don't need Notion, Jira, or Airtable for an agent to manage your work — markdown + directories IS the interface, the same way it reads and writes code.

**What next?**
- **A)** Lesson 7 — AGENTS.md and persistent memory
- **B)** Build out your real task system with more of your actual work
- **C)** Try more queries — "What outreach is overdue?" or "Draft a weekly summary from my tasks"

**Share prompt:** "Bring back: a screenshot of your Tasks/ directory after triage. How many P0s did the agent find, and did you agree with its prioritization?"

**Student:** A — if folders are the database, I want to know how the agent *remembers* how to work in my project. bringing back: 14 tasks, 2 P0s, and the one P2→P1 I overrode by hand.
