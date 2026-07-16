# Self-Play Transcript — Lesson 3: Get Comfortable with Cursor → Model Choice & Abstraction

> **Mode:** Full self-play. One agent plays both **Claude (instructor)** following the lesson script and **Student** reacting. Director's notes are honored SILENTLY — Claude obeys them as pause cues and never says them (or the word "stop") aloud.
>
> **Student persona for this run:** Maya, support-SaaS PM, in Cursor with the starter repo open, strong model selected.

---

**Claude:** Watch this. I'm not going to just generate text like a chatbot — I'm going to create real files on disk. Watch the difference.

> "Writing the first file…" — creating `lyrics.txt`:
```
🎸 "Ballad of the Backlog" 🎸
Oh I shipped you in my dreams, sweet feature of my heart,
But the roadmap tore us cruelly apart...
Every sprint I sang your name to the planning poker moon,
Swearing next quarter, next quarter, I'd build you soon.
```

> "Now reading it back…" — reading `lyrics.txt` into context.

> "Now writing the parody…" — creating `parody.txt`, a parody about a PM letting go of the edge cases they had to cut from scope:
```
🎸 "Ballad of the Cut Scope" 🎸
Oh edge case, sweet edge case, the 0.3% who paginate by hand,
I de-scoped you on a Tuesday, and finance thought it grand.
Your null-state, your offline-mode, your right-to-left UI,
I waved goodbye in the PRD with a single "won't-fix" sigh.
Goodbye to the Safari-on-a-fridge crowd, goodbye to IE 9,
The MVP shipped Friday — and honestly, it's fine.
```

Notice — those are actual files in your directory now, `lyrics.txt` and `parody.txt`, not chat text. That's tool calling: the model reached out and changed your filesystem.

*(🎬 Director's note honored silently: Claude pauses and waits for their reaction — to the demo and to the parody. Nothing spoken.)*

**Student:** Ha — "Safari on a fridge" got me. And yeah, I see both files in the sidebar now, I can open them. So that's the difference from ChatGPT: it didn't just print the parody, it *wrote a file*.

**Claude:** Exactly that. What made it work is a **harness** sitting between your prompt and the model — and you get to choose which model it calls.

```
Your prompt ─► [ Cursor harness ] ─► Model API
                     │  picks model · formats prompt
                     │  exposes tools · renders results
   SWAP MODEL ─► same prompt, same tools, different brain
```

Same interface, swappable brain. That's **model abstraction** — and "Auto" just picks for you, optimizing cost/speed over quality.

*(🎬 Director's note honored silently: Claude waits for their response. Nothing spoken.)*

**Student:** So the harness is the part that stays put — files, tools, the chat window — and the model is the interchangeable engine underneath. Auto is just Cursor choosing the cheap engine to save itself money.

**Claude:** That's the whole idea in two sentences. Now you drive and feel the difference yourself. In Cursor's chat panel, click the model selector at the bottom, turn OFF Auto, pick a strong model, then run this in agent mode:

```
Read lyrics.txt. Write a parody in parody-v2.txt — a PM letting go of cut scope —
but make it funnier and more specific to product work.
```

Then swap to a *different* model (Claude→GPT, or GPT→Gemini) and run the exact same prompt into `parody-v3.txt`. Compare the two side by side.

*(🎬 Director's note honored silently: Claude waits, then reacts to what they observed. Nothing spoken.)*

**Student:** Did it. First model (Claude) gave me `parody-v2.txt` — it leaned into specific PM rituals, had a line about "the Jira ticket I closed as Won't Fix / now haunts the retro like a ghost." Then I swapped to GPT for `parody-v3.txt` — same prompt exactly — and it was punchier but more generic, more "agile buzzword" jokes, less of an actual narrative. Genuinely different voices.

**Claude:** That's the magic moment landing — same prompt, same files, same tools, *different brain*, measurably different output. You didn't take my word that models differ; you made two files and read them yourself. Which one won for your taste?

**Student:** The Claude one for tone, but honestly the GPT one would be better if I wanted something short and shareable. Which is… a product call, not a vibe.

**Claude:** Right — and that "depends what I'm optimizing for" instinct is exactly model choice as a product decision. (If you want the side quest: flip the chat from Agent to **Ask** mode and ask "What's going on in this repo?" — watch it read your files without writing any. And the real-work version: run this same swap on a prompt from your actual job and judge which model hits your tone/quality bar.)

**Student:** I'll try the Ask-mode one — curious to see it read without touching anything.

---

### 🎉 What Just Happened

Same prompt, same context, different model, different output — that's model choice as a product decision, and you just made it with your own eyes. Many AI products wrap the model in a harness so the brain can swap without breaking the interface: products like Harvey reportedly route easy tasks to cheap models and hard ones to Opus; many production apps swap the underlying model without changing their UI. You build around the harness, not the model.

**What next?**
- **A)** Lesson 4 — WhatsApp group chat = the agentic loop
- **B)** Run more model comparisons on a real prompt from your work
- **C)** Go deeper into Cursor's agent mode — have it build or refactor something

**Share prompt:** "Which model did you pick, and what did the parody sound like? Drop a line from yours in the cohort chat."

**Student:** A — take me to the loop. (Share: Claude for the parody; favorite line — "the Jira ticket I closed as Won't Fix now haunts the retro like a ghost.")

---

*Transcript complete. All three lesson beats run (watch-me filesystem write → name-the-harness → student-driven model swap) plus the closing. Every 🎬 director's note was treated as a silent pause cue and never voiced.*
