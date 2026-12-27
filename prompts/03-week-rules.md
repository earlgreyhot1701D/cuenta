Thanks, both good catches. My picks:

1. Late Sunday invoices: Option A, plus a safety net.
- Option A: "changed since the draft" also catches a new non-voided invoice dated in that week, so the preview shows the note and Rebuild draft.
- Safety net: each roundup includes every non-voided invoice dated on or before the Sunday that ends its week and that is not already in a sent roundup. A late invoice entered after a roundup was sent rolls into the next one instead of getting lost. Add a B2 test for this case.
If the safety net needs a schema change beyond what's planned, describe it in your report and wait for my approval before running Gate 0.

2. Failure alerts: Option A. A failure is logged and shows on the preview. No failure email. Keep lib/email/send.ts unchanged. Note in the plan that a missing Monday review email is the signal to open Cuenta.

3. S1: test the combined PDF with 30 invoices instead of 8, and keep the 20-second page-wait check.

Write these into the plan, CHECKLIST.md if needed, and save this message as prompts/03-week-rules.md. Then run Gate 0 exactly as listed in prompts/02-gate-0.md, and report back as that prompt asks.
