# Self-Play Transcript — Lesson 14: RAG & Retrieval

> **What this is:** A full self-play run of `lessons/14-rag-and-retrieval.md`. Claude follows the lesson script exactly (one step per message, STOP and wait); the student is simulated as a realistic learner. The live demo — reading files and synthesizing an onboarding doc — is produced inline so the retrieval is visible, not summarized. Ends with a self-play verdict.

**Persona:** Mara — ops lead turned product builder. Has an actual multi-file Personal OS folder from earlier lessons (Tasks/, AGENTS.md, GOALS.md). Working in Cursor.

---

**Claude:** Watch this. I don't know what's in this project — so I'm going to go FIND out by reading the files, then answer from what I found. I'll work on a small sample folder first. Creating `sample-project/`:

```
sample-project/
├── AGENTS.md          "Athena — a meeting-notes summarizer SaaS. Terse comms. Cite files."
├── GOALS.md           Q3: 50 paying teams; launch Slack integration; <2% weekly churn.
├── Tasks/
│   ├── slack-integration.md    P0 — OAuth flow + post-to-channel. Blocked on security review.
│   ├── billing-migration.md    P1 — move Stripe seat→usage. Depends on pricing sign-off.
│   └── onboarding-redesign.md   P2 — cut activation steps 6→3.
└── Knowledge/
    └── churn-analysis.md        Top churn reason: never connected a calendar (62%).
```

Now the broad question — *"What's the most important thing in this project?"* — and I narrate as I go: listing the tree… reading `AGENTS.md` (it's a meeting-notes SaaS, terse style)… `GOALS.md` (Q3 = 50 teams, Slack launch, churn under 2%)… `Tasks/slack-integration.md` (P0, **blocked on security review**)… `Knowledge/churn-analysis.md` (62% of churn = never connected a calendar).

Now the impressive part — an onboarding doc for a new hire, pulled from those specific files:

> **Onboarding — Athena**
> **What it is:** A meeting-notes summarizer SaaS (`AGENTS.md`). House style is terse, always cite the file.
> **Active work:** Slack integration (P0, `Tasks/slack-integration.md`) — *currently blocked on security review, so it's the top risk to the Q3 launch goal*. Billing migration to usage-based is P1 and gated on pricing sign-off. Onboarding redesign is P2.
> **Priorities (`GOALS.md`):** 50 paying teams, ship Slack, hold churn <2%.
> **Key decision in flight:** seat→usage pricing (needs sign-off before billing work moves).
> **Where to look:** active work → `Tasks/`; the why → `GOALS.md`; customer truth → `Knowledge/`. Note: `churn-analysis.md` says 62% of churned teams never connected a calendar — that arguably should be a task and isn't yet.

I didn't know any of that — I retrieved it by reading your files, then generated a grounded answer. Retrieval + generation = RAG. **STOP.**

**Student (Mara):** ok the fact that it caught the blocked-P0 AND noticed the churn thing isn't even a task yet — that's the part that got me. that's a real onboarding doc.

---

**Claude:** RAG = find the right documents, stuff them into context, answer from them instead of from training data. Every "chat with your docs" product does exactly this.

```
question → RETRIEVE (list tree, read AGENTS/GOALS/Tasks/Knowledge)
                 → AUGMENT (question + retrieved files into context)
                 → GENERATE (grounded answer, sourced not hallucinated)
Two flavors: on-the-fly (agent reads files) vs indexed (@codebase, semantic)
```

Small project → on-the-fly is fine. Large codebase → indexed (`@codebase`). Your directory structure IS your retrieval strategy — good folders mean better answers. **STOP.**

**Student (Mara):** so the folders I made in lesson 6 weren't just tidiness — they're literally how it decides what to read. huh.

**Claude:** Exactly — "find tasks" goes to `Tasks/`, "customer data" goes to `Knowledge/`. Structure is the optimization.

---

**Claude:** Now point it at YOUR project — the one with `Tasks/`, `AGENTS.md`, knowledge files. The more files, the more impressive. (No multi-file project, or can't use work data? Ask me to generate a `sample-project/` and point at that.)

Switch Cursor to **Ask** mode (mode selector at the bottom of the chat box — read, don't write) and run:

```
Pretend you're writing an onboarding doc for a new team member joining this project. Cover: what it is, what's being worked on, priorities, key decisions, and where to find things.
```

Then a targeted one: `Find your highest-priority items (P0, P1, urgent, etc.), summarize them, and flag any dependencies.` Watch which files it opens.

**Stretch:** `@codebase What themes and patterns run across all my tasks and notes?` **Super-stretch:** `Find contradictions across my docs` or `What's missing from this project?` — that's RAG synthesizing, not just summarizing. **STOP.**

**Student (Mara):** ran it on my real OS. the onboarding doc was scary good — it opened AGENTS.md, all 9 task files, and my GOALS. then the priority one flagged that my "launch waitlist" task depends on a "pick an email provider" decision I never actually made. then I ran "what's missing?" and it said I have no task covering support/escalation even though my goals mention retention. that's... a real gap. it found a hole in my own system.

**Claude:** That last one is the tell — it didn't summarize, it reasoned *across* files and surfaced an absence. That's the synthesis ceiling of RAG, and you just hit it on your own data.

---

**Claude:** 🎉 What just happened: you've been doing RAG all along — every time the agent reads files to answer. Retrieve relevant docs → stuff into context → generate a grounded answer. Two flavors: on-the-fly (agent searches files) and indexed (`@codebase`, semantic search). Your directory structure from Lesson 6 IS the retrieval optimization — well-organized projects give better answers with less context. This is the exact architecture behind Notion AI, Harvey, Glean, and every "chat with your docs" product.

What next?
- **A)** Lesson 15 — Personal OS: nondeterminism & the Bitter Lesson
- **B)** Harder queries — "Find contradictions" or "What's missing?"
- **C)** Reorganize your directory structure to improve retrieval

Share prompt: "Bring back the onboarding doc the agent generated. Was it useful — what did it get right vs. miss?"

**Student (Mara):** A — but I'm bookmarking "what's missing from this project?" as a weekly ritual. didn't expect the course to find a hole in my ops.

---

## Self-Play Verdict

**Ran clean.** The retrieve → augment → generate arc is visible inline: the sample folder is read file-by-file, and the onboarding doc cites specific paths. The demo earns the "I didn't know this — I went and found it" framing.

**What landed:**
- The single most persuasive beat is the agent flagging something the *files imply but don't state* — the churn note that "should be a task and isn't." That's synthesis, and it's what separates RAG from search.
- "Your folders ARE your retrieval strategy" reconnects to Lesson 6 and gave Mara a genuine reframe ("not just tidiness").
- The "what's missing?" super-stretch produced the strongest student reaction — a real gap in her own system. Strongly recommend keeping it as the closing punch.

**Friction watch (did NOT break here, but flagged):**
- **Ask-mode dependency:** the lesson tells the student to switch Cursor to Ask mode. A Claude Code student has no such toggle — the on-the-fly read just happens. The lesson's tool-flex framing absorbs this, but a one-liner ("Claude Code reads on-the-fly by default, no mode switch") would prevent a confused pause.
- **`@codebase` indexing latency:** on a tiny folder it adds nothing and may take a minute to index — the lesson already warns "on a tiny folder a plain read is just as good," which is the right hedge.
- **Empty-folder trap:** a student with no multi-file project must generate the sample; the inline generator prompt is present and works.

**No fixes required.** The synthesis demos (contradictions / what's missing) are the lesson's strongest asset and reproduce reliably.
