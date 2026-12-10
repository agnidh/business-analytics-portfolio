# Running the analytics function

How I take in requests, plan and track the work, keep the live dashboards correct from one month to the next, and keep the whole setup recoverable: the program-management side of revenue analytics at a seed-stage travel company.

`Status: Live (requests app since August 2026, tracker since October 2026, data architecture reference since December 2026)` · `Users: CBO, business heads, managers, team leads, supply team` · `Stack: Next.js, Prisma and Neon (requests app); Python and the Google Drive, Sheets and Slides APIs; git and Vercel; Postgres, BigQuery, MongoDB`

![How the work runs](../assets/screens/diagram-operations-loop.jpg)
*Diagram of how it works.*

## The problem

I sit in the founder's office and own revenue analytics end to end. The people asking for work are the CBO (chief business officer), the heads of BU1, BU2 and BU3 (our business units, grouped by destination), their managers and team leads, and the supply team. Requests came in on WhatsApp, in meetings and in passing in the corridor. Nobody could see what was queued, what had been promised, or what had quietly slipped, me included.

The work also runs on a monthly cycle. Almost every dashboard depends on that month's roster, targets, lead plan and holidays. On the first of each month those values have to change in many places at once, and anything missed shows up as a wrong number in front of a business head.

Underneath sit four data systems that disagree: the Postgres operational database, a BigQuery mirror that feeds the Looker Studio revenue dashboards, MongoDB behind the customer app, and Metabase on top. Things also change without warning. In July 2026 a laptop migration lost the notes, the git history and, for a while, a service-account key. In October 2026 the company database became read-only for analytics, from one day to the next.

## What it does

### Take requests in one place (Analytics Requests app)

- **Structured intake**: a requester picks one of eight categories (data issue, data extract, analysis question, new dashboard, change to an existing dashboard or rule, bug, access request, other), describes the need and the business context, sets a requested priority from P0 to P3 as a signal, and gives a **needed-by date**. Data-issue and bug forms ask for a screenshot.
- **Three dates side by side**: the business's *Needed*, my *Committed* delivery date (with an effort size from XS to XL and a status), and a **CBO deadline** the CBO can set when they want to weigh in. The list and the detail page flag any request whose committed date is later than either of the others.
- **Statuses**: New, Needs clarification, Reviewed, Scheduled, In progress, Blocked, Completed, Deferred, Cancelled.
- **Meetings**: any request can be marked as needing a meeting. A Meetings board (for me and the CBO) groups them as needs scheduling, scheduled and done, with inline scheduling. Post-meeting notes are posted as **Updates**, which can close the meeting.
- **Comments and history**: internal notes or requester-visible comments, attachments kept in the database and served only to signed-in people who can see the request, and an append-only activity history of every change.
- **Ad hoc work log**: work that never had a ticket (date, what, category, function, related ticket, minutes, planned or unplanned, after hours), so the unplanned load is visible too.
- **Filters**: title search, status, category, priority, function, and "needs a meeting".
- **Roles enforced on the server**: business users see their own requests, business heads their function's, the CBO and I see everything. Only I commit dates; only the CBO sets a CBO deadline.

### Track the work (the analytics tracker)

- **Tracker workbook, then a shared Google Sheet**: tabs for a dashboard inventory (link, status, audience, access, purpose, data source), a weekly-updates Gantt (one cell per dashboard per week of the month, each line tagged Launched, New, Change, Fix or Access and counted), issue logs for the tech team, the dialer vendor and the WhatsApp vendor (status, owner, next step), a pending list (decisions waiting on the business, tech, vendors, our own to-dos, monthly recurring), and a summary built from formulas. The build script writes each formula's value into the file, so the numbers show in previews and on phones.
- **Working sheet**: a dashboard map (dashboard, then view, then section, with what it shows, filters, link and who sees it) with a "Reviewed by the CBO" tick box and a remarks column for the CBO, plus the weekly updates.
- **Clear ownership of cells**: an AI assistant appends the current week's lines and adds new rows through a script. It never edits past weeks, my status cells or the CBO's columns; when it thinks a status changed, it writes a suggestion in its own column.

### Roll the dashboards over every month

- **One driver per month**: a script reads the month's plan (since December 2026, straight from the plan Google Sheet described in [Planning and monthly reviews](planning-and-reviews.md)) and writes every roster artefact in one run: team mappings for each sales app, the funnel report's roster workbook, the seller lists for lead allocation and Seller Config, leadership targets and seat counts, the lead plan, and a report of CRM-name mismatches, email sources and accounts to create.
- **A written runbook** of every surface (the [sales dashboards](sales-dashboards.md) and everything around them) and every hard-coded month constant, extended each month with whatever the last rollover missed.
- **Access moves with the roster**: joiners get accounts with a forced first password, leavers are deactivated, and anyone who changes team or destination has their sign-in scope moved in every app.

### Get the numbers right

- **Reconcile against what people already trust**: before a number ships, I find the SQL behind the dashboard it will be compared with (Looker Studio, Metabase, another of ours) and reproduce it.
- **A numbered knowledge base of traps**: every cross-system surprise goes into a numbered log, now in the hundreds of entries, with the symptom, the cause, the fix and the rule for next time. Table catalogues per source sit alongside it.
- **Agreed definitions where sources can't match**: for app daily active users, the app's own clickstream in MongoDB is the source for anything joined to customers, and GA4 is the reference figure business people quote. They measure different things, so instead of forcing them equal I apply agreed parity filters (drop the pre-sign-in bucket, web traffic and internal seller logins) and alert only when the gap leaves an agreed band.
- **Fix it everywhere, then report**: when a task surfaces a wrong number, I fix it at the source in every dashboard that carries it, redeploy, and then report three things: what was wrong (with an example), what changed, and the effect.

### Document how the data fits together

- **Data architecture reference**: a set of pages on where the company's data lives and how it joins. What each database schema is for, the core tables, how tables are keyed and indexed and which filters are slow, and the time-zone convention of each source. How a lead becomes a deal, stage by stage, and how IDs join across the CRM, the itinerary builder, WhatsApp and the dialer, with phones as the glue. For each of our apps: what it reads, how it refreshes, what it writes and which settings it needs. A map shows which system writes where.
- **Generated, not typed**: the full reference of every schema, table, column, key and index comes from a script that reads only the database's system catalogue, never table rows, so no customer data can reach it. Rerunning the script refreshes it.
- **Open questions, checked with aggregates only**: each page ends with what is not yet verified. A script checks those with counts, date ranges and value formats; it never selects names, phones or message text.
- **Rules that save the most time**: a short list on the front page (where bookings and revenue come from, the two time conventions, how deal IDs are formed, soft deletes in the new CRM, never query backup copies) for anyone writing a new query.

### Work safely in Google Workspace

- **Decks pushed as native slides**: a build replaces a Google Slides deck in place, keeping its link. First it compares the live deck with Google's own copy saved at the last upload (slide order and every shape's text, position and size). If anyone else has edited it, the push stops and saves their version for merging.
- **Drive files replaced only when safe**: a PowerPoint file behind a Drive link is replaced only when it matches the last upload byte for byte, or has the same text and formatting on every slide; afterwards the file is downloaded back and compared.
- **Excel workbooks copied with their look**: values, number formats, fonts, fills, borders, widths, frozen panes and column groups all carry over into Google Sheets, and the sheet is read back against the workbook.
- **Claude sheets into Google Sheets**: a sheet built in Claude and exported to Excel loses its conditional colours, table outlines and charts. A converter rebuilds them in the Google Sheet, and it writes only into an empty target.
- **Sheet comments read back**: a reader lists who commented on which cell, the replies and whether each is resolved, so review comments left in a sheet get picked up and applied.

### Keep writes off the company database

- **Our own write store**: sign-in accounts and logs for every portal, review-tool actions and call audits, NPS labels, the adoption snapshot, Seller Config tickets and leadership passwords all live in a separate Neon Postgres store.
- **No new writes to the company database**: any new table a dashboard needs goes into the store, behind the same switch.

### Deploy and verify

- **Deploy right after each change, then check the live site**: fetch the page or API and confirm the new code and data are there before calling it live. An explicit "hold" from the business always overrides this.
- **Fetch and merge before every production deploy.**
- **Snapshot first, then live**: most dashboards open on a baked snapshot and refresh live in the background, so a slow database never shows an empty page.

### Control access

- **One sign-in across the sales portals**, with a role, a business-unit grant and a per-person scope: a seller sees their own row, a team lead their team, a manager or business head their teams or destinations, an admin everything.
- **Account hygiene**: forced change of the first password, lockout after repeated failures, renamed accounts followed.
- **Sign-in log and accounts page** for admins on each portal, with daily use measured from "Update data" clicks.
- **Allowlists for sensitive links**: anything that shows incentive amounts appears only for leadership.
- **Separate sign-ins where the audience differs**: the leadership view has its own sign-in, the requests app keeps its own roles, and the leadership assistant reads dashboards through a read-only key.

### Stay recoverable

- **Migration runbook**: every location, secret, and absolute path that breaks on a new machine, with how to regenerate each secret.
- **Backup bundles**: one script builds a portable bundle (code, notes, git, assistant memory) and a separate secrets bundle, for off-machine storage.
- **Deployed source in git**: the code of every live dashboard is kept in the repository, not only on the host.
- **Full private archive**: a dated archive of the workspace, the repositories and every AI session transcript, read back after each refresh.

## How it works

- **Request flow.** Business raises, I review and commit a date, the CBO watches the whole list and sets deadlines where needed. The requests app is the only Next.js and TypeScript app among our tools. It shares the dashboards' sign-in without writing to their account table, and keeps its own users, roles and data in its own database. It deliberately has no AI triage, SLA engine or notifications.
- **Weekly rhythm.** Each week's launches, changes, fixes and access changes go into the tracker as tagged lines. The issue logs carry only issues I raised myself, with the latest email or WhatsApp update appended and dated.
- **Monthly rhythm.** Driver run, then rebakes and deploys of every roster-based app, then checks: the live month chips, the frozen copy of the month that just closed, sign-in scopes for movers, the lead plan file and the dialer agent list built from call logs.
- **Deploys.** Each app is deployed from a flat staging folder to Vercel's Mumbai region, usually after re-baking its instant-load snapshot. Before deploying I check the build's own output line, syntax-check extracted page scripts, and parse changed SQL. After a deploy, the first refresh can still hit the previous instance, so I check again after a short wait before judging. Several work sessions (mine, and AI coding agents in their own checkouts) deploy straight from their own trees, and Vercel has no merge step; once, a deploy from a checkout that was behind put old code back on several dashboards for a few minutes. So every production deploy starts with fetching and merging the remote branch.
- **Access model.** A signed session carries each person's site grants, so page views never touch the database; only sign-in, password changes and data refreshes do. Scopes come from a roster file shipped with each app and are read on every request, so a scope fix takes effect without anyone signing in again.
- **Google Workspace access.** The Drive, Sheets and Slides scripts sign in as the analytics service account, so they reach only files someone has shared with it. Every write to a shared file checks first for edits made by people.
- **Timezone rule.** Everything is reported in IST. Postgres stores IST wall-clock time without a zone; MongoDB stores true UTC. Python will happily compare the two and be wrong by the IST offset without any error, so both sides are converted to zone-aware times before any comparison.

## Hard parts

- **Month constants scattered across the code.** Company holidays were a literal repeated in more than ten files, so a missed copy made one review tool count a month as having one working day too many. Month chips that weren't bumped left a dashboard "stuck in October". A funnel check hard-coded to one month silently copied the live month's rates into an older column for weeks. Past-month rosters were never shipped to the servers, so every past month showed the current team. A review tool whose just-closed month had no frozen copy rebuilt that month on every click, hit the hosting time limit and showed "could not load that month". A one-off bake run without the revenue switch made the BU2 review tool label itself BU1. Each of these became a runbook line, and where possible a guard in code: the bake script now refuses to write a payload whose mode doesn't match its folder, and namesake emails are pinned in the driver because re-running an old month's script had undone a hand fix.
- **Two sources of truth that drift.** Reproducing the Looker revenue numbers from Postgres undercounted or misfiled bookings for four separate reasons: two pricing JSON formats (one destination's format hid every booking from a naive filter), a per-version destination that differed from the CRM's, the wrong itinerary version holding the prices, and a booking date that comes from the CRM rather than the operations system. After all four fixes a small residual remained, traced to missing or overwritten rows in the CRM sync. I documented it and did not patch around it. When BigQuery was reported shut down, I wrote a translator that ran each dashboard's BigQuery SQL unchanged against the Postgres mirror; then I found BigQuery still running and drifting from the mirror. The rule since then: pin any reconciliation to a closed date range, and treat recent-day differences as freshness, not logic.
- **The CRM writing things that never happened.** A sync created ghost duplicate deals that surfaced as overdue tasks and instant replies on leads the CRM showed as lost. Rather than patch each dashboard, I added one read-only rewrite at the database-connection level that removes them from every query on every dashboard, and fails open if anything goes wrong. It later also added the missing "lost" event for leads the new CRM had closed but the old stage log still showed as open.
- **Write rights gone overnight.** One morning our login could still read the company database but no longer write to it. Password changes failed, the sign-in log stopped, review actions wouldn't list and Seller Config's buttons said "Network error". I set up a separate Neon store and copied each table with verification (row count, highest key and a hash of every row, ordered the same way on both servers despite different collations). Each app now reads a switch row once and uses the store. Two weeks later the store hit its free-plan compute quota, and the apps' silent fallback to the old database copy made it look like the original fault. I moved the store to a paid plan and made Seller Config, where a stale read does the most harm, fail loudly instead of falling back.
- **A coincidence that looked like an answer.** A reported gap between two dashboards happened to match a difference in the month-to-date view, and I first explained it away as "by design". The real gap was in the "Booked today" tile, and there was a genuine bug behind it. Now, for any "X and Y don't match", I check every window both screens show and find the tile whose gap equals the reported amount before explaining anything. The same goes for any data claim, whoever makes it: one look-up at the source before it goes into a mail or a fix.
- **Losing a machine.** The July 2026 move between laptops lost the notes folder, the git history and the BigQuery key. The deployed code survived only on Vercel, and I recovered it from there into the repository. Since then: a migration runbook listing every location, secret and absolute path that breaks on a new machine, a script that builds a portable bundle and a separate secrets bundle, and a dated private archive of the workspace, the repositories and every AI session transcript, read back after each refresh to prove it restores.

## How it evolved

- **May and June 2026**: first dashboards and analyses on BigQuery, built one request at a time, all static pages with baked data: a lead-journey board for high-score leads by destination and week, with a decision tree for one month's lead leak; a Thailand lead-journey page; an end-of-day audit of stage-marking habits (itineraries marked sent in bursts, leads pulled back a stage); a board for the first dialer pilot in one destination; and a first Thailand seller dashboard, whose pipeline became the sales dashboards' engine. None of the others is in use now.
- **July 2026**: the lossy laptop move; migration runbook, backup bundles and the deployed source recovered into git; the BU1 sales dashboard and the lead allocation dashboard launched.
- **August 2026**: dashboards moved onto the Postgres mirror through a BigQuery-to-Postgres SQL translator, then both sources found live; release notes for each round of changes; the Analytics Requests app built, then reworked the same day from priority overrides to a date-driven flow, because a committed date answered requesters more clearly than a priority label; Meetings and the ad hoc work log were added.
- **September 2026**: a monthly rollover across every dashboard (rosters, month toggles, name matching); a release email for the month's changes.
- **October 2026**: one driver script per rollover; the move to our own write store; the tracker workbook and its shared Google Sheet version; standing rules to deploy and verify right after every change and to fetch and merge first.
- **November 2026**: a lighter working sheet with the dashboard map, for the CBO's review; the rollover runbook extended (month chips, review months, frozen lead counts); the store quota incident and the move to a paid plan. Deck pushes rebuilt to stop on anyone else's edits, after a push of mine overwrote a reviewer's slide order; the comment reader and the Claude-sheet converter.
- **December 2026**: the rollover run straight from the plan Google Sheet; just-closed months frozen for the review tools; the lead plan kept as data, not page code; a full private archive with a read-back check. The nightly bake-and-deploy job switched off, because every page now pulls live on open and each deploy rebakes its snapshot. The data architecture reference, generated from the database catalogue, with value checks for its open questions.

## My role

I set up this operating layer myself: how requests come in, how work is committed and tracked, how a month turns over, how numbers are checked, how the data is documented, and how the dashboards are deployed and backed up. I agreed the request process and the reporting rhythm with the CBO and the business heads, and I run all of it week to week.
