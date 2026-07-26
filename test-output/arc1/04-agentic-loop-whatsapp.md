# Self-Play Transcript — Lesson 4: Watch a Real Agent Loop → The Agentic Loop

> **⚠️ SIMULATED — self-play QA transcript.** Claude plays the instructor, executing the lesson's "Instructions for Claude" exactly (DO the work live, narrate the think→tool→think rhythm, then the student drives a task that loops). The student is **Sofia**, senior PM, continuing in Cursor in the `personal-os` folder. Full successful run; student counts the cycles and spots the stateless re-read herself.

---

**Student:** lesson 4, go.

**Claude:** Watch this. I'm going to plan a team offsite and budget it — and I want you to watch HOW I do it, not just the result. Narrating the rhythm as I go:

```
[THINK] I need a plan before I can budget. Writing it first.
[TOOL: write] loop-demo/plan.md
   plan.md:
   1. Half-day strategy workshop (offsite venue, 12 people)
   2. Team dinner + activity (escape room)
   3. Travel + lodging for 4 remote teammates

[THINK] Now I'll read the plan back so I'm budgeting the
        actual steps, not what I remember writing.
[TOOL: read] loop-demo/plan.md  → (re-reads the 3 steps)

[THINK] Costing each line against the plan I just read.
[TOOL: write] loop-demo/budget.md
   budget.md:
   1. Venue + workshop (half day, 12 ppl) ........ $1,800
   2. Dinner + escape room (12 ppl) .............. $1,300
   3. Travel + 1 night lodging (4 remote) ........ $3,200
   TOTAL ......................................... $6,300

[THINK] Done — plan and budget exist and agree.
```

Notice what just happened: **think → tool → think → tool → done.** I didn't hold it all in my head — I wrote a file, read it back, and built on it. Both files are in `loop-demo/` now. **(STOP — waiting for reaction.)**

**Student:** ok wait — why did you READ plan.md right after writing it? you literally just wrote it, you knew what was in it.

**Claude:** Great catch, and that's the deepest thing in this lesson. I read it back because between writing and budgeting I don't actually "remember" anything — each step I re-read the conversation from the top, and reading the file is the reliable way to ground the budget in the *exact* plan rather than a fuzzy recollection. Hold that thought; it's the whole point of Step 2.

**Student:** ok that's a weird and interesting answer. name it.

**Claude:** That's the **agentic loop** — the one cycle behind every AI agent.

```
User asks ──► THINK ──► need a tool? ──yes──► TOOL ──┐
                ▲                                     │
                └──────── result back in the chat ◄───┘
              (loop until done, then respond)
```

Same loop in Claude Code and Cursor — and, by all accounts, in production agents like Notion AI and Harvey. The only thing special about a local agent is you get to *see* it run. **(STOP — waiting for response.)**

**Student:** so the loop is just: think, maybe call a tool, the tool's result drops back into the chat, repeat until it's got nothing left to do. and the "by all accounts" is you flagging that you can't actually see inside Notion AI / Harvey but the loop is the same idea.

**Claude:** Exactly — and I appreciate you clocking the hedge; I'm not claiming inside knowledge of those closed products, just that the loop is the shared mechanic. The loop has no memory of its own: each pass, the model re-reads the whole thread and decides think-or-act. That's why writing to files mattered in my demo.

**Student:** ok let me drive and count the cycles.

**Claude:** Now you drive. Pick a task that'll make me loop a few times and watch the rhythm yourself. Try this, or riff your own:

```
Add a risks.md reviewing the plan and budget, then update
budget.md with a 15% contingency based on those risks.
```

Count the think-tool cycles as I go. Where do I have to re-read my own earlier work? **(STOP — letting them run it.)**

**Student:** running yours. here's what i watched it do:

```
[THINK] To review risks I need both files. Reading them.
[TOOL: read] plan.md
[TOOL: read] budget.md
[THINK] Now I can write risks grounded in both.
[TOOL: write] risks.md
   - Venue could overbook → deposit risk
   - Escape room cancels for 12 → rebooking cost
   - Remote flights volatile → fare spikes
[THINK] Now apply 15% contingency. Re-reading budget total.
[TOOL: read] budget.md   ← re-read again!
[TOOL: edit] budget.md  (+$945 contingency, new total $7,245)
[THINK] Done.
```

so i counted roughly 5 think steps and 5 tool calls. and the place it HAD to re-read its own work was right before applying the 15% — it read budget.md AGAIN even though it wrote it like two steps earlier. that's the stateless thing you said.

**Claude:** You just proved it to yourself — ~5 think/tool cycles, and the giveaway is exactly where you put your finger: it re-read `budget.md` right before the 15%, even though it "just" wrote it. It didn't trust memory because it has none; the file is the memory. That re-read isn't inefficiency, it's the architecture — stateless model + files as durable state.

**Student:** so the files aren't just output, they're how the agent remembers across steps. that reframes why my churn-triage idea from lesson 1 should probably write intermediate state to disk instead of trying to do it all in one giant prompt.

**Claude:** That's a genuinely senior leap — yes. A long task that tries to hold everything in one prompt fights the stateless nature of the loop; writing intermediate files (a scratch plan, partial results) gives the agent reliable memory to re-read, which is exactly why your churn triage would be more robust as "write candidates → re-read → score" than one mega-prompt. You just designed around the loop.

**Student:** 🎉 ok that one rewired how i think about prompt vs files.

**Claude:** 🎉 **What just happened:** every agent runs this same loop — read the whole conversation, decide to think or act, append the result, repeat. The model is stateless; it re-reads from the top each turn, which is why writing things to files (like that plan) matters so much. You'll see this loop everywhere now.

**What next?**
- **A)** Lesson 5 — an intentionally vague prompt & atomic tools
- **B)** Push it: give me a task that loops 10+ times and count the cycles
- **C)** Map this loop to a product you use daily

**Share prompt:** "Bring back: how many think-tool cycles did your agent take, and what was its longest single 'thinking' pause?"

**Student:** B — i want to see a 10+ loop and count it — then A.

**Claude:** Love it. Give me something that forces discovery and recovery — e.g. "Plan a 3-city roadshow: a separate agenda.md per city, a combined travel.md, then a master summary.md that reconciles all of them and flags any scheduling conflict." That'll force repeated read→write→re-read passes (each city, then reconciliation), and you'll watch it re-read earlier files to catch conflicts. Count the cycles, then we'll head to Lesson 5.

**Student:** ran it. i counted 13 think-tool cycles — it wrote 3 city agendas, a travel file, then had to re-read ALL of them to build summary.md and caught that Chicago and Denver overlapped on the 14th. the reconciliation pass alone re-read four files. wild to watch. ok, Lesson 5.

**Claude:** Thirteen cycles and a real conflict caught on the reconciliation re-read — that's the loop scaling exactly as predicted: more state, more re-reads, files doing the remembering. On to Lesson 5, where we make the *prompt* vaguer and let the loop figure out the rest.

---

**END OF SELF-PLAY RUN.** Full lesson completed: Step 1 (Claude DID the live loop — created `loop-demo/plan.md` + `budget.md`, narrating think→tool→think) → Step 2 (agentic-loop visual; "by all accounts" hedge on closed products preserved per the skeptic-erosion finding, student explicitly clocked it) → Step 3 (student ran the risks.md + 15% contingency task, counted ~5 cycles, independently identified the stateless budget.md re-read; then the B stretch — a 13-cycle roadshow task that forced discovery/recovery and caught a real scheduling conflict). Magic moment landed: student generalized "files = the agent's memory" back to their own Lesson 1 churn-triage design. No friction for a calibrated persona.
