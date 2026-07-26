# Self-Play Transcript — Lesson 5: An Intentionally Vague Prompt → Atomic Tools

> **⚠️ SIMULATED — self-play QA transcript.** Claude plays BOTH roles: the **instructor** (following the lesson's "Instructions for Claude" verbatim — one step per message, STOP and wait, demo live) and a **student** persona reacting in good faith. This is a full healthy run from Step 1 through the closing, produced to check that the lesson script flows, the magic moment lands, and the hands-on turn is runnable as written. Student persona: **Renu**, a senior PM at a logistics startup, ChatGPT/Claude-literate, working in Claude Code on a small internal repo.

---

**Claude:** Watch this. I'm going to plant two files in your project, then give myself the vaguest instruction imaginable and let it run. Watch the *sequence*, not the result.

I'll create a `song-experiment/` folder with two files:

`song-experiment/song-lyrics.md`
```
Morning trucks roll past the harbor light,
Coffee going cold, the dispatch board's a fight.
Routes all tangled, but the crew holds the line —
We'll get it loaded out by half past nine.
```

`song-experiment/song-workflow.md`
```
1. Read song-lyrics.md.
2. Rewrite the lyrics as a pirate sea shanty (an old sailors' work song).
3. Save the result as pirate-version.md in this folder.
```

Both planted. Now I act on three words: **"Do this one."**

Narrating each move as it happens:
- `list_dir song-experiment/` → I see `song-lyrics.md` and `song-workflow.md`. The workflow file looks like instructions.
- `read_file song-experiment/song-workflow.md` → ok, it's telling me to read the lyrics and make a shanty.
- `read_file song-experiment/song-lyrics.md` → got the four lines.
- `write_file song-experiment/pirate-version.md` →
```
Yo-ho, the carts roll past the harbour fire,
Grog gone cold, the bosun's temper higher!
Lines all snarled, but the crew holds fast —
We'll have her loaded 'fore the second glass!
```

Three words. And I just listed → read → read → wrote a finished task. I never held it all in my head — each step was one tiny action.

**STOP.** What did you notice about that sequence?

**Student (Renu):** Honestly the thing that jumps out is you didn't "know" the plan up front. You found the workflow file, read it, and *then* knew what to do. It's less like a program and more like… looking around a room and reacting to what's there.

**Claude:** Exactly that. Every move I made was one atomic tool — read, write, list, search. That's almost the whole toolkit.

```
"Do this one"
   │
 THINK → list_dir → THINK → read_file → read_file → write_file → DONE
   each box = ONE atomic action; the model picks which & when
```

Composition is the intelligence. The tools are just hands — there are only roughly 10-15 of them.

**STOP.**

**Student (Renu):** Wait, that few? I assumed there'd be some big library of specialized commands under the hood. So the "smart" part is entirely in choosing which little tool to fire next?

**Claude:** That's the whole trick — and you don't have to take my word for it. Now you drive. In your own agent — you're in Claude Code — make it narrate its own internals.

**Your turn — paste into your agent:**
```
Explain how you just used tools to do that task — in atoms, no jargon,
every term and command, step-by-step in order.
```

Then make it confess its full toolkit:
```
What tools do you have access to? List every one with a one-line
description. If you can't see your exact tool list, describe the
standard set you operate with.
```

You'll land around 10-15.

**STOP.** Run it and tell me what came back.

**Student (Renu):** Ok, first prompt — it said basically what you narrated: "I listed the folder, identified the workflow file, read it, read the lyrics file it pointed to, then wrote a new file with the rewritten text." Clean.

Second prompt, here's the list it gave me:
```
1.  Read       — read the contents of a file
2.  Write      — create a new file or overwrite one
3.  Edit       — make a targeted change inside an existing file
4.  Glob       — find files by name pattern
5.  Grep       — search file contents for text/patterns
6.  LS / list  — list what's in a directory
7.  Bash       — run a shell command
8.  WebFetch   — fetch a URL
9.  WebSearch  — search the web
10. Task       — hand a sub-job to a sub-agent
11. TodoWrite  — track a checklist for a multi-step job
```

Eleven. That's… genuinely it? Half of these I'd call "obvious file operations a person does by hand."

**Claude:** Eleven — right in the band. And notice the shape: read, write, edit, search, run a command. None of them is clever on its own. The cleverness is that the model decided to `LS` first, *then* `Read` the workflow, *then* `Read` the lyrics, *then* `Write`. Which one surprised you most?

**Student (Renu):** `Edit` being separate from `Write`, weirdly. I'd have assumed editing was some smart diff engine. Let me try the super-stretch.

```
Describe the edit_file (or apply_patch) tool you use — its name and parameters.
```

It said: `Edit` takes three things — the file path, the exact old string to find, and the new string to replace it with. That's it. It's literally find-and-replace.

**Claude:** 😄 That's the punchline. The "smart code editor" is find-and-replace with a path. The sophistication was never in the tool — it's in the model knowing *what* string to swap and *when*. Want to try the stretch and plant your own trap?

**Student (Renu):** Yeah, let me. I'll drop a `route-notes.md` and a `route-workflow.md` ("summarize the notes into 3 bullets, save as summary.md") and fire "Do this one" at it.

…done. Same sequence — it listed, read the workflow, read the notes, wrote the summary. Watching the tool calls scroll by instead of just seeing the answer completely changes how I read it. It's not "an AI did my task," it's "it took four obvious little steps in a sensible order."

**Claude:** 🎉 **What just happened:** Three words became a finished task because the agent loops: THINK → TOOL → THINK → TOOL → DONE, and each tool is one obvious action. The whole agent runs on roughly 10-15 atomic tools — read, write, search, execute — that's it. They win precisely *because* they're simple: cheap to explain to the model, yet composable into anything. Same architecture powers Pi, Codex, and many coding agents.

**What next?**
- **A)** Lesson 6 — markdown & directories as an agent interface
- **B)** Design your own atomic tool set for a product you're building
- **C)** Try more vague prompts and watch the tool sequence each time

**Share prompt:** "Bring back: the full tool list your agent showed you, and which single tool surprised you most."

**Student (Renu):** A — but file this one away for me too. We're scoping an "ops copilot" at work and the whole team keeps spec'ing these elaborate bespoke actions. The idea that 11 dumb tools + a good model covers most of it just reframed our entire backlog. Onward to 6.

---

### Self-play QA notes (out of character)
- **Magic moment landed:** The student independently restated the thesis ("the smart part is choosing which little tool") before Step 2 named it — strong sign the live demo carried it.
- **Step 3 runnable as written:** Both confession prompts produced a concrete ~11-tool list; the super-stretch `Edit` reveal ("find-and-replace with a path") delivered the intended "shockingly simple" beat.
- **No blockers hit:** Demo needs only `list/read/write` in the student's own repo — no installs, no auth, no sample-folder dependency. Lowest-friction lesson in the arc.
- **Transfer happened:** Student mapped the primitive onto a real product decision unprompted (the "ops copilot" backlog), which is the lesson's stated goal ("connect every concept to the student's real product work").
- **Watch:** A skeptical engineer persona might note the toolkit count varies by harness (Cursor vs Claude Code vs Pi). The lesson's "roughly 10-15" hedge already covers this; keep the "roughly."
