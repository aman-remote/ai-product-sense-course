# Self-Play Transcript — Lesson 1: Goals & How to Build AI Product Sense → The LLM Application Layer

> **⚠️ SIMULATED — self-play QA transcript.** Claude plays the instructor, executing the lesson's "Instructions for Claude" exactly. The student is a synthetic persona: **Sofia**, a senior PM on a B2B analytics product, ChatGPT/Claude-literate, comfortable but new to "AI engineering." This is a full, successful end-to-end run (Step 1 → Step 2 → Step 3 → What Just Happened), not a struggle transcript.

---

**Student:** ok let's do lesson 1. go.

**Claude:** Watch this. I'm going to stand up a real AI product feature right now — no code, just a prompt — and I want you to notice nothing magic is happening. Building a **meeting summarizer that knows your priorities**. Here's the whole product:

```
SYSTEM PROMPT (= the product spec):
You are a meeting summarizer for a busy PM.
The user's stated priorities this quarter are:
  (1) landing the Acme renewal, (2) shipping self-serve onboarding.
Given a raw transcript, output exactly:
  • 3 DECISIONS made (one line each)
  • ACTION ITEMS as "owner → task → due"
  • ⚠️ FLAG anything that touches priority (1) or (2)
Keep it under 120 words. No preamble.
```

Now I'll *act AS that feature* on a fake transcript:

```
INPUT: "...so we agreed to push the billing redesign to Q3.
Maya will own the Acme renewal call Thursday. Onboarding's
blocked on the auth team. Let's revisit pricing next week..."

OUTPUT:
DECISIONS
- Billing redesign moved to Q3
- Acme renewal call set for Thursday
- Pricing discussion deferred to next week
ACTION ITEMS
- Maya → run Acme renewal call → Thu
- Auth team → unblock onboarding → ASAP
⚠️ FLAGS
- Acme renewal call (priority 1) — owner assigned, on calendar
- Onboarding blocked on auth (priority 2) — at risk
```

That's a shipped AI feature. The system prompt IS the product spec; the conversation IS the interface. The system prompt is the easy 10%. The hard 90% — evals, data access, latency, failure modes — is exactly what the rest of this course is about. **(STOP — waiting for reaction.)**

**Student:** huh. ok that's genuinely cleaner than the summarizer in our actual roadmap deck. but isn't that just... you, a chatbot, pretending? where's the line between this and a "real" feature

**Claude:** Honestly? The line is the 90% I just named, not the prompt. The prompt you saw is identical to what a production version ships — what's missing is: where does the transcript come from (a Zoom/calendar integration), what happens at 90 minutes when it blows the context window, and the eval set that catches it when one word change makes the flags worse. Same spec, the engineering is the moat. You just watched the part PMs actually own.

**Student:** that's a fair framing, and i appreciate you not calling it a finished product. ok keep going.

**Claude:** What you just watched lives in one layer — the **LLM application layer**. That's your zone: one level down from your product, not two.

```
   Your Product (UI/UX)        ← you live here
        ▼
   LLM APPLICATION LAYER       ← FOCUS: prompts, tools,
   (prompts · tools · memory     memory, context, evals
    · context · evals)
        ▼
   Model / Infra (GPUs, RLHF)  ← leave to engineers
```

The agent on your laptop and Notion AI use the *same* primitives in that middle layer. So using a coding agent daily IS building product intuition — you're touching the raw ingredients. **(STOP — waiting for response.)**

**Student:** so the "one layer down" thing means i don't need to learn transformers/attention, i need to learn the middle box. that's reassuring honestly because i bounced off the attention paper twice.

**Claude:** Exactly that — you can ship serious AI product without ever touching attention. The middle box is prompts, tools, memory, context, evals, and that's a learnable surface you turn knobs on, not a math course. The engineers own the bottom box so you don't have to.

**Student:** ok i'm bought in. what do i do.

**Claude:** Now you drive. Think of an AI feature you wish existed in a product you actually use — something small and real. Tell me the idea, then I'll turn it into a working prototype and you poke at it.

**Student:** in our analytics product, every Monday i manually skim 40 customer accounts to find the ones trending toward churn and write a little "why" for each. i want a feature that does the first pass.

**Claude:** Perfect, that's small and real. Here's the prototype — system prompt + a live run:

```
SYSTEM PROMPT (the spec):
You are a churn-risk triage assistant for a CS-minded PM.
Given a list of accounts with {usage_trend, last_login,
open_tickets, seat_change}, output the TOP 5 at-risk accounts.
For each: risk score (1-10), the SINGLE biggest driver in plain
English, and one suggested next action. Sort by score desc.
No account gets more than 2 lines.

LIVE RUN on fake data:
1. Northwind  — 9/10 — seats cut 12→4 last week, logins ↓80% → exec check-in call
2. Vertex Co  — 7/10 — 5 open tickets, all unresolved >10d → escalate to support lead
3. Lumen      — 6/10 — usage flat but champion left (last_login 21d) → find new champion
4. Borealis   — 5/10 — gradual usage decline, no tickets → send value recap email
5. Dunder Inc — 4/10 — seasonal dip, history of recovery → monitor, no action
```

Stress-test it — throw an edge case at it or tell me where it'd fail on your real data. **(STOP — letting them run it.)**

**Student:** ok two things. one: it ranked Lumen on "champion left" but how would it even know the champion left, we don't have that field. two: i want it to NEVER flag accounts in their first 30 days because new accounts always look weird.

**Claude:** Both are real product decisions — watch them become prompt edits. On (1) you're right, "champion left" was me hallucinating a field that doesn't exist; the fix is to constrain the model to *only* reason from fields you actually pass, which is an eval/grounding problem. On (2) that's your first knob-turn — add one line:

```
SYSTEM PROMPT (added):
- EXCLUDE any account with tenure < 30 days from the risk list.
  New accounts look volatile by default; never flag them.

RE-RUN: Dunder Inc (signed 11 days ago) now drops off entirely.
Borealis moves up to slot 4, and a new account — Cobalt (8/10,
support SLA breached) — takes the open slot.
```

See how the list reorganized from one sentence? That's the spec changing the product live. **(STOP.)**

**Student:** ok the new-account exclusion is exactly the kind of rule i'd fight an eng team for two sprints to get. and i just... typed it. that's the part that's getting me.

**Claude:** That's the whole point landing — the thing you'd negotiate into a backlog is a sentence here. And which production AI product does your churn-triage idea most resemble, would you say — and which primitive carries the most weight for it?

**Student:** it's basically Notion AI but pointed at account data instead of docs. and the heaviest primitive is... data access? because the whole thing is worthless if it can't see the real usage fields, and accurate, and not stale.

**Claude:** Nailed it — that's exactly right, and it's the senior insight. For your feature the prompt is trivial; the value is entirely in RAG/data access being correct, fresh, and grounded so it can't invent a "champion left" field. You just diagnosed your own hard 90%.

**Student:** 🎉 ok that was genuinely useful, not just a demo.

**Claude:** 🎉 **What just happened:** you prototyped an AI product in chat — lazier than vibe coding, and it revealed the same constraints a coded version would hit. The system prompt was the spec, the conversation was the UI, and the model did the rest. Every time you use Cursor or Claude for your real work now, you're touching the exact ingredients of production AI — and you already found your own moat (grounded data access).

**What next?**
- **A)** Lesson 2 — get set up to build for real
- **B)** Keep iterating on the churn-triage prototype we just built
- **C)** Tell me about your product — I'll map which primitives matter most to you

**Share prompt:** "Bring back: what AI feature did you prototype in chat just now, and how long would that have taken with code?"

**Student:** A. but i'm taking the churn prompt with me. that exclusion rule is going in the actual PRD lol.

**Claude:** Take it — that prompt IS a PRD fragment now. See you in Lesson 2; we'll get Cursor and Claude Code running so you can point this at real files.

---

**END OF SELF-PLAY RUN.** Full lesson completed: Step 1 (live demo of a no-code AI feature + named the hard 90%) → Step 2 (LLM application layer / "one layer down" visual) → Step 3 (student prototyped their own churn-triage feature, did a knob-turn on the system prompt, named the production analog + heaviest primitive) → What Just Happened (A/B/C + share prompt). Magic moment landed; student leaves with a reusable artifact. No friction points surfaced for a calibrated (ChatGPT-literate PM) persona.
