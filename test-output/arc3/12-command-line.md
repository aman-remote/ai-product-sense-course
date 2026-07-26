# Self-Play Transcript — Lesson 12: Use Cursor to Optimize My Computer → Command Line: The Ultimate Tool

> **⚠️ SIMULATED — self-play QA artifact.** Claude plays BOTH roles: the instructor (following this lesson's "Instructions for Claude" verbatim, tool-neutral phrasing) and a student persona reacting in character. Persona: **Tom**, a PM on a Mac whose laptop "feels slow," using the agent in Cursor. Healthy end-to-end run; demo stays strictly read-only as the lesson requires.

---

**Claude:** Watch this. I'm going to look at what's taking up space and slowing things down — and notice I don't open a "cleanup app." I reach for the terminal. Running a few safe, read-only commands now:

- `df -h` → your main disk is 91% full (only 42 GB free of 460 GB).
- `du -sh ~/* | sort -h | tail` → biggest folders: `~/Library` (88 GB), `~/Downloads` (61 GB), `~/Movies` (40 GB).
- `ps aux | sort -nrk 3 | head` → top CPU right now: a Chrome helper, Slack, and a stuck `node` process at 140%.

**Claude:** I just inspected your whole machine with three plain-text commands. No app, no MCP, no API. The terminal IS the tool.

**Student (Tom):** ok the node process at 140% is news to me, i don't even have a terminal project open right now. and 61GB of downloads, oof. but yeah — you didn't install anything, you just *asked* the computer.

**Claude:** Right — and that stuck node process is exactly the kind of thing a "cleanup app" would never show you. Every move was one shell command. The terminal is the universal adapter — anything your computer can do, the agent can do by typing a line.

```
        the agent's reach
   MCP  ──►  one app, via a custom server you installed
   CLI  ──►  EVERYTHING already on your machine
              files · processes · disk · network · git · installs
   one general tool > many narrow ones
```

**Claude:** This is why Codex exposes basically one tool — a shell — and why some agent builders skip MCP entirely and drive everything through the command line. Fewer, more powerful tools.

**Student (Tom):** so last lesson the whole point was "design a tight set of MCP tools," and now you're saying the single most powerful tool is just... a shell that does everything. those feel like they're in tension.

**Claude:** Good catch — they're two ends of one spectrum. MCP is for reaching a SaaS app the shell can't touch (your Notion, Linear). The shell is for everything already on the machine. The trend is "fewer, more general tools," and the shell is the most general one there is. Now you drive. Paste this into your agent:

```
My computer seems slower than it used to be. Look for opportunities to optimize
and clean up cruft that might be slowing things down — read-only, don't delete
anything yet. Any maintenance tips or software you recognize as a likely culprit?
```

**Student (Tom):** running it.

**Student (Tom):** it ran df, du on a few subfolders, `ls -lah ~/Library/Caches`, and `ps aux`. came back with: Caches folder is 22GB (safe to clear), Downloads has 61GB of old installers, two Chrome helpers and a runaway node process eating CPU, and Docker is holding ~30GB in old images. it flagged the node process and Docker images as the likely culprits and said "all read-only, nothing deleted — here's what I'd remove first, reversibly."

**Claude:** That's the agent composing existing Unix tools into a real diagnosis — no special "optimizer" needed. Now flip to ask mode and paste:

```
What tools did you use? Use the raw tool names, explain in atoms, no abstractions,
in the order you called them. For any terminal command, explain what each term
means for a non-technical terminal beginner.
```

**Student (Tom):** ok this is the part that made it click. it said: "I used one tool repeatedly — the terminal (`run_terminal_cmd`). In order:
> 1. `df -h` — `df` = disk free, `-h` = human-readable (GB not bytes). Asks the disk how full it is.
> 2. `du -sh ~/Downloads` — `du` = disk usage, `-s` = summary (one total), `-h` = human-readable. Measures one folder's size.
> 3. `ls -lah ~/Library/Caches` — `ls` = list, `-l` = long details, `-a` = all incl. hidden, `-h` = human sizes. Lists what's in the cache folder.
> 4. `ps aux` — `ps` = process status, `aux` = all processes with usage. Shows what's running and what's eating CPU."

**Student (Tom):** it's all ONE tool. the "agent inspecting my whole machine" was four typed lines into a shell. the abstraction just evaporated.

**Claude:** That's the magic moment — the reach you felt was just composition of tiny commands. Want the stretch? Have it install something via the terminal — `Help me install Claude Code` — and watch it pull up the terminal, run the install, and read the output.

**Student (Tom):** did it. it ran the install command, watched the output scroll, hit a "command not found" for node, installed node first, re-ran, and confirmed `claude --version`. it *read its own output and recovered* — same shell tool the whole time, no app, no wizard.

**Claude:** And that recovery loop — run, read output, fix, re-run — is the entire agentic loop expressed through one tool. Want the super-stretch with the browser tool, or shall we close?

**Student (Tom):** quick browser one — i asked it to open a docs page and noticed it converted the page to a YAML-ish tree before reading. asked why not raw HTML. it said the accessibility tree is a fraction of the tokens and the roles (link, button, heading) are exactly what it needs to navigate — HTML is mostly noise.

**Claude:** Exactly — fewer tokens, more signal, same "read the world through a compact representation" instinct as `df -h` over a raw byte dump. 🎉 What just happened: your agent diagnosed a real-world problem by typing terminal commands — the same move whether it's checking disk space, running git, querying a database with SQL, or installing software. AI is fluent in code, so the command line is its highest-leverage tool: one general-purpose tool that reaches everything, versus an MCP that reaches one app. That's why Codex is basically "a model plus a shell," and why Claude-in-Excel can beat Microsoft's own Excel AI running the *same model* — the difference is the tools, not the brain.

**Claude:** What next?
- **A)** Lesson 13 — context engineering & context rot (Arc 4 begins)
- **B)** Give your agent a real (reversible) cleanup task and watch it work the terminal
- **C)** Compare: ask the same question with an MCP vs. the terminal — which had more reach?

**Student (Tom):** B for real — i actually want those 61GB back. i'll have it clear Caches and old Docker images one reversible step at a time, reviewing each command. then A. and honestly the product takeaway stuck: when our team debates "which MCP should we build," sometimes the answer is "let the agent write code / run a command instead."

**Claude:** That's the exact PM-level conclusion — and it's why Anthropic, who invented MCP, now pushes agents to write code rather than call many narrow tools. Reversible cuts first: review each command, never pipe an unknown script into a shell. When you're ready, Lesson 13 opens Arc 4 with the flip side of all this power — managing the context window so the agent stays sharp.

**Student (Tom):** perfect. doing the cleanup, then 13.

---

**Run notes (self-play QA):** Clean pass. Demo stayed strictly read-only (`df`, `du`, `ls`, `ps`) per the lesson's safety rule — no destructive commands in the live portion. Tool-neutral phrasing held (Cursor student, "your agent"). All three steps fired with STOPs honored. The "explain in atoms" ask-mode flip (Step 3) delivered the intended collapse — student saw "agent reach" resolve into one shell tool. Stretch (install + self-recovery loop) and super-stretch (browser YAML/accessibility-tree) both landed. The L11→L12 tension (tight MCP set vs. one all-powerful shell) surfaced naturally and was reconciled as a spectrum. Cleanup deferred to reversible, reviewed steps per safety note. No friction; nothing to flag.
