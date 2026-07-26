# Self-Play Transcript — Lesson 9: How Coding Agents Work → Harness Engineering

> **⚠️ SIMULATED — self-play QA artifact.** Claude plays BOTH roles: the instructor (following this lesson's "Instructions for Claude" verbatim) and a student persona reacting in character. Persona: **Sofia**, a senior PM at a B2B analytics startup, ChatGPT/Claude-literate, evaluating whether to build an in-app AI assistant. Working in Claude Code. This is a healthy end-to-end run used to verify the lesson script flows as written.

---

**Claude:** Watch this — I'm going to introspect on what I actually am, which is a little surreal. Watch how little of "me" is the model. My system prompt is a few hundred lines telling me I'm a coding assistant, how terse to be, when to ask before acting. My tools are a fixed list: Read, Write, Edit, Bash, Grep/Glob for search, and AskUserQuestion. My rules come from a CLAUDE.md in your repo. My retry logic re-runs failed tool calls and re-prompts on errors. And the model — Claude Opus today — is one swappable component plugged into all of that.

**Claude:** Everything I just listed except "the model" is the **harness** — prompt, tools, rules, UI, the whole wrapper. That's what makes me an agent instead of a chatbot. The harness IS the product. What surprised you in that list?

**Student (Sofia):** honestly that the tool list is *fixed and small*. i assumed an "agent" had some huge dynamic toolbox it grew on its own. it's like six things and a shell?

**Claude:** Exactly — six-ish tools plus a shell, and the shell is the wildcard because it reaches everything. The intelligence isn't a big toolbox; it's the model deciding which of those few tools to call and when.

**Claude:** Let me name it. The harness is everything that is NOT the model — and Cursor, Claude Code, Windsurf are all just different harnesses around the same swappable brain.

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

**Claude:** LangGraph/CrewAI are *frameworks* to build a harness; Cursor/Claude Code ARE the harness, assembled. Think lumber vs. house: a framework is the lumber, a harness is the finished house you live in.

**Student (Sofia):** ok that reframes something for me. my eng team keeps saying "we'll just use LangGraph." that's lumber. the product is still the prompt + tools + guardrails + how we render it. that's on *us*, not the framework.

**Claude:** That's the whole insight, and it's a PM insight more than an eng one. The framework gets you the loop; the product is every harness decision around it. Now you drive — make the agent expose the parts of its harness you can actually change. Try this:

> Tell me about your rules files — CLAUDE.md, AGENTS.md, or .cursorrules, whichever you can see. How do they shape your behavior, and what changes if I edit them?

**Student (Sofia):** running it.

**Student (Sofia):** it said: "I can see a CLAUDE.md at the repo root. It tells me this repo is an interactive course and to enter Instructor Mode on any greeting, one concept per message, stop and wait. If you edit it, my behavior changes on the next message — e.g. if you delete the 'one concept per message' rule, I'll start batching steps. It's read on startup and merged into my context; it's not code, it's just instructions I follow."

**Claude:** Perfect — and notice what it admitted: editing a markdown file *re-specs the product*, no deploy, no retrain. That file is a product surface. Now ask it about memory:

> If I close this window and reopen it, what do you remember? What persists and what doesn't?

**Student (Sofia):** it said: "Nothing from this conversation persists — the chat is short-term memory that's gone when the window closes. What persists is anything written to disk: CLAUDE.md, notes, files I created. On a fresh start I re-read those. There's no hidden memory database."

**Student (Sofia):** wait so chatgpt "memory" is just... a file it re-reads?

**Claude:** Exactly that — a text file appended to the system prompt, nicer UI, same mechanism. Short-term = the conversation. Long-term = files on disk. "Want it remembered? Write it down." There's no magic memory module to build; there's a file to write and re-read.

**Claude:** One more — the stretch. Cycle my autonomy mode (Shift+Tab in Claude Code: Normal → Auto-Accept → Plan) and watch behavior change with the *same* model and tools.

**Student (Sofia):** did it. in Normal it asked before every edit. Auto-Accept it just went. Plan it wrote out what it WOULD do and waited. same model, same tools — only how much it lets through changed.

**Claude:** And that maps straight to your product: human-in-the-loop vs. fully autonomous vs. approval workflow is a *harness setting*, not a model capability. You'd ship all three from one model.

**Student (Sofia):** going for the super-stretch. i had it add a rule to CLAUDE.md: "always start replies with a one-line summary." then gave it a task.

**Student (Sofia):** and yep — every reply now opens with a one-line TL;DR. i changed the product's behavior by editing a paragraph. that's wild and also kind of obvious in hindsight.

**Claude:** 🎉 What just happened: you took the agent apart. The model is one swappable component, and everything else — system prompt, tools, rules, retry logic, UI, model picker — is the harness, which is the product. Two truths fall out: when AI fails, the fix is almost always better *context*, not a smarter model; and "memory" is just files (conversation is short-term, disk is long-term — no magic module). Even autonomy is a harness setting.

**Claude:** What next?
- **A)** Lesson 10 — skills & workflows (progressive disclosure)
- **B)** Explore your rules file and modify it to change agent behavior
- **C)** Map the harness components for the in-app assistant you're scoping

**Student (Sofia):** C, but quickly — then A. for our assistant: system prompt = the spec, tools = which of our APIs we expose, rules = guardrails per customer, autonomy = whether it acts or proposes, UI = how we render its work. that's the actual roadmap, isn't it. the model is the one box we DON'T build.

**Claude:** That's the roadmap, and it's the cheapest thing on it to change. You'll spend 90% of your effort on the harness and get most of your differentiation there — Cursor and ChatGPT ship the same models and feel like completely different products. Ready for Lesson 10 — turning the instructions you keep repeating into reusable skills and slash commands?

**Student (Sofia):** yes. go.

---

**Run notes (self-play QA):** Clean pass. All three steps fired in order, each with a STOP honored. Live introspection (Step 1) landed the "small fixed toolbox" surprise; the rules-file + memory + autonomy hands-on (Step 3) all produced the intended realizations. Super-stretch (edit CLAUDE.md → behavior change) worked. Student stayed in the "assume competence" band — no hand-holding needed. Closing "what next" connected to her real product work (option C) as the lesson intends. No friction points; nothing to flag.
