# Self-Play Transcript — Lesson 18: Slice Open Any AI Product → Evals & Product Strategy

> **What this is:** A full simulated run of `lessons/18-slice-open-evals.md`. "Claude" plays the instructor exactly as scripted; "Student" is a synthetic learner (here: a Cursor user, PM on a customer-support SaaS). The 🎬 director's notes are honored as **SILENT** — the instructor pauses where they say to, but never voices them or the word "stop." One step per message, short messages, demo-then-hand-over. Note: this lesson has FOUR steps (slice demo → name it → student slices + saves a template → student proves it with a tiny eval).

---

**Claude:** Watch this. I'll take a product everyone knows — Spotify's AI DJ — and slice it into the parts that go to an LLM versus the parts that are just fast, boring, deterministic code.

The recommendation engine? Years-old non-LLM machine learning, not the frontier model. Your listening history and skips? Plain deterministic signals. The LLM only shows up for the spoken DJ banter and parsing your natural-language requests. Playback, search, licensing — all plain software.

Notice how little of it is actually "the AI." The magic is mostly *what context they feed the model* and *which parts they refused to hand to an LLM at all.*

**Student:** huh. i would've guessed the recommendations were the "AI" part. but that's the old ML system, and the LLM is basically just... the voice and the request parsing on top?

**Claude:** Right — the recommendations are the boring, battle-tested ML engine; the LLM is a thin, charming layer on top that talks and interprets. That's the slice: every AI product is LLM parts + deterministic parts + a context strategy + a set of tools. Once you can draw that line, you can reverse-engineer almost anything.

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

**Student:** "which work to withhold" — that's a mindset flip. i've been assuming more-to-the-LLM is better. ready to try one.

**Claude:** Now you drive. Pick an AI product you use often and actually understand — Spotify's AI DJ, Cal's scheduling agent, LinkedIn's AI job search, a feature in your own product, anything you know well. Paste this into your agent (it'll save a file; if you don't have a `knowledge/` folder it'll just make one):

```
I'm giving you the name of an AI product. Help me slice it open — figure out how
the AI and non-AI components come together. Save the analysis as a file.

- What parts would you give an LLM?
- What parts would you give to regular, fast, deterministic code?
- How would you manage the context window? What fills it fast? When would you reset
  vs. keep it?
- What tools would it need? Would those tools make sense as MCP or not, and why?
```

Then make it reusable, in a second message:

```
Now distill those questions into a reusable slicing.md template (just the framework,
not this product's answers), then apply slicing.md to a different product: Granola.
```

You'll walk away with a `slicing.md` you can point at any product forever. **Stretch:** ask how you'd Wizard-of-Oz it by hand — fake it with no real AI — and what's the dumbest, oldest, cheapest model you could get away with. **Super-stretch:** scale that down to a one-word prompt that works with any model.

**Student:** i did Intercom's Fin (support bot — close to my own product). the split surprised me. i assumed the LLM "knows" the answers. but the agent sliced it as: LLM does intent classification + final answer phrasing, but the actual answers come from RAG over the help-center articles (deterministic retrieval), ticket routing is rules-based, and the "did this resolve your issue" loop is plain product analytics. the LLM is maybe 20% of it.

saved it as knowledge/fin-slice.md, then made slicing.md and ran it on Granola — and yeah, the Granola one flagged that timestamp-aligning notes to transcript is deterministic, not the LLM. i would've gotten that wrong.

**Claude:** That's the surprise that makes the lesson stick — the part you assumed was "the AI knowing things" is mostly retrieval plumbing plus a thin reasoning layer, and the genuinely clever bit (Granola's timestamps) is deterministic context doing work people credit to the model. You sliced it. Now the half nobody does: how would you *prove* the LLM part actually works? Not a benchmark — your own test cases. Paste this into your agent:

```
For the product I just sliced, write 3 concrete eval cases for its main LLM step:
each with an input, and what a GOOD output must include vs. a FAIL. Then run all 3
against a cheap/old model and a strong model, and show me a pass/fail table.
```

Watch which cases the cheap model fails. That gap — not a leaderboard — is what tells you which model you actually need.

**Student:** ran it on Fin's "answer phrasing + intent" step. here's the table it gave me —

```
Case                                  | cheap model | strong model
--------------------------------------|-------------|-------------
1. simple "how do I reset password"   |   PASS      |   PASS
2. multi-intent ("billing AND a bug") |   FAIL      |   PASS
3. out-of-scope ("can you call me?")  |   FAIL      |   PASS
   → must say it can't, not hallucinate
```

so the cheap model is fine for the easy FAQ stuff but it merges the two intents in #2 and on #3 it INVENTED a phone callback feature we don't have. that's the exact failure that'd burn a customer.

**Claude:** And there's your real decision, made on your own cases instead of a leaderboard: the cheap model ships fine for single-intent FAQ, but the moment you hit multi-intent or out-of-scope it either drops a request or hallucinates a feature — case 3 is a trust-killer. That gap is what tells you where you *must* pay for the strong model, and where you can route cheap. That's an eval: repeatable tests on your own cases and your own quality bar. "Evals, not benchmarks." It's how every serious AI product decides what's good enough to ship.

You just used every primitive from this course as a *diagnostic lens*: model choice, atomic tools, context engineering, RAG, MCP, system prompts. And you hit the real strategy question — if everyone calls the same Claude/GPT API, what's the innovation? The model is becoming a commodity. Your moat is everything around it: the data you can reach, the skills you've built, the UX, the reliability you engineered, and how deeply you know your industry. "Your moat is not the model. Your moat is everything you build around it." The way you *prove* any of it works isn't a leaderboard benchmark — it's evals: your own repeatable tests on your own cases. Slice, build, then prove with evals.

**What next?**
- **A)** Lesson 19 — OpenClaw hands-on (the ultimate slicing capstone)
- **B)** Run `slicing.md` on three more products back to back
- **C)** Slice your OWN product and list its real moat from the shortlist below

**Share prompt:** "Bring back: the one AI product you sliced, and the single part you were surprised they DIDN'T hand to an LLM."

**Student:** definitely C — i want to slice our own support product and figure out the moat. gut says it's not the model, it's that we have five years of resolved tickets nobody else can train retrieval on. and the surprise-DIDN'T-hand-to-an-LLM for me was Fin's ticket routing — i assumed that was AI, it's rules.

**Claude:** That's the moat instinct landing exactly where the lesson points — five years of resolved tickets is *data + learning effects*, the kind of edge a competitor can't clone by calling the same API. Let's slice your own product next and name the moat from the shortlist: clever input/output context, distribution, data & learning effects, network effects, opinionated product, 10x experience, system of record, brand trust. Paste me your product's name and the one LLM step you're least sure about, and we'll run the same slice — then a tiny eval on that step.

---

*Director's notes in the source lesson (Steps 1, 2, 3, 4) were observed silently: the instructor paused for the student's reaction after each beat and never spoke the notes or the word "stop." Tool-neutral language ("your agent") used throughout per the lesson's Cursor-majority guidance.*
