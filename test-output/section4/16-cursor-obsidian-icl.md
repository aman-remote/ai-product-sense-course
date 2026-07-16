# Self-Play Transcript — Lesson 16: Make It Sound Like You — Fine-Tuning vs In-Context Learning

> **Format note:** Full interactive self-play of `lessons/16-cursor-obsidian-icl.md` — the **Arc 4 capstone**. Claude plays the **instructor** (per the lesson's Instructions for Claude) and a representative **student** (Sam, PM at Cadence, with a `Knowledge/voice-samples/` folder in their Personal OS). Every 🎬 director's note is honored as a *silent* pause — never spoken aloud, never the word "stop." One step per message, 3–5 sentences each. This is a culmination — it connects every primitive used so far.

---

**Student:** last one of the arc — lesson 16. ready.

**Claude (instructor):** One of the most useful little uses of AI is helping you say no — to invites, opportunities, events. Watch what happens when I just ask cold. Here's a real-ish invite: a LinkedIn message — *"Hi Sam! Big fan of Cadence. I'm building in the scheduling space too — could I grab 30 min to pick your brain on go-to-market?"* Running **zero-shot**:

```
I have a hard time saying "no" or phrasing it correctly, and I spend too
much energy on it. Help me say no to this: [paste the message]
```

**Zero-shot result:**
> *"Thank you so much for reaching out and for your kind words about Cadence! While I'd love to connect, my schedule is quite full at the moment and I'm unable to take on new meetings. I wish you the very best of luck with your venture and hope our paths cross in the future!"*

Technically fine. But it doesn't sound like a human, let alone like *you* — it's missing the actual reasons and rhythm of how you decline.

*(— silent wait for their reaction —)*

**Student:** yeah that's… aggressively generic. "I hope our paths cross in the future" — I would never. it reads like a form rejection.

**Claude (instructor):** Now the only change: I give it a few examples of how I actually say no. No retraining, no settings — just examples in the prompt (these come straight from your `voice-samples.md`):

```
...Help me say no to this: [same message]

Examples of how I say no that landed well:
- Right now I'm in a "saying no" phase to new engagements while I focus on
  the next push.
- I'd love to connect — honestly though, my schedule's really tight so I'm
  keeping calls to a minimum.
- I have to hit pause on this. I need to put more focus into ____, even when
  it means delaying things I'm excited about.
- I'm being extra disciplined about focus right now.
- I wish I could say yes, but I have to cut down on commitments to stay focused.
```

**Few-shot result:**
> *"Honestly I'd love to — but I'm in a 'saying no' phase right now while we push on mobile v1, so I'm keeping calls to a real minimum. I have to stay disciplined about focus this quarter, even when it means passing on stuff I'd genuinely enjoy. Good luck with the build — it's a great space to be in."*

Same model, same task — but now it borrows my phrasing ("saying no phase," "disciplined about focus") and my reasons. That swing came entirely from five lines of example. That's **few-shot**, and the model was never trained to sound like you.

*(— silent wait for their reaction —)*

**Student:** ok that's uncanny. it grabbed "saying no phase" AND "disciplined about focus" and stitched them into something I'd actually send. five lines did that?

**Claude (instructor):** Five lines did that. Two ways to make AI "know" something: **fine-tuning** (retrain the weights — costly, slow, needs ML skill) or **in-context learning** (hand it the info at runtime — ~free, instant, just type or write a file). You just did the second:

```
  FINE-TUNING                 IN-CONTEXT LEARNING (few-shot)
  retrain the weights         paste examples in the prompt
  $$$, hours, ML skill        ~$0, instant, anyone
  redo it to update           edit a line to update
  ── rare (≈5%) ──            ── almost everything (≈95%) ──
```

Every file in your Personal OS, every AGENTS.md, every retrieved doc, every example like the ones you just pasted — all in-context learning.

*(— silent wait for their response —)*

**Student:** so the whole arc — the AGENTS.md, the RAG'd files, now these voice samples — it's all the same trick: put it in the context, don't retrain.

**Claude (instructor):** Exactly — you just connected the whole arc in one sentence. Now you drive. Make it learn a pattern from YOUR examples. **Important:** pick something with a voice or format only you have — how you write task descriptions, how you open a tricky email, your standup style. Give your agent 2–3 real examples, then ask for a new one in that pattern:

```
Here are 3 examples of how I write [X]: [paste]. Now write a new one for
[situation], matching my pattern exactly.
```

**Stretch — save your voice:** drop a `voice-samples.md` into your Personal OS, then ask the agent to draft "in my voice, using voice-samples.md" — persistent ICL, every future session sounds like you. **Super-stretch — Obsidian (optional):** open your Personal OS folder as an Obsidian vault, edit a file in Cursor, watch it appear in Obsidian instantly — two interfaces, one folder of plain files, no sync service.

*(— silent wait; let them run it —)*

**Student:** I gave it 3 of my real Slack standup updates — I always lead with a 🎯 line, then "shipped / stuck / today", super terse, no fluff. asked it to write today's standup for the board-deck + dashboard situation. it nailed the format: "🎯 unblock Thursday's board deck. Shipped: Tempo slide draft. Stuck: activation dashboard, waiting on data eng schema. Today: chase data eng, then onboarding interviews." that's MY format exactly. then I did the stretch — saved `voice-samples.md` and re-asked in a fresh chat "draft a Northwind reply using voice-samples.md" and it stayed in voice across the session reset.

**Claude (instructor):** That fresh-chat reply staying in your voice is the persistent-ICL payoff — the file *is* the memory, no retraining anywhere in sight. One honesty note: if one example nailed it, run it a couple more times — could be a lucky draw (nondeterminism); more examples stabilize it.

*(— silent wait; react to how well it matched their pattern —)*

**Student:** ran the standup three more times — held the format every time. the 🎯 lead line and the shipped/stuck/today skeleton were rock solid. ok, that's persistent and reliable.

**Claude (instructor):** 🎉 You changed the model's output dramatically without touching the model — just by adding examples to the context. That's **in-context learning**, and few-shot prompting is its sharpest form: 2–5 examples beat paragraphs of instructions. It's genuinely surprising it works at all — the model is doing something it was never explicitly trained to do. This is why fine-tuning peaked years ago for most use cases, and why you don't have to spell everything out in AGENTS.md: give it examples and it figures out the pattern. And by now you've touched EVERY primitive hands-on — model choice, atomic tools, the agentic loop, harness engineering, context engineering, markdown, system prompts, RAG, nondeterminism, and now in-context learning — not from a textbook, but by building a system for yourself and watching it work.

**What next?**
- **A)** Lesson 17 — Subagents & multi-agent systems (context segregation)
- **B)** Build a richer `voice-samples.md` and make every draft sound like you
- **C)** Review the primitive map and connect each one to your product

**Share prompt:** "Bring back: the generic 'no' vs. your few-shot 'no' — paste both and show the cohort the difference five examples made."

**Student:** that primitive list at the end actually landed — I did touch all of those, hands-on, building my own thing. going with B to fatten up voice-samples, then I'll tackle 17. solid capstone.

---

*End of self-play. Director's notes at Steps 1, 2, 3, and 4 were each honored as silent pauses — the instructor never spoke them and never said "stop"; the wait is rendered as the turn handed back to the student.*
