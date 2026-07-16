# Self-Play Transcript — Lesson 5: An Intentionally Vague Prompt → Atomic Tools

> **⚠️ SIMULATED — self-play QA transcript.** One person plays BOTH roles: the **Instructor** (running the lesson script live, demoing in the session) and a plausible **Student** driving the hands-on turn. 🎬 Director's notes from the lesson are honored as **silent pauses** — the Instructor stops and waits at each one and never speaks the note (or the word "stop") aloud. One step per message.

---

### Step 1 — Watch 3 Words Trigger a Whole Task

**Instructor:** Watch this. I'm going to plant two files, then give myself the vaguest instruction imaginable and let it run. Watch the *sequence*, not the result.

```
$ mkdir song-experiment

# song-experiment/song-lyrics.md
Neon rivers down the avenue,
a paper moon I'm holding onto you,
the city hums a song it never knew.

# song-experiment/song-workflow.md
1. Read song-lyrics.md
2. Rewrite the lyrics as a pirate sea shanty (an old sailors' work song)
3. Save the result as pirate-version.md
```

Now I act on the prompt **"Do this one"** — listing the directory… found a workflow file… reading it… reading the lyrics… now writing the shanty:

```
song-experiment/pirate-version.md
  Oh, neon rivers down the harbor wide,   heave ho!
  a paper moon to guide us on the tide,   heave ho!
  the sea she hums a tune we never knew,
  so haul away, me hearties, me and you!
```

Three words. And I just listed → read → read → wrote a finished task. I never held it all in my head — each step was one tiny action.

> 🎬 *(silent — waiting for the student's reaction; asking what they noticed about the sequence)*

**Student:** huh. the wild part is "Do this one" had basically no information in it. it had to go *look* first — list the folder — before it even knew what "this" was. it figured out the task by reading, not because I told it.

**Instructor:** Exactly that. The intelligence wasn't in the prompt — it was in the loop: look, read, decide, act. The prompt just pointed.

---

### Step 2 — Name It (briefly)

**Instructor:** Every move I made was one atomic tool — read, write, list, search. That's almost the whole toolkit.

```
"Do this one"
   │
 THINK → list_dir → THINK → read_file → read_file → write_file → DONE
   each box = ONE atomic action; the model picks which & when
```

Composition is the intelligence. The tools are just hands — there are only roughly 10-15 of them.

> 🎬 *(silent — waiting for the student's response)*

**Student:** ok so the boxes are dumb and the arrows are smart. the model isn't a tool, it's the thing deciding which tool fires next.

**Instructor:** Perfectly put. Dumb hands, smart conductor. Now let's make YOUR agent confess its own hands.

---

### Step 3 — Your Turn: Make the Agent Confess Its Toolkit

**Instructor:** Now you drive. In your own agent — Cursor chat or Claude Code, whichever you're in — make it narrate its own internals.

**Your turn — paste into your agent:**
```
Explain how you just used tools to do that task — in atoms, no jargon,
every term and command, step-by-step in order.
```

Then the **Important** one — make it list its full toolkit:
```
What tools do you have access to? List every one with a one-line
description. If you can't see your exact tool list, describe the
standard set you operate with.
```

> 🎬 *(silent — letting them run it; reacting to what surprised them)*

**Student:** ran both. the narration came back like: "1) I listed the directory to see what was there, 2) I read the workflow file to learn the instructions, 3) I read the lyrics file, 4) I wrote a new file with the shanty." plain atoms, exactly like you said.

then the toolkit list — it gave me 12:
```
read_file        – read the contents of a file
write_file       – create or overwrite a file
edit_file        – apply a targeted change to an existing file
list_dir         – list the contents of a directory
glob/file_search – find files by name pattern
grep/codebase    – search file contents
run_terminal     – execute a shell command
read_terminal    – read terminal output
web_search       – search the web
fetch_url        – read a web page
todo_write       – track a task list
ask_followup     – ask me a question
```

I genuinely expected like 50. surprised me most was that **search and edit are separate tiny tools** — I assumed "edit" was one giant smart thing, but it's just "find the text, swap the text."

**Instructor:** That's the whole punchline. Twelve hands. You also did the **Stretch** energy without me asking — noticing edit is just find-and-swap is basically the **Super-stretch** (`Describe the edit_file tool — its name and parameters`): it usually takes `path`, `old_string`, `new_string`. Shockingly simple.

> 🎬 *(silent — reacting to what surprised them)*

**Student:** yeah I almost don't believe something this useful runs on 12 dumb verbs.

---

### 🎉 What Just Happened

**Instructor:** Three words became a finished task because the agent loops: THINK → TOOL → THINK → TOOL → DONE, and each tool is one obvious action. The whole agent runs on roughly 10-15 atomic tools — read, write, search, execute — that's it. They win precisely *because* they're simple: cheap to explain to the model, yet composable into anything. Same architecture powers Pi, Codex, and many coding agents.

**What next?**
- **A)** Lesson 6 — markdown & directories as an agent interface
- **B)** Design your own atomic tool set for a product you're building
- **C)** Try more vague prompts and watch the tool sequence each time

**Share prompt:** "Bring back: the full tool list your agent showed you, and which single tool surprised you most."

**Student:** going with A — if folders ARE the interface I want to see that. bringing back my 12-tool list and "edit is just find-and-swap" as the thing that surprised me.
