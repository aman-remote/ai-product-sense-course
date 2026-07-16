# Self-Play Transcript — Lesson 10: Skills & Workflows → Progressive Disclosure

> **⚠️ SIMULATED self-play.** A full straight-through run of the lesson as scripted. The 🎬 director's notes are honored as SILENT — Claude never says them aloud and never says the word "stop"; they only mark where Claude pauses and waits. Student persona: **Priya**, a competent PM working in Cursor (2.4) against the repo's `sample-personal-os/`. Claude correctly detects the tool and uses Cursor paths throughout.

---

**Student:** ok lesson 10, go

**Claude:** Watch this — I'm going to run a slash command and show you it's not a feature, it's just a workflow you could've written yourself. Typing `/` here in Cursor pops the menu; opening your rules file shows the same thing from the other side. See? `/compact` just summarizes the conversation, `/clear` resets it, and your `/standup` reads a file and follows steps. Each one is a named sequence of steps — a workflow with a keyboard shortcut.

The insight: you can define your OWN workflows just by writing the steps in AGENTS.md. No code. The agent reads them and follows them.

*(🎬 silently waits for Priya's reaction)*

**Student:** wait, /standup is already in this AGENTS.md? so the "command" is literally just that paragraph at the bottom of the file?

**Claude:** Exactly that paragraph — "read Tasks/, summarize what's `doing`, list today's P0/P1 focus, flag anything `blocked`." No plugin, no registration. The agent reads the file, sees the trigger, runs the steps. That's the entire mechanism.

Two ways to extend your agent — and the only real difference is who decides to use it.

```
┌──────────────┬──────────────────────┬─────────────────────┐
│ Invocation   │  YOU type /command   │  AGENT decides when │
│ Stored as    │  Text in AGENTS.md   │  Folder + SKILL.md  │
└──────────────┴──────────────────────┴─────────────────────┘
  Slash command = explicit ("do this now")
  Skill         = model-invoked ("recognize when this applies")
```

Both are just markdown. ⚠️ Heads up: model-invoked skill calling is still improving — if the agent doesn't auto-use a skill when you expect, just invoke it manually.

*(🎬 silently waits for Priya's response)*

**Student:** got it — explicit vs the agent noticing on its own. makes sense

**Claude:** Right — slash command = you point at it; skill = the agent recognizes the situation and reaches for it. Now you build both. You're going to teach your agent a new ability with plain English — that's the whole mechanism behind Anthropic's Agent Skills.

**Important — create a skill by describing it:**
```
Create a skill called "focus-plan" that helps me decide what to work on today.
It should: 1) read my Tasks/ folder for P0 and P1 items IF it exists (otherwise
ask me for my open items), 2) check due dates, 3) consider my available time
(ask me if not provided), 4) return my top 3 priorities with time estimates.
Save it as .cursor/skills/focus-plan/SKILL.md with proper frontmatter.
```
Then add a `/standup` command. Yours already has one — let's make a fresh explicit one at `.cursor/commands/standup.md` so you see where Cursor stores commands. Run it, then chain: `/standup then triage my backlog`.

*(🎬 silently lets Priya build and run it, will react to what she made)*

**Student:** ok it wrote .cursor/skills/focus-plan/SKILL.md with frontmatter (name, description, when-to-use). then i ran focus-plan, told it i have 3 hours. it read the Tasks/ folder and came back: 1) board deck for mobile v1 (P0, doing, due Thursday) ~90min, 2) push the onboarding redesign (P0, doing) ~60min, 3) line up the 3 customer drop-off interviews (P1) ~30min. it even flagged the board deck is partly blocked on the stale activation dashboard.

**Claude:** That's a skill working exactly as designed — it read real task frontmatter, weighed priority + due date + your 3-hour budget, and surfaced the blocker without being told to. You wrote an ability in a paragraph and the agent executed it. Now run the chain — `/standup then triage my backlog` — and watch it run an explicit command and then keep going into a looser request.

**Student:** the chain worked. /standup gave me the doing/P0/blocked summary, then it triaged BACKLOG.md — ranked the 13 brain-dump items by impact on activation, pushed "decide on freemium tier" to the bottom (matches GOALS.md "explicitly NOT doing"), and pulled "talk to 3 customers about drop-off" near the top since it feeds the activation leak.

**Claude:** Notice what just happened: the explicit command and the loose triage ran back-to-back, and the triage obeyed GOALS.md's "not doing freemium" without you reminding it — that's rules + workflow + judgment composing. That ranked-by-activation move is your AGENTS.md working underneath the skill.

🎉 **What just happened:** A slash command is a workflow with a shortcut; a skill is a folder with a SKILL.md the agent loads when relevant — and you can write both in plain English. The design discipline is progressive disclosure: start with loose plain requests, and only codify a workflow the third time you catch yourself typing the same instructions. And the bridge to your Personal OS: a workflow is stateless steps, but workflow + memory + judgment = an agent. That's what you've been building.

**What next?**
- **A)** Lesson 11 — MCP and thoughtful tool design
- **B)** Go deeper: install a community skill and inspect it
- **C)** Apply it: build a skill for a task you do every week at work

**Share prompt:** "Bring back: what's one instruction you type over and over? Turn it into a /command or a skill and share what you named it."

**Student:** C — every monday i paste the same 6-line "turn my weekend notes into a prioritized week plan" prompt. that's clearly a skill now. then onto 11.

**Student:** the thing that got me is the "third time" rule. i've been writing one-off prompts forever instead of saving them. i'm going to codify the monday one as `/weekplan` today.

**Claude:** That's progressive disclosure landing exactly right — you've typed that Monday prompt way more than three times, so it's earned a home. Save it as `.cursor/commands/weekplan.md` with those six lines as numbered steps, point step 1 at wherever your weekend notes live, and you'll never paste it again. Want me to draft `/weekplan` now before we move to Lesson 11?
