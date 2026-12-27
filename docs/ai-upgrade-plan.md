# Cuenta v1.1: The AI Upgrade Plan

**Program:** The AI Upgrade (Build Club), Dec 20, 2026 to Jan 10, 2027 (Pacific)
**Main workflow:** Weekly invoice roundup, approved by Eileen before it sends
**Goal:** Cuenta v1.1, something Eileen can use every week
**Builder:** Claude Code, staged prompts (propose, approve, implement)
**Status:** Draft v3.2, updated Dec 27, 2026 after the pre-check, D1, the 7-day week and the week rules
**Suggested home:** `docs/ai-upgrade-plan.md` in the Cuenta repo

AI assisted. Human approved.

---

## Gate 0: Before anything is built

- [ ] Kickoff attended (Tue Dec 22, 3 PM Pacific) and the questions in Section 1 asked
- [ ] Decisions D1 to D4 in Section 1 made (D1 made Dec 27)
- [ ] Baseline timed: one real weekly roundup done the old way, start to finish
- [ ] Repo tagged `v1.0` at `8a2a43c`, work happens on branch `v1.1`
- [ ] `prompts/` folder committed on `v1.1`. Progress is tracked only in `CHECKLIST.md`

---

## 1. Decisions

### Made (Dec 19)

| # | Decision |
|---|---|
| 1 | The roundup goes to **one client** |
| 2 | During testing, **everything goes to Eileen** (Cuenta's existing test mode) |
| 3 | Eileen gets the draft **Monday morning** |
| 4 | It covers **the full prior week, Monday through Sunday** (changed Dec 27: Eileen delivers on any day, weekends included. Adjust after testing if needed) |
| 5 | **One combined PDF.** The client can sort it out |
| 6 | Eileen uses an **iPhone** |
| 7 | The email message is fixed: "Hello, This week's invoices are attached. Thank you! - LBC" |
| 8 | The email also lists **each invoice number and total, then the week's total**, all built in code |
| 9 | **No AI in the roundup.** It says the same thing every week, so code is cheaper and safer |
| 10 | Roundups get **their own table**. Existing invoice fields stay as they are |
| 11 | **Shadowing:** Shara enters invoices and runs Cuenta. Emails still go to Eileen, and she approves |
| 12 | Keep costs as low as possible |
| 13 | This release is called **v1.1** |

### Made (Dec 27, after the pre-check)

| # | Decision |
|---|---|
| 14 | The client is **Corazon**, a restaurant group. All 4 cafes in Cuenta are Corazon locations, so one roundup covers every non-voided invoice from all 4 cafes |
| 15 | During testing every roundup goes to Eileen through test mode (`EMAIL_TEST_TO`). Corazon's real address is added later, when Eileen is ready. No billing emails are filled in now |
| 16 | **Send the draft as it was on Monday.** The PDF bytes are stored in the roundup table. If an invoice in the draft was edited or voided afterwards, the preview shows a note and a **Rebuild draft** button |
| 17 | **Vercel Hobby** for building and testing: the schedule runs once a week, timing within the hour. Upgrade to Pro before the first real send to Corazon |
| 18 | **No `STATUS.md`.** `CHECKLIST.md` is the only tracker. Spike results go in its notes |
| D1 | **Approval happens on the PIN-protected preview screen.** The Monday email to Eileen only links to the preview. She approves with a button there (POST). No signed approval link, no approval route outside the PIN, no Photon. The only open route is the schedule route |

### Still open

| # | Question | Options | Decide by |
|---|---|---|---|
| D2 | Voice counts in or out? | In, with the cheapest tool that passes the comparison spike, or out for now. Note: the ElevenLabs track is now for conversational agents, so voice counts don't fit it | After kickoff |
| D3 | Add one more item from the stub list? | Eileen's real menu and cafes with edit screens, or overdue reminders, or neither | After kickoff |
| D4 | Enter a prize track? | The Photon option no longer applies now that D1 dropped Photon. Best Replit Build is still pending | After kickoff, once entry rules are posted |

### Questions to ask Build Club (kickoff or reply to Annie)

1. Does a tool **built with AI** count, or does the tool itself need to use AI?
2. Are existing projects okay, if the new workflow is built during the program?
3. When are prize entry rules and deadlines posted?
4. What time is the Jan 6 workshop in Pacific time?

---

## 2. Scope

| Feature | Label | Notes |
|---|---|---|
| Gather the prior week's invoices, Monday through Sunday | MUST | All 4 Corazon cafes. Skip voided invoices. Late invoices from earlier weeks roll in (see the safety net in Section 4) |
| Week facts: invoice list with numbers and totals, week total | MUST | Code, whole cents, existing money helpers |
| Fixed email message plus the invoice list | MUST | Code template |
| One combined PDF | MUST | One Chrome render for the whole week. Bytes stored with the draft |
| Preview screen in Cuenta | MUST | Behind the PIN, so Eileen sees exactly what will be sent |
| Eileen's approval before anything sends | MUST | Approve button on the preview, a POST behind the PIN (D1) |
| Rebuild draft | MUST | Shown when an invoice in the draft was edited or voided after the draft was made |
| Email to the client (Resend) | MUST | `send-roundup.ts` builds the message and calls the existing `sendEmail()`, so test mode still applies. Never calls Resend directly |
| Monday morning schedule | MUST | Creates the draft and emails Eileen a link to the preview. Never sends to Corazon on its own |
| Feature flag `ROUNDUP_ENABLED` | MUST | Turn off without code changes |
| Voice counts | Pending D2 | If in: its own spike, blocks, and checkpoint, after the roundup passes B6 |
| One stub-list item | Pending D3 | |
| Outstanding invoices in the email | STUB | Pairs with the aging report stub later |
| Sending without Eileen's approval | NEVER | |
| Changes to Count, Deliver, Invoice, or Ledger behavior | NEVER | New work sits beside them |
| Storing voice recordings | NEVER | If voice is added |

---

## 3. Before and after

| | Before | After (target) |
|---|---|---|
| Steps | Gather paper invoices, scan to PDF, write email, attach, send | Check the preview, approve |
| Time | 2+ hours a week (to be timed) | A few minutes |
| Weight | Hangs over her all week | Arrives Monday morning, done in one tap |

| When | What | Who |
|---|---|---|
| Week 1 | One roundup done the old way, timed | Eileen |
| Week 3 | One roundup done with Cuenta, timed from draft to sent | Eileen approves, Shara runs Cuenta |

**For Demo Day:** say plainly that Shara ran the app and Eileen approved. Keep Shara's invoice entry time separate from the roundup time.

---

## 4. Architecture

### How it flows

```
Monday 16:00 UTC (8 AM Pacific in winter, 9 AM in summer; Hobby fires within the hour)
  -> Vercel calls GET /api/roundup/schedule with Authorization: Bearer $CRON_SECRET
  -> Work out the prior Monday through Sunday from todayPacific() (code)
  -> Gather non-voided invoices from all 4 cafes dated on or before that Sunday
     and not already in a sent roundup (code; the safety net below)
  -> Build the invoice list and week total (code)
  -> Make one combined PDF (headless Chrome, one render)
  -> Save the draft, PDF bytes included, as "waiting"
  -> Email Eileen a link to the preview (no approval in the email itself)
  -> Eileen opens the preview (PIN) and taps Approve, or Cancel
     (if an invoice changed since Monday: a note and a Rebuild draft button)
  -> On approve: the stored PDF + message + invoice list go to Corazon
     via sendEmail() (to Eileen while EMAIL_TEST_TO is set)
  -> Draft marked "sent" (or "failed": logged and shown on the preview, no failure email)
```

No review email by mid-Monday morning means something failed: Eileen opens Cuenta and checks the preview.

### New files (one job each)

| File | Job |
|---|---|
| `db/schema/weekly-roundups.ts` | The roundup table |
| `db/migrations/0004_weekly_roundups.sql` | Add-only migration, made with `drizzle-kit generate --name weekly_roundups` |
| `lib/queries/roundups.ts` | Read and write roundups, following the other files in `lib/queries/` |
| `lib/roundup/select-week.ts` | Work out the prior Monday through Sunday from `todayPacific()` and find its invoices, late ones included (the safety net) |
| `lib/roundup/week-facts.ts` | Invoice list, totals |
| `lib/roundup/email-body.ts` | Fixed message plus the invoice list, and Eileen's short "ready to review" email with the preview link |
| `app/print/week/[id]/page.tsx` | Token-gated print page, every invoice one per page, using the existing invoice design. Already open through the `/print/` rule in `proxy.ts` |
| `lib/pdf/render-roundup-pdf.ts` | One render for the week |
| `lib/email/send-roundup.ts` | Builds the roundup email and calls the existing `sendEmail()`. Never calls Resend directly, so test mode always applies |
| `app/api/roundup/schedule/route.ts` | `GET`, called by the Vercel schedule. Checks `Authorization: Bearer $CRON_SECRET` |
| `app/api/roundup/[id]/route.ts` | `POST` behind the PIN, fixed actions only: approve, cancel, rebuild |
| `app/(app)/roundup/[id]/page.tsx` | Preview screen, behind the PIN, with Approve, Cancel and (when needed) Rebuild draft |
| `lib/roundup/flag.ts` | Reads `ROUNDUP_ENABLED` |

### Existing files touched

| File | Change | Why |
|---|---|---|
| `proxy.ts` | Add `/api/roundup/schedule` to the open paths | The schedule can't use the PIN cookie. The route checks `CRON_SECRET` instead |
| `lib/log.ts` | Add a roundup field (id or week) to `LogFields` | Roundup log lines, still with no phone numbers or email addresses |
| `.env.example` | Add `CRON_SECRET`, `ROUNDUP_ENABLED`, `ROUNDUP_NOTIFY_TO` (Eileen's inbox for the review email) and `ROUNDUP_TO` (Corazon's address, left empty until Eileen is ready). Names only, no values | Setup |
| `vercel.json` (new) | Schedule `0 16 * * 1` for `/api/roundup/schedule` | Scheduling, within Hobby's once-a-day limit |

`lib/email/send.ts` stays as it is. Its required attachment fits both emails: the review email to Eileen carries the same combined PDF.

### The roundup table (add-only)

| Column | Purpose |
|---|---|
| id | Roundup id |
| week_start, week_end | Which Monday through Sunday. `week_start` is unique, so a repeated schedule call can't make a second draft |
| invoice_list | jsonb: each invoice's id, number, cafe, date and total as they were when the draft was made. The email list comes from here |
| total_cents | Week total |
| pdf | bytea: the combined PDF exactly as Eileen previewed it |
| status | waiting, sending, sent, failed, cancelled (five; a draft is saved straight into "waiting") |
| notice_message_id, email_message_id | Delivery records: Eileen's review email, the email to Corazon |
| created_at, sent_at, failed_at | Timeline. Rebuild draft replaces the list, total, PDF and created_at in the same row |

**Which invoices a roundup holds (the safety net):** every non-voided invoice dated on or before the Sunday that ends its week, and not already in a sent roundup's `invoice_list`. An invoice entered after its week's roundup was sent rolls into the next one instead of getting lost. The look-back starts at the earliest roundup's `week_start` (or this roundup's own, for the first one), so the first roundup doesn't sweep in every invoice since v1.0. No schema change: "already sent" is read from the `invoice_list` of roundups with status sent.

**Changed since the draft:** any of these makes the preview show the note and Rebuild draft:
- an invoice in `invoice_list` is now voided, or its number, date or total no longer matches
- a new non-voided invoice qualifies under the safety net but isn't in `invoice_list` (a late Sunday invoice, for example)
- an invoice in `invoice_list` is now in another roundup that was sent (two waiting drafts can share a late invoice; whichever is approved first sends it, and the other must be rebuilt, so nothing goes out twice)

Comparing stored facts, not `updated_at`, matters because marking an invoice paid or emailing it also stamps `updated_at`.

---

## 5. Security

### The new routes

The riskiest part of the build. The schedule route is the only new part of Cuenta that answers without the PIN.

| Route | Who can call it | Checks |
|---|---|---|
| `GET /api/roundup/schedule` | The Vercel schedule only | `Authorization: Bearer $CRON_SECRET`. Wrong or missing means 401, nothing done. It only ever makes a draft and emails Eileen; it can't send to Corazon |
| `POST /api/roundup/[id]` | Eileen, signed in | The PIN session, like every other app route. Accepts approve, cancel or rebuild only |

Approval links never approve anything. The Monday email only opens the preview, so a mail app or link scanner opening the link can't send the roundup.

**Send only once:** "waiting" changes to "sending" in one database step. A second tap or a retry finds nothing waiting and does nothing.

### 11-point pre-deploy checklist

| # | Item | How it's covered |
|---|---|---|
| 1 | Authorization | PIN for the preview and the approve, cancel and rebuild route. `CRON_SECRET` for the schedule route |
| 2 | Validation and sanitization | Server checks every input. The roundup route accepts fixed actions only |
| 3 | CORS | No cross-site calls. No CORS headers added |
| 4 | Rate limiting | Approve ignores repeats after the first. The schedule can't make two drafts for one week |
| 5 | Password reset expiration | No passwords and no approval links. Existing PIN session rules apply |
| 6 | Frontend error handling | Preview shows clear states: waiting, sent, failed, cancelled |
| 7 | Database indexes | Status and week_start |
| 8 | Logging | Existing `lib/log.ts`, plus one roundup field. Never logs phone numbers or email addresses |
| 9 | Alarms | Failures are logged and show on the preview. No failure email (`sendEmail()` needs an attachment and `send.ts` stays unchanged). A missing Monday review email is Eileen's signal to open Cuenta |
| 10 | Rollback plan | Section 9 |
| 11 | Prompt injection protection | No AI in the roundup, so no prompt to inject. Revisit if voice is added |

**Plus:** API keys only in server-side `process.env`. `textContent`, not `innerHTML`. No `eval()`. try/catch on every fetch.

---

## 6. Spikes

15 minutes each. Pass or fail, written as a note in `CHECKLIST.md`.

| # | Spike | Pass if | Needed? |
|---|---|---|---|
| S1 | Combined PDF, 30 sample invoices, on a Vercel preview | Renders in under 30 seconds, and inside the existing 20-second page load wait in `render-invoice-pdf.ts` | Yes |
| S2 | Monday schedule on Vercel Hobby | Schedule calls the route with `CRON_SECRET`. Route rejects a call without it | Yes |
| S3 | Preview and Approve on Eileen's iPhone: tap the link in a test email from the iPhone mail app | The preview opens (after the PIN if Safari isn't signed in; the home screen app keeps its sign-in separately), and a test Approve button sends once, then does nothing | Yes |
| S4 | Voice comparison: Safari's built-in speech recognition (free) vs. ElevenLabs vs. one other, same 20 spoken counts with background noise | At least 18 of 20 numbers right, every miss visible before Save, cost fits | Only if D2 = in |

Before picking any tool in S4: run the tool longevity check (docs, changelog, last release date).

---

## 7. Build blocks

One block at a time. PASS or FAIL after each. Each block's prompt saved in `prompts/` and committed with its code.

| Block | What | Checkpoint (PASS if) |
|---|---|---|
| B1 | Spikes S1, S2, S3 | All pass |
| B2 | Table, migration, `select-week`, `week-facts`, `email-body`, with unit tests on mock data | Tests pass. Totals match a hand-checked week. Monday through Sunday edges correct: a Sunday invoice is in, the Monday the schedule runs is out, and a run on either side of the clock change picks the same week. Safety net: an invoice dated in a week whose roundup was already sent rolls into the next roundup; an invoice already in a sent roundup is never picked again; the first roundup doesn't reach back before its own week |
| B3 | Combined PDF print page and renderer | A mock week renders correctly, under 30 seconds |
| B4 | Roundup email sender (calls `sendEmail()`) | In test mode, the email reaches Eileen only, with the PDF, message, and invoice list |
| B5 | Roundup route and preview screen | Approve sends once. Cancel cancels. A sent or cancelled roundup does nothing. An edited, voided, late or already-sent invoice shows the note, and Rebuild draft refreshes the list, total and PDF |
| B6 | Schedule and full run in test mode | Full loop works end to end with `EMAIL_TEST_TO` set to Eileen: draft made, review email arrives, Approve sends |
| B7 | Live run, timed (Vercel upgraded to Pro and `ROUNDUP_TO` set to Corazon first) | One real roundup sent and timed. Before-and-after recorded |

If D2 or D3 adds work, it gets its own blocks after B6.

---

## 8. Failure paths

| What fails | What happens |
|---|---|
| No invoices that week | No draft. Logged |
| PDF fails | Draft marked failed. Logged and shown on the preview. No review email arrives, which is Eileen's signal to open Cuenta |
| Review email to Eileen fails | Draft still waits. Logged. Eileen can open the preview from Cuenta |
| An invoice is entered after its week's roundup was sent | It rolls into the next roundup (safety net) |
| Eileen doesn't approve | Draft stays waiting. Nothing sends |
| An invoice changes after the draft | Preview shows a note and Rebuild draft. Nothing sends until she approves |
| Schedule fires twice | `week_start` is unique, so the second call finds the draft and does nothing |
| Email to Corazon fails | Marked failed. Logged and shown on the preview. Retrying can't double-send |

---

## 9. Removal and rollback

| Step | How |
|---|---|
| Turn off without code changes | `ROUNDUP_ENABLED=false` |
| Roll back the code | Return to tag `v1.0` |
| Data | Roundup table is add-only. Leaving it does no harm. Dropping it touches nothing else |
| Open route | Gone with the code. With the flag off, the schedule route and the roundup pages return 404 |

---

## 10. Costs

| Service | Cost | Notes |
|---|---|---|
| Roundup (code only) | $0 | No AI model |
| Approval on the preview | $0 | Review email uses Resend, already in place |
| Voice counts | $0 to about $5 a month | Safari built-in is free. ElevenLabs is about $5 a month after hackathon credits, for a commercial license |
| Vercel | Hobby $0 while building. Pro before the first real send | Upgrade is Eileen's decision, already planned in Handoff |
| Neon, Resend | No change expected | A weekly PDF in the table is small |

---

## 11. Timeline

All times Pacific.

| Week | Dates | Program | Build |
|---|---|---|---|
| 1 | Kickoff Tue Dec 22, 3 to 4 PM | Learn basics, choose task, time it | Gate 0, decisions D1 to D4, baseline timing, B1 |
| 2 | Workshop around Jan 5 or 6 (time not posted) | Build and test first version | B2 to B6 |
| 3 | Demo Day Sun Jan 10, 3 to 4 PM | Show results | B7 live run |

**Certificate:** finish the lessons, share 3 updates, show a before-and-after.

| Update | Moment |
|---|---|
| 1 | After the baseline timing |
| 2 | After B6, the first full loop in test mode |
| 3 | After B7, the real "after" |

---

## 12. Status

Tracked only in `CHECKLIST.md` at the repo root. Spike results go in its notes. Each block's prompt is saved in `prompts/` and committed with its code.

## Change log

| Date | Change |
|---|---|
| Dec 19, 2026 | v1 draft |
| Dec 19, 2026 | v2: recap moved to code (no AI in the roundup), invoice list added to the email, Eileen's answers recorded, shadowing added, approval channel and voice made open decisions after the ElevenLabs track changed to conversational agents, Demo Day corrected to Sun Jan 10 Pacific, release named v1.1 |
| Dec 27, 2026 | v3, after the code pre-check: D1 decided (approve with a button on the PIN-protected preview; Photon and the signed link dropped, so the schedule route is the only open route); client is Corazon, all 4 cafes; test sends go to Eileen; PDF stored as bytea and sent as it was Monday, with Rebuild draft when an invoice changes; Vercel Hobby until the first real send; STATUS.md dropped for CHECKLIST.md; S3/S4 replaced by one iPhone preview spike, voice spike renumbered S4; corrections: send-roundup calls sendEmail(), schedule is a GET with CRON_SECRET at Monday 16:00 UTC, week from todayPacific(), lib/log.ts touched, migration named with --name, kickoff Tue Dec 22; five statuses, no "drafted" |
| Dec 27, 2026 | v3.1, before Gate 0: decision 4 widened to the full prior week, Monday through Sunday, since Eileen delivers any day; D4 text updated (Photon no longer applies, Best Replit Build pending); leftover "texts" in decision 11 removed; B2 week-edge tests rewritten for a 7-day week |
| Dec 27, 2026 | v3.2: late-invoice safety net (on or before the week's Sunday, not in a sent roundup, look-back from the earliest roundup) with B2 tests; "changed since the draft" also catches new late invoices and invoices already sent in another roundup; failures logged and shown on the preview, no failure email, a missing review email is the signal; S1 raised to 30 invoices |
