# Cuenta v1.1 · The AI Upgrade

Tracks the AI Upgrade program and the v1.1 weekly roundup build. Plan details live in `docs/ai-upgrade-plan.md`.

Only checkbox lines count toward progress. Plain bullets are notes. When a decision adds work (voice, a stub item, a prize entry), add its checkbox lines to the matching phase. This file is the only tracker (no STATUS.md). Spike results go here as notes under their phase.

## Phase 1: Program setup
- [x] Accepted into The AI Upgrade
- [x] RSVP for kickoff on Luma
- [ ] Fill in the portal task worksheet (task, times per week, minutes before, success, what I check)
- [ ] Choose one starter tool in the portal
- [x] Start a private Showcase project draft

Weekly X post footer (about 124 characters, leaves about 156 for the update):
- What would you try first in your business? / https://aiupgrade.live/ / With @buildclub_ and @PhotonHQ / #TheAIUpgrade #BuildClub

Optional, not tracked:
- Intro post on LinkedIn or X, or join the member directory
- Request to join the WhatsApp group (members see your number)
- Claim $100 Treg credits (Google Form in the portal)
- Replit Core code arrives by email. Redeem before Jan 20, 2027 if using Replit

## Phase 2: Kickoff and decisions
- [x] Attend kickoff Tue Dec 22, 3 PM Pacific, or watch the replay
- [ ] Ask Build Club: does a tool built with AI count?
- [ ] Ask Build Club: are existing projects okay?
- [ ] Ask Build Club: when do prize entry rules and deadline post?
- [ ] Ask Build Club: what time is the Jan 6 workshop?
- [x] D1 decided: approval by email link or Photon text
- D1 (Dec 27): Eileen approves with a button on the PIN-protected preview. The Monday email only links there. No Photon, no signed link
- Decision 4 changed (Dec 27): each Monday's roundup covers the full prior week, Monday through Sunday, because Eileen delivers any day. Adjust after testing if needed
- [ ] D2 decided: voice counts in or out
- [ ] D3 decided: add one stub item or not
- [ ] D4 decided: enter a prize track or not

## Phase 3: Gate 0
- [ ] Baseline timed: one roundup done the old way
- [x] Tag repo v1.0 at 8a2a43c and create branch v1.1
- [x] Commit prompts/ folder on v1.1
- [x] Week 1 X post (starting point), linked in Showcase

## Phase 4: Spikes (B1)
- [ ] S1 pass: combined PDF of 30 invoices renders under 30 seconds, inside the 20-second page wait
- [ ] S2 pass: Monday schedule on Vercel Hobby calls the route and rejects a call without CRON_SECRET
- [ ] S3 pass: email link opens the preview on Eileen's iPhone, and Approve sends once
- Spike code lives on throwaway branch spike/b1 (local, never merges into v1.1)
- S1 local run (Dec 27, local Chrome, production build): 30 invoices became 30 pages, 522 KB, cold 0.8 s, warm 0.4 s, page load 0.2 s. Not the pass: the Vercel preview run is waiting on the Deployment Protection choice
- S1 finding for B3: styles/print.css only breaks pages inside one invoice, so the week page must add a break between invoices
- S2 local run (Dec 27): stub route gave 200 with the secret, 401 with none or a wrong one. Not the pass: preview run waiting on CRON_SECRET and the protection choice
- S2: Vercel runs cron jobs only on production, so the schedule actually firing gets checked after the first production deploy

## Phase 5: Build (B2 to B6)
- [ ] B2 pass: roundup table, week selection (Monday through Sunday, late-invoice safety net), invoice list and totals, unit tests
- [ ] B3 pass: combined PDF print page and renderer
- [ ] B4 pass: roundup email reaches Eileen only in test mode
- [ ] B5 pass: preview screen with Approve, Cancel and Rebuild draft behind the PIN, sends once
- [ ] B6 pass: full loop end to end in test mode (draft, review email, Approve, send)
- [ ] Expert-led workshop Jan 6 attended or replay watched
- [ ] Week 2 X post (first test), linked in Showcase

## Phase 6: Live run (B7)
- [ ] Vercel upgraded to Pro and Corazon's address set (ROUNDUP_TO) before the first real send
- [ ] One real roundup sent with Eileen's approval
- [ ] After time recorded, including review
- [ ] Before and after written up
- [ ] Week 3 X post (results), linked in Showcase

## Phase 7: Demo Day
- [ ] RSVP for public Demo Day (separate from kickoff)
- [ ] Shareable example chosen, no customer details
- [ ] Demo shows the original task and how long it took
- [ ] Demo runs Cuenta and shows what Eileen still checks
- [ ] Demo compares before and after time
- [ ] Present at Demo Day, Sun Jan 10, 3 PM Pacific
- [ ] Showcase project published
- [ ] Program lessons complete (certificate)
