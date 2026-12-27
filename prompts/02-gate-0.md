Approved. Thanks for the careful work. This round: finish the doc updates, then run Gate 0.

APPROVED ADDITIONS (keep all of them)
- ROUNDUP_NOTIFY_TO and ROUNDUP_TO settings (ROUNDUP_TO stays empty for now)
- POST /api/roundup/[id] behind the PIN, accepting only approve, cancel, or rebuild
- lib/queries/roundups.ts
- invoice_list jsonb snapshot in place of invoice_ids, used for the "changed since the draft" check
- week_start unique
- Eileen's review email attaches the same PDF
- Redacting Eileen's address in the prompt files. Keep doing this in every prompt file

ONE CHANGE TO DECISION 4
Eileen has no regular schedule and delivers on any day, weekends included. Each Monday's roundup now covers the full prior week, Monday through Sunday (7 days), worked out from todayPacific(). Update the plan, CHECKLIST.md, and any test notes to match. We'll adjust after testing if needed.

D4
Leave D4 open, but update its text: the Photon option no longer applies now that D1 dropped Photon, and Best Replit Build is still pending.

STEP 1: DOCS
1. Make the Decision 4 and D4 changes above.
2. Do one full top-to-bottom read-through of docs/ai-upgrade-plan.md and fix anything that contradicts the decisions (leftover Photon, signed link, STATUS.md, Monday to Friday, approval_code, expires_at, or file lists that don't match).
3. Save this message as prompts/02-gate-0.md, with Eileen's address redacted.
4. If the read-through turns up anything that needs a decision from me, STOP after Step 1 and ask. Otherwise go on to Step 2.

STEP 2: GATE 0
1. Confirm git status shows no real changes to app code. If it does, stop and tell me.
2. git tag -a v1.0 8a2a43c -m "Cuenta v1.0 (handoff)"
3. git push origin v1.0
4. git switch -c v1.1
5. Commit .gitignore, AGENTS.md, CHECKLIST.md, docs/ai-upgrade-plan.md, and prompts/ in one commit, with the attribution line. Do not commit .agents/, .claude/, agent/, or skills-lock.json.
6. In CHECKLIST.md, check off only the Gate 0 lines this round completed (tag and branch, prompts folder). Include that in the same commit.
7. git push -u origin v1.1

DO NOT touch any app code. DO NOT refactor anything. DO NOT check off the baseline timing line. I'll do that after Eileen's real roundup is timed.

Then report back with:
- A short summary of the doc changes, file by file
- Anything the read-through fixed
- The output of git log --oneline -3, git tag, and git status
- Confirmation that the v1.0 tag and the v1.1 branch are on GitHub
- The next step in the plan (B1 spikes), described but not started

Stop after the report and wait for my approval.
