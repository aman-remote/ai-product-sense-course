# Self-Play Transcript — Lesson 20: Make It Yours & Keep Compounding → Voice + Compound Returns

> **SIMULATED — self-play QA run.** Claude plays BOTH roles: the **instructor** (following the lesson's "Instructions for Claude" verbatim) and a **synthetic student**. Full successful walk-through of the course finale to the magic moment. Persona: **Kenji**, a fluent non-native English PM (Japan) on a developer-tools product, in Cursor — concepts land fast, idioms occasionally slow him, but copy here is clean.

---

**Student:** Lesson 20. The last one. Ready.

**Claude:** Watch this. Out of the box, the agent writes in "AI voice" — polished, formal, generic. I'll show you how three real samples fix that.

Here's a generic example to read first: *"I hope this message finds you well. I wanted to reach out to provide a brief update regarding the current status of our ongoing initiative."* Reading the fingerprint live: long sentences, hedging openers, "wanted to reach out," "regarding," zero personality. That's the default. It's nobody's actual voice — it's the average of everybody's.

That's the whole mechanism — voice samples are just context files that shape the output. Same context-engineering primitive from Lesson 13, pointed at a person. Now let's point it at YOU.

**Student:** Yes. The generic version is very clear to me — I read many emails like this. "I wanted to reach out" appears in maybe half of them. They all sound the same. So the idea: give it real examples of MY writing, and it copies the pattern instead of the average.

**Claude:** Exactly. Voice is context. And the real lesson of this whole course is what that context does over time:

```
Today (8 hrs) ─▶ 1 week ─▶ 3 weeks ─▶ 2 months
   basic OS     small tweaks  real workflows  feels like
                you needed    you live in     a teammate

The key word in "Personal OS" is PERSONAL. You keep listening
to your own needs and making small changes. Each new model/tool
= an incremental upgrade for you, not a new thing to chase.
```

**Student:** I like "incremental upgrade, not a new thing to chase." Every week a new model launches and I feel behind. This says: I don't chase it, I plug it into the system I already have. Good. Now I make it mine?

**Claude:** Now you make it yours. Drop in 2-3 real things you've actually written — emails, Slack messages, a PRD intro, a LinkedIn post. Real, sent, unedited. (Can't share work writing? A public LinkedIn post or a few fresh lines work too.) Start here:

```
Create a folder called Knowledge/voice-samples
```

Then copy 2-3 real samples into `.md` files inside it.

**Student:** Folder made. I added three: a Slack message to my team about a launch, a reply I sent to a customer about an API change, and one LinkedIn post about developer onboarding. All real, all sent. They are in `Knowledge/voice-samples/` as three `.md` files.

**Claude:** Good — real and sent is what makes this work. Now extract the fingerprint:

```
Read Knowledge/voice-samples/ and describe my writing style in 5 specific bullet
points — sentence length, tone, punctuation habits, words I lean on, how I open
and close.
```

**Student:** It returned this, and it is accurate in a slightly uncomfortable way:

- Short, declarative sentences. Rarely more than 15 words. Often starts a point on its own line.
- Direct, low-hedging tone — states the conclusion first, explains after.
- Uses numbered lists for anything with more than two parts.
- Leans on concrete verbs: "ship," "break," "fix," "unblock." Avoids "leverage," "synergy."
- Opens with the context in one line, closes with a clear next action or a question. Rarely a sign-off beyond the name.

I did not know I always put the conclusion first and explain after. But it is true. I do that.

**Claude:** That's the fingerprint you couldn't see from inside. Now make it reusable — both a skill and a subagent — and decide when you'd use each:

```
Turn this writing guide into a skill AND a subagent (with examples) for when I draft
emails and posts. Explain when I'd use each — and should I add anything to AGENTS.md?
```

**Student:** Done. It made `.cursor/skills/my-voice/` (the skill) and `.cursor/agents/voice-writer.md` (the subagent), both with example before/after pairs from my samples. Its explanation:

- **Skill** — model-invoked, fires automatically when it notices I'm drafting something. Good for "make this sound like me" inline, while I work.
- **Subagent** — I delegate a whole drafting task to it in a clean context. Good when I want a full draft from scratch without my current chat's clutter.
- For **AGENTS.md** it suggested one line: "When drafting third-party communication in my voice, prefer the my-voice skill; for full delegated drafts use the voice-writer subagent." So the rest of my Personal OS knows they exist.

So: skill = automatic helper while I write, subagent = I hand off the whole job. That distinction is clear now.

**Claude:** Clear and correct — automatic vs delegated. Now test it on something real:

```
Draft an email to my manager asking to push a deadline back one week. Use my voice.
```

**Student:** Here is the draft:

> Subject: Moving the SDK v3 deadline one week
> The SDK v3 release needs to move from the 18th to the 25th.
> Reason: the migration guide broke for two large customers in testing. I will not ship a release that breaks their build.
> Three things in flight, all on track otherwise. Plan to fix and re-test by the 23rd, ship the 25th.
> Is the new date a problem on your side?
> — Kenji

This is close to me. The conclusion is first. Short lines. A question at the end. But — I would not write "Three things in flight." That is a little casual-American for me. I would write "The other three workstreams are on track."

**Claude:** That last part is the most important thing you'll do all course. Tell the agent exactly that — "I wouldn't say 'in flight,' I'd say 'the other three workstreams are on track'" — and add it to your voice guide. That feedback loop is how it gets more "you" over time. The draft was 90% there from three samples; the correction closes the last 10%, and the next draft starts from the corrected baseline.

**Student:** I added the note to the skill: "Avoid casual idioms like 'in flight'; prefer plain phrasing — 'on track,' 'in progress.'" I asked it to redraft and it used "The other three workstreams are on track." Now it is me. The idiom thing is exactly my real friction in English, and now my own agent corrects for it automatically. That is genuinely useful to me specifically.

**Claude:** 🎉 You just made the agent sound like you with nothing but in-context examples — no fine-tuning, same primitive as Lesson 16's ICL lesson — and the feedback loop ("that's not quite me, here's why") makes it more you every week. But here's the real lesson: the 8-hour build was never the point. The compounding habit is. When new tech drops, your Step 1 will be to simulate it inside your Personal OS — so you evaluate anything new in minutes instead of chasing it. You came in with people sense; you leave with tech sense too. That combination, in one brain, is where the best product magic happens.

What next?
- **A)** Revisit any lesson — say a number and we'll go deeper
- **B)** Plan your next two weeks of small Personal OS upgrades
- **C)** Slice open an AI product you're curious about and design how you'd build it

**Student:** Let me do the stretch first — summarize my course takeaways in my voice and tell me what to prioritize next quarter.

**Claude:** Run it:

```
Summarize my course takeaways in MY voice, then based on these and my top goal —
ship a self-serve onboarding flow for our SDK next quarter — what should I
prioritize next quarter at work?
```

**Student:** It wrote the summary in my voice (short lines, conclusion first — correct), then prioritized: (1) build an eval set for the onboarding agent's first-reply quality *before* building features, using the slicing + evals method from Lesson 18; (2) a voice-writer subagent for the customer-facing docs so they sound consistent; (3) a HEARTBEAT-style nightly job to triage new SDK-issue reports into a backlog. It connected three different lessons to one real goal. That is the "teammate" feeling from the diagram.

**Claude:** That's the finale fully landed — your system reasoning across the whole course, in your voice, pointed at your actual next quarter. The ONE small upgrade to make this week is the thing that compounds; pick it and check back in a month.

**Student:** My one upgrade this week: feed it five more real samples and correct two more idioms, so the voice is solid before I point it at our public docs. Small, but it compounds. Thank you — this is the first AI course where I leave with a system, not just notes.

**Claude:** That's the whole point — the system is the seed, not the deliverable. Go compound it.

---

**Where it landed:** Student grasped voice-as-context immediately, built `Knowledge/voice-samples/`, extracted an accurate fingerprint, correctly distinguished skill (automatic) vs subagent (delegated) and updated AGENTS.md, ran the draft, and — critically — drove the feedback loop himself with a precise correction tied to his real friction (idioms in non-native English). Completed the stretch (course summary in-voice + next-quarter priorities cross-referencing Lessons 18/19). Magic moment landed on "now it is me."

**Self-play note (QA):** Lesson copy here was idiom-clean, so the non-native persona hit zero lexical stalls (contrast: the L4 "sea shanty" failure mode). The feedback-loop beat doubled as the persona's most resonant moment — the agent learning to avoid the exact idioms he struggles with — which is the best-case landing for this lesson. Skill-vs-subagent distinction stated correctly; AGENTS.md note added. No re-lecture friction since the student verbalized takeaways before the closing.
