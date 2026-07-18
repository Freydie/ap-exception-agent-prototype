# Exception Resolution Agent — interactive prototype

A working prototype for an autonomous accounts-payable exception-resolution capability, built for the Stampli AI-Native Product Builder assessment.

**Live demo:** _add your GitHub Pages link here once published_
**Author:** Freydie Sinai — AI-Native Product, Finance Innovation

---

## What this is

Most AP automation handles the clean invoices. The hard part — the exceptions (price variances, quantity mismatches, missing POs, duplicates) — still lands on a person who investigates, emails the vendor, waits days, and re-keys the fix by hand.

This prototype demonstrates an agent ("Billy") that resolves those exceptions autonomously: it investigates against the invoice, PO, and contract, messages and chases the vendor, re-matches on reply, and proposes a resolution. A human stays in control of every decision that moves money or the ledger.

The prototype is a clickable interaction model — a single self-contained HTML file, no build step, no backend.

## How to use it

1. **Set Billy's confidence bar.** The slider at the top is the confidence Billy must clear before acting on its own. Raise it for more caution (Billy resolves fewer, hands more to you); lower it to let Billy handle more. Watch the inbox tally rebalance as you drag.

2. **Open an invoice from the inbox.** The "My invoices" list is the AP clerk's queue. Each row shows the exception, its status, and Billy's confidence.

3. **Run the resolution flow.** On an in-confidence invoice, press *Run Billy* and watch it investigate, message the vendor, and propose a fix. Then:
   - **Accept** the resolution, or
   - **Edit** the proposed figure (your override is logged alongside Billy's proposal), or
   - **Reject** it with a reason (which feeds back to train the confidence model).

4. **Follow the full lifecycle.** After you accept, the invoice routes to the budget owner for spend approval, then to payment, then posts to the ERP. Billy owns only the first step; the existing approval chain is untouched.

5. **Try the hand-offs.** Open a below-the-bar invoice to see Billy hand off *pre-investigated*:
   - **No contract on file:** Billy drafts the vendor message but leaves the send to you.
   - **Fraud signal (bank-detail change):** Billy refuses to act and gives you an out-of-band verification checklist before anything can proceed.

## What it demonstrates

- **Autonomy under control** — Billy automates the labor (investigate, communicate, re-match); the human owns the authority (accept the fix, approve the spend).
- **A tunable trust dial** — the confidence bar lets a controller set exactly how much Billy is trusted to close on its own, and widen it over time as results prove out.
- **Honest hand-offs** — the agent knows its limits and escalates differently depending on the risk, always with the groundwork done.

## Notes

This is a scripted, single-session prototype for illustration: vendor replies and approvals are simulated, figures are illustrative, and state resets on reload. It models the interaction and the control boundary, not a production backend.

Colors and marks evoke Stampli's brand for illustration only and are not official Stampli assets.
