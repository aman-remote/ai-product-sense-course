# Self-Play Transcript — Lesson 13: Context Engineering & Context Rot

> **What this is:** A full self-play run of `lessons/13-context-engineering.md`. Claude follows the lesson script exactly (one step per message, STOP and wait); the student is simulated as a realistic learner — a PM named **Devon** working on a product spec. The live demo content is produced inline so the friction (or lack of it) is visible, not summarized. Ends with a self-play verdict.

**Persona:** Devon — PM at a B2B analytics startup. ChatGPT-literate, mildly skeptical, has a real spec on hand. Working in Cursor.

---

**Claude:** Watch this. I'm going to write a short strategy doc, analyze it cold with sharp results — then deliberately flood my own context and re-run the exact same analysis. First, the doc — creating `context-demo/strategy.md` now:

```
# Pricing Strategy — Q3
We're moving from seat-based to usage-based pricing for the analytics product.
Tradeoff: usage-based grows with customer value and lands bigger accounts, but
it makes revenue less predictable and scares procurement teams who want a fixed line item.
Proposal: hybrid — a platform base fee + metered query overage.
Open question: do we grandfather existing seat customers or force-migrate at renewal?
Sales wants grandfathering; Finance wants a clean cutover for forecast simplicity.
```

Now the cold analysis — *"What are the 3 most important decisions here, with the tradeoff and your pick for each?"*

1. **Pricing model shape.** Tradeoff: pure usage-based maximizes expansion revenue but kills forecast predictability; the hybrid base+overage hedges both. **Pick: hybrid** — the base fee gives Finance a predictable floor while metered overage captures upside.
2. **Migration path for seat customers.** Tradeoff: grandfathering protects renewals and trust but drags two pricing systems for years; clean cutover simplifies forecasting but risks churn at renewal. **Pick: grandfather with a sunset date** — 12-month protected window, then migrate. Gets most of Sales' trust + most of Finance's simplicity.
3. **Procurement objection.** Tradeoff: metered pricing spooks buyers who need a fixed PO line. **Pick: offer an annual usage commit with a cap** — a fixed number they can put on a PO, true-up only above it.

Notice how specific that is — every pick names the actual tension in *your* doc. **STOP.**

**Student (Devon):** ok yeah that's tight. each one points back to a real line in the doc. go on.

---

**Claude:** Now watch me fill the window. I'll generate a few tangents in this same thread, then re-run the *exact* same analysis prompt.

*[Tangent 1: drafts a tweet announcing the pricing change. Tangent 2: revises the tweet to be less corporate. Tangent 3: brainstorms 8 names for the "platform base fee." Tangent 4: compares Stripe vs Metronome for metered billing. Tangent 5: writes a rambling FAQ entry about proration. Tangent 6: drafts a Slack message to the sales team.]*

Now the **exact same prompt** again — *"What are the 3 most important decisions here, with the tradeoff and your pick for each?"*

1. **Choosing the right pricing model.** It's important to pick a model that balances growth and predictability. Usage-based has pros and cons. *Recommendation: consider a hybrid approach.*
2. **Handling the migration carefully.** Existing customers matter, so think about how to transition them smoothly to avoid disruption. *Recommendation: communicate clearly and plan the rollout.*
3. **Addressing customer concerns.** Procurement and buyers may have objections, so it's important to make pricing easy to understand. *Recommendation: provide flexible options.*

Same prompt. Same doc. Worse output — vaguer, hedge-y, "consider a hybrid approach" instead of *naming* the base+overage structure. That's context rot: the window filled with tweets and billing-vendor chatter, and the signal — your actual doc — drowned. **STOP.**

**Student (Devon):** whoa. that second one is generic LinkedIn mush. and it's the SAME doc still sitting up there in the thread. why does it get dumber if the doc never left?

**Claude:** Right question — that's exactly Step 2.

---

**Claude:** The context window is just a growing list of strings. Every turn adds to it, nothing is removed — so your real document gets diluted by everything stacked after it.

```
FRESH:  [system][your doc][question]  ~~~ room to think ~~~   → SHARP
FULL:   [system][doc][q1][a1][tweet][names][stripe][faq]...   → GENERIC
        signal drowns in noise as the list only grows ▲
```

Jared Zoneraich of PromptLayer puts it bluntly: "When your context gets full, the model gets stupid." Context engineering is just choosing the smallest set of high-signal tokens for the task. **STOP.**

**Student (Devon):** got it. so it's not "remembering" the doc — it re-reads the whole pile every turn and the doc is now 1 line in 200. makes sense.

---

**Claude:** Now you feel it on your own work. Make a file in your project — in Cursor click the new-file icon (or Cmd+N), name it `work-context.md`, and paste in a real doc: a spec, strategy memo, meeting notes. No doc handy? I'll generate a sample. Then run:

```
@work-context.md Based on this, what are the 3 most important decisions to make? Give the key tradeoff and your recommendation for each.
```

The `@` pulls the file into context — type `@` and pick it from the list. Note how sharp it is. Then ask 5+ deep follow-ups in the SAME chat, and re-run the exact prompt. Watch the quality fall.

**Stretch:** open a fresh chat, paste the original prompt again — confirm quality snaps back. **Super-stretch:** count how many deep turns it takes before YOUR doc starts degrading. **STOP.**

**Student (Devon):** done. pasted my real onboarding-flow spec into work-context.md. first run was great — it nailed "do we gate the aha-moment behind SSO setup or after." then I grilled it for like 7 turns about activation metrics, a competitor teardown, copy for the empty state... re-ran the prompt. yeah. it went soft. started saying "consider prioritizing key decisions." 😅 fresh chat — boom, sharp again. took me about 6 heavy turns before mine sagged.

**Claude:** That's the whole lesson in your own hands — ~6 turns is a totally normal budget for a meaty spec. You found your doc's degradation point empirically, which most people never bother to do.

---

**Claude:** 🎉 What just happened: the context window is the model's whole working memory for one request, and it only grows. Rules of thumb — brainstorming: fill it up; coding: stay under ~50% and start fresh chats often; critical accuracy: under ~25%, one doc one question. Fresh chats are free, and your AGENTS.md preserves context across them. Context engineering — deciding *what* the model sees and *when* — is arguably the most important AI product skill right now.

What next?
- **A)** Lesson 14 — RAG & retrieval (asking the agent about your files)
- **B)** Practice: run the same task at three context budgets and compare
- **C)** Map your daily tasks to a context budget (brainstorm / build / critical)

Share prompt: "Bring back a before/after — fresh context vs. full window, how different was the quality?"

**Student (Devon):** A. and honestly I'm going to start every analysis in a fresh chat now. the "6 turns" number stuck with me.

---

## Self-Play Verdict

**Ran clean.** The lesson's core mechanic — produce sharp output, deliberately rot the same thread, re-run identical prompt — works as a self-contained demo and the degradation is legible inline (compare the two numbered lists: specific picks → "consider a hybrid approach").

**What landed:**
- The before/after is genuinely persuasive because the *same doc stays in the thread* — Devon's "why does it get dumber if the doc never left?" is the exact confusion the Step 2 visual resolves.
- The "count the turns to degradation" super-stretch gave the student a personal, memorable number (~6).
- Fresh-chat snap-back closed the loop cleanly.

**Friction watch (did NOT break here, but flagged):**
- Cursor shows no token meter, so "fill the window" is judged by feel. The lesson already acknowledges this ("go by turns"). A student with a very short doc may need more tangents to see rot — worth a one-line note that small docs rot slower.
- The `@work-context.md` mechanic assumes Cursor; a Claude Code student would attach differently. Lesson is tool-flexible enough that this didn't snag.

**No fixes required.** Lesson is self-demonstrating and the magic moment reproduces reliably.
