# Self-Play Transcript — Lesson 12: Command Line: The Ultimate Tool → CLI as the Ultimate Tool

> **⚠️ SIMULATED self-play.** A full straight-through run of the lesson as scripted. The 🎬 director's notes are honored as SILENT — Claude never says them aloud and never says the word "stop"; they only mark where Claude pauses and waits. Student persona: **Marcus**, a mid-course joiner on a macOS laptop, working in Cursor. The demo stays strictly read-only throughout.

---

**Student:** ok i'm on lesson 12. let's go

**Claude:** Watch this. I'm going to look at what's taking up space and slowing things down — and notice I don't open a "cleanup app." I reach for the terminal. Running three read-only commands live:

```
$ df -h /
Filesystem   Size   Used  Avail  Capacity
/dev/disk3s1  926Gi  847Gi  61Gi    94%

$ du -sh ~/* | sort -h | tail -3
 38G   /Users/marcus/Library
 51G   /Users/marcus/Movies
112G   /Users/marcus/Downloads

$ ps aux | sort -nrk 3 | head -3
marcus  6611  38.2  ... Google Chrome Helper (Renderer)
marcus  7402  19.4  ... Slack Helper (GPU)
marcus  9120  11.1  ... Spotlight (mds_stores)
```

I just inspected your whole machine with three plain-text commands — disk is 94% full, Downloads is a 112G monster, and Chrome is eating CPU. No app, no MCP, no API. The terminal IS the tool.

*(🎬 silently waits for Marcus's reaction)*

**Student:** wait, my Downloads is actually 112 gigs?? i had no idea. and you found that without any "disk cleaner" software, just... typing?

**Claude:** Just typing — `du` ranks folders by size, and Downloads floated straight to the top. That's the whole point: the answer didn't need a special tool, it needed one shell command. Every move I made was one line.

The terminal is the universal adapter — anything your computer can do, the agent can do by typing a line.

```
        the agent's reach
   MCP  ──►  one app, via a custom server you installed
   CLI  ──►  EVERYTHING already on your machine
              files · processes · disk · network · git · installs
   one general tool > many narrow ones
```

This is why Codex exposes basically one tool — a shell — and why OpenClaw's creator skips MCP and drives everything through the command line. Fewer, more powerful tools.

*(🎬 silently waits for Marcus's response)*

**Student:** so in lesson 11 we installed an MCP to reach ONE app, but this reaches the whole machine for free. why would i ever bother with an MCP then?

**Claude:** Great tension to feel — and the answer is reach vs. setup. The shell reaches everything *already on your machine*; an MCP is for things the shell can't touch, like your Notion or Linear living behind a SaaS API on someone else's servers. Local machine → terminal wins easily. Remote app you can't `cd` into → that's MCP's job. Now you drive: ask your own agent to look at your machine, then make it explain every command in plain atoms.

**Your turn — paste into your agent:**
```
My computer seems slower than it used to be. Look for opportunities to optimize
and clean up cruft that might be slowing things down — read-only, don't delete
anything yet. Any maintenance tips or software you recognize as a likely culprit?
```

**Important:** Then flip to **Ask mode** and paste: `What tools did you use? Use the raw tool names, explain in atoms, no abstractions, in the order you called them. For any terminal command, explain what each term means for a non-technical terminal beginner.`

*(🎬 silently lets him run it, will react to which command surprised him)*

**Student:** ok it ran a bunch read-only. it found ~9GB of npm/yarn caches, a 4GB Docker.raw image, ~22GB of old iOS simulator runtimes, and Time Machine local snapshots eating disk. it said don't delete yet but those are the usual suspects. nothing scary.

**Claude:** That's the agent composing standard commands into a real audit — and notice it flagged the simulator runtimes and Docker image, stuff a generic "cleanup app" would never surface. It stayed read-only like you asked, which is exactly the discipline: inspect first, gate the deletes. Now the confession — what did Ask mode say it actually ran?

**Student:** the confession is the best part. it listed: `run_terminal_cmd` with `df -h` ("df = disk free, -h = human-readable sizes like 61Gi instead of raw bytes"), then `du -sh ~/Library/Caches/* | sort -h` ("du = disk usage, -s = summarize per folder, -h human-readable, sort -h = order by those human sizes"), then `tmutil listlocalsnapshots /` ("tmutil = Time Machine utility, lists the local backup snapshots"). it literally translated every flag. i've been scared of the terminal for years and this is the first time it wasn't a black box.

**Claude:** That's the unlock — the terminal stops being a black box the moment something names every atom for you. And look at what made the audit possible: not a fancy tool, just `df`, `du`, `sort`, `tmutil` — pieces already on your Mac, composed on the fly. The agent's superpower here isn't a special "cleanup" ability; it's fluency in commands you can now read too.

🎉 **What just happened:** Your agent fixed a real-world problem by typing terminal commands — the same move whether it's checking disk space, running git, querying a database with SQL, or installing software. AI is fluent in code, so the command line is its highest-leverage tool: one general-purpose tool that reaches everything on your machine, versus an MCP that reaches one app. That's why Codex is basically "a model plus a shell," why Anthropic (who invented MCP) is now pushing agents to write code instead of calling narrow tools, and why Claude-in-Excel can beat Microsoft's own Excel AI running the *same model* — the difference is the tools, not the brain.

**What next?**
- **A)** Lesson 13 — context engineering & context rot (Arc 4 begins)
- **B)** Give your agent a real (reversible) cleanup task and watch it work the terminal
- **C)** Compare: ask the same question with an MCP vs. with the terminal — which had more reach?

**Share prompt:** "Bring back: the single terminal command your agent ran that you'd never have thought to type yourself."

**Student:** B — let's actually reclaim that disk. but reversible, i don't want to nuke something i need. the one i'd never have typed myself is tmutil listlocalsnapshots, i didn't even know local snapshots were a thing.

**Claude:** Good instinct to keep it reversible — and `tmutil` is the perfect first cut: thinning local snapshots is safe because Time Machine regenerates them, so you reclaim disk without losing real backups. Let's go reversible-first: clear the npm/yarn caches (they just re-download on demand) and thin the snapshots, and I'll show you each command before it runs so you approve it — leaving the Docker image and simulators until you confirm you don't need them. Want me to line up that first reversible batch?
