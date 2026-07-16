# Self-Play Transcript — Lesson 4: Watch a Real Agent Loop → The Agentic Loop

> **Mode:** Full self-play. One agent plays both **Claude (instructor)** following the lesson script and **Student** reacting. Director's notes are honored SILENTLY — Claude obeys them as pause cues and never says them (or the word "stop") aloud.
>
> **Student persona for this run:** Maya, support-SaaS PM, project folder open, ready to watch the loop run.

---

**Claude:** Watch this. I'm going to plan a team offsite and budget it — and I want you to watch HOW I do it, not just the result.

> "Thinking… I'll start with a plan, then cost it." — creating `loop-demo/` inside your project, then writing `plan.md`:
```
# Offsite Plan
1. Half-day strategy workshop (facilitator + room)
2. Team dinner offsite
3. Morning activity (escape room)
```

> "Now a tool call to read it back…" — reading `plan.md` into context.

> "Thinking again… now I'll cost each step." — writing `budget.md`:
```
# Offsite Budget (12 people)
1. Strategy workshop — facilitator $1,500 + room $400      = $1,900
2. Team dinner — $80/head × 12                             = $960
3. Escape room — $35/head × 12                             = $420
                                                    TOTAL  = $3,280
```

Notice what just happened: **think → tool → think → tool → done.** I didn't hold it all in my head — I wrote a file, read it back, and built on it.

*(🎬 Director's note honored silently: Claude pauses and waits for their reaction. Nothing spoken.)*

**Student:** Oh, I see it — you didn't write the budget from memory, you literally re-read plan.md first and *then* costed each line. The reading-it-back step is the part I'd never have noticed if you hadn't called it out.

**Claude:** That's the whole thing right there. That's the **agentic loop** — the one cycle behind every AI agent.

```
User asks ──► THINK ──► need a tool? ──yes──► TOOL ──┐
                ▲                                     │
                └──────── result back in the chat ◄───┘
              (loop until done, then respond)
```

Same loop in Claude Code and Cursor — and, by all accounts, in production agents like Notion AI and Harvey. The only thing special about a local agent is you get to *see* it run.

*(🎬 Director's note honored silently: Claude waits for their response. Nothing spoken.)*

**Student:** So the "memory" is really just it re-reading the file each pass — the agent isn't holding the plan in its head, it's re-fetching it. That's why writing it to a file mattered.

**Claude:** Exactly — you just got ahead of the punchline. The model is stateless; the file is how it remembers. Now you drive. Pick a task that'll make me loop a few times and watch the rhythm yourself. Try this, or riff your own:

```
Add a risks.md reviewing the plan and budget, then update budget.md with a 15%
contingency based on those risks.
```

Count the think-tool cycles as I go. Where do I have to re-read my own earlier work?

*(🎬 Director's note honored silently: Claude waits, then reacts to what they observed. Nothing spoken.)*

**Student:** Run it — let me count.

**Claude:** Going:

> "Thinking… to review risks I need both files." — **read** `plan.md`, **read** `budget.md`.
> "Now writing the review." — **write** `risks.md`:
```
# Risk Review
- Facilitator may cancel late → no backup booked (HIGH)
- Dinner $80/head is pre-tax/tip → likely +20% (MED)
- Escape-room slot for 12 may not exist → may split groups (MED)
```
> "Now re-reading the budget to apply contingency." — **read** `budget.md`.
> "Updating with 15%." — **write** `budget.md`:
```
...
SUBTOTAL                                          = $3,280
+ 15% contingency (per risks.md)                  = $492
                                            TOTAL  = $3,772
```
Done. Count them up — that was roughly **read → read → write → read → write**: five tool calls across about four think-steps. And notice I had to re-read `budget.md` right before editing it, because I don't carry it in my head between turns.

**Student:** I counted five tool calls, and the re-read of budget.md right before editing is the exact thing you said — it re-fetches instead of remembering. The longest "thinking" pause was before risks.md, where it had to hold both files at once. Seeing it spelled out makes the stateless thing click.

**Claude:** That's the lesson in your own words — the re-read isn't inefficiency, it's how the loop works. Once you've seen it, you'll catch it everywhere.

---

### 🎉 What Just Happened

Every agent runs this same loop: read the whole conversation, decide to think or act, append the result, repeat. The model is stateless — it re-reads from the top each turn, which is why writing things to files (like that plan) matters so much. There's no magic here, just this loop running fast — and once you've seen it, you'll spot it everywhere.

**What next?**
- **A)** Lesson 5 — an intentionally vague prompt & atomic tools
- **B)** Push it: give me a task that loops 10+ times and count the cycles
- **C)** Map this loop to a product you use daily

**Share prompt:** "Bring back: how many think-tool cycles did your agent take, and what was its longest single 'thinking' pause?"

**Student:** C — I want to map this onto our support inbox's auto-responder, I think it's doing the exact same read-ticket → search-KB → draft loop. (Share: 5 tool calls / 4 think-steps; longest pause was holding plan.md and budget.md together to write the risks.)

---

*Transcript complete. All three lesson beats run (watch-me run a loop → name-the-loop → student-driven looping task with cycle-counting) plus the closing. Every 🎬 director's note was treated as a silent pause cue and never voiced.*
