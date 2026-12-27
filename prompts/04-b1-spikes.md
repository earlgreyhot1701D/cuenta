Approved. Start B1 spikes. Save this message as prompts/04-b1-spikes.md on v1.1.

SETUP
- Create a throwaway branch spike/b1 from v1.1. All spike code lives there and never merges into v1.1.
- Only the pass/fail notes go into CHECKLIST.md on v1.1, after each spike.
- Do not change any app code on v1.1.

S1: Combined PDF (run now)
Throwaway print page with 30 sample invoices, one per page, rendered on a Vercel preview with the existing getBrowser(). Pass: under 30 seconds, and the page loads within the 20-second wait.

S2: Schedule route (run now, changed)
Vercel runs cron jobs only on production deployments, so a preview can't test the schedule firing. On the preview, call a stub GET route by hand: it must succeed with Authorization: Bearer $CRON_SECRET and return 401 without it. Note in CHECKLIST.md that the schedule firing gets checked after the first production deploy. Tell me exactly where to set CRON_SECRET in Vercel. I'll set it myself.

S3: iPhone preview (prepare now, run tonight)
Build a stub preview page behind the PIN with a test Approve button that works once and then does nothing, plus a way to send one test email, through the existing test mode, with a link to that page.
- Check Vercel Deployment Protection first. If previews require a Vercel login, Eileen's phone will hit that instead of the PIN screen. Tell me the options and wait for my choice. Don't change protection settings yourself.
- DO NOT send the test email until I say Eileen is ready.

Report back with S1 and S2 results, what's ready for S3, anything I need to set in Vercel, and the exact steps for tonight's phone test. Then stop and wait.
