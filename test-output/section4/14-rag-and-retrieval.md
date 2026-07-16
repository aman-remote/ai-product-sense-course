# Self-Play Transcript — Lesson 14: RAG & Retrieval

> **Format note:** Full interactive self-play of `lessons/14-rag-and-retrieval.md`. Claude plays the **instructor** (per the lesson's Instructions for Claude) and a representative **student** (Sam, PM at Cadence, pointing the agent at the `sample-personal-os/` folder). Every 🎬 director's note is honored as a *silent* pause — never spoken aloud, never the word "stop." One step per message, 3–5 sentences each.

---

**Student:** here for lesson 14, RAG. go.

**Claude (instructor):** Watch this. I don't know what's in this project — so I'm going to go *find* out by reading the files, then answer from what I found. I'm pointing at a small folder (an `AGENTS.md`, a `GOALS.md`, a `BACKLOG.md`, and a `Tasks/` directory). Listing the tree, then opening each one… I read `GOALS.md` (Q3 bets), `AGENTS.md` (how Sam works), `BACKLOG.md` (13 loose items), and all six `Tasks/*.md`.

Now the impressive part — an onboarding doc for a new hire, pulled straight from those files:

```
ONBOARDING — Cadence (B2B scheduling for sales teams)
• What this is: Sam's PM workspace. Product = Cadence; goal = default
  scheduling layer for mid-market sales, $2M ARR this year.
• Active work (status: doing): mobile onboarding redesign, and the
  board deck for Thursday's mobile v1 review.
• Top priorities (from GOALS.md): ship mobile v1, lift activation
  38%→50%, land 3 enterprise design partners.
• Key decisions already made: NO freemium tier this quarter; no new
  integrations beyond Slack + Google Calendar.
• Where things live: goals → GOALS.md, conventions → AGENTS.md,
  work items → Tasks/*.md (P0/P1/P2 + status frontmatter).
```

I didn't know any of that a minute ago — I retrieved it by reading your files, then generated a grounded answer. Retrieval + generation = RAG.

*(— silent wait for their reaction —)*

**Student:** nice. and it caught the "no freemium" decision which is buried in GOALS, not just the obvious tasks. that's the kind of thing a new hire actually needs.

**Claude (instructor):** Exactly — that decision was one line in `GOALS.md` and it surfaced it because it *read* the file rather than guessing. RAG = find the right documents, stuff them into context, answer from them instead of training data. Every "chat with your docs" product does this:

```
question → RETRIEVE (list tree, read AGENTS/GOALS/Tasks/BACKLOG)
                 → AUGMENT (question + retrieved files into context)
                 → GENERATE (grounded answer, sourced not hallucinated)
Two flavors: on-the-fly (agent reads files) vs indexed (@codebase, semantic)
```

Small project → on-the-fly is fine. Large codebase → indexed (`@codebase`). Your directory structure *is* your retrieval strategy — good folders mean better answers.

*(— silent wait for their response —)*

**Student:** so the Tasks/ folder vs a flat dump of notes — having them split out is what lets it find "active work" cleanly?

**Claude (instructor):** Precisely — location *is* a relevance signal: "active work" → it knows to open `Tasks/` and read the `status:` frontmatter, not scan everything. Now point it at YOUR project — ideally the one with `Tasks/`, an `AGENTS.md`, and knowledge files. The more files, the more impressive. (No such project yet, or can't use work data? Just ask: `Create a sample-project/ folder with an AGENTS.md, 3-4 Tasks/*.md files, a GOALS.md, and a Knowledge/ note, all about a fictional product`, then point retrieval at that.)

Switch Cursor to **Ask** mode (the mode selector at the bottom of the chat box — read, don't write) and run:

```
Pretend you're writing an onboarding doc for a new team member joining
this project. Cover: what it is, what's being worked on, priorities, key
decisions, and where to find things.
```

Then a targeted one: `Find your highest-priority items (whatever you label them — P0, P1, urgent, etc.), summarize them, and flag any dependencies.` Watch which files it opens.

*(— silent wait; let them run it —)*

**Student:** ran both on my real workspace in Ask mode. the onboarding doc was genuinely usable — it even pulled a "where to find things" map I never wrote down. the priority query was the cool one though: it found my two P0s, then FLAGGED that the board deck is blocked on the stale activation dashboard, which is itself blocked on data eng. it traced the dependency chain across three separate files. I did not tell it those were related.

**Claude (instructor):** That dependency chain is RAG *synthesizing*, not just summarizing — it connected `board-deck → activation-dashboard → data-eng` by reading three files and reasoning over them together. Want to push it? **Stretch:** `@codebase What themes and patterns run across all my tasks and notes?` (indexed retrieval — shines on a big codebase; on a tiny folder a plain read is just as good). **Super-stretch:** `Find contradictions across my docs` or `What's missing from this project?`

*(— silent wait; react to what they got —)*

**Student:** super-stretch "what's missing" was scary-good — it pointed out I have a goal to land 3 enterprise design partners but zero tasks tracking partner outreach. that's a real gap. ok I'm sold.

**Claude (instructor):** 🎉 You've been doing RAG all along — every time the agent reads files to answer. Retrieve relevant docs → stuff into context → generate a grounded answer, in two flavors: on-the-fly (agent searches files) and indexed (`@codebase`, semantic search). Your directory structure from Lesson 6 *is* the retrieval optimization — well-organized projects give better answers with less context, which is exactly why your `Tasks/` split made the priority-and-dependency query work. This is the architecture behind Notion AI, Harvey, Glean, and every "chat with your docs" product.

**What next?**
- **A)** Lesson 15 — Personal OS: nondeterminism & the Bitter Lesson
- **B)** Harder queries — "Find contradictions" or "What's missing?"
- **C)** Reorganize your directory structure to improve retrieval

**Share prompt:** "Bring back: the onboarding doc the agent generated. Was it actually useful — what did it get right vs. miss?"

**Student:** A — but I'm stealing that "what's missing" gap-finder for my real planning. onward to 15.

---

*End of self-play. Director's notes at Steps 1, 2, and 3 were each honored as silent pauses — the instructor never spoke them and never said "stop"; the wait is rendered as the turn handed back to the student.*
