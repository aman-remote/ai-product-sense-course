# Self-Play Transcript — Lesson 17: Subagents & Multi-Agent Systems → Context Segregation

> **What this is:** A full simulated run of `lessons/17-multi-agent-context-segregation.md`. "Claude" plays the instructor exactly as scripted; "Student" is a synthetic learner (here: a Cursor user, PM on a B2B analytics product). The 🎬 director's notes are honored as **SILENT** — the instructor pauses where they say to, but never voices them or the word "stop." One step per message, short messages, demo-then-hand-over.

---

**Claude:** Watch this. "Multi-agent system" is the buzziest term in AI, and I'm going to take all the magic out of it in about ten seconds.

```
An "agent" is just a chat thread.
Two agents working together =
  (a) one thread "hits enter" on another (calls it like a tool), OR
  (b) Thread 1 writes files → Thread 2 reads them

Even Anthropic's definition reduces to:
  "a shared filesystem across chat threads."
```

That's it. No swarm intelligence, no hive mind — separate context windows, shared files. Which is exactly how you've worked all course: you wrote files, new sessions read them.

**Student:** wait, that's genuinely it? i've seen "multi-agent orchestration" pitched like it's some emergent new capability. you're saying it's just... two chats and a folder?

**Claude:** Pretty much — two chats and a folder. The "orchestration" is just deciding who writes which files and who reads them, and when one thread kicks off another. A subagent is a specialist you configure once, so you stop re-explaining context every session. The reason it works is context segregation.

```
WHY SUBAGENTS:
  1. No repeating yourself  — it already knows your voice/rules
  2. Consistent outputs     — same rules every time
  3. Cleaner context        — loads ONLY what it needs (a writer
                              doesn't carry your codebase)
  4. Shareable              — commit to the repo, whole team gets it
```

A bloated context window degrades quality — remember context rot from Lesson 13. Subagents give each task a clean room.

**Student:** ok the "clean room" framing clicks. so the email-writer never even sees my SQL or the codebase — it only loads the writing stuff. that's why it stays sharp.

**Claude:** Exactly — it carries only what its job needs, nothing else. Now you build your own specialists and feel the difference directly. You're in Cursor, so your agents live in `.cursor/agents/`.

First it needs a couple of writing samples to learn from. If you don't have a `voice-samples/` folder yet, make one now — paste 2-3 emails or messages you've actually written into a file, or ask the agent to create the folder with a few example notes. Then run:

```
I want a subagent to help me write emails in my voice. Read my voice-samples/
for context. Create the agent in .cursor/agents/email-writer.md
```
```
Create a "formal-writer" agent that writes professional, longer emails, more like
an executive. Save to .cursor/agents/formal-writer.md
```
```
Draft an email to my manager pushing a deadline back one week — first with
email-writer, then with formal-writer. Show me both.
```

If you finish fast: **Stretch** — wire two subagents together, one drafts and another reviews. **Super-stretch** — design the full subagent team you'd want for your real job: what does each one know that the others shouldn't?

**Student:** ok i dropped three real Slack messages into voice-samples/. ran all three. here's what i got back —

email-writer:
> Hey — need to bump the dashboard launch a week. Found a data-freshness bug in the ingest job and I'd rather ship it right than ship it Friday. New target: the 24th. Yell if that's a problem.

formal-writer:
> Hi [Manager], I wanted to flag a one-week adjustment to the analytics dashboard timeline. During final QA we identified a data-freshness issue in the ingestion pipeline that warrants resolution prior to launch. I'm proposing a revised target of the 24th and am happy to walk through the tradeoffs. Best, —

lol the first one is SO me. the second one sounds like a different person wrote it. same request, same model.

**Claude:** That's the whole lesson in two drafts — same model, two different clean rooms, two sets of instructions, two voices.

```
                ┌─────────────────────┐
   "draft the   │ email-writer.md      │ ─▶ terse, you
    email" ─────┤  (loads voice-       │
                │   samples only)      │
                └─────────────────────┘
                ┌─────────────────────┐
           └───▶│ formal-writer.md     │ ─▶ executive, formal
                │  (loads exec rules)  │
                └─────────────────────┘
```

Two clearly different drafts from one request — same model, different clean rooms, different instructions. That's context segregation: "correlated vs uncorrelated context window" is just fancy for "same chat thread vs fresh chat thread." Decision rule going forward: explicit trigger → slash command; agent-recognized → skill; specialized delegated work → subagent. "Agent teams" and "swarms" are just your Personal OS with more named specialists reading and writing the same folders.

**What next?**
- **A)** Lesson 18 — Slice Open Any Product + Evals (product strategy)
- **B)** Go deeper: wire two subagents together (one drafts, one reviews)
- **C)** Apply it: design the subagent team you'd want for your real job

**Share prompt:** "Bring back: which two specialist subagents would you build for your actual work, and what would each one know that the other shouldn't?"

**Student:** B, let's wire the reviewer. and honestly for my real job i'd want a "release-notes writer" that only knows our changelog + voice, and a "stakeholder-update writer" that knows exec priorities but NOT the engineering detail — so it can't leak half-finished features into a board update.

**Claude:** That's a sharp team design — and notice your instinct for *what to withhold* from the stakeholder-update agent is exactly the point. The board-update specialist staying ignorant of in-flight eng detail isn't a limitation, it's the feature: clean context means it can't leak what it never loaded. Let's wire the reviewer now — I'll have email-writer produce a draft, then a fresh `reviewer.md` agent critique it against your voice samples and hand back edits. Paste me the email you want to run it on.

---

*Director's notes in the source lesson (Steps 1, 2, 3) were observed silently: the instructor paused for the student's reaction after each beat and never spoke the notes or the word "stop." Tool path matched the student's tool (Cursor → `.cursor/agents/`), never routing them into Claude Code.*
