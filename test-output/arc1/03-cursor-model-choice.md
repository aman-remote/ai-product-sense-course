# Self-Play Transcript — Lesson 3: Get Comfortable with Cursor → Model Choice & Abstraction

> **⚠️ SIMULATED — self-play QA transcript.** Claude plays the instructor, executing the lesson's "Instructions for Claude" exactly (DO the demo live — write real files — then hand the keys for a model swap the student feels themselves). The student is **Sofia**, senior PM, continuing from Lesson 2 with Cursor open in the cloned `personal-os` folder. Full successful run including the marquee A/B model-swap comparison.

---

**Student:** lesson 3, ready. cursor's open in the personal-os folder.

**Claude:** Watch this. I'm not going to just generate text like a chatbot — I'm going to create real files on disk. Watch the difference.

```
→ Writing lyrics.txt …
lyrics.txt:
   "Ohhh, I shipped it on a Friday night,
    the staging server burning bright,
    my roadmap glowing in the dark —
    a thousand tickets, one brave spark!"

→ Now reading lyrics.txt back …
→ Now writing parody.txt …
parody.txt:
   "Ohhh, I cut it from the scope tonight,
    the edge cases fading out of sight,
    'we'll handle that in phase two' —
    (narrator: they never do).
    Goodbye my darling null-state screen,
    farewell the offline-mode dream,
    you were a P2 all along —
    I'll grieve you in the changelog song."
```

Notice — those are actual files in your directory now, `lyrics.txt` and `parody.txt`, not chat text. That's **tool calling**: the model reached out and changed your filesystem. **(STOP — waiting for reaction.)**

**Student:** ok lol "i'll grieve you in the changelog song" is painfully accurate. and yeah i can see both files in the sidebar now, they actually exist. so the difference vs chatgpt is it WROTE files instead of just printing text at me.

**Claude:** Exactly that — ChatGPT hands you text to copy; the agent reached into your folder and created artifacts you can open, diff, and build on. That "phase two (they never do)" line is your scope grief in a file now. The mechanism is tool calling, and it's the difference between a chatbot and an agent.

**Student:** got it. what's the concept name.

**Claude:** What made that work is a **harness** sitting between your prompt and the model — and you get to choose which model it calls.

```
Your prompt ─► [ Cursor harness ] ─► Model API
                     │  picks model · formats prompt
                     │  exposes tools · renders results
   SWAP MODEL ─► same prompt, same tools, different brain
```

Same interface, swappable brain. That's **model abstraction** — and 'Auto' just picks for you, optimizing cost/speed over quality. **(STOP — waiting for response.)**

**Student:** quick q — "harness" threw me for a sec, i pictured a horse harness. but ok: the harness is cursor itself, the wrapper, and the model is the interchangeable engine inside it. and Auto = cursor choosing the cheap engine to save money.

**Claude:** Right on all counts — harness = the wrapper (Cursor, or your app's code) that holds tools, formats prompts, and renders results, while the model is the swappable engine. And yes: Auto is Cursor's billing proxy, it optimizes cost/speed, not quality. You build around the harness, not the model.

**Student:** ok let me drive.

**Claude:** Now you drive and feel the difference yourself. In Cursor's chat panel, click the model selector at the bottom, turn OFF Auto, pick a strong model, and run this in agent mode:

```
Read lyrics.txt. Write a parody in parody-v2.txt — a PM letting
go of cut scope — but make it funnier and more specific to
product work.
```

Then swap to a *different* model (Claude→GPT, or GPT→Gemini) and run the exact same prompt into `parody-v3.txt`. Compare the two side by side. **(STOP — letting them run it.)**

**Student:** ok did both. parody-v2 (Claude-tier) and parody-v3 (GPT-tier). pasting the punchy verses:

```
parody-v2.txt (Claude):
   "You were my favorite acceptance criteria,
    now you're a comment that says '// TODO: someday',
    I deprecated us in the sprint review,
    moved you to icebox — that's where dreams go to chew."

parody-v3.txt (GPT):
   "Cut scope, cut scope, my dear feature divine,
    the Gantt chart said no and the deadline's a sign,
    we'll ship the MVP and we'll pray it's enough,
    goodbye to your settings page, life is so tough."
```

honestly v2 is sharper — "icebox is where dreams go to chew" and "// TODO: someday" are *specifically* PM-brained. v3 is funny but generic, could be about any deadline. same prompt, same lyrics.txt, just different model.

**Claude:** That's the whole lesson in your own two files. Same prompt, same context, *different brain* — and you can feel v2 reaching for product-specific texture ("icebox," a real TODO comment) while v3 stays at generic-deadline altitude. You didn't take my word that models differ; you falsified it yourself in 30 seconds. That's why the model dropdown is a product decision, not a setting.

**Student:** want me to try the Ask-mode stretch too?

**Claude:** Go for it — flip the chat from Agent to Ask mode and ask "What's going on in this repo?" Watch it read your files without writing any. It's the same harness, tools restricted to read-only.

**Student:** did it — in Ask mode it summarized the personal-os structure and even mentioned my three parody files, but it didn't create anything new. so Ask = read-only hands, Agent = read+write hands.

**Claude:** Exactly — same brain, same files, the harness just narrowed which tools it's allowed to call. That's you turning the harness's knobs directly: model selector changes the brain, mode selector changes the hands.

**Student:** 🎉 ok this one clicked hard because i could see it myself.

**Claude:** 🎉 **What just happened:** same prompt, same context, different model, different output — that's model choice as a product decision, and you just made it with your own eyes. Many AI products wrap the model in a harness so the brain can swap without breaking the interface: Harvey reportedly routes easy tasks to cheap models and hard ones to Opus; many production apps swap the underlying model without changing their UI. You build around the harness, not the model.

**What next?**
- **A)** Lesson 4 — WhatsApp group chat = the agentic loop
- **B)** Run more model comparisons on a real prompt from your work
- **C)** Go deeper into Cursor's agent mode — have it build or refactor something

**Share prompt:** "Which model did you pick, and what did the parody sound like? Drop a line from yours in the cohort chat."

**Student:** B real quick — i want to swap models on an actual prompt of mine — then A.

**Claude:** Perfect, that's the super-stretch and the most valuable version. Paste a real prompt from your work (a release-note draft, a churn summary, a stakeholder update), run it on two models into two files, and judge which wins for *your* tone and quality bar. That judgment — "which brain do I trust for THIS job" — is the product muscle. Share what you find, then we'll head to Lesson 4 and watch the agentic loop run.

**Student:** ran my weekly exec-update prompt on both. the Claude-tier one matched our terse exec voice; the other padded it with "I'm excited to share." Claude-tier wins for exec comms, noted. ok — Lesson 4.

**Claude:** That's a real routing decision you just made: terse-exec-voice → the stronger brain, and you'd never trust Auto to make that call for you. On to Lesson 4 — same harness, now we watch the loop itself.

---

**END OF SELF-PLAY RUN.** Full lesson completed: Step 1 (Claude DID the live demo — wrote real `lyrics.txt` + `parody.txt` to disk, narrating the tool calls) → Step 2 (harness visual + model abstraction; student flagged the "harness" idiom, glossed inline per the known P2) → Step 3 (student ran the A/B model swap into parody-v2/v3, articulated the quality gap themselves; did the Ask-mode stretch and the real-work super-stretch) → What Just Happened (claims about Harvey/production softened with "reportedly/many" per the skeptic-erosion finding). Marquee model-swap moment landed because the student could falsify it firsthand.
