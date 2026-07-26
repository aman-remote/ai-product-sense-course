# Self-Play Transcript — Lesson 18: Slice Open Any AI Product → Evals & Product Strategy

> **SIMULATED — self-play QA run.** Claude plays BOTH roles: the **instructor** (following the lesson's "Instructions for Claude" verbatim) and a **synthetic student**. Full successful walk-through of all four steps to the magic moment. Persona: **Marcus**, a PM on a customer-support SaaS, in Cursor, sharp and skeptical, likes to falsify claims himself.

---

**Student:** lesson 18. let's do the product-slicing one.

**Claude:** Watch this. I'll take a product everyone knows — Spotify's AI DJ — and slice it into the parts that go to an LLM versus the parts that are just fast, boring, deterministic code.

The recommendation engine is years-old, non-LLM machine learning — not the frontier model. Your listening history and skips are plain deterministic signals. An LLM only shows up for two things: the spoken DJ banter and parsing your natural-language requests. Playback, search, and licensing are all plain software.

Notice how little of it is actually "the AI." The magic is mostly *what context they feed the model* and *which parts they refused to hand to an LLM at all.*

**Student:** ok that's a good cut. i'd have guessed the recommendations were the "AI" but you're right — that's a recommender system that predates ChatGPT by a decade. the LLM is basically just the voice and the request parser bolted onto an old engine.

**Claude:** Exactly. That's the slice: every AI product is LLM parts + deterministic parts + a context strategy + a set of tools. Once you can draw that line, you can reverse-engineer almost anything.

```
   ANY AI PRODUCT
   ┌──────────────────────────────────────────────────┐
   │  LLM parts       what genuinely needs reasoning   │
   │  deterministic   fast/cheap/exact, keep off LLM   │
   │  context         what to feed, when to reset      │
   │  tools / MCP     what it can reach and act on     │
   └──────────────────────────────────────────────────┘
```

Same four questions every time. The skill is knowing which work to *withhold* from the model.

**Student:** "withhold" is the interesting word there. ok let me drive — i'll slice my own product. we do AI-assisted customer support: agent suggests replies to support reps.

**Claude:** Perfect — something you actually understand. Paste this into your agent; it'll save a file:

```
I'm giving you the name of an AI product. Help me slice it open — figure out how
the AI and non-AI components come together. Save the analysis as a file.

- What parts would you give an LLM?
- What parts would you give to regular, fast, deterministic code?
- How would you manage the context window? What fills it fast? When would you reset
  vs. keep it?
- What tools would it need? Would those tools make sense as MCP or not, and why?
```

**Student:** ran it, saved to `knowledge/slice-support-copilot.md`. the split it produced is genuinely sharper than how i'd pitch it internally:

- **LLM parts:** drafting the reply, tone-matching, summarizing a long ticket thread. that's it.
- **Deterministic:** ticket routing (rules + a classifier we already have), SLA timers, looking up the customer's plan/entitlements, detecting the language, redacting PII *before* anything hits the model.
- **Context:** the customer's last 3 tickets + the current thread + our top 5 relevant help-center articles (RAG). reset per ticket — don't let ticket #41's context bleed into #42.
- **Tools:** `search-help-center`, `fetch-order`, `fetch-entitlements`, `create-followup-task`. it argued help-center search makes sense as MCP (reusable, read-only, other internal agents want it too) but `create-followup-task` should NOT be MCP — it's a write action tightly coupled to our ticketing schema and you want a tight, audited, non-generic interface around writes.

that MCP-vs-not distinction is the part i hadn't thought through. read-only reusable = MCP; coupled write = keep it close.

**Claude:** That's the real judgment call — and you got it. Now make it reusable so you can point it at anything forever:

```
Now distill those questions into a reusable slicing.md template (just the framework,
not this product's answers), then apply slicing.md to a different product: Granola.
```

**Student:** done — `knowledge/slicing.md` is now a clean blank framework, and it ran it on Granola. the Granola result surprised me: it flagged that the *timestamp of when you typed a note* is a deterministic signal Granola uses to align your notes to the right moment in the transcript. people assume the LLM is "figuring out what you meant" — but a lot of it is just a timestamp doing the work. that's exactly your "withhold from the model" point.

**Claude:** That's the one that surprises everyone — a deterministic input doing work people credit to the model. You've now got a `slicing.md` you can aim at any product forever. Now the half nobody does: how would you *prove* the LLM part of YOUR product actually works? Not a benchmark — your own test cases.

```
For the product I just sliced, write 3 concrete eval cases for its main LLM step:
each with an input, and what a GOOD output must include vs. a FAIL. Then run all 3
against a cheap/old model and a strong model, and show me a pass/fail table.
```

**Student:** this is the part i've been avoiding doing at work, so good. it wrote 3 cases for the reply-drafting step:

1. **Angry customer, billing error** — GOOD: acknowledges the error, states the refund amount from the ticket data, no false promises on timing. FAIL: invents a refund date, or gets defensive.
2. **Vague "it's not working" ticket** — GOOD: asks one specific clarifying question, doesn't guess the product area. FAIL: assumes which feature, drafts a confident wrong answer.
3. **Multi-part question (refund + how-to)** — GOOD: addresses BOTH parts. FAIL: answers only one.

pass/fail table:

```
Case                     cheap/old model   strong model
1 billing refund         PASS              PASS
2 vague ticket           FAIL (guessed)    PASS
3 multi-part question    FAIL (1 of 2)     PASS
```

so the cheap model is fine when the answer is grounded in ticket data (case 1) but falls apart exactly where it needs to *restrain* itself — not guessing (2) and not dropping a sub-question (3).

**Claude:** That gap — not a leaderboard — is what tells you which model you actually need. The cheap model handles grounded extraction; it fails on judgment and completeness. So you might route: cheap model for data-grounded replies, strong model for vague or multi-part tickets. That's an eval: repeatable tests on your own cases and your own quality bar. "Evals, not benchmarks." It's how every serious AI product decides what's good enough to ship.

**Student:** the routing idea falls right out of the table. i could run case 2 and 3's pattern as a gate — if the ticket is vague or multi-part, escalate to the strong model; otherwise cheap. that's a real cost decision backed by my own tests, not a vibe.

**Claude:** 🎉 You just used every primitive from this course as a *diagnostic lens*: model choice, atomic tools, context engineering, RAG, MCP, system prompts. And you hit the real strategy question — if everyone calls the same Claude/GPT API, what's the innovation? The model is becoming a commodity. Your moat is everything around it: the data you can reach, the skills you've built, the UX, the reliability you engineered, and how deeply you know your industry. "Your moat is not the model. Your moat is everything you build around it." And you prove it works with evals, not a leaderboard.

What next?
- **A)** Lesson 19 — OpenClaw hands-on (the ultimate slicing capstone)
- **B)** Run `slicing.md` on three more products back to back
- **C)** Slice your OWN product and list its real moat

**Student:** quick on C before i go to 19 — our moat from the shortlist isn't the model, obviously. it's two things: the entitlements/order data we can reach that a generic chatbot can't, and the audited, schema-tight write actions. the part i was surprised i'd *withhold* from the LLM is PII redaction — i'd never let the model decide what to redact; that's deterministic, runs before the model, no exceptions.

**Claude:** That's the lesson fully landed — your moat is the data reach plus the engineered reliability, and the sharpest instinct is what you refuse to hand the model at all. On to 19.

---

**Where it landed:** Student sliced his own product cleanly, hit the MCP-vs-coupled-write distinction unprompted, was genuinely surprised by the Granola timestamp example, built a reusable `slicing.md`, ran a real 3-case eval that exposed the cheap model's *restraint* failures, and derived a model-routing decision plus named his real moat. All four steps complete, magic moment landed on the eval table.

**Self-play note (QA):** Clean run. Student is the "Dev/skeptic"-style power user the test flagged as hard to convince — but the demo claims here are falsifiable (he checked the Spotify recommender cut himself) and the eval table is concrete, so no disengagement. No overgeneralization tripwires hit; the lesson copy says "every AI product is LLM + deterministic + context + tools," which the student accepted because the slice was demonstrable rather than asserted.
