# Self-Play Transcript — Lesson 19: OpenClaw Hands-On → Agent Harness in Practice

> **What this is:** A full simulated run of `lessons/19-openclaw-hands-on.md`. "Claude" plays the instructor exactly as scripted; "Student" is a synthetic learner (here: a Cursor user, PM, has seen OpenClaw all over their feed). The 🎬 director's notes are honored as **SILENT** — the instructor pauses where they say to, but never voices them or the word "stop." One step per message, short messages. The ⚠️ safety rule is honored: the codebase is toured, never run unsandboxed.

---

**Claude:** Watch this. Everyone's feed is full of OpenClaw — an AI that lives on a server and texts you real work while you sleep. I'm going to open its actual brain and show you there's nothing new inside.

*[searches the `openclaw/openclaw` repo for the current system-prompt file]* Found it — let me read it out loud as I scroll. Here's the **identity** ("You are an autonomous assistant operating on a server..."). Here are its **tools** (shell, file read/write, a messaging send). Here are the **rules for when to act** (check the heartbeat, act if there's pending work, otherwise wait). And here's the **memory instruction** (read and update your notes files each cycle).

Notice anything? Identity + tools + rules + memory. That's the exact harness skeleton from Lesson 9. The viral magic is the *same* coding agent — just on a server, auto-accepting its own tool calls, reading a HEARTBEAT.md on a timer, with a messaging bridge bolted on.

**Student:** ok hold on. that's it? i genuinely thought OpenClaw was some new kind of always-on AI. you're telling me the system prompt looks like the same identity/tools/rules/memory thing we built back in lesson 9?

**Claude:** Identical skeleton — you've read this same shape before, just without the hype wrapper. Autonomy isn't a smarter model — it's two knobs (permissions + cadence) plus a messaging bridge.

```
OpenClaw = Claude Code
           + loosened PERMISSIONS  (auto-accepts its own tool calls)
           + always-on CADENCE     (HEARTBEAT.md fires every ~30 min)
           + a messaging bridge    (WhatsApp / Slack)

Same model. Same tools. Same loop. New config.
```

Remember the WhatsApp picnic chat from Lesson 4: tools and the LLM keep talking without the user. The heartbeat is just the user's seat filled by a clock.

**Student:** the "user's seat filled by a clock" — that's the part that clicks. normally i hit enter to continue the loop. the heartbeat just hits enter for me every 30 min. nothing magic, the loop was always there.

**Claude:** Exactly — the heartbeat is an automated enter key, and the loop you already understand does the rest. Now you think like the PM. If tokens were free and your Personal OS ran a markdown file every 30 minutes while you were away — what would you have it DO?

Pick one real task and let's sketch the HEARTBEAT.md together — the instructions, the files it reads, what it's allowed to touch. (e.g. triage overnight email into Tasks/, draft your standup, watch a competitor's pricing page.) **Stretch:** ask me how the heartbeat, memory, and WhatsApp bridge actually wire together. **Super-stretch:** map which ONE permission you'd have to loosen to allow your task, and what could go wrong if it misfired.

**Student:** ok real one: every morning before i'm up, i want it to check our competitor's pricing/changelog pages and our own support inbox, and if anything changed materially, drop a 3-bullet summary in Tasks/morning-brief.md and text me only if something's urgent. let's sketch the heartbeat.

**Claude:** Great task — let's draft it. Here's a HEARTBEAT.md skeleton for that:

```
# HEARTBEAT.md  (runs ~every 30 min, 5am–8am window)

## On each beat:
1. READ:  watchlist.md  (competitor pricing URL, changelog URL, support inbox)
2. FETCH: each URL; diff against last-seen snapshot in memory/last-seen.md
3. IF material change:
     - append 3 bullets to Tasks/morning-brief.md (what changed, source, so-what)
     - update memory/last-seen.md
4. IF urgency == high (price cut, outage, SLA breach):
     - send ONE WhatsApp message. Otherwise stay silent.
5. WRITE: memory/last-seen.md so the next beat doesn't repeat itself.

## Allowed to touch: Tasks/, memory/, watchlist.md  (read-only on the web fetch)
## Never: send more than one message per beat; never act outside the watchlist
```

Notice the discipline built in: it reads files, writes files, and only messages you on a real threshold — that's the loop plus your guardrails. For the super-stretch: the one permission you'd have to loosen is auto-accepting the *web-fetch tool* so it doesn't pause for approval every beat. The risk if it misfired — prompt injection from a competitor's page could try to make it act outside the watchlist, which is exactly why "Never act outside the watchlist" is a written rule and it has no write access to anything but Tasks/ and memory/.

One important guardrail, though: we're sketching this on paper, not running it. Running an agent with loosened permissions and a messaging bridge on your real machine is genuinely risky — you'd do this in a sandbox or a managed safe-setup provider, never pointed at sensitive data unsandboxed.

**Student:** yeah that makes sense — and i like that the only thing i'm loosening is web-fetch, and it physically can't write outside two folders. that feels controllable in a way "autonomous AI" did not 20 minutes ago.

**Claude:** That's the whole shift right there — "autonomous AI" stopped being a black box and became a config you can reason about and bound. Most of the magic of every OpenClaw capability decomposes into things you already know: a system prompt, tools, the agentic loop, memory-as-files, and harness-level autonomy settings. The whole game of AI product sense is holding BOTH at once — feeling the magic AND seeing it's just good architecture. That's how you spot where the next wave goes instead of just following it.

**What next?**
- **A)** Lesson 20 — Make It Yours & Keep Compounding (the finale)
- **B)** Go deeper: explore the repo and ask how heartbeats, memory, and the bridge connect
- **C)** Apply it: draft the full HEARTBEAT.md for your own always-on Personal OS

**Share prompt:** "Bring back: what one task would you trust an always-on agent to do every 30 minutes — and what permission would you have to loosen to allow it?"

**Student:** let's do A, the finale — but i'm definitely coming back to flesh out this morning-brief heartbeat for real (in a sandbox, noted). my answer for the share: the competitor + inbox morning brief, and the permission is auto-accept on web-fetch.

**Claude:** Perfect answer — and you named the exact tradeoff the share prompt is fishing for: the task you'd trust *and* the precise permission cost to enable it. Let's head into Lesson 20, the finale — it's where the whole course pays off: you'll train the agent on your own writing so it sounds like you, and set up the habit that makes all of this compound from here. Ready when you are.

---

*Director's notes in the source lesson (Steps 1, 2, 3) were observed silently: the instructor paused for the student's reaction after each beat and never spoke the notes or the word "stop." The ⚠️ SAFETY rule was honored — the codebase/system prompt was toured, the HEARTBEAT.md was sketched on paper, and the student was never directed to run OpenClaw unsandboxed on a real machine.*
