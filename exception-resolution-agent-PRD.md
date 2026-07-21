# PRD — The Exception Resolution Agent

**A Billy capability that autonomously resolves AP exceptions, under human control.**

| | |
|---|---|
| **Author** | Freydie Sinai — AI-Native Product, Finance Innovation |
| **Status** | Proposal for review |
| **Target** | v1 build in one quarter (≈3 months) |
| **Surface** | Stampli AP · the invoice workspace · Billy |
| **One-line** | Billy resolves the ~13% of invoices that become exceptions — investigating, messaging the vendor, and re-matching autonomously — and proposes a fix a human approves. |

---

## 1. Problem & context

Stampli AI already generates suggestions across the overwhelming majority of ERP-structured invoice fields, and when it suggests, it is correct the large majority of the time. That is the *clean* path: capture, code, match, route. It is largely solved.

The unsolved part is the **exception** — the invoice that doesn't cleanly match. A price variance against the PO, a quantity mismatch, a missing PO, a suspected duplicate, a line the contract prices differently. These are a minority of invoices but consume a disproportionate share of AP's time, because each one drops out of automation and onto a person who must investigate it, email the vendor, wait days for a reply, interpret that reply, and re-key the correction by hand.

Today Stampli surfaces the exception well — it flags the mismatch, shows the discrepancy, and gives the team a structured place to resolve it on the invoice. But the *resolution work itself* is still manual. Billy tells you there's a problem; a human does the chasing and fixing.

**This PRD proposes closing that gap:** an agentic capability that performs the investigation, vendor communication, and re-matching autonomously, then hands a human a proposed resolution to approve. It extends Stampli's existing model — AI suggests, human approves before anything posts to the ERP — from the clean 87% into the hard 13%.

### Why this is the right problem, now

- **It's Stampli's weakest competitive axis.** Stampli leads on ERP depth and collaboration but trails autonomous players on exception resolution. Autonomous exception handling today exists mainly at the enterprise tier; nobody pairs it with mid-market focus, deep ERP integration, and the invoice-as-workspace model. That intersection is open.
- **It uses assets only Stampli has together.** Autonomous resolution requires deep ERP context (to know what "correct" is) *and* a vendor-conversation surface (to fix it). Stampli has both natively — the ERP-aligned invoice record and the conversation living on that record. This feature is hard for others to copy precisely because it depends on both.
- **The market is moving from suggestion to action.** The industry frontier in AP is exception handling and supplier communication — the exact scope here. Buyers increasingly expect AI that *completes* work, not just recommends it, while still demanding control. This feature is that shift, executed conservatively.

---

## 2. Goals & non-goals

### Goals (v1)

1. Autonomously resolve the common, well-structured exception types (price variance, quantity mismatch, duplicate, missing PO) end-to-end up to a proposed resolution.
2. Keep a human in control of every irreversible action — nothing posts to the ERP or releases payment without explicit human approval.
3. Give finance a single dial — a confidence threshold — to tune how much the agent does autonomously, and widen it safely over time.
4. Prove correctness with a measurable, near-zero false-resolution rate that governs how fast autonomy expands.

### Non-goals (v1)

- **Not** auto-posting to the ERP or auto-releasing payment. The human approval gate is the product, not a limitation to remove.
- **Not** replacing Stampli's existing spend-approval hierarchy. The agent resolves the *exception*; the budget owner still approves the *spend* through the existing chain.
- **Not** handling fraud-signal cases autonomously. Bank-detail changes and similar signals are hard-gated to a human, by rule.
- **Not** a general finance chatbot. This is a scoped, workflow-embedded agent, not a conversational assistant.
- **Not** deep contract-clause reasoning in v1 (that's a fast-follow — see §11).

---

## 3. Personas & the user's job

| Persona | Role in this feature | Their job-to-be-done |
|---|---|---|
| **AP clerk** *(primary user — build for)* | Reviews and **accepts** Billy's proposed resolution | "Clear my exception queue without spending my day chasing vendors." |
| **AP manager** | Monitors throughput and the autonomous/manual split | "Handle more volume without adding headcount, and know nothing's stuck." |
| **Controller** *(economic buyer — sell to)* | Sets the confidence threshold; owns control & audit | "Let AI do more, but never lose control or auditability." |
| **CFO** *(exec sponsor)* | Owns the outcome | "Recover leaked spend and expand capacity as complexity grows." |

**Design principle:** build for the clerk (where the work is trapped), sell to the controller (who owns the risk), sponsored by the CFO (who owns the outcome).

The critical role distinction that shapes the whole design: **three actors, three actions.** Billy *resolves* the exception → the AP clerk *accepts the resolution* → the budget owner *approves the spend* through Stampli's existing approval chain. Billy inserts itself *before* the approval chain to clean up the exception; it never replaces or bypasses it. *Billy changes how the exception gets resolved, not who approves the spend.*

---

## 4. Solution overview

When an invoice becomes an exception, Billy runs a resolution loop on it:

1. **Investigate** — read the invoice, the linked PO and receipt, the vendor's history, and any contract on file; identify and explain the specific discrepancy.
2. **Communicate** — if the discrepancy needs the vendor, draft a message on the invoice, send it, and follow up on a schedule until the vendor replies.
3. **Re-match** — when the vendor replies (or the data otherwise resolves), re-match the corrected figures against the PO and re-code as needed.
4. **Propose** — produce a proposed resolution with a confidence score, and stop. A human accepts, edits, or rejects. Only on acceptance does the invoice proceed to the normal approval-and-payment path.

Everything up to *propose* is autonomous. Everything from *approve* onward is human. The boundary between them is a confidence threshold the controller sets (§8).

The entire loop happens **on the invoice record**, inside Stampli's ERP-connected environment — the same surface where all invoice messaging, coding, and approvals already live. That is what makes the agent's work native rather than bolted-on: the investigation reads live ERP-aligned data, the vendor conversation is the invoice's own conversation, and the proposed fix is validated against ERP rules before it can ever post.

**Worked example (used throughout this doc and the deck).** Ridgeline Supply Co., invoice INV-1172, arrives at **$13,300** against **PO-2214** for $10,900 — a $2,400 price variance. Billy investigates (invoice, PO, receipt, contract), finds the gap is off-contract freight above the $600 cap plus a unit-price uplift over the contracted $11.90 (per MSA §4), messages the vendor and chases the reply, and on confirmation re-matches to the PO and proposes a corrected total of **$10,900** — recovering **$2,400** (coded to GL 5010, ready to sync to NetSuite). The AP clerk accepts the resolution; the spend still routes to the budget owner for approval.

---

## 5. Agent architecture

The agent is a **perceive → reason → act → gate** loop with durable state, not a single prompt. Each cycle:

```
                 ┌─────────────────────────────────────────────┐
                 │                 EXCEPTION                    │
                 │        (invoice fails clean matching)        │
                 └───────────────────────┬─────────────────────┘
                                         ▼
        ┌───────────────────────────────────────────────────────┐
        │  PERCEIVE   Gather context via read-only tools:        │
        │             invoice, PO, receipt, contract, vendor     │
        │             history, prior corrections                 │
        └───────────────────────────────┬───────────────────────┘
                                         ▼
        ┌───────────────────────────────────────────────────────┐
        │  REASON     Classify exception type · locate the       │
        │             discrepancy · decide next action ·         │
        │             compute a confidence score                 │
        └───────────────────────────────┬───────────────────────┘
                                         ▼
             confidence ≥ threshold ?  ──── no ──►  HAND OFF
                     │                              (pre-worked, to a human)
                    yes
                     ▼
        ┌───────────────────────────────────────────────────────┐
        │  ACT        Take the next reversible action via tools: │
        │             draft/send vendor message, re-match to PO, │
        │             re-code — looping on vendor chase           │
        └───────────────────────────────┬───────────────────────┘
                                         ▼
        ┌───────────────────────────────────────────────────────┐
        │  GATE       Produce a PROPOSED resolution + confidence. │
        │             STOP. No ERP post, no payment.             │
        │             Human accepts / edits / rejects.           │
        └───────────────────────────────────────────────────────┘
```

Three properties matter for a reviewer:

- **The act phase is restricted to *reversible* actions.** Sending a vendor message and re-matching are reversible/correctable; posting to the ERP and releasing payment are not, and are excluded from the agent's action space entirely. The irreversibility of an action, not its difficulty, is what determines whether the agent may take it.
- **The loop is re-entrant across time.** A vendor reply can arrive three days later. The agent persists its state (§7) and resumes the loop on the reply, rather than treating each invoice as a one-shot.
- **The gate is unconditional for irreversible outcomes.** Regardless of confidence, the transition from "proposed" to "posted/paid" always requires a human. Confidence tunes how much *autonomous work* the agent does before the gate — never whether the gate exists.

---

## 6. Tool / skill definitions

The agent acts only through a small set of explicitly-permissioned tools. This is deliberate: an agent's safety and testability come from a *narrow, well-defined action space*, not from a capable model alone. Each tool declares its inputs, outputs, side-effects, and — most importantly — its **permission class**.

**Permission classes**

- `READ` — no side effects; always allowed.
- `REVERSIBLE` — external side effect that can be corrected (e.g. a message that can be followed up, a match that can be re-done); allowed autonomously above the confidence threshold.
- `GATED` — irreversible or trust-critical; **never** executed autonomously, always requires human approval.

### Read tools (`READ`)

```
get_invoice(invoice_id) -> InvoiceRecord
    Full invoice: header, line items, coding, current match status.

get_po(po_id) -> PurchaseOrder | null
    Linked PO with lines, quantities, unit prices, remaining balance.

get_receipt(po_id) -> GoodsReceipt | null
    Receiving data for 3-way match.

get_contract(vendor_id) -> Contract | null
    Contract terms on file (pricing, freight caps, effective dates).
    Returns null when no current contract exists — a first-class signal.

get_vendor_history(vendor_id) -> VendorProfile
    Prior invoices, past corrections, coding patterns, dispute history,
    known-good contact details.
```

### Reasoning skills (`READ` — pure functions over gathered context)

```
classify_exception(invoice, po, receipt) -> ExceptionType
    One of: PRICE_VARIANCE | QTY_MISMATCH | DUPLICATE | MISSING_PO | OTHER.

locate_discrepancy(invoice, po, contract) -> Discrepancy
    The specific delta, in money and in words, with the field(s) responsible.
    e.g. "$2,400 = freight above the $600 contract cap + a unit-price uplift over the contracted $11.90 (per MSA §4)".

score_confidence(discrepancy, history, contract) -> Confidence   # 0–100
    How certain the agent is that its proposed resolution is correct.
    Explicitly LOW when: no contract on file, novel vendor/pattern,
    conflicting data, or any fraud signal present.
```

### Action tools

```
draft_vendor_message(invoice_id, discrepancy) -> Draft        # REVERSIBLE (draft only)
    Composes a vendor query grounded in the discrepancy. Does not send.

send_vendor_message(invoice_id, draft) -> MessageThread       # REVERSIBLE
    Posts the message to the invoice's conversation and sends to the vendor.
    Autonomous only above threshold AND only when a contract/ground-truth
    exists to reason from; otherwise the draft is handed to a human to send.

schedule_followup(thread_id, cadence) -> void                 # REVERSIBLE
    Chases the vendor on a defined cadence until reply or timeout.

rematch_to_po(invoice_id, corrected_values) -> MatchResult    # REVERSIBLE
    Re-runs 2-/3-way matching with corrected figures; updates coding.
    Writes to Stampli's working state, NOT to the ERP.

propose_resolution(invoice_id, resolution, confidence) -> Proposal   # GATE
    Presents the proposed fix + confidence to the human. Terminal for the
    autonomous loop. The human's accept is what advances the invoice.

post_to_erp(...)            # GATED — human-only, never in the agent's action space
release_payment(...)        # GATED — human-only, never in the agent's action space
approve_bank_change(...)    # GATED — human-only, hard fraud gate
```

The two design choices worth calling out: `draft_vendor_message` and `send_vendor_message` are **deliberately split** so the "draft, but a human sends" hand-off (no-contract case) is a first-class path, not a special case. And the `GATED` tools are listed but **excluded from the agent's callable set** — they exist in the system, but only a human can invoke them. The agent literally cannot post to the ERP or move money.

---

## 7. Orchestration & state

A single exception is not one model call — it's a **stateful, potentially multi-day workflow**. The orchestration layer manages this.

**Chaining.** The default happy path chains: `perceive → classify → locate → score → (send + schedule_followup) → [await reply] → rematch → score → propose`. Each step's output is the next step's input; the orchestrator, not the model, decides the transition based on tool results and the confidence score.

**Looping.** The vendor-chase is a loop, not a step: `send → wait → no reply → follow up → wait → …` until reply or a timeout cap, at which point it escalates to a human. Bounding this loop (max follow-ups, max elapsed days) is a hard requirement — an unbounded agent that chases forever is a failure mode.

**Pausing & durable state.** The workflow spends most of its wall-clock time *paused*, waiting on a vendor. State must therefore be durable and external to any single execution: for each in-flight exception the system persists the exception context, the conversation thread, the last action, the current step, and the confidence trace. A vendor reply (or a timeout) is an event that **wakes** the workflow and resumes the loop. This is what lets one clerk have dozens of exceptions in flight, each at a different stage, all progressing without anyone babysitting them.

**The gate as a first-class pause.** `propose_resolution` pauses the workflow pending a human decision. Accept resumes it into the (human-owned) approval-and-payment path; edit adjusts the proposal and resumes; reject terminates the autonomous attempt and captures the reason as a training signal (§9).

**Idempotency & concurrency.** Every side-effecting action carries an idempotency key so a retried `send_vendor_message` can't double-send, and re-matching is safe to re-run. Because the underlying invoice may also be touched by humans, the agent operates on optimistic-concurrency writes to Stampli's working state and re-reads before proposing.

---

## 8. Automate vs human-control & the confidence model

The boundary between what Billy does alone and what a human must do is a single, controller-set **confidence bar** — the minimum confidence the agent must clear before it acts autonomously.

| Billy does autonomously (above the bar) | The human always controls |
|---|---|
| Read invoice, PO, receipt, contract, history | Final approval of any resolution |
| Identify and explain the discrepancy | Anything that posts to the ERP |
| Draft, send, and follow up with the vendor | Anything that releases a payment |
| Re-match to the PO on the vendor's reply | Low-confidence cases (below the bar) |
| Propose a resolution, ready to approve | Fraud-signal cases (hard-gated) · no-contract sends |

**Direction of the dial (this matters).** The bar is the *minimum confidence Billy must clear to act on its own.* **Raise the bar → more caution → Billy resolves fewer, hands off more. Lower the bar → more autonomy → Billy resolves more.** Confidence ≥ bar ⇒ autonomous; confidence < bar ⇒ hand off, pre-worked.

**Two hand-off types (the honest 80/20).** Roughly 80% of exceptions are resolvable autonomously; ~20% need a human. The hand-off is not a dead end — the agent hands off *pre-investigated*:

- **No contract on file.** Billy investigates and *drafts* the vendor message, but does not send it. A human reviews, edits, and sends — becoming the sender. (This is why the send tool is split from the draft tool.)
- **Fraud signal (e.g. bank-detail change).** Billy *refuses to act* and presents an out-of-band verification checklist. A human verifies through a known contact, then either approves the bank change or freezes and escalates. Hard-gated, by rule, regardless of confidence.

**Phasing of trust.** In v1, Billy proposes and a human approves *every* resolution — no auto-close. As the false-resolution rate (§9) proves out near-zero, the controller can lower the bar so the safest, highest-certainty, low-dollar, repeat-pattern cases auto-close. Control never leaves the system; the human *chooses* how much to delegate as the evidence earns it. The confidence bar is the instrument of that choice.

---

## 9. Evaluation & quality strategy

For an agent that touches money, **being fast is worthless without being correct.** Evaluation is a first-class part of this product, not an afterthought.

**The guardrail metric: false-resolution rate.** The share of accepted-and-posted resolutions later found to be wrong (wrong amount, wrong coding, wrong vendor outcome). This must stay near-zero. It is the single number that *governs how fast autonomy widens* — the bar cannot be lowered while this metric is elevated. Trust is the product; this metric measures trust.

**Offline evaluation sets.** Before and during rollout, the agent is evaluated against curated sets of historical exceptions with known-correct resolutions, spanning each exception type, each ERP, and deliberately-hard edge cases (no contract, partial receipts, multi-line variances, near-duplicate invoices). New model or prompt versions must clear a regression bar on these sets before shipping. This is how we change the agent without gambling on production.

**Human decisions as labeled signal.** Every human action at the gate is a label:

- **Accept** → the proposal was correct (positive).
- **Edit** → the proposal was close but off; the human's correction is the ground-truth delta (a precise, high-value label).
- **Reject + reason** → the proposal was wrong; the reason chip categorizes *why* (wrong figure / wrong vendor read / missing context / policy).

These accumulate into the training and evaluation corpus, so the agent's accuracy on a given customer's real patterns compounds over time — consistent with how Stampli's AI already learns from corrections, approvals, and coding patterns in live environments.

**Confidence calibration.** The confidence score is only useful if it's *calibrated* — i.e. proposals scored 90 are actually correct ~90% of the time. We monitor calibration (predicted confidence vs. observed acceptance/correctness) and recalibrate, because the entire automate-vs-control boundary rests on the score meaning what it says.

**Online guardrails.** Bounded chase loops, idempotent actions, optimistic-concurrency writes, and a hard fraud gate (§7–8) are the runtime safety net that complements offline evals.

---

## 10. Integration & API surface

The feature is not a new system beside Stampli — it's a capability *inside* Stampli, and its credibility depends on using Stampli's existing platform rather than reinventing it.

**ERP connectivity.** Billy already works natively inside Stampli's ERP-connected environment, syncing vendors, GLs, POs, and transactions in real time across systems like Oracle, Sage, Microsoft Dynamics, QuickBooks, and Acumatica (70+ ERPs). The read tools in §6 are thin, typed contracts over *this existing sync layer* — the agent reads live ERP-aligned data, it does not build a parallel copy. Critically, this means the definition of "correct" the agent reasons against is the customer's real ERP master data (chart of accounts, dimensions, approval hierarchies, tax logic), not a generic model.

**The write boundary.** The agent's `REVERSIBLE` writes (`rematch_to_po`, coding updates) land in **Stampli's working state on the invoice**, never directly in the ERP. Posting to the ERP remains a `GATED`, human-approved action, and — consistent with how Stampli already operates — the result is validated against ERP rules before it posts back to the system of record. The agent thus inherits Stampli's existing validation and audit guarantees rather than needing its own.

**The conversation surface.** Vendor messaging uses the invoice's existing conversation thread — the "invoice is the workspace" model — so the agent's outreach, the vendor's reply, and the human's actions all live on one auditable record. There is no separate mailbox to reconcile.

**Data contracts.** Each tool's input/output is a versioned, typed schema (§6). This lets the reasoning layer evolve independently of the connector layer, and lets us add exception types without touching integrations.

**Non-functional considerations.**

- *Latency:* investigation and proposal run in the background (seconds), not on a user's blocking interaction — the clerk sees a completed proposal, not a spinner. Multi-day vendor waits are the norm and are handled by durable state, not open connections.
- *Cost:* model cost per exception is bounded by the small, structured tool loop and by scoping v1 to well-defined exception types; the offline eval harness tracks cost-per-resolution alongside accuracy so autonomy is expanded only where it's economical *and* correct.
- *Auditability:* every perceive/reason/act step, the confidence trace, and every human decision are logged to the invoice's audit trail — a requirement for finance, and a byproduct of running on the invoice record.

---

## 11. Scope & phasing

**v1 (this quarter) — resolve the common cases, always human-approved.**
Exception types: price variance, quantity mismatch, duplicate, missing PO. The full loop (investigate → communicate → re-match → propose). Confidence bar with both hand-off types. Human approves every resolution. Evaluation harness + guardrail metric live from day one.

**Fast-follow — deepen and safely widen.**
Deep contract-clause matching (reason against specific contract terms, not just PO + history). Bank-change fraud verification workflow as a fully built gated path. Controller-tunable auto-close for the safest high-certainty cases, gated on a proven false-resolution rate.

**Later — move control upstream (the north-star sequence).**
Control at the commitment (enforce the contract before the invoice is even wrong) and control before the spend (predict and flag risk ahead of the decision). This feature is priority 1 of that sequence because control has to be won at the invoice before it can move upstream.

---

## 12. Prioritization (RICE)

RICE is used here to justify (a) why this feature over the other north-star priorities, and (b) how v1 is scoped. Scores are structured judgment, not measured precision — they encode the reasoning, and the ranking is robust to the exact numbers.

**A. This feature vs. the other control priorities**

| Priority | Reach | Impact | Confidence | Effort | RICE |
|---|---:|---:|---:|---:|---:|
| **Exception Resolution Agent (P1 — now)** | 8 | 3 | 0.75 | 4 | **4.5** |
| Contract-aware control (P2 — next) | 6 | 3 | 0.55 | 7 | 1.4 |
| Predictive spend control (P3 — later) | 5 | 2 | 0.45 | 8 | 0.6 |

*Exception resolution wins on reach (every AP team has exceptions today), tractable effort (it extends existing assets rather than building new surfaces), and confidence (the problem and the solution shape are both well understood).*

**B. Sub-feature scoping within the agent**

| Sub-feature | Reach | Impact | Confidence | Effort | RICE | Cut |
|---|---:|---:|---:|---:|---:|---|
| Investigate & explain | 9 | 3 | 0.85 | 3 | **7.7** | v1 |
| Communicate (draft/send/chase) | 8 | 3 | 0.80 | 4 | **4.8** | v1 |
| Re-match & propose | 8 | 3 | 0.80 | 4 | **4.8** | v1 |
| Deep contract-clause matching | 6 | 3 | 0.55 | 7 | 1.4 | fast-follow |
| Bank-change fraud verification | 5 | 3 | 0.60 | 6 | 1.5 | fast-follow |

*The v1 line is drawn where reach × impact × confidence per unit of effort is highest — the three capabilities that constitute the core loop — while the two lower-confidence, higher-effort items become the fast-follow.*

---

## 13. Success metrics

Measured in two layers: **adoption within the customer base** (this is a land-and-expand play, not an acquisition one — Stampli already has the customers) and **operational impact** (what it does to the AP workload once adopted).

**Adoption funnel (B2B land-and-expand).** Because this is a capability inside an existing platform, the funnel is about landing inside accounts, proving value, and expanding — not acquiring new logos:

| Stage | Metric | Target |
|---|---|---|
| Adopt | % of AP teams that turn Billy on and resolve their first exception | ~40% in year 1 |
| Engage | share of the exception queue Billy handles | → 80% |
| Retain | % still using it at 90 days — the churn lever | > 90% |
| Expand | teams that widen the confidence bar, adopt fast-follows (NRR) | the growth engine |

*Retain and Expand are the same motion as trust: a team that keeps using it lowers its confidence bar so Billy handles more, and adopts the fast-follow capabilities. Expansion (net revenue retention) is the growth engine; the guardrail below governs how fast it can move.*

**Acquisition assist (not a growth loop).** The feature does not acquire customers on its own — that is Stampli's sales motion. It contributes to acquisition as a *differentiator* that helps sales win new-logo deals against the competitive field.

**North-star for the feature:** touchless exception rate — the share of exceptions resolved end-to-end without a human doing the investigation/communication/re-match work.

**Operational impact, per persona:**

| Persona | Success metric |
|---|---|
| AP clerk | Touchless exception rate · hours saved per week |
| AP manager | Invoices processed per FTE · exception backlog at close |
| Controller | % of resolutions approved-as-proposed · audit-trail completeness |
| CFO | $ recovered from overbilling/duplicates · early-payment discounts captured |

**Guardrail (caps the rest):** false-resolution rate near-zero. It caps how fast the confidence bar — and therefore Expand — can move. No autonomy expansion while it's elevated.

**Directional business impact** (modeled on published AP benchmarks for a mid-market operation at ~5,000 invoices/month; figures are illustrative, not committed): ~80% of exceptions resolved without a human; exception resolution time from days to hours; ~$900k/year in recovered spend and capacity; 30–50% more volume absorbed without added headcount.

---

## 14. Risks & mitigations

| Risk | Mitigation |
|---|---|
| A wrong autonomous message damages a vendor relationship | Confidence bar + grounded, tone-controlled drafts; low-confidence/no-contract drafts wait for a human to send in v1 |
| The agent auto-approves a fraudulent bank change | Fraud-signal cases are hard-gated to a human — excluded from the agent's action space, never auto-resolved, by rule |
| Over-automation erodes the control Stampli is known for | Human owns every ERP post and payment; full audit trail on the invoice; v1 approves every resolution |
| Contract data is missing or messy, limiting quality | v1 reasons from PO + history alone and hands off cleanly when there's no ground truth; deep contract matching is the fast-follow |
| The confidence score is miscalibrated, so the dial lies | Calibration is monitored and corrected (§9); the guardrail metric gates autonomy expansion independently of the score |
| An agent loop runs away (chases a vendor forever, double-sends) | Bounded loops, timeouts, idempotency keys, optimistic-concurrency writes (§7) |

**The honest tradeoff:** autonomy and trust pull against each other. We start conservative — narrow autonomy, wide human control — and earn the right to widen it as the false-resolution rate proves out. That is a deliberate posture, not a limitation.

---

## 15. Open questions

1. **Timeout policy.** What's the right maximum vendor-chase duration and follow-up cadence per exception type before mandatory human escalation?
2. **Auto-close criteria.** Which exact conditions (dollar ceiling, exception type, vendor tenure, confidence floor) qualify for eventual auto-close, and who signs off on enabling it?
3. **Cross-invoice reasoning.** Should the agent reason across a vendor's *set* of open invoices (e.g. a systemic pricing error affecting many), or strictly per-invoice in v1?
4. **Vendor-side experience.** Do we expose a lightweight structured reply path for vendors (vs. free-text email) to raise re-match reliability?
5. **Confidence surfacing.** How much of the confidence trace do we show the clerk — a single score, or the contributing factors — to best build calibrated trust?

---

*This PRD deliberately integrates agent-system design (architecture, tools, orchestration, evaluation, integration) into a standard product spec, because for this feature the product decisions and the system decisions are the same decisions — where the gate sits, what the agent may touch, and how trust is measured are simultaneously product judgments and engineering contracts.*
