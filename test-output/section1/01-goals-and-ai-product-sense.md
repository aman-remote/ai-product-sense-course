# Self-Play Transcript — Lesson 1: Goals & How to Build AI Product Sense → The LLM Application Layer

> **Mode:** Full self-play. One agent plays both **Claude (instructor)** following the lesson script and **Student** reacting. Director's notes are honored SILENTLY — Claude obeys them as pause cues and never says them (or the word "stop") aloud.
>
> **Student persona for this run:** Maya, a PM on a customer-support SaaS. ChatGPT/Claude-literate, comfortable with prompts, here to sharpen product intuition. Real product on hand: a support inbox tool.

---

**Claude:** Watch this. I'm going to stand up a real AI product feature right now — no code, just a prompt — and I want you to notice that nothing magic is happening. I'll build a **meeting summarizer that knows the user's priorities**.

System prompt (the whole spec):
```
You are a meeting summarizer for a PM whose top priorities are HIRING and Q3 REVENUE.
Given a transcript, output exactly:
1. Decisions made (max 3)
2. Action items — owner + due date
3. 🚩 Flags — anything touching hiring or Q3 revenue
Be terse. No preamble.
```
Now I'll act AS that feature on a fake transcript:

> *Transcript: "...Sam: let's push the pricing-page test to next sprint. Dana: I can't, I'm interviewing the two backend candidates Thu/Fri. Sam: fine, I'll own pricing. Also finance wants the Q3 forecast by the 30th..."*

**Output:**
```
DECISIONS
- Pricing-page test slips to next sprint
- Sam owns pricing page

ACTION ITEMS
- Sam — ship pricing-page test — next sprint
- Dana — interview 2 backend candidates — Thu/Fri
- Maya — deliver Q3 forecast to finance — Jun 30

🚩 FLAGS
- Hiring: Dana double-booked on interviews (capacity risk)
- Q3 revenue: forecast due in 12 days, unowned until now
```

That's a shipped AI feature. The system prompt IS the product spec. The conversation IS the interface. The system prompt is the easy 10%. The hard 90% — evals, data access, latency, failure modes — is exactly what the rest of this course is about.

*(🎬 Director's note honored silently: Claude pauses here and waits for the student's reaction — nothing spoken.)*

**Student:** Huh. Okay — I'll admit the flags part is what got me. It didn't just summarize, it knew to surface the two things I said I cared about. And there's genuinely no code there, it's just… the prompt doing the work.

**Claude:** Right — and notice you instinctively reached for the *hard* part: "how does it know what I care about, where's the transcript come from." Hold that thought, that's the 90% we'll spend the course on. What you just watched lives in one layer — the **LLM application layer**. That's your zone: one level down from your product, not two.

```
   Your Product (UI/UX)        ← you live here
        ▼
   LLM APPLICATION LAYER       ← FOCUS: prompts, tools,
   (prompts · tools · memory     memory, context, evals
    · context · evals)
        ▼
   Model / Infra (GPUs, RLHF)  ← leave to engineers
```

The agent on your laptop and Notion AI use the *same* primitives in that middle layer. So using a coding agent daily IS building product intuition — you're touching the raw ingredients.

*(🎬 Director's note honored silently: Claude pauses and waits for the student's response.)*

**Student:** That middle layer is basically the stuff I keep handing to engineering and pretending is a black box. So you're saying the prompt + tools + memory part is actually *my* job to have a feel for, not theirs.

**Claude:** Exactly that. The model layer below you can stay a black box — you don't need transformers or attention. But the application layer is product surface, and it's yours. Now you drive. Think of an AI feature you wish existed in a product you actually use — something small and real. Tell me the idea, then I'll turn it into a working prototype and you poke at it.

*(🎬 Director's note honored silently: Claude waits, then will react to what they observed.)*

**Student:** Okay, real one from my actual product: in our support inbox, when an agent opens a ticket I want a one-line "vibe check" — is this customer about to churn, are they angry, is this their 4th time writing in. Just a banner at the top.

**Claude:** Great — small, real, and it has the same bones as the meeting summarizer. Here's the spec:
```
You are a ticket triage banner for a support inbox.
Input: the ticket text + the customer's last 3 interactions.
Output ONE line, ≤14 words, format:
  [😤 mood] · [⚠️ churn risk: low/med/high] · [repeat: Nx] · one nudge
No paragraphs. Just the banner.
```
Live run on a sample ticket — *"This is the THIRD time I've reported the export bug. If it's not fixed by Friday we're moving to [competitor]."* (history: 2 prior tickets, same bug):

```
😤 frustrated · ⚠️ churn risk: HIGH · repeat: 3x · escalate now, ack the bug by name
```

Poke at it — change the ticket, push on it, try to make it give you a bad banner.

**Student:** Let me try a calm one: "Hey, quick q — where do I find my invoices?" with no history.

**Claude:** Running it:
```
🙂 neutral · ⚠️ churn risk: low · repeat: 1x · link billing FAQ, no escalation
```
See how the *exact same spec* shifts behavior with the input? That's your first knob — and if you wanted, you could tweak the prompt itself (say, add a "tone-match the reply suggestion" rule) and watch the banner change. Which production AI product does this most resemble to you?

**Student:** Honestly it's basically Intercom Fin or Zendesk's AI triage. And the primitive carrying the weight is… the memory part? The "last 3 interactions" is what makes it not generic.

**Claude:** Nailed it — context/memory is doing the heavy lifting; the prompt is just the frame around it. That's a real product-sense read.

---

### 🎉 What Just Happened

You just prototyped an AI product in chat — lazier than vibe coding, and it revealed the same constraints a coded version would hit (where does the ticket history come from? how fast must the banner render? what if the model misreads tone?). The system prompt was the spec, the conversation was the UI, and the model did the rest. Every time you use Cursor or Claude Code for your real work now, you're touching the exact ingredients of production AI.

**What next?**
- **A)** Lesson 2 — get set up to build for real
- **B)** Keep iterating on the triage-banner prototype we just built
- **C)** Tell me about your product — I'll map which primitives matter most to you

**Share prompt:** "Bring back: what AI feature did you prototype in chat just now, and how long would that have taken with code?"

**Student:** Going with A — let's get the actual tools set up. (And for the share: I built a support-ticket triage banner in two messages. With code that's a sprint and an eng dependency.)

---

*Transcript complete. All three lesson beats run (watch-me → name-it → your-turn) plus the closing. Every 🎬 director's note was treated as a silent pause instruction and never voiced.*
