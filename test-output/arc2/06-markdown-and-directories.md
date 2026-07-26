# Self-Play Transcript — Lesson 6: Markdown & Directories → Structured Text as Interface

> **⚠️ SIMULATED — self-play QA transcript.** Claude plays BOTH roles: the **instructor** (following the lesson's "Instructions for Claude" — one step per message, STOP and wait, demo live on a sample then hand off to the student's real work) and a **student** persona reacting in good faith. Full healthy run from Step 1 through the closing. Student persona: **Marcus**, a PM who joined the cohort mid-course, on a git-tracked personal repo, comfortable in the terminal.

---

**Claude:** Watch this. I'll take a messy brain-dump and turn it into a queryable system out of nothing but text files and folders.

Creating `md-demo/BACKLOG.md` in your project:
```
- fix mobile notif bug (some users get dupes)
- P0: board demo prep Thursday
- competitor analysis on the new entrant
- write May investor update
- hire senior designer
- renew SOC2 audit paperwork
- reply to the partnerships email from Friday
- spike: can we cut onboarding to 3 steps?
- update pricing page copy
- 1:1 notes -> follow up with Dana on roadmap
```

Now I triage it. Creating a `Tasks/` dir, one `.md` per item with YAML frontmatter, then clearing BACKLOG.md. Example — `Tasks/board-demo-prep.md`:
```
---
title: Board demo prep
priority: P0
category: exec
status: todo
due: Thursday
---
Prep the deck and live demo path for Thursday's board meeting.
```

Ten files written, one per item. Let me open one and point at the `---` block — that top section between the dashes is the frontmatter: named fields a machine can filter on.

Now I query it live: **"What are my P0 tasks and what should I focus on today?"**

I just read every file in `Tasks/`, filtered by the `priority` field, and summarized:
> **P0 (1):** Board demo prep (due Thursday). **P1 that's time-sensitive:** partnerships email reply (aging since Friday), May investor update. **Focus today:** lock the board demo path first — it's the only P0 and it's dated. Then clear the partnerships reply because it's already stale.

That was a database query against a folder of markdown. No app, no database, no installs.

**STOP.** Reaction?

**Student (Marcus):** Ok the part that got me is "clearing BACKLOG.md after." So the backlog is an inbox, and triage *moves* things into structure. And the P0 query — you didn't open a tool, you just… read the folder and filtered a field. That's a SELECT WHERE priority = 'P0' with no database.

**Claude:** Exactly. Markdown is the native tongue of LLMs — fewer tokens than JSON, human-readable, structure-preserving. And location IS metadata: moving a file changes its meaning.

```
project/
├── Tasks/      ← "actionable"   (frontmatter = queryable fields)
├── Knowledge/  ← "reference"
├── Archive/    ← "done"         (move here = mark done, no edit)
└── GOALS.md    ← "what matters now"
The NAMES and LOCATIONS are the explanation. Git = version control, free.
```

Markdown + directories + git = a queryable, version-controlled database that needs zero software. This is how Claude Code's own memory works.

**STOP.**

**Student (Marcus):** The Archive insight is sneaky-good — "done" isn't a status edit, it's a `mv`. The file doesn't change, its *location* changes its meaning. I've been mentally treating folders as dumb containers this whole time.

**Claude:** Right — the directory tree is carrying meaning you'd otherwise store in a `status` column. Now do it to YOUR real work. This is the point where it stops being a demo.

**Important:** In your project, dump a real brain-dump into `BACKLOG.md` — actual tasks from your job. Then run:
```
Triage my backlog. Create a Tasks/ directory with one file per item, each with
YAML frontmatter: title, priority (P0-P3), category, status. Use your judgment
on priority. Then tell me my P0s and what to focus on today.
```
Open a task file, check the frontmatter, and see if you agree with the priorities.

One precondition before the git stretch: if this folder isn't a git repo yet, run `git init` and `git add -A && git commit -m "before triage"` first — otherwise `git checkout` has nothing to revert to.

**STOP.** Run it and tell me what your triage produced.

**Student (Marcus):** It's already a git repo, so I committed first: `git add -A && git commit -m "before triage"`. Then dumped ~12 real items into `BACKLOG.md` and ran the prompt.

It made `Tasks/` with 12 files. P0s it picked:
```
- pen-test-remediation.md   (P0, security)
- enterprise-deal-redlines.md (P0, sales)
```
And it flagged my "ship search v2" as P1, which I'd have called P0. When I opened `Tasks/ship-search-v2.md` the frontmatter said `priority: P1` with a body note: "no hard third-party deadline found in the item text, deprioritized vs. the dated security and contract items." Which is… actually a defensible call. It deprioritized it because *I* didn't write a deadline, not because it's unimportant.

**Claude:** That disagreement is the most useful thing that just happened — the frontmatter made the agent's reasoning *inspectable*, so you can see it inferred priority from "is there a deadline in the text." Want to push it with the stretch?

**Student (Marcus):** Yeah:
```
Review Tasks/ and reprioritize — the board meeting is Thursday. Update the
frontmatter and tell me what changed and why.
```
It bumped `board-prep.md` to P0 and dropped `pen-test-remediation.md` to P1, explaining the board demo is now the nearest hard date. Then super-stretch — `git diff`:
```
-priority: P1
+priority: P0
...
-priority: P0
+priority: P1
```
I can see the *exact* two-field swap it made. And `git checkout Tasks/board-prep.md` reverted just that one. That's genuinely wild — I have undo on my todo list and a full audit trail of why each priority moved, for free.

**Claude:** 🎉 **What just happened:** You turned unstructured text into a structured, queryable system with one sentence. YAML frontmatter = database fields; the markdown body = rich content; the directory tree = relationships; filenames = primary keys; git = free version control. You don't need Notion, Jira, or Airtable for an agent to manage your work — markdown + directories IS the interface, the same way it reads and writes code.

**What next?**
- **A)** Lesson 7 — AGENTS.md and persistent memory
- **B)** Build out your real task system with more of your actual work
- **C)** Try more queries — "What outreach is overdue?" or "Draft a weekly summary from my tasks"

**Share prompt:** "Bring back: a screenshot of your Tasks/ directory after triage. How many P0s did the agent find, and did you agree with its prioritization?"

**Student (Marcus):** Two P0s, and I disagreed on exactly one — which turned out to be a deadline I never wrote down, so the fix was on me, not the agent. Going with A, but I'm keeping this `Tasks/` folder. This is the first "task system" I've ever set up that I think I'll actually keep using, precisely because there's nothing to maintain.

---

### Self-play QA notes (out of character)
- **Magic moment landed:** Student named the SQL analogy ("SELECT WHERE priority='P0' with no database") unprompted, and the Archive-as-`mv` insight clicked hard.
- **Disagreement was a feature, not a bug:** The agent's P1-vs-P0 split surfaced *why* (no deadline in the item text), and the inspectable frontmatter let the student adjudicate. This is the lesson working as designed — don't "fix" the agent to always agree.
- **Git precondition guard worked:** Student was already in a repo and committed before triage, so `git checkout` had a restore point. The lesson's inline precondition note is load-bearing — keep it; a cold folder would have made `git checkout` destructive.
- **Casing watch:** This lesson references `GOALS.md` (correct). Cross-lesson bug noted in SYNTHETIC-USER-TEST.md is L12/L18 using `Goals.md` — not triggered here, but flag stays open for the arc-3/arc-5 runs.
- **Privacy note:** Student used real work tasks with no hesitation here; a locked-down/confidential-data persona (Marcus's other mode) would want the `sample-personal-os/` fallback. This lesson doesn't *require* it because triage works fine on a throwaway 12-item dump.
