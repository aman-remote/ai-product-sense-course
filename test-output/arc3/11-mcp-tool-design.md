# Self-Play Transcript — Lesson 11: MCP & Thoughtful Tool Design → MCP & Tool Design

> **⚠️ SIMULATED — self-play QA artifact.** Claude plays BOTH roles: the instructor (following this lesson's "Instructions for Claude" verbatim) and a student persona reacting in character. Persona: **Lena**, a PM at a workflow-SaaS company evaluating whether to ship an MCP server for her own product. She has a personal Notion workspace (no admin wall). Running Claude Code. Healthy end-to-end run; the tool-design critique is the payoff.

---

**Claude:** MCP = Model Context Protocol — a standard way to give an agent new hands beyond local files. Before you wire one up, which tool do you actually use at work — Notion, Linear, Slack, Postgres? I'll show you the shape, then you install the one you'll really use.

**Student (Lena):** notion, all day. i have a personal workspace too so no IT approval needed.

**Claude:** Perfect — Notion's the easiest, and personal workspace sidesteps the admin wall. Once connected, the agent gains tools like `notion-search`, `notion-fetch`, `notion-create-pages`. Your turn — install it in Claude Code:

```
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

A browser window pops open — just click **Allow** to authorize (no API token to hunt for). You just gave the agent new hands: same model, bigger toolkit.

**Student (Lena):** ran it. browser opened, "Authorize access," picked my personal workspace, clicked Allow. terminal now lists notion-search, notion-fetch, notion-create-pages, notion-update-page. they're showing up as available tools.

**Claude:** That's the install — the agent can now reach across the network. But it's the same agentic loop from Lesson 4, just with tools that hit an API instead of local files.

```
Agent ─► calls notion-search ─► MCP server ─► Notion API ─► result
   ▲                                                          │
   └───────── think → tool → think → tool → respond ◄─────────┘
```

**Claude:** MCP standardizes the plug, like USB did for devices. A good server doesn't just proxy the API 1:1 — it can combine calls, filter big responses, and expose higher-order actions.

**Student (Lena):** "standardize the plug" clicks for me. so any agent that speaks MCP can use my notion the same way. that's the portability pitch.

**Claude:** Exactly the pitch. Now you drive — and this is where the real product lesson lives. Run a real query:

```
Search my Notion workspace for our product strategy/roadmap. Summarize the top priorities.
```

Watch the multiple tool calls scroll by — that's the loop reaching across the network.

**Student (Lena):** it called notion-search, then notion-fetch three times on the pages it found, then gave me: "Top priorities this quarter: 1) ship the v2 permissions model, 2) reduce onboarding drop-off, 3) launch the public API beta." that's exactly what's in my roadmap doc. it read across four pages in one go.

**Claude:** That's the loop crossing your own tools. Now the payoff — make the agent critique its own tools:

```
You've now used these MCP tools. Honest product feedback:
1. Which tools were most useful? Which were unnecessary?
2. Were any descriptions confusing or ambiguous?
3. If you designed this connector for an AI agent (not a human), what would you change?
4. What tools are MISSING that would've made your job easier?
Be specific, with examples from what you just did.
```

**Student (Lena):** ok this is genuinely fascinating. it said:

> 1. `notion-search` was essential. `notion-fetch` was useful but I called it three times to read whole pages when I only needed the priorities section from each — wasteful of context.
> 2. `notion-fetch`'s description didn't say whether it returns full page content or a summary; I had to call it to find out it dumps everything.
> 3. For an agent I'd add a `max_depth` or `fields` parameter so I can pull just a section, and I'd have search return short snippets so I often wouldn't need to fetch at all.
> 4. Missing: a `get-page-summary` tool, and a `query-database` tool — I had to fetch and scan instead of asking the database directly.

**Student (Lena):** it's reviewing its own UI. as a designer. of an interface for itself.

**Claude:** That's the discipline almost nobody does well yet — tool design *as product design*, where the description is the UI label and the output shape steers the agent's reasoning. Notice its core complaint: a tool that returns too much burns context it needed for thinking.

**Student (Lena):** going for the stretch — i asked it to describe notion-search verbatim.

**Student (Lena):** it printed the full schema: name, a description string, params (`query` required, `filter` optional), and the return shape (list of page objects with id/title/url). so THAT paragraph is what the model reads to decide when to use it. the description literally is the product copy.

**Claude:** And that's the whole lesson in one artifact: the schema is the agent's UI. A vague description = a confused agent, same as a bad button label confuses a user. Want the super-stretch — reverse-engineer what an MCP for *your own product* should expose?

**Student (Lena):** yes, this is the part i actually need. it gave me 7 tools for our product — search_workspace, get_item_context, create_item, update_status, query_items, summarize_project, take_bulk_action — and said it'd deliberately NOT expose raw per-field CRUD endpoints because "an agent picks the wrong one half the time and it burns context." 7 meaningful actions instead of our 40 REST endpoints.

**Claude:** 🎉 What just happened: you installed a real connector, watched the agent cross your own tools in one loop, then ran a product review of an interface built for AI. The big idea: most connectors today are lazy API wrappers (47 tools, model picks wrong half the time); thoughtful ones expose 4-8 meaningful actions. The context window is a public good — every tool definition and every fat result steals tokens the agent needs to think.

```
LAZY: get_user, list_users, get_user_teams… (47 tools, context burned)
GOOD: search_workspace, get_context, take_action, summarize_project (4-8)
```

**Claude:** What next?
- **A)** Lesson 12 — the command line as the ultimate tool
- **B)** Design an MCP tool set for your own product
- **C)** Install another MCP and compare its tool-design quality

**Student (Lena):** B — but i basically just started it. our eng team was about to mirror all 40 REST endpoints as 40 tools. that's the lazy wrapper, and now i can name *why* it's wrong: context cost and wrong-tool-selection. i'm taking the 7-tool sketch to them. then A.

**Claude:** That's exactly the intervention the lesson is for — and you can back it with Anthropic's own finding that bloated tool sets degrade agent performance. Fewer, clearer, summarized. Ready for Lesson 12 — where you'll see the one "tool" with more reach than any MCP: the command line?

**Student (Lena):** ready.

---

**Run notes (self-play QA):** Clean pass. Personal Notion workspace avoided the admin-approval wall (the documented L11 blocker for work SaaS) — sample-connector fallback not needed here but remains the path for blocked students. All three steps fired with STOPs honored. Real query produced genuine multi-call loop; the self-critique (Step 3 payoff) landed hard and surfaced the intended insights (over-fetching, context cost, missing higher-order tools). Stretch (verbatim schema = the UI) and super-stretch (design your own 4-8 tools) both connected directly to the student's real product decision (option B). No friction; nothing to flag.
