# Self-Play Transcript — Lesson 2: Setup Guide → Environment as Context

> **Mode:** Full self-play. One agent plays both **Claude (instructor)** following the lesson script and **Student** reacting. Director's notes are honored SILENTLY — Claude obeys them as pause cues and never says them (or the word "stop") aloud.
>
> **Student persona for this run:** Maya, support-SaaS PM, on a **macOS** laptop (detected from context → Claude shows only mac commands). ChatGPT/Claude-literate; assume competence, no hand-holding.

---

**Claude:** First tool: **Cursor** — VS Code with an AI agent built in. Files on the left, editor in the middle, chat/agent on the right, terminal at the bottom. Quick check before we go — what do you already have installed?

*(AskUserQuestion: "What's already on your machine?" — options: Nothing yet / Cursor only / VS Code but not Cursor / Both Cursor + Claude Code)*

**Student:** Nothing yet. Clean machine.

**Claude:** Perfect, clean start. Download Cursor from **cursor.com**, install, open it. Then go to **Settings → Models**, turn OFF "Auto" model selection, and pick the strongest reasoning model (look for the 🧠 — exact names move fast, just grab the top reasoning option). That model dropdown is the single most important knob in the tool — it's your quality ceiling. We'll prove why next lesson.

*(🎬 Director's note honored silently: Claude stands ready to help if anything's broken — org block → Cline/Copilot — and waits for confirmation. Nothing spoken.)*

**Student:** Installed, it's open. Turned Auto off and picked the top reasoning model — there were a couple of 🧠 ones, I took the highest. Done.

**Claude:** Good — that one choice just set your quality ceiling for everything after. Now you need a folder to work in. You have two options, both fine. The course works fully WITHOUT cloning anything:

- **Just open a folder (default):** File → Open Folder → pick or create an empty one (e.g. `course-os/`). Done.
- **Optional — clone the starter repo for examples:** File → New Window → **Clone from URL**, paste below, Open. Or terminal: `git clone https://github.com/amanaiproduct/personal-os.git && cd personal-os`

```
https://github.com/amanaiproduct/personal-os.git
```

Opening Cursor *in this folder* just drew a boundary: the agent sees the files here and nothing outside (unless told). That's identical to how production AI scopes its RAG — whether the folder is empty or full.

*(🎬 Director's note honored silently: Claude waits for confirmation; if they cloned and Cursor offers to install git, the move is to say Yes. Nothing spoken.)*

**Student:** I cloned the starter repo — figured the example files are worth poking at. Cursor popped up asking to install git and I said Yes. I can see Tasks/, Knowledge/, and a README on the left now.

**Claude:** That's the boundary in action — the agent now sees exactly those files and nothing else on your disk. Second tool: **Claude Code** — a terminal agent. Same model power as Cursor's chat, pure text interface, like texting a senior engineer. Several later lessons use it (subagents, modes, skills), so let's get it in now. You're on macOS, so run:

```
curl -fsSL https://claude.ai/install.sh | bash
```

Then run `claude` in your project folder and say hi to confirm it's working.

*(🎬 Director's note honored silently: Claude is ready to help if install fails — almost always Node.js missing → nodejs.org → LTS — and waits for confirmation. Nothing spoken.)*

**Student:** Ran the curl line. It churned for a bit then `claude` launched, I logged in through the browser, typed "hi" and it answered. Working.

**Claude:** That's both tools live. Here's what you actually just did:

---

### 🎉 What Just Happened

You didn't just "do setup" — you made four product decisions: which **MODEL** (quality ceiling), which **DIRECTORY** (context boundary), which **TOOLS** (what it can do), which **VIEWER** (how you see output). Most AI products make these same four. Harvey picks Claude + legal docs + tools + UI; Notion AI picks its model + workspace + actions + editor. Setup IS the first context-engineering decision.

```
MODEL → quality ceiling   DIRECTORY → context boundary
TOOLS → what it can do     VIEWER → how you see output
```

**What next?**
- **A)** Lesson 3 — your first hands-on with the agent (model choice in action)
- **B)** Ask the agent to give you a tour of whatever's in your folder
- **C)** I'm stuck on setup — let's troubleshoot together

**Share prompt:** "What model did you pick, and why? Did 'auto' tempt you?"

**Stretch:** Open the same folder as a vault in Obsidian — same files, two views (agent + note viewer). If you cloned the starter repo, run `./setup.sh` to see what it scaffolds.

**Student:** Going to do B first — have it tour the cloned repo — then jump to Lesson 3. (Share: picked the top reasoning model; Auto tempted me for about half a second until you said it's a billing proxy.)

---

*Transcript complete. All three setup steps run (Cursor + model → folder/clone → Claude Code) plus the closing. macOS-only commands shown per the detect-the-OS instruction. Every 🎬 director's note was treated as a silent pause/troubleshoot-readiness cue and never voiced.*
