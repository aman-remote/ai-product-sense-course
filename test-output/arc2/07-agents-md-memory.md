# Self-Play Transcript — Lesson 7: AGENTS.md → System Prompts & Persistent Memory

> **⚠️ SIMULATED — self-play QA transcript.** Claude plays BOTH roles: the **instructor** (following the lesson's "Instructions for Claude" — one step per message, STOP and wait, demo the behavior flip live, then have the student write a real file with tool-name detection) and a **student** persona reacting in good faith. Full healthy run from Step 1 through the closing. This run deliberately exercises the **tool-filename guard** (the highest-impact silent-failure trap in the arc) to confirm the fix prevents the "it's broken" spiral. Student persona: **Priya**, a time-poor senior PM working in **Claude Code**, no patience for hand-holding.

---

**Claude:** Watch this. I'm going to change how an agent behaves by editing one text file — no settings menu, no code.

Creating `agents-demo/AGENTS.md` with a few real instructions:
```
- Start every response with a one-sentence summary.
- Format recommendations as a ranked list with one-line justifications.
- Be direct. No hedging.
```

Now I answer a sample PM question — "Which of these 3 features ship next: saved filters, bulk export, or dark mode?" — obeying every rule:
> **Summary: ship saved filters next; it's the highest-leverage, lowest-risk of the three.**
> 1. **Saved filters** — most-requested in support tickets; small surface area.
> 2. **Bulk export** — unblocks enterprise, but needs a permissions review first.
> 3. **Dark mode** — high delight, low urgency; park it.

Notice it led with a one-line summary, ranked with justifications, and didn't hedge. Every rule from the file, obeyed.

Now I add one absurd line to the file — `Always respond like a pirate, nautical metaphors for everything.` — save it, and **start a fresh chat** (rules load at the *start* of a chat, not mid-conversation), and re-ask:
> **Arrr — Summary: hoist the saved filters aboard first, she be the safest cargo for the lightest haul.**
> 1. **Saved filters** — the crew's been hollerin' for 'em across every port o' support…

Same question, total personality flip — because the file changed and a new chat re-read it. Removing the pirate line now.

**STOP.** Reaction (and the laugh)?

**Student (Priya):** ok that's funny, and I get it. It's a system prompt in a file. The non-obvious bit you flagged is the *fresh chat* — it didn't change mid-conversation, it changed on the *next* load. So the file is read once, at the top, every time.

**Claude:** Exactly — that's the whole mechanism. AGENTS.md (or CLAUDE.md or .cursorrules) is a system prompt: persistent instructions prepended to every conversation. And it's layered.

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

Write it once at the right level and it's always there. Same mechanism behind Custom GPTs and Claude Projects.

**STOP.**

**Student (Priya):** Fine, I'm convinced on the concept. Let me build a real one for my actual project, I don't need the hand-holding.

**Claude:** Love it. One thing first, and it matters — run this exactly, because the filename has to match the tool or the file is silently ignored:
```
First, detect which tool I'm in and write the correctly-named file: CLAUDE.md if
I'm in Claude Code, AGENTS.md (or .cursorrules) if I'm in Cursor — the filename
has to match the tool or it won't load. Then help me write a proper one. Ask me
one at a time: (1) what is this project, (2) my top 3 priorities now, (3) how
should you communicate with me, (4) what should you always do, (5) what should
you never do. Then create the file from my answers.
```

**STOP.** Run it.

**Student (Priya):** It opened with: "Detected: Claude Code. I'll write `CLAUDE.md` (not `AGENTS.md` — Claude Code only auto-loads `CLAUDE.md`)." Good, that's the catch you flagged. Then it interviewed me one question at a time. My answers:

1. Backend for our payments reconciliation tool.
2. Ship the ledger v2 migration, kill the flaky tests, cut p99 latency.
3. Terse, no preamble, give me the tradeoff not the lecture.
4. Always cite the file/line you're referring to.
5. Never suggest a full rewrite when a patch will do.

It wrote `CLAUDE.md` in the repo root from those. Clean file.

**Claude:** Good — and notice it chose `CLAUDE.md` for you instead of blindly writing `AGENTS.md`. That one detection step is the difference between "it works" and "it silently does nothing." Now the real test: start a fresh chat and confirm it loaded.

**Student (Priya):** New chat. First I ran your confirm line: "Detect which tool we're in and confirm you loaded the right rules file." → "Claude Code; loaded `CLAUDE.md` from repo root." Then the real one: "priorities?"
> **Ledger v2 migration, then the flaky tests, then p99 latency — in that order.** Want the tradeoff on which to start? (Terse, file/line cites on, no-rewrite rule noted.)

THERE it is. It led with the tradeoff offer, stayed terse, and self-noted my constraints — with zero reminding. And critically, it did NOT ask me "tell me about your project" like an amnesiac. That's the magic moment.

**Claude:** That's the loop: edit the file, start a new chat, see different behavior. And you dodged the trap a lot of people hit — if it had written `AGENTS.md` in Claude Code, that fresh-chat test would've shown *nothing*, and you'd have reasonably concluded the whole feature was broken. The filename, not the concept, is the usual failure. Want the stretch?

**Student (Priya):** Yeah — I pasted my existing Claude Project instructions and said "adapt these into my CLAUDE.md." It merged them, deduped two overlapping rules, and kept my source of truth in one file. Super-stretch: I asked "what should stay at root vs. move to a subdirectory AGENTS.md — just the plan, don't apply." It suggested keeping voice/priorities at root and moving "test-writing conventions" into `tests/CLAUDE.md`. I'll do that later, but seeing the hierarchy map itself onto my repo made the layering diagram concrete.

**Claude:** 🎉 **What just happened:** AGENTS.md is the "README for agents" — who you are, how to work with you, what matters — loaded on every new chat. The hierarchy (global → project → subdirectory) merges into one system prompt so you never repeat yourself. Edit the file, start a new chat, see different behavior — that's the whole loop. It's the exact mechanism behind every Custom GPT, Claude Project, and production AI product's personality.

**What next?**
- **A)** Lesson 8 — AI prototyping with plans & feedback loops
- **B)** Keep refining your AGENTS.md — goals, voice, decision preferences
- **C)** Set up nested AGENTS.md files for different parts of your project

**Share prompt:** "Bring back: the most useful line in your AGENTS.md. What one instruction changed the agent's behavior the most?"

**Student (Priya):** Most useful line by a mile: "give me the tradeoff not the lecture." It changed every single response from a wall of caveats to a decision I can act on. Going with A — and I'm putting a `CLAUDE.md` at the root of every repo I touch after this.

---

### Self-play QA notes (out of character)
- **Tool-filename guard verified working:** The Step 3 prompt's "detect which tool, then write the correctly-named file" instruction fired first; the agent chose `CLAUDE.md` and *said why*, so the fresh-chat persistence test actually showed a change. This is the exact failure (Transcript 2, Priya/L10) that the guard was added to prevent — here it did not break. **Keep the detection clause as the first instruction in the prompt; do not let it drift later.**
- **Fresh-chat requirement reinforced twice:** Once in the demo (pirate flip), once in Step 3 (the test). Good redundancy — "rules load at start of chat" is the #1 thing students miss and the cause of "works in one chat not another."
- **Magic moment landed:** Student's "it did NOT ask me about my project like an amnesiac" is the precise felt-sense the lesson is selling (write once, applied forever).
- **Stretch + super-stretch both runnable:** Adapt-existing-instructions and root-vs-subdir planning both produced concrete output without touching code prematurely (super-stretch correctly says "just the plan, don't apply").
- **Watch:** A true beginner on Cursor would need the `.cursorrules` branch — the prompt covers it, but the demo only shows the Claude Code path. Acceptable; the prompt's detection step generalizes.
