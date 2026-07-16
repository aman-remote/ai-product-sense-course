# Self-Play Transcript — Lesson 8: AI Prototyping → Plans & Feedback Loops

> **⚠️ SIMULATED — self-play QA transcript.** One person plays BOTH roles: the **Instructor** (prototyping live so the student SEES plan mode and a feedback loop happen) and a plausible **Student** driving on their own idea. 🎬 Director's notes from the lesson are honored as **silent pauses** — the Instructor stops and waits at each one and never speaks the note (or the word "stop") aloud. One step per message.

---

### Step 1 — Watch Me Plan Before I Build

**Instructor:** Watch this. I'm going to prototype a tiny app — a tip splitter — but I want you to watch what I do BEFORE I write a single line of code.

*(Plan mode on — asking myself the clarifying questions one at a time, out loud)*

> - Split evenly, or weight by what each person ordered? → **Even split, with an optional custom number of people.**
> - Tip as a percentage or a flat amount? → **Percentage, with 15/18/20% quick buttons + a custom field.**
> - Round up per person? → **Yes, optional "round up to nearest dollar."**

Now I write the spec to disk — **without touching any app file yet**:

```
# plan.md
## Tip Splitter — spec
Inputs: bill amount, party size, tip % (preset 15/18/20 or custom), round-up toggle
Outputs: tip total, grand total, per-person amount
UI: single page, big number inputs, three preset tip buttons
Logic: perPerson = ceil?( (bill * (1+tip/100)) / people )
Non-goals: no itemized splitting, no persistence, no backend
```

See that? I interviewed the spec out, wrote it to a *file*, and didn't touch code yet. When this chat gets compacted or I start fresh tomorrow, the plan's still on disk. That's the whole trick — Plan mode is just "ask questions, then save the spec to a file."

> 🎬 *(silent — waiting for the student's reaction)*

**Student:** so "Plan mode" produced... a markdown file. that's the artifact. I keep imagining it's some special reasoning engine but the durable output is literally `plan.md` sitting on disk that any future session can re-read.

**Instructor:** That's the demystification. The mode is a convenience wrapper; the *file* is the thing that survives. Hold that thought — there's a second primitive coming.

---

### Step 2 — Name It (briefly)

**Instructor:** Two primitives make long-horizon agents work — and you just saw the first.

```
Plans are DURABLE, chat is EPHEMERAL:
  Session 1 ──writes──▶ plan.md ──reads──▶ Session 2
                                  (picks up exactly where it left off)

Feedback loops make agents SELF-SUFFICIENT:
  write → SEE RESULT → correct → SEE RESULT → done
  (eyes = screenshots, terminal output, console + server logs, tests)
```

Lovable/Bolt felt like painting blindfolded because agents got *write* access but not *read* — they couldn't see their own output. Give an agent eyes and it self-corrects. There's no magic to Plan mode either — it's just saving a text file you could write yourself. "It's not the AI, it's the plumbing."

> 🎬 *(silent — waiting for the student's response)*

**Student:** "painting blindfolded" — yes, that's exactly why the early app-builders frustrated me. they'd confidently generate something broken and have no idea it was broken because they never *looked* at the result. so the fix isn't a smarter model, it's giving it eyes.

**Instructor:** That's the whole lesson in one sentence. Eyes before brains. Now you drive — and you'll close your own loop.

---

### Step 3 — Your Turn

**Instructor:** Now you drive. Pick a simple utility you'd actually find useful or funny — a DJ looper, a meal planner, a rent-vs-buy calculator. It does NOT need to be well-specified. We're going to riff.

**Important** — put your agent in Plan mode (Shift+Tab in Claude Code; mode selector at the bottom of the chat box in Cursor) and describe it — voice/dictation encouraged:
```
Build [your thing] using wiredjs (a hand-drawn-sketch-style UI library)
and the Gloria Hallelujah font. Ask me questions one at a time if you
need to.
```
Then close the loop yourself:
```
Run it and tell me if it works: read the terminal/console output, or
open the HTML file in my browser and tell me what you see. If anything
is broken, fix it and check again.
```

> **Stretch:** add a real test or wire in server logs, then watch it run longer unattended.
> **Super-stretch:** `Where did you save the plan? Show me the file.` — confirm it's just text.

> 🎬 *(silent — letting them run it; reacting to what they observed)*

**Student:** I went with a **rent-vs-buy calculator** (housing decision I'm actually chewing on). Put Cursor in Plan mode, gave it the wiredjs + Gloria Hallelujah prompt. It interviewed me one question at a time:
> - Time horizon in years? → **7**
> - Include home appreciation %? → **yes, 3%/yr default, editable**
> - Account for rent increases? → **yes, 4%/yr default**

It wrote `rent-vs-buy-plan.md`, THEN built `index.html`. Hand-drawn sketchy UI, the handwriting font — looks like a napkin doodle, kind of perfect for a back-of-envelope calc.

then the feedback-loop prompt. it opened the file and read the console:
> Console error: `Uncaught ReferenceError: wired is not defined` — the wiredjs `<script>` loaded after the code that used it.

it SAW its own error, moved the script tag into `<head>`, reloaded, re-read the console:
> No errors. Inputs render, "Buy wins by ~$18,400 over 7 years" updates live on change.

it fixed itself because it could *see* the broken result. I didn't debug anything.

**Instructor:** THAT is the feedback loop in the flesh — write → see the console error → correct → see it pass → done. No bigger model, just eyes on the output. And the sketch UI made a dry calculator fun to poke at.

> 🎬 *(silent — reacting to what they observed)*

**Student:** also did the Super-stretch — asked "where's the plan?" and it printed `rent-vs-buy-plan.md` and `cat`-ed it. just text on disk, exactly like your tip-splitter spec. and the Stretch: I had it add a tiny assertion that per-year totals never go negative, then it ran longer on its own tweaking defaults without me babysitting.

---

### 🎉 What Just Happened

**Instructor:** Long-horizon agents work because of two things: plans written to files that survive compaction and new sessions, and feedback loops that let an agent see its own output and self-correct. This isn't a coding trick — Anthropic's Agent SDK uses the same pattern (an initializer agent sets up the environment, a coding agent makes incremental progress leaving clean artifacts each session). 90% planning, 10% coding — alignment and memory were always the bottleneck, not typing code.

**What next?**
- **A)** Lesson 9 — how coding agents work (harness engineering)
- **B)** Go deeper: add more feedback loops (tests, logs) and watch it run longer unattended
- **C)** Apply it: map the plan + feedback loop for an AI feature you're building at work

**Share prompt:** "Bring back: what feedback loop would your product need to give an AI agent so it could close its own loop instead of guessing?"

**Student:** C — I want to map this onto our product. For us the feedback loop would be: let the agent **read the reconciliation report it just generated and diff it against the source ledger** — right now it writes a result and can't check itself, which is exactly the blindfold you described. That's the loop we're missing.
