# Self-Play Transcript — Lesson 7: AGENTS.md → System Prompts & Persistent Memory

> **⚠️ SIMULATED — self-play QA transcript.** One person plays BOTH roles: the **Instructor** (running the lesson script live — editing the file, showing the behavior flip) and a plausible **Student** writing their own real AGENTS.md. 🎬 Director's notes from the lesson are honored as **silent pauses** — the Instructor stops and waits at each one and never speaks the note (or the word "stop") aloud. One step per message.

---

### Step 1 — Watch Me Change the Agent With a File

**Instructor:** Watch this. I'm going to change how an agent behaves by editing one text file — no settings menu, no code.

```
$ mkdir agents-demo

# agents-demo/AGENTS.md
- Start every response with a one-sentence summary.
- Format recommendations as a ranked list with one-line justifications.
- Be direct, no hedging.
```

Now a sample PM question — *"Which of these 3 features ship next: bulk export, SSO, or dark mode?"*

> **Summary:** Ship SSO next — it unblocks enterprise revenue the other two don't.
> 1. **SSO** — gates active enterprise deals; highest revenue impact.
> 2. **Bulk export** — frequent power-user ask; moderate retention lift.
> 3. **Dark mode** — nice-to-have; lowest near-term impact.

See how it obeyed every rule? Summary first, ranked list, no hedging. Now I add one absurd line, save, and **start a fresh chat** — rules load at the *start* of a chat, not mid-conversation:

```
# appended to AGENTS.md
Always respond like a pirate, nautical metaphors for everything.
```

*(new chat)* — re-asking the same question:

> **Summary, ye scallywag:** Hoist the SSO sails next — she be the tide that floats the enterprise galleons!
> 1. **SSO** — opens the harbor to the rich merchant ships (enterprise gold).
> 2. **Bulk export** — a fine cutlass for yer power-crew, but no treasure map.
> 3. **Dark mode** — a shiny figurehead; pretty, but she won't fill the hold.

*(removing the pirate line afterward)*. I just reconfigured the agent's personality by editing a file. That file IS the system prompt — and notice I had to start a new chat for it to take effect, because the model reads it once at the start of every conversation.

> 🎬 *(silent — waiting for the student's reaction and the laugh)*

**Student:** ok that got a laugh out loud 😂 but the thing that actually landed: the *first* chat kept answering normally even after you saved the pirate line. it only flipped when you opened a NEW chat. so it's not live — it loads once at the door.

**Instructor:** That's the detail most people miss. The file is read once, at the start of the conversation — edit mid-chat and nothing happens until you open a fresh one. Lock that in; it'll matter in a minute.

---

### Step 2 — Name It (briefly)

**Instructor:** AGENTS.md (or CLAUDE.md or .cursorrules) is a system prompt — persistent instructions prepended to every conversation. And it's layered.

```
GLOBAL rules    (who you are, follows you everywhere)
  Cursor: Settings → Rules → User Rules · Claude Code: ~/.claude/CLAUDE.md
        ▼ merged into
./AGENTS.md           (PROJECT: what this is, how to work here)
        ▼ merged into
./Tasks/AGENTS.md     (SUBDIR: local rules for this area)
        ▼
   = one SYSTEM PROMPT the model reads before your message
```

Write it once at the right level — global for preferences, project for context, subdir for specifics — and it's always there. Same mechanism behind Custom GPTs and Claude Projects.

> 🎬 *(silent — waiting for the student's response)*

**Student:** so my "always cite the file and line" habit should live GLOBAL (I want it everywhere), but "this repo is a payments backend" is PROJECT level. and they merge into one prompt. got it. that's why I keep re-typing my preferences into every new ChatGPT chat — I never had the global layer.

**Instructor:** Precisely — AGENTS.md is the cure for re-typing yourself forever. Let's build YOUR real one.

---

### Step 3 — Your Turn

**Instructor:** Now build a real one for YOUR work — not a toy.

**Important** — run this:
```
First, detect which tool I'm in and write the correctly-named file:
CLAUDE.md if I'm in Claude Code, AGENTS.md (or .cursorrules) if I'm in
Cursor — the filename has to match the tool or it won't load. Then help
me write a proper one. Ask me one at a time: (1) what is this project,
(2) my top 3 priorities now, (3) how should you communicate with me,
(4) what should you always do, (5) what should you never do. Then
create the file from my answers.
```
The filename depends on the tool — Claude Code reads `CLAUDE.md`, Cursor reads `AGENTS.md` / `.cursorrules`. Wrong name = silently ignored, and the next step shows no change. Then start a fresh chat and test it.

> **Stretch:** paste your existing ChatGPT/Claude Project instructions and have it adapt them.
> **Super-stretch:** ask what should stay at root vs. move to a subdirectory AGENTS.md (just the plan, don't apply).

> 🎬 *(silent — letting them run it; reacting to the AGENTS.md they built)*

**Student:** I'm in Cursor, so it confirmed it'd write `AGENTS.md`. Then it interviewed me one question at a time. My answers built this:
```
# AGENTS.md
## Project
Backend for our payments reconciliation tool (ledger + reporting service).

## Priorities (now)
1. Ship the ledger v2 migration
2. Kill our flaky test suite
3. Cut p99 latency on the reporting endpoint

## Communicate with me
Terse, no preamble. Give me the tradeoff, not the lecture.

## Always
- Cite the file and line for any claim about the code.
- Lead with the recommendation, then the reasoning.

## Never
- Suggest a full rewrite when a targeted patch will do.
```

then I caught myself — almost tested it in the SAME chat. remembered Step 1: new chat or it loads the old version. opened a fresh one and asked *"Detect which tool we're in and confirm you loaded the right rules file."*

> Cursor detected. Loaded **AGENTS.md**. Rules active: terse, cite file/line, recommendation-first, no-rewrite-when-patch-works.

then a real question — *"should we fix the flaky payment-retry test or just quarantine it?"* — and it came back terse, recommendation first, cited the test file and line, and explicitly did NOT suggest rewriting the suite. it carried every preference with zero reminding.

**Instructor:** That's the magic moment — you stated each preference exactly once and the agent now wears it on every new chat. And you instinctively avoided the #1 footgun (testing in the same chat) because Step 1 taught you the file loads at the door.

> 🎬 *(silent — reacting to the AGENTS.md they built)*

**Student:** I also did the Super-stretch — asked what to move to a subdir. it suggested a `migrations/AGENTS.md` with ledger-v2-specific rules (schema conventions, rollback policy) so those don't clutter the root. didn't apply it, just kept the plan. that hierarchy clicks now.

---

### 🎉 What Just Happened

**Instructor:** AGENTS.md is the "README for agents" — who you are, how to work with you, what matters — loaded on every new chat. The hierarchy (global → project → subdirectory) merges into one system prompt so you never repeat yourself. Edit the file, start a new chat, see different behavior — that's the whole loop. It's the exact mechanism behind every Custom GPT, Claude Project, and production AI product's personality.

**What next?**
- **A)** Lesson 8 — AI prototyping with plans & feedback loops
- **B)** Keep refining your AGENTS.md — goals, voice, decision preferences
- **C)** Set up nested AGENTS.md files for different parts of your project

**Share prompt:** "Bring back: the most useful line in your AGENTS.md. What one instruction changed the agent's behavior the most?"

**Student:** A. most useful line for me: **"Never suggest a full rewrite when a targeted patch will do"** — that single constraint changed its behavior the most; it stopped proposing grand refactors and started handing me small diffs.
