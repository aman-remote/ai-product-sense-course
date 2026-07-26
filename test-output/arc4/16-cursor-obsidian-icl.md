# Self-Play Transcript — Lesson 16: Make It Sound Like You — Fine-Tuning vs In-Context Learning (Arc 4 Capstone)

> **What this is:** A full self-play run of `lessons/16-cursor-obsidian-icl.md`. Claude follows the lesson script exactly (one step per message, STOP and wait); the student is simulated as a realistic learner. The zero-shot vs few-shot "say no" drafts are produced inline so the voice swing is visible, not asserted. Ends with a self-play verdict that also checks the capstone "you've touched every primitive" claim.

**Persona:** Jules — founder/operator, writes a lot, hates that AI makes her sound like a press release. Has done lessons 1–15. Working in Cursor.

---

**Claude:** One of the most useful little uses of AI is helping you say no — to invites, opportunities, events. Watch what happens when I just ask cold. Here's a real-ish invite:

> *"Hi Jules — loved your talk at SaaStr. I'm building in the same space and would love 30 min to pick your brain on go-to-market. Any time next week work?"*

Running **zero-shot** — *"I have a hard time saying no... Help me say no to this: [message]"*:

> "Hi [Name], thank you so much for reaching out and for your kind words about my talk! I really appreciate your interest in connecting. Unfortunately, due to my current commitments, I'm unable to schedule a call at this time. I wish you the very best of luck with your venture, and I hope our paths cross again in the future. Warm regards, Jules"

Technically fine. Polite, competent, and completely generic — that's not how a real person talks. It's missing the actual reasons and rhythm of how *you* decline. **STOP.**

**Student (Jules):** oof. "I wish you the very best of luck with your venture." nobody has ever typed that sentence sincerely. that's a HR autoresponder. yeah, not me.

---

**Claude:** Now the only change: I give it a few examples of how I actually say no. No retraining, no settings — just examples in the prompt. Re-running with **few-shot** (using the sample voice lines):

> *...Help me say no to this: [same message]*
> *Examples of how I say no that landed well:*
> *- Right now I'm in a "saying no" phase to new engagements while I focus on the next push.*
> *- I'd love to connect — honestly though, my schedule's really tight so I'm keeping calls to a minimum.*
> *- I have to hit pause on this. I need to put more focus into ____.*
> *- I'm being extra disciplined about focus right now.*
> *- I wish I could say yes, but I have to cut down on commitments to stay focused.*

Result:

> "Hey — thank you, that means a lot. Honestly I'm in a 'saying no' phase right now to keep my focus on the next push, so I'm keeping calls to a real minimum. I wish I could say yes — I just have to be disciplined about it at the moment. Rooting for you in the same space."

Same model, same task — but now it borrows my phrasing ("saying no phase," "the next push," "be disciplined") and my reasons. That swing came entirely from five lines of example. That's few-shot, and the model was never trained to sound like me. **STOP.**

**Student (Jules):** ok that's eerie. "rooting for you in the same space" is exactly the kind of thing I'd actually send. and it's warm but it's a clear no. all from five bullet points pasted in?

**Claude:** That's the whole trick — let me name it.

---

**Claude:** Two ways to make AI "know" something: **fine-tuning** (retrain the weights — costly, slow, ML skill) or **in-context learning** (hand it the info at runtime — ~free, instant, just type or write a file). You just did the second.

```
  FINE-TUNING                 IN-CONTEXT LEARNING (few-shot)
  retrain the weights         paste examples in the prompt
  $$$, hours, ML skill        ~$0, instant, anyone
  redo it to update           edit a line to update
  ── rare (≈5%) ──            ── almost everything (≈95%) ──
```

Every file in your Personal OS, every AGENTS.md, every retrieved doc, every example like the ones you just pasted — all in-context learning. **STOP.**

**Student (Jules):** wait so my whole AGENTS.md from lesson 10 is the same mechanism as those five "say no" lines? it's all just... examples and context loaded at runtime?

**Claude:** Exactly — system prompt, retrieved docs, pasted examples, project files. Different surfaces, one mechanism. Which is why fine-tuning is the ~5% case.

---

**Claude:** Now you drive. Make it learn a pattern from YOUR examples. Pick something with a voice or format only you have — how you write task descriptions, how you open a tricky email, your standup style. Give 2–3 real examples, then ask for a new one:

```
Here are 3 examples of how I write [X]: [paste]. Now write a new one for [situation], matching my pattern exactly.
```

**Stretch — save your voice:** drop a `voice-samples.md` into your Personal OS with things you've actually written, then ask the agent to draft "in my voice, using voice-samples.md." Now it's persistent ICL — every future session sounds like you.

**Super-stretch — Obsidian (optional):** open your Personal OS folder as an Obsidian vault, edit a file in Cursor, watch it appear in Obsidian instantly — two interfaces, one folder of plain files, no sync service. Nice illustration of "files as the data layer," but the ICL exercise above is the real point. **STOP.**

**Student (Jules):** did it. gave it 3 of my real cold-email openers — I always open with a specific detail about the person, never "I hope this finds you well." asked for a new one to a potential design partner. it nailed it — opened with "saw you just shipped the CSV-import thing people kept begging for" which is *exactly* my move. then I made voice-samples.md with like 8 things I've written and asked for a LinkedIn post draft "in my voice" — first draft sounded like me, no em-dash-laden AI throat-clearing.

then I opened the folder in Obsidian out of curiosity. edited a task in Cursor, watched it update in Obsidian live. same file, two windows. that finally made "files as the data layer" click — there's no database, it's just markdown on disk.

**Claude:** That cold-email opener test is the cleanest possible proof: the pattern wasn't "write an email," it was *your specific move* — lead with a concrete detail — and it generalized that from three samples. And `voice-samples.md` just turned a one-time trick into persistent ICL. The Obsidian moment is the bonus: same plain files, interchangeable interfaces.

---

**Claude:** 🎉 What just happened: you changed the model's output dramatically without touching the model — just by adding examples to the context. That's in-context learning, and few-shot prompting is its sharpest form: 2–5 examples beat paragraphs of instructions. It's genuinely surprising it works at all — the model is doing something it was never explicitly trained to do. This is why fine-tuning peaked years ago for most use cases, and why you don't have to spell everything out in AGENTS.md: give it examples and it figures out the pattern. And by now you've touched EVERY primitive hands-on — model choice, atomic tools, the agentic loop, harness engineering, context engineering, markdown, system prompts, RAG, nondeterminism, and now in-context learning — not from a textbook, but by building a system for yourself and watching it work.

What next?
- **A)** Lesson 17 — Subagents & multi-agent systems (context segregation)
- **B)** Build a richer `voice-samples.md` and make every draft sound like you
- **C)** Review the primitive map and connect each one to your product

Share prompt: "Bring back the generic 'no' vs. your few-shot 'no' — paste both and show the cohort the difference five examples made."

**Student (Jules):** B first, then A. I want every draft going through voice-samples.md from now on. and honestly — going back over the arc, I did touch all of those. I didn't read about RAG, I caught a gap in my own ops with it. that's a different kind of knowing.

---

## Self-Play Verdict

**Ran clean — and works as a capstone.** The zero-shot → few-shot swing is the cleanest demo in the whole course because the *only* variable is the five example lines, and the inline before/after proves it: "I wish you the very best of luck with your venture" → "rooting for you in the same space." A student cannot miss the difference.

**What landed:**
- The "say no" task is genuinely relatable, so the voice transformation feels personal, not academic. Jules's "nobody has ever typed that sentence sincerely" is the intended reaction to the generic draft.
- The student's own realization — "my whole AGENTS.md is the same mechanism as these five lines" — is the exact conceptual unification the lesson wants (ICL = system prompts + retrieved docs + examples, one mechanism). Hitting that in the student's own words is the capstone working.
- The cold-email-opener test produced the strongest proof because the pattern learned was a *personal idiosyncrasy* (lead with a concrete detail), not a generic format — exactly what the lesson means by "teach it something only you know."
- `voice-samples.md` correctly reframed from one-shot trick → persistent ICL.

**Friction watch (did NOT break here, but flagged):**
- **Obsidian correctly demoted.** The Reference Material explicitly deprecates the old Obsidian-kanban exercise as unreliable across models and makes sync an optional finisher. The self-play respected that — the ICL "say no" / voice exercise carried the lesson, and Obsidian was a 30-second bonus. This is the right call; promoting Obsidian to the spine would reintroduce the deprecated flakiness.
- **Lucky-one-shot trap:** the Reference Material warns a single good example could be nondeterministic luck — worth the agent gently suggesting the student re-run or add examples to stabilize. Didn't bite here (Jules used 3), but a student who pastes one example and gets a great result may over-trust it.
- **Capstone "every primitive" claim:** the closing list (model choice → atomic tools → agentic loop → harness → context engineering → markdown → system prompts → RAG → nondeterminism → ICL) maps cleanly to lessons 1–16. The claim holds; it's not overreach.

**No fixes required.** The zero-shot/few-shot spine is the course's single most reproducible magic moment — keep it as the capstone, keep Obsidian as bonus.
