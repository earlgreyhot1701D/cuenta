Thanks, the pre-check is approved. Here are my answers and decisions. This round: update the docs and .gitignore only, then stop and show me a summary. No git commands that change state yet.

ANSWERS TO YOUR QUESTIONS
G1. The client is Corazon, a restaurant group. All 4 cafes in Cuenta are Corazon locations, so one roundup covers every non-voided invoice from all 4 cafes for the prior Monday to Friday, in one combined PDF.
G2. During testing, every roundup goes to Eileen at [Eileen's test inbox, redacted] through the existing test mode (EMAIL_TEST_TO). Corazon's real address will be added later, when Eileen is ready. Do not fill in any billing emails.
G3. Send the draft as it was on Monday. Store the PDF bytes in the roundup table. If an invoice in the draft was edited or voided after the draft was made, the preview shows a note and a "Rebuild draft" button.
G4. Vercel is on Hobby. It stays there for building and testing, and I'll upgrade to Pro before the first real send to Corazon. Design the schedule for Hobby: once a week, timing within the hour.
G5. Add .agents/, .claude/, agent/ and skills-lock.json to .gitignore. Do not commit them.
G6. No STATUS.md. CHECKLIST.md is the only tracker. Spike results go in CHECKLIST.md notes.

DECISIONS
D1 (decided): Approval happens on the PIN-protected preview screen. The Monday email to Eileen only links to the preview, and she approves with a button there (POST). No signed approval link, no approval route outside the PIN, no Photon. The only open route is the schedule route.
D2, D3, D4 stay open. Don't change them.

ACCEPTED FROM YOUR REPORT
- C1: lib/email/send-roundup.ts builds the message and calls sendEmail(). It never calls Resend directly.
- C2: Store the PDF in a bytea column.
- C3: The schedule route accepts GET and checks Authorization: Bearer $CRON_SECRET.
- C4: Work out the week from todayPacific(). Schedule for Monday 16:00 UTC, which is 8 AM Pacific in winter and 9 AM in summer.
- C5: Adding a roundup field to lib/log.ts is allowed. Add it to the plan's list of touched files.
- C6: Fix the kickoff date to Tue Dec 22.
- C7: Use drizzle-kit generate --name for the migration.
- Ponytail: five statuses, with no "drafted" state left behind. Keep render-roundup-pdf.ts as its own file, per the plan. Keep week-facts.ts and email-body.ts separate. Keep lib/roundup/flag.ts.

THIS ROUND, DO ONLY THIS
1. Update docs/ai-upgrade-plan.md with everything above: D1 decided, Photon and the signed link removed, spikes S3/S4 replaced by one spike for the preview and Approve button on Eileen's iPhone, no STATUS.md, the corrections C1 to C7, and a new change log line.
2. Update CHECKLIST.md to match: D1 checked, spike and build lines matching the new plan, STATUS.md removed. Keep the checkbox format exactly as it is (only "- [ ]" and "- [x]" lines count).
3. Add the skills folders to .gitignore.
4. Save this round's prompts as files for the repo: prompts/00-precheck.md (the pre-check prompt I sent you) and prompts/01-decisions.md (this message), plus prompts/README.md with one line saying build prompts are saved here with the code they produced.

DO NOT run git tag, branch, commit or push. DO NOT touch any app code. DO NOT refactor anything.

Then stop and show me a short summary of every change, file by file. After I approve, the next round is Gate 0: tag v1.0 at 8a2a43c, push the tag, create branch v1.1, commit, and push.
