Read-only pre-check for Cuenta v1.1. DO NOT edit, create, delete, commit, or run any command that changes files or git state. DO NOT refactor anything.

Context: I'm adding a weekly invoice roundup to Cuenta for Build Club's The AI Upgrade program. The plan is docs/ai-upgrade-plan.md. Progress is tracked in CHECKLIST.md at the repo root.

Ponytail is active for code discipline. The plan decides scope: if a Ponytail rule would add, change, or clean up anything the plan doesn't call for, flag it in your report instead of doing it.

Please read, in this order:
1. AGENTS.md (follow its Next.js note before reasoning about any Next.js code)
2. docs/ai-upgrade-plan.md
3. CHECKLIST.md
4. README.md and devpost/prd.md, devpost/spec.md, devpost/checklist.md
5. The files the plan names as touch points: proxy.ts, lib/email/send.ts, lib/email/test-mode.ts, lib/pdf/browser.ts, lib/pdf/render-invoice-pdf.ts, app/print/invoice/[id]/page.tsx, db/schema/invoices.ts, db/schema/customers.ts, lib/queries/invoices.ts, lib/money.ts, lib/dates.ts, .env.example

Then run these read-only checks:
- git status and git log -3
- git diff --stat, and git diff --ignore-all-space --ignore-cr-at-eol --stat (I believe the 50 "modified" files are line endings only; confirm or correct)
- Note the installed Next.js version from package.json

Report back with:
A. Summary: in plain words, what the plan builds and how it fits the existing code
B. Repo state: anything uncommitted that matters, and whether the line-ending noise needs fixing before we tag v1.0
C. Plan check: anything in the plan that conflicts with the actual code (wrong file names, functions that don't exist, patterns the repo doesn't use)
D. Ponytail check: any place where Ponytail's rules and the plan's scope pull in different directions
E. Gate 0 proposal: the exact steps you'd take to tag v1.0, create branch v1.1, and add prompts/ and STATUS.md. Propose only, do not do them
F. Your own suggestions: risks, simpler options, or anything you'd change in the plan
G. Questions you need me to answer before building

Open decisions in the plan (D1 to D4) are still mine to make. Point out where your findings affect them, but don't decide them.

Keep the report short and in plain language. Use tables where they help. Stop after the report and wait for my approval.
