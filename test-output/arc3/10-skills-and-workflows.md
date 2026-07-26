# Self-Play Transcript — Lesson 10: Skills & Workflows → Progressive Disclosure

> **⚠️ SIMULATED — self-play QA artifact.** Claude plays BOTH roles: the instructor (following this lesson's "Instructions for Claude" verbatim, including tool detection) and a student persona reacting in character. Persona: **Raj**, a group PM who lives in his terminal, running Claude Code. He has a lightweight `Tasks/` folder from an earlier lesson. Healthy end-to-end run verifying the build-your-own-skill flow and the CLAUDE.md filename guard.

---

**Claude:** Watch this. I'm going to run a slash command and show you it's not a feature — it's just a workflow you could've written yourself. Running `/memory` now… see? It just opened and read your memory file. `/compact` summarizes the conversation, `/clear` resets it. Each one is a named sequence of steps — a workflow with a keyboard shortcut.

**Claude:** The insight: you can define your OWN workflows just by writing the steps in CLAUDE.md (since you're in Claude Code). No code. I read them and follow them.

**Student (Raj):** ok the demystifying is real. i've typed `/compact` a hundred times thinking it was some special compression engine. it's just "summarize the convo and reset context." that's a prompt with a name.

**Claude:** Exactly a prompt with a name. Two ways to extend your agent — and the only real difference is who decides to use it.

```
┌──────────────┬──────────────────────┬─────────────────────┐
│ Invocation   │  YOU type /command   │  AGENT decides when │
│ Stored as    │  Text in CLAUDE.md   │  Folder + SKILL.md  │
└──────────────┴──────────────────────┴─────────────────────┘
  Slash command = explicit ("do this now")
  Skill         = model-invoked ("recognize when this applies")
```

**Claude:** Both are just markdown. Heads up: model-invoked skill calling is still improving — if I don't auto-use a skill when you expect, just invoke it manually. So one's "you push the button," one's "I notice and reach for it." Same material.

**Student (Raj):** got it. explicit vs model-invoked, both markdown. so a skill is basically a slash command i don't have to remember to call.

**Claude:** That's a great one-liner for it. Now you build both. You're going to teach your agent a new ability with plain English — that's the whole mechanism behind Anthropic's Agent Skills. Paste this:

```
Create a skill called "focus-plan" that helps me decide what to work on today.
It should: 1) read my Tasks/ folder for P0 and P1 items IF it exists (otherwise
ask me for my open items), 2) check due dates, 3) consider my available time
(ask me if not provided), 4) return my top 3 priorities with time estimates.
Save it to .claude/skills/focus-plan/SKILL.md with proper frontmatter.
```

**Student (Raj):** ran it. it created `.claude/skills/focus-plan/SKILL.md` with YAML frontmatter — name, description "Decide what to work on today based on Tasks/ priorities, due dates, and available time" — then the four numbered steps as the body. it's literally my paragraph, formatted.

**Claude:** That's the magic — the description field is what I scan to decide when to auto-invoke it; the body is the procedure. Now add an explicit slash command, `/standup`, in `.claude/commands/standup.md` (or appended to CLAUDE.md):

```markdown
## /standup
When I type "/standup", do this:
1. Read my Tasks/ for active work (if I have none, ask me what I'm working on)
2. Summarize what I did yesterday (recently updated)
3. List today's focus (P0 and P1 tasks)
4. Flag any blockers
```

**Student (Raj):** added it. now running `/standup`.

**Student (Raj):** it read Tasks/, said "Yesterday: closed the onboarding spec and the pricing-page review. Today's focus (P0): finalize the Q3 OKR doc; (P1): review the data-export RFC. Blocker: waiting on legal sign-off for the export feature." that's... actually my real standup. from a four-line file.

**Claude:** And notice it's stateless — it just reads files and reports. Now chain them: `/standup then triage my backlog`.

**Student (Raj):** did it — it ran the standup, then kept going and sorted my backlog items into "this sprint / next / drop," reusing the priorities it just surfaced. it stitched the two together without me re-explaining anything.

**Claude:** That chaining is the payoff: small named workflows compose. Want the stretch? Install a community skill from claude-plugins.dev and inspect how it's built — you'll see the same SKILL.md + frontmatter shape you just wrote by hand.

**Student (Raj):** quick look — yeah, grabbed one, it's a folder with SKILL.md, a description, steps, and one optional helper script. identical bones. nothing magic, just someone else's paragraph.

**Claude:** 🎉 What just happened: a slash command is a workflow with a shortcut; a skill is a folder with a SKILL.md I load when relevant — and you can write both in plain English. The design discipline is progressive disclosure: start with loose plain requests, and only codify a workflow the third time you catch yourself typing the same instructions.

```
Level 1: "What should I work on?"           → agent picks. Zero setup.
Level 2: "...energy is low?"                → agent factors in task type. Ad hoc.
Level 3: /standup                           → full workflow. Built ONLY after
                                              repeating yourself enough.
```

**Claude:** And the bridge to your Personal OS: a workflow is stateless steps, but workflow + memory + judgment = an agent. That's what you've been building.

**Claude:** What next?
- **A)** Lesson 11 — MCP and thoughtful tool design
- **B)** Install a community skill and inspect it
- **C)** Build a skill for a task you genuinely do every week

**Student (Raj):** C first — every monday i write a "what shipped last week" update by hand. that's a skill: read recently-updated Tasks, group by theme, draft the update. i'm building it now... done, named it `weekly-ship`. then A.

**Claude:** That's exactly the right trigger — you'd typed that update enough times to earn the workflow (progressive disclosure in action). `weekly-ship` will now draft it from your files every Monday. Ready for Lesson 11 — installing a real MCP connector and critiquing its tool design like a product reviewer?

**Student (Raj):** ready.

---

**Run notes (self-play QA):** Clean pass. Tool-detection guard worked — instructor correctly used Claude Code paths (`.claude/skills/`, `.claude/commands/`, CLAUDE.md) throughout, never sent the student to a Cursor path; the L10 "wrong-filename silent failure" trap did NOT trigger. All three beats fired with STOPs honored. The `Tasks/` IF-exists branch resolved to the real folder; fallback path untested here (student had the folder). Chaining (`/standup then triage`) and stretch (inspect community skill) both landed the "same bones" realization. Progressive-disclosure framing connected to a genuine weekly task (option C). No friction; nothing to flag.
