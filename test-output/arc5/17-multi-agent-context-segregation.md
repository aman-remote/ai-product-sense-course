# Self-Play Transcript — Lesson 17: Subagents & Multi-Agent Systems → Context Segregation

> **SIMULATED — self-play QA run.** Claude plays BOTH roles: the **instructor** (following the lesson's "Instructions for Claude" verbatim) and a **synthetic student**. This is a full, successful walk-through of every step to the magic moment — a reference for how the lesson lands when nothing breaks. Persona: **Sofia**, a senior PM on a B2B analytics product, working in Cursor, ChatGPT/Claude-literate, has a `voice-samples/` folder from an earlier lesson.

---

**Student:** ok lesson 17. i keep seeing "multi-agent systems" everywhere on linkedin and honestly it sounds like hype. go.

**Claude:** Watch this. "Multi-agent system" is the buzziest term in AI, and I'm going to take all the magic out of it in ten seconds.

```
An "agent" is just a chat thread.
Two agents working together =
  (a) one thread "hits enter" on another (calls it like a tool), OR
  (b) Thread 1 writes files → Thread 2 reads them

Even Anthropic's definition reduces to:
  "a shared filesystem across chat threads."
```

That's it. No swarm intelligence, no hive mind. Separate context windows, shared files — which is exactly how you've worked all course: you wrote files, new sessions read them.

**Student:** huh. ok that's deflating in a good way. so all the "agent swarm orchestration" content is just... folders and new tabs? i genuinely thought there was some emergent coordination thing happening.

**Claude:** Nope — separate context windows, shared files. A subagent is a specialist you configure once, so you stop re-explaining context every session. The reason it works is context segregation:

```
WHY SUBAGENTS:
  1. No repeating yourself  — it already knows your voice/rules
  2. Consistent outputs     — same rules every time
  3. Cleaner context        — loads ONLY what it needs (a writer
                              doesn't carry your codebase)
  4. Shareable              — commit to the repo, whole team gets it
```

A bloated context window degrades quality — remember context rot from Lesson 13. Subagents give each task a clean room.

**Student:** right, the context rot thing. so the writer agent isn't dragging my whole codebase around in its head every time it drafts an email. makes sense. what do i actually do.

**Claude:** Now you build your own specialists and feel the difference directly. You're in Cursor, so agents live in `.cursor/agents/`. You've already got a `voice-samples/` folder, so let's point a writer at it. Paste this in:

```
I want a subagent to help me write emails in my voice. Read my voice-samples/
for context. Create the agent in .cursor/agents/email-writer.md
```

**Student:** done. it read three of my samples and wrote the file. it pulled out stuff like "short sentences, opens with the ask, no 'I hope this finds you well', uses dashes a lot." that's... eerily me. here's the frontmatter it made:

```
---
name: email-writer
description: Drafts emails in Sofia's voice — direct, short, ask-first.
---
You write emails the way Sofia writes them. Rules pulled from voice-samples/:
- Lead with the ask or the decision in sentence one.
- Short sentences. One idea each. Em-dashes over semicolons.
- No "I hope this finds you well." No corporate preamble.
- Warm but brief sign-off. Often just "— Sofia".
```

**Claude:** That's the fingerprint, caught from three real samples. Now make a contrast agent so you can feel the segregation — a totally different personality, same task later:

```
Create a "formal-writer" agent that writes professional, longer emails, more like
an executive. Save to .cursor/agents/formal-writer.md
```

**Student:** made it. this one's the opposite — "full sentences, measured tone, context before the ask, formal close." two agents now sitting in `.cursor/agents/`.

**Claude:** Two clean rooms, two different sets of instructions. Now run the SAME request through both and watch them diverge:

```
Draft an email to my manager pushing a deadline back one week — first with
email-writer, then with formal-writer. Show me both.
```

**Student:** ok wow. these are really different.

email-writer:
> Subject: Pushing the dashboard launch a week
> Quick heads up — I need to move the v2 dashboard launch to the 24th. The
> data pipeline migration ate two days we didn't plan for. Everything else is
> on track. Shout if that's a problem.
> — Sofia

formal-writer:
> Subject: Request to Adjust the Dashboard v2 Launch Timeline
> Hi [Manager], I wanted to flag a timing adjustment on the v2 dashboard. During
> implementation we encountered an unplanned data-pipeline migration that
> consumed roughly two additional days of engineering effort. To preserve quality,
> I'd like to move the launch date to the 24th. All remaining workstreams remain on
> schedule, and I'm happy to walk through the details. Best regards, Sofia

same request, same model, same deadline — and they don't even sound like the same person wrote them.

**Claude:** That's context segregation. "Correlated vs uncorrelated context window" is just fancy for "same chat thread vs fresh chat thread." Same model, two clean rooms, two sets of instructions, two voices. Want the stretch — wire them together so one drafts and the other reviews?

**Student:** yeah let's do the stretch. that's the part i'd actually use.

**Claude:** Add a reviewer that never writes, only critiques against your voice rules:

```
Create a "voice-reviewer" agent in .cursor/agents/ that takes a draft and checks it
against my voice-samples/ — flags anything that sounds off-brand, too formal, or
buries the ask. It edits nothing; it only returns a punch list.
```

Then chain them:

```
Have email-writer draft a note declining a vendor demo, then have voice-reviewer
critique it. Show me the draft and the punch list.
```

**Student:** the reviewer came back with: "Line 2 buries the ask under a thank-you — move the no up. 'At this time' is corporate filler, cut it. Otherwise on-voice." that's a real editing pass from a separate agent that only knows my voice rules and nothing else. it didn't get distracted by anything because it literally has nothing else in its context.

**Claude:** 🎉 Exactly that. Two clearly different drafts plus a focused critique — same model, different clean rooms, different instructions. Decision rule going forward: explicit trigger → slash command; agent-recognized → skill; specialized delegated work → subagent. "Agent teams" and "swarms" are just your Personal OS with more named specialists reading and writing the same folders. No hive mind — just folders and fresh context windows.

What next?
- **A)** Lesson 18 — Slice Open Any Product + Evals (product strategy)
- **B)** Go deeper: you've wired two; design a 3rd reviewer for tone-by-audience
- **C)** Apply it: design the full subagent team for your real job

**Student:** i'll take A next. but quick — the super-stretch about designing my whole team. for my job i'd want exactly two: a "voice-writer" that knows how i talk and nothing about our roadmap, and a "spec-reviewer" that knows our PRD conventions and acceptance-criteria format but nothing about my personal voice. the whole point is they DON'T share context — i don't want roadmap politics leaking into a customer email, and i don't want my casual voice leaking into a formal acceptance-criteria doc.

**Claude:** That's the lesson, fully internalized — the value isn't what each one knows, it's what you deliberately keep OUT of each one's context. Clean rooms by design. Onward to 18.

---

**Where it landed:** Student deflated the buzzword in Step 1, felt the segregation directly when the same request produced two distinctly-voiced drafts, completed the stretch (draft→review chain), and articulated the super-stretch unprompted — naming context *exclusion* as the real design lever. Full successful run, no friction.

**Self-play note (QA):** Clean path throughout. The Cursor-path branch (`.cursor/agents/`) was selected correctly per the lesson's tool-detection instruction; no Claude Code `/agents` confusion. Magic moment ("two voices, one request") landed on the diverging drafts exactly as designed.
