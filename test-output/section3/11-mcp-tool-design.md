# Self-Play Transcript — Lesson 11: MCP & Thoughtful Tool Design → MCP & Tool Design

> **⚠️ SIMULATED self-play.** A full straight-through run of the lesson as scripted. The 🎬 director's notes are honored as SILENT — Claude never says them aloud and never says the word "stop"; they only mark where Claude pauses, waits, and quietly troubleshoots auth. Student persona: **Dev**, an ex-engineer PM in Cursor whose work Notion is admin-locked — so Claude uses the no-auth filesystem-MCP fallback and still reaches the tool-design payoff.

---

**Student:** lesson 11. let's see the MCP thing

**Claude:** MCP = Model Context Protocol — a standard way to give an agent new hands beyond local files. Let me show you the shape, then you wire up one you actually use. Quick question before we pick a connector:

> *[AskUserQuestion]* Which tool do you want to give the agent hands into?
> — **Notion** (easiest, hosted) · **Linear** · **Slack** · **Postgres** · **None of these / locked down**

A connected Notion agent, for example, gains tools like `notion-search`, `notion-fetch`, `notion-create-pages`. Which fits your setup?

**Student:** notion is my whole life but it's admin-locked at work, IT has to approve integrations and that'll take a week. so realistically, none of these.

**Claude:** No problem — and we don't need to wait on IT. We'll use the **filesystem MCP**, which gives the agent a folder as new "hands" with zero signup. Same lesson, same loop, nothing to authorize.

**Your turn — install it in Cursor:** Settings → Tools & Integrations → **Add MCP server** (or add to `.cursor/mcp.json`), name `filesystem`, command:
```
npx -y @modelcontextprotocol/server-filesystem ~/projects/_worktrees/aps-stopfix/sample-personal-os
```
That points the new tools at the sample Personal OS folder. You just gave the agent new hands: same model, bigger toolkit.

*(🎬 silently waits — will troubleshoot if the server doesn't list tools)*

**Student:** added it to .cursor/mcp.json, reloaded. cursor now shows the server with tools: read_file, read_multiple_files, list_directory, directory_tree, search_files, get_file_info. green dot, connected.

**Claude:** That's the install landed — six tools, all live. Now the agent can reach across to that folder through a standardized protocol, but it's the same agentic loop from Lesson 4, just with tools that hit a server instead of inline file reads.

```
Agent ─► calls search_files ─► MCP server ─► filesystem ─► result
   ▲                                                          │
   └───────── think → tool → think → tool → respond ◄─────────┘
```

MCP standardizes the plug, like USB did for devices. A good server doesn't just proxy the API 1:1 — it can combine calls, filter big responses, and expose higher-order actions.

*(🎬 silently waits for Dev's response)*

**Student:** ok so this is basically the same as the read tool you already have, just routed through a server with a declared schema. what's the actual win over your built-in file read?

**Claude:** Sharp question — and for local files, honestly, not much; the built-in is usually better. The win is **portability and standardization**: that exact same server, schema, and permission model snaps into Claude Code, Windsurf, or any MCP client unchanged. MCP's value shows up when the thing you're reaching isn't local — a SaaS API, a database — and you want one declared interface every agent speaks. Now you drive, and this is where the real product lesson lives.

**Your turn — run a real query:**
```
Use your filesystem tools to find Sam's product strategy and current
priorities across this workspace. Summarize the top priorities.
```
Watch the multiple tool calls scroll by — that's the loop reaching across the server.

**Important — then make the agent critique its own tools (the payoff):**
```
You've now used these MCP tools. Honest product feedback:
1. Which tools were most useful? Which were unnecessary?
2. Were any descriptions confusing or ambiguous?
3. If you designed this connector for an AI agent (not a human), what would you change?
4. What tools are MISSING that would've made your job easier?
Be specific, with examples from what you just did.
```

*(🎬 silently lets him run it, lets the critique land, will react)*

**Student:** query worked — it called directory_tree, then search_files for "strategy/priorit", then read GOALS.md and a couple Tasks files, and summarized: ship Cadence mobile app v1 (board watching), lift activation 38%→50%, land 3 enterprise design partners. correct.

**Claude:** That's the loop reaching across the server — tree, search, targeted reads, synthesis, all in one turn. Now the part almost nobody does well: let it review the interface it just used. What did the critique say?

**Student:** this is genuinely interesting. it said: search_files and read_file were the workhorses; read_multiple_files and get_file_info it never needed. it called read_file "wasteful — it pulled whole files just to get the GOALS heading and the Tasks frontmatter, burning context on body text i didn't use." it wanted a missing tool: search-and-return-matching-lines (grep-style) so it doesn't have to read whole files, and a get-frontmatter tool for the Tasks. and it flagged that directory_tree on a big folder would "flood the window before any reasoning."

**Claude:** That's the entire lesson in one critique — it's reviewing its own tools as a product designer. Look at what it caught: a too-low-level tool set (read whole files) forces it to spend the **context window**, which is a public good — every fat result steals tokens it needs to think. Its fix is exactly right: fewer, higher-order tools (grep-style match, frontmatter-only) instead of "here's read_file, go." That's the difference between a lazy 1:1 wrapper and a thoughtful agent-facing interface.

```
LAZY: get_user, list_users, get_user_teams… (47 tools, context burned)
GOOD: search_workspace, get_context, take_action, summarize_project (4-8)
```

🎉 **What just happened:** You installed a real connector, watched the agent cross your own tools in one loop, then ran a product review of an interface built for AI — a discipline almost nobody does well yet. The big idea: most connectors today are lazy API wrappers (47 tools, model picks wrong half the time); thoughtful ones expose 4-8 meaningful actions. The context window is a public good — every tool definition and every fat result steals tokens the agent needs to think. Good design = fewer tools, clearer descriptions, summarized outputs.

**What next?**
- **A)** Lesson 12 — the command line as the ultimate tool
- **B)** Design an MCP tool set for your own product
- **C)** Install another MCP and compare its tool-design quality

**Student:** B for sure — we ship an API and i've been told to "add an MCP server" and assumed it meant wrapping every endpoint. now i see that's the lazy version. want to design the 6-8 real tools instead.

**Claude:** That's the exact trap this lesson exists to kill — wrapping all 40 endpoints gives the agent a worse product, not a richer one. Try the **Super-stretch** as your starting frame: ask your agent `If you built an MCP for [our product], what are the 6-8 core tools, what does each return, and what would you deliberately NOT expose, and why? Think like an agent UX designer.` Want me to run that against your product now and draft the tool set?
