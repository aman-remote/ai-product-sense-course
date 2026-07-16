# Self-Play Transcript — Lesson 13: Context Engineering & Context Rot

> **Format note:** This is a full interactive self-play of `lessons/13-context-engineering.md`. Claude plays the **instructor** (following the lesson's Instructions for Claude) and a representative **student** (Sam, PM at Cadence, working in their Personal OS folder). Every 🎬 director's note is honored as a *silent* pause — never spoken aloud, never the word "stop" — rendered as the instructor handing the turn back and waiting. One step per message, 3–5 sentences each.

---

**Student:** ok, lesson 13. ready when you are.

**Claude (instructor):** Watch this. I'm going to write a short strategy memo, analyze it cold for sharp results — then deliberately flood my own context and re-run the *exact same* analysis on the *exact same* doc. I'm creating `context-demo/strategy.md` now:

```
# Cadence — Activation vs. Mobile v1 (memo)
We have one quarter and two big bets competing for the same eng hours.
Mobile v1 is what the board is watching; activation (38%→50%) is what
actually grows ARR. The onboarding redesign serves BOTH, but only if we
ship the mobile flow first. Tempo just raised and is going down-market.
Open question: do we slip mobile v1 two weeks to land the activation fix,
or ship mobile thin and patch activation after?
```

Cold analysis — *the 3 most important decisions, each with the tradeoff and my pick:*
1. **Sequence mobile v1 vs. activation** — tradeoff: board optics vs. real ARR growth. Pick: ship mobile v1 *thin* on time, because the onboarding redesign rides on the mobile flow existing at all.
2. **Respond to Tempo now or ignore** — tradeoff: reactive roadmap churn vs. losing the down-market narrative. Pick: ignore for the quarter; one competitive slide in the board deck, no roadmap change.
3. **Two-week slip decision** — tradeoff: a cleaner activation launch vs. a missed board commitment. Pick: don't slip; patch activation in the first week post-launch.

See how specific that is? Every pick is grounded in a line of the doc.

*(— the instructor pauses here, waiting for the reaction; the director's note to wait is honored silently —)*

**Student:** yep, that's sharp. it's clearly reading the actual memo — the "onboarding rides on mobile" point is straight from the text.

**Claude (instructor):** Now watch me fill the window. Same thread, no new doc — I'll just ramble: draft a Tempo teardown, revise it twice, brainstorm six freemium pricing tiers, compare two board-deck outlines, spin up a hiring plan for the mobile engineer… (six tangents later) … now I re-run the **exact same** prompt:

```
"investing in mobile is important. activation matters too. there are
tradeoffs to weigh. you should consider board expectations and also
growth. a phased approach could work. competitors are a factor to
monitor. align with stakeholders before deciding."
```

Same prompt, same doc, worse output — vaguer, repetitive, generic, no longer quoting the memo. That's **context rot**: the window filled with conversation history and the signal of your actual doc drowned.

*(— silent wait for their reaction —)*

**Student:** oof, yeah. the second one didn't even mention the two-week slip or the onboarding dependency. it just got mushy.

**Claude (instructor):** Right — the context window is just a growing list of strings. Every turn adds to it, nothing is removed, so your real document gets diluted by everything stacked after it. Here's the shape of what you just saw:

```
FRESH:  [system][your memo][question]  ~~~ room to think ~~~   → SHARP
FULL:   [system][memo][q1][a1][q2][a2][draft][revision][q3]... → GENERIC
        signal drowns in noise as the list only grows ▲
```

As Jared Zoneraich of PromptLayer puts it: "When your context gets full, the model gets stupid." Context engineering is just finding the smallest set of high-signal tokens for the task.

*(— silent wait for their response —)*

**Student:** got it. the model isn't "remembering" the memo, it's re-reading the whole pile every turn and the memo is now 1 line out of 30.

**Claude (instructor):** Exactly — you nailed the mechanic. Now you feel it on your own work. Make a file in your project — in Cursor click the new-file icon (or `Cmd/Ctrl+N`), name it `work-context.md`, and paste in a real doc (a spec, strategy memo, meeting notes). No doc handy? Ask me to generate a sample. Then run:

```
@work-context.md Based on this, what are the 3 most important decisions to
make? Give the key tradeoff and your recommendation for each.
```

The `@` pulls the file into context. Note how sharp it is — then ask 5+ deep follow-ups in the *same* chat and re-run the exact prompt. **Stretch:** open a fresh chat, paste the original prompt, confirm quality snaps back. **Super-stretch:** count how many deep turns it takes before *your* doc starts degrading.

*(— silent wait; let them run it —)*

**Student:** did it on my real Q3 planning doc. first pass was great — named the three live decisions with the actual tradeoffs. then I went deep: asked it to expand each one, war-game Tempo, draft three messaging angles, redo the headcount math twice. re-ran the prompt — and yeah, turn 7 it started going generic, dropped the specific dollar figures, started hedging. fresh chat with the original prompt? snapped right back to crisp. so about 6–7 deep turns before MY doc rotted.

**Claude (instructor):** 🎉 That's the whole thing in your hands. The context window is the model's entire working memory for one request, and it only grows — so signal-to-noise falls as the conversation piles up. Rules of thumb: brainstorming, fill it up; coding, stay under ~50% and start fresh chats often; critical accuracy, keep it under ~25%, one doc one question. Fresh chats are free, and your AGENTS.md preserves context across them — so resetting costs you nothing. Context engineering, deciding *what* the model sees and *when*, is arguably the most important AI product skill right now.

**What next?**
- **A)** Lesson 14 — RAG & retrieval (asking the agent about your files)
- **B)** Practice: run the same task at three different context budgets and compare
- **C)** Map your own daily tasks to a context budget (brainstorm / build / critical)

**Share prompt:** "Bring back: a before/after. What did the agent produce with fresh context vs. a full window — how different was the quality?"

**Student:** A. that "6–7 turns and my own doc rots" number is going to stick with me. let's do RAG.

---

*End of self-play. Director's notes at Steps 1, 2, and 3 were each honored as silent pauses — the instructor never spoke them and never said "stop"; the wait is rendered as the turn handed back to the student.*
