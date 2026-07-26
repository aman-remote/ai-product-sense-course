# Self-Play Transcript — Lesson 2: Setup Guide → Environment as Context

> **⚠️ SIMULATED — self-play QA transcript.** Claude plays the instructor, executing the lesson's "Instructions for Claude" exactly (detect OS, three brisk steps, assume a capable ChatGPT-literate PM, troubleshoot but don't hand-hold). The student is **Sofia**, senior PM, on **macOS**, already has ChatGPT/Claude accounts. A full successful run with one realistic Node-missing hiccup that resolves cleanly.

---

**Student:** lesson 2. setting up. i'm on a mac (M3), and i already pay for Claude Pro if that matters.

**Claude:** Pro matters — it means Claude Code will just work once installed. First tool: **Cursor** — VS Code with an AI agent built in. Files on the left, editor in the middle, chat/agent on the right, terminal at the bottom. Download it from cursor.com (or open it if you've got it), then open Settings, turn OFF "auto" model selection, and pick the strongest reasoning model — look for the 🧠, exact names move fast so just grab the top reasoning option. That model dropdown is the single most important knob in the tool — it's your quality ceiling, and we'll prove why next lesson. **(STOP — help if blocked.)**

**Student:** ok downloaded, installed, it's open. went into settings → models. there's a big list. i turned off Auto. for the reasoning one i see a few with a little brain icon — i picked the top one (it's a Claude Opus-tier one). good?

**Claude:** That's the right move — top reasoning option, Auto off. You just set your quality ceiling to the best available brain, which is exactly what you want while you're learning to see the differences. Don't overthink the exact name; the 🧠 tier is the point.

**Student:** done. next.

**Claude:** Now you need a folder to work in — two options, both fine. The course works fully WITHOUT cloning anything: just open any folder (or make a fresh `course-os/`) so the agent has a home base. Or clone the optional starter repo for example files to poke at:

- **Just open a folder (default):** File → Open Folder → pick or create an empty one (e.g. `course-os/`).
- **Optional — clone the starter:** File → New Window → **Clone from URL**, paste below, Open. Or in terminal: `git clone https://github.com/amanaiproduct/personal-os.git && cd personal-os`

```
https://github.com/amanaiproduct/personal-os.git
```

Opening Cursor *in this folder* just drew a boundary: the agent sees the files here and nothing outside unless told. That's identical to how production AI scopes its RAG. **(STOP — if you cloned and Cursor offers to install git, say Yes.)**

**Student:** i'll clone the starter, i like having examples to poke at. did File → New Window → Clone from URL, pasted it. it asked where to save, i picked ~/Documents. now it's asking "would you like to install the recommended git extension" — yes?

**Claude:** Yes — say yes to that. It's just making sure Cursor can read the repo's version history; harmless and useful. Once it finishes you should see `Tasks/`, `Knowledge/`, a `README.md` and an `AGENTS.md` in the left sidebar.

**Student:** yep there they are — Tasks, Knowledge, README.md, AGENTS.md, setup.sh. cloned and open.

**Claude:** Perfect, you've got a populated home base now. Second tool: **Claude Code** — a terminal agent. Same model power as Cursor's chat, pure text interface, like texting a senior engineer. Several later lessons use it (subagents, modes, skills), so let's get it in now. You're on macOS, so in Cursor's terminal (Cmd+`) run:

```
curl -fsSL https://claude.ai/install.sh | bash
```

Then run `claude` in your project folder and say hi to confirm it's working. **(STOP — help if install fails, almost always Node missing.)**

**Student:** ran the curl. it churned for a bit then i ran `claude` and got:
```
env: node: No such file or directory
```
so something's missing?

**Claude:** Yep — that's the one common snag: Claude Code needs Node.js and it's not on your machine yet. Quick fix: go to nodejs.org, download the **LTS** version with the **.pkg** installer (the Mac one), double-click, click through it, then come back and run `claude` again. You don't need to re-run the curl — just Node, then `claude`.

**Student:** installed Node LTS from the .pkg, reopened the terminal, ran `claude`. it opened a login flow in the browser, i logged in with my Claude Pro account, came back and it's showing a prompt. i typed "hi" and it answered. we're live.

**Claude:** That's it — both tools up. You didn't just "do setup" — you made four product decisions: which **MODEL** (quality ceiling), which **DIRECTORY** (context boundary), which **TOOLS** (what it can do), which **VIEWER** (how you see output). Most AI products make these same four — Harvey picks Claude + legal docs + tools + UI; Notion AI picks its model + workspace + actions + editor. Setup IS the first context-engineering decision.

```
MODEL → quality ceiling   DIRECTORY → context boundary
TOOLS → what it can do     VIEWER → how you see output
```

**Student:** ok the four-decisions framing actually reframes the annoying Node detour as "i was wiring up the TOOLS box." that's a nice reframe.

**Claude:** Exactly — the Node install was you provisioning the TOOLS box, not busywork. Every one of those four maps to a real architecture choice you'll recognize in production AI for the rest of the course.

**Student:** 🎉 good. what's next?

**Claude:** 🎉 **What just happened:** four product decisions, made by hand — model, directory, tools, viewer — the same architecture an AI product picks. 

**What next?**
- **A)** Lesson 3 — your first hands-on with the agent (model choice in action)
- **B)** Ask the agent to give you a tour of whatever's in your folder
- **C)** I'm stuck on setup — let's troubleshoot together

**Share prompt:** "What model did you pick, and why? Did 'auto' tempt you?"

**Stretch:** Open the same folder as a vault in Obsidian — same files, two views (agent + note viewer). Since you cloned the starter, run `./setup.sh` to see what it scaffolds.

**Student:** B first — i want to see it read the cloned repo — then A.

**Claude:** Good instinct. In Cursor's chat (Cmd+L), with Auto still off, try: "Give me a tour of this folder — what's here and what's it for?" Watch it read `README.md`, `AGENTS.md`, and peek into `Tasks/` and `Knowledge/`. When you've seen the tour, say "Lesson 3" and we'll do the model swap.

**Student:** ran it — it walked through the README, explained AGENTS.md is the agent's rules file, and summarized the Tasks kanban idea. cool. ok, Lesson 3.

**Claude:** That tour was the DIRECTORY box doing its job — it only saw what's in your folder, nothing else. On to Lesson 3, where the MODEL box gets proven.

---

**END OF SELF-PLAY RUN.** Full lesson completed: Step 1 (Cursor installed, Auto off, top 🧠 reasoning model picked) → Step 2 (cloned the optional starter repo, said yes to git extension) → Step 3 (Claude Code install, hit the expected `node: No such file or directory`, resolved via nodejs.org LTS .pkg, logged in with Pro, confirmed "hi") → What Just Happened (four-decisions framing + ASCII + A/B/C, student took B then A). OS-detected macOS path only. The one friction point (missing Node) resolved in a single troubleshooting turn exactly as the lesson's reference material predicts — no anxiety spiral for a capable persona.
