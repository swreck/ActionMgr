# Action Manager: intent, function and status

Written November 30, 2026, when the app was set aside. Read this first if you pick it up again.

## Status in one paragraph

The app is dormant. Ken last used it on July 14, 2026, when he archived or completed about 25 items in one sitting. On November 30, 2026 the production server on Railway was stopped, so the app costs nothing and nothing in it runs. All code is on GitHub and all data is backed up in three places (see "Where everything is"). The database itself still exists on Neon, idle, and is untouched.

## Intent

Ken makes a lot of commitments to people, across family, work and the places he owns. Ordinary to-do apps make him file, date and rank each one by hand. The premise here is that he should only have to say the commitment ("Call Mom before Friday") and the app should work out what it is, when it matters, who it involves and how urgent it is.

The deeper motive is keeping promises to people, with some delight along the way. It is a commitment tracker for one person. It is not a productivity tool or a team tool.

## What it does

**Capture.** Ken types or speaks a commitment, in the app or through a Siri Shortcut (setup in `docs/siri-shortcut-setup.md`). Claude Haiku reads it and returns a short title, a due date, the people involved, an urgency and a confidence score. Ken can accept it or answer a follow-up question.

**Gmail.** Claude Haiku reads Ken's inbox (last 14 days) and proposes commitments it finds in email. Newsletters, mailing lists and automated senders are filtered out first. Threads are de-duplicated.

**Where things live.** Each commitment sits in one of three places:
- **Now**: ready to act on.
- **Waiting**: blocked until something happens. Five kinds of trigger release it: a date, a date window, an email reply, a manual check, or a condition on the web (checked by Claude Sonnet with web search, for example "tickets go on sale").
- **Unconfirmed**: proposed by the AI, waiting for Ken to accept.

Anything due more than 21 days out goes to Waiting automatically and comes back 21 days before it is due. Recurring items ("every quarter") come back on schedule.

**Today view** (the default screen, built March 2026). Shows what is due today, what just became ready, what is at risk and what is coming up. Swipe right to complete, swipe left to delete, a clock icon to postpone. There is a weekly check-in screen.

**Reminders.** Push notifications to the phone: an item became ready, a stale item needs attention, and a morning brief with an optional evening wrap-up.

**Learning from corrections (tuning).** When Ken corrects the AI, the app writes a rule. The rule runs silently alongside real parses until it proves itself (at least 80% success), then asks Ken to approve it. Approved rules go into the AI's instructions. Three rejections in a category tell it to stop suggesting that kind of rule.

**Goal groups.** Claude looks across scattered commitments and suggests when several are parts of one goal (for example, three furnace tasks). Ken can accept the group, and finishing every item archives it.

**Other.** Search across everything including archived items, bulk select, history of every change per item, and source details (sender, subject, a link back to Gmail).

## How it is built

React 19 + Vite PWA served by an Express 5 + TypeScript backend on Railway; Prisma on Neon Postgres; Anthropic SDK (Haiku for parsing, Gmail and goal detection; Sonnet with web search for web conditions). CLAUDE.md has the developer detail: commands, deploy steps and gotchas.

## Data at the time it was set aside

294 commitments in all, 828 history events, 32 triggers, 67 tuning rules.

Six were still open. The app is no longer reminding Ken of these:

| Due | Commitment |
|---|---|
| no date | Submit the odometer reading for the 2026 Kia EV9 to State Farm |
| Jul 30, 2026 | De-scale the Portola Valley Nespresso machine |
| Aug 1, 2026 | Send the quarterly Apple Mastercard statements to Amy |
| Aug 31, 2026 | Schedule the 2-year follow-up with Dr. Moshfeghi |
| Nov 1, 2026 | Recheck Medicare Part D drug plans |
| Oct 7, 2027 | Change the Aprilaire furnace filter |

## What still costs money, and what doesn't

| Service | State on Nov 30, 2026 | Ongoing cost |
|---|---|---|
| Railway `action-manager-backend` | Deployment removed; service kept so it can return | None |
| Railway `action-manager-frontend` | Its last deploy failed in March 2026; nothing running | None |
| Neon database | Exists, idle; nothing connects to it | Storage for about 1 MB; compute only while queried, so none |
| Anthropic API | Called only by the running server | None |
| Gmail | Read only by the running server | None |
| Vercel copy of the frontend | An old, unused copy of the screens only; it has no server or data of its own | Not checked (no Vercel login on this Mac); static pages on Vercel's free tier cost nothing |

There are no scheduled jobs anywhere: no timers in the code (removed June 23, 2026), no Railway cron, no GitHub Actions, no jobs on Ken's Mac. While the server ran, it ran its scans once at each start. With the server stopped, nothing can start them.

The Railway Hobby plan ($5 a month) is shared with Ken's other projects, so stopping this app lowers usage but does not remove that plan fee.

## Where everything is

- **Code:** GitHub `swreck/ActionMgr` (private), branch `main`, tag `dormant-2026-11-30`.
- **Backups:** the folder `ActionMgrBackups` in three places, each holding the same files and its own README with restore steps:
  - Google Drive: `~/Library/CloudStorage/GoogleDrive-krosen@perworks.com/My Drive/ActionMgrBackups/`
  - iCloud: `~/Library/Mobile Documents/com~apple~CloudDocs/ActionMgrBackups/`
  - This Mac: `~/Documents/ActionMgrBackups/`
- **Secrets** (database password, Anthropic key, Gmail app credentials) are in `backend/.env` on this Mac and in Railway's settings for the service. They are deliberately not in the backup folders.

## How to bring it back

1. `railway redeploy --service action-manager-backend --from-source --yes` from the project folder. This builds the latest commit on `main` and starts the server.
2. Open https://action-manager-backend-production.up.railway.app.
3. In Settings, reconnect Gmail if scans report it is not connected (the Google sign-in has likely expired after months unused).
4. Expect one round of scans right after start: a Gmail scan, trigger checks and possibly a push notification for overdue items.

## Open work

### Known problems
1. **Morning and evening briefs no longer arrive.** Since June 23, 2026 they could fire only if the server happened to start inside the 15 minutes after the brief time. The same change made the daily follow-up nudges, missed-recurrence sweep and goal detection run only at server start. This was a deliberate trade to stop the database running around the clock.
2. **Dates can show a day early.** Dates are saved in UTC and shown in local time, so an item due "Friday" can display as Thursday in California.
3. **Gmail false positives still open:** unsolicited asks (donations, vendor marketing), community broadcasts (Nextdoor, "does anyone know…"), actions addressed to Ken himself, and commitments in long threads that were already done before the scan.
4. **The test suites write into the real database.** They have tripped the "stop suggesting" rule before.

### Planned but not built
- **Tuning Option A, learning from behaviour.** Ken agreed to build this after the manual tuning loop, which is done. The app would watch what he does (reclassify, delete, change urgency), notice patterns such as "you always delete Nextdoor emails", offer to act on them, and keep a list of fixes that need a developer.

### Suggested by Claude
1. **Bring back timed work without an always-on server.** Use a Railway cron service that starts at set times, runs the brief and the sweeps, then exits. That restores problem 1 and costs only those few minutes of compute.
2. **Change the database password before reviving.** On Nov 30, 2026 an error message printed the connection string into a Claude Code session log on this Mac. Rotate it in Neon, then update `backend/.env` and Railway.
3. **Give the tests their own database** (a Neon branch), so test runs never touch Ken's data.
4. **Fix the date display** by saving due dates as plain calendar dates.
5. **Clean up the two leftovers:** the failed Railway frontend service and the Vercel copy.
