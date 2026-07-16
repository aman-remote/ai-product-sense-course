# Self-Play Transcript — Lesson 9: How Coding Agents Work → Harness Engineering

> **⚠️ SIMULATED self-play.** A full straight-through run of the lesson as scripted. The 🎬 director's notes are honored as SILENT — Claude never says them aloud and never says the word "stop"; they only mark where Claude pauses and waits. Student persona: **Tomas**, a PM in Cursor evaluating an internal copilot, working against the repo's `sample-personal-os/`.

---

**Student:** lesson 9, ready

**Claude:** Watch this — I'm going to introspect on what I actually am, which is a little surreal. Watch how little of "me" is the model. My **system prompt** sets my role and tone; my **tools** are Read, Write, Edit, Bash, Search, AskUser, plus any MCP servers you've wired in; my **rules** come from a CLAUDE.md / AGENTS.md / .cursorrules and the permission settings; and there's **retry and error handling** wrapping every tool call. The model itself — the reasoning brain — is just one component I could swap for another.

Everything I just listed except "the model" is the **harness** — prompt, tools, rules, UI, the whole wrapper. That's what makes me an agent instead of a chatbot. The harness IS the product.

*(🎬 silently waits for Tomas's reaction)*

**Student:** huh. so when our internal copilot "feels dumber" than cursor it's probably not the model, it's all that wrapper stuff?

**Claude:** Exactly — and that's the whole reframe. You're very likely running a similar model under the hood; the gap is the harness: which tools it can call, how its rules are written, how it handles a failed call, how much context it injects. When AI underperforms, the fix is almost always better *context* in the harness, not a smarter model.

The harness is everything that is NOT the model — and Cursor, Claude Code, Windsurf are all just different harnesses around the same swappable brain.

```
        THE HARNESS  (= the product)
 ┌──────────────────────────────────────┐
 │ system prompt · tool definitions      │
 │ rules/guardrails · retry & errors     │
 │ model picker · UI / rendering         │
 │  ┌────────────────────────────────┐   │
 │  │  THE MODEL (one swappable part)│   │
 │  └────────────────────────────────┘   │
 └──────────────────────────────────────┘
```

LangGraph/CrewAI are *frameworks* to build a harness; Cursor/Claude Code ARE the harness, assembled. Think lumber vs. house: a framework is the lumber, a harness is the finished house you live in.

*(🎬 silently waits for Tomas's response)*

**Student:** ok the lumber/house thing clicks. our team keeps debating "should we build on langgraph" — that's choosing to mill our own lumber instead of moving into a house

**Claude:** That's the exact tradeoff, said better than most eng leads say it. Frameworks give you control and a build cost; a harness gives you a finished product you mostly configure. Now you drive — make the agent expose the parts of its harness you can actually change.

**Your turn — paste into your agent:**
```
Tell me about your rules files — CLAUDE.md, AGENTS.md, or .cursorrules,
whichever you can see. How do they shape your behavior, and what changes
if I edit them?
```

**Important:** then ask about memory: `If I close this window and reopen it, what do you remember? What persists and what doesn't?`

*(🎬 silently lets Tomas run it, will react to what he observed)*

**Student:** ran the first one against the sample-personal-os folder. it found AGENTS.md and said its rules are: prioritize by impact on activation, be direct no hedging, ranked lists with one-line justifications, start every reply with a one-sentence summary, and read GOALS.md before prioritizing. then it said if i edit those lines its behavior changes on the next turn — no restart needed.

**Claude:** That's the harness laid bare — five English sentences in a file are steering every answer, and you can rewrite any of them in ten seconds. Notice it even named the `/standup` workflow defined at the bottom of that same AGENTS.md. Now the memory question — what did it say persists?

**Student:** it said the conversation is short-term and vanishes when i close the window, but anything written to disk — AGENTS.md, GOALS.md, the Tasks/ files — is long-term and gets re-read on startup. "there's no memory database, just files i read."

**Claude:** That's the punchline of the whole lesson: "memory" is just files. The conversation is RAM; the disk is the hard drive. ChatGPT's "memory" feature is the same trick — a text file quietly appended to the system prompt, nicer UI. Want me to remember something? Write it down.

If you've got a minute, try the **Stretch**: cycle the autonomy modes in Cursor (Agent / Plan / Ask) and watch behavior change with the *same* model and tools — autonomy is a harness setting, not a model feature.

*(🎬 silently lets him run it, will react)*

**Student:** did it. Ask mode just answers and won't touch files, Plan mode proposes a plan and waits, Agent mode just goes. same model the whole time. wild that "how bold is the agent" is literally a dropdown.

**Claude:** That dropdown is the human-in-the-loop dial every production agent ships — approve-every-action, propose-then-approve, or fully autonomous. Same loop, the harness just decides how much it lets through. You've now touched all three knobs: rules (files), memory (files), autonomy (a setting).

🎉 **What just happened:** You took the agent apart: the model is one swappable component, and everything else — system prompt, tools, rules, retry logic, UI, model picker — is the harness, which is the product. Two truths fall out: when AI fails, the fix is almost always better *context*, not a smarter model; and "memory" is just files (the conversation is short-term, disk is long-term — there's no magic memory module). Even autonomy is a harness setting, not a model feature.

**What next?**
- **A)** Lesson 10 — skills & workflows (progressive disclosure)
- **B)** Explore your rules file and modify it to change agent behavior
- **C)** Map the harness components for an AI product you're building or evaluating

**Share prompt:** "Bring back: what did your agent say when you asked it to describe itself? What part of the harness surprised you most?"

**Student:** C — i want to map our internal copilot's harness against cursor's and find where we're losing. and honestly the thing that surprised me is "memory = files." we've been scoping a vector-DB memory project that might just be a markdown file.

**Claude:** Then C is the highest-leverage place to point this next. Quick frame for the map: list your copilot's tools vs. Cursor's, its rules source, its retry behavior, and what it persists between sessions — the gaps almost always sit in tools and rules, not the model. And hold that memory insight: prove the markdown-file version first; reach for a vector DB only when retrieval over a large corpus actually demands it. Want me to draft the harness-comparison table to start?
