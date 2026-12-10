# How I run analytics with Claude

The working setup behind the rest of this portfolio: Claude Code connected to our data systems through MCP, starting every session from a written operating manual, a numbered log of traps and a set of standing rules, so that one analyst can build and run tools for the whole sales and supply organisation.

`Status: In use since April 2026` · `Users: me; leaders reach part of it through Ask Dory` · `Stack: Claude Code, MCP servers for Postgres, MongoDB, BigQuery, Metabase and DoubleTick, Python, git, Vercel, Gemini for bulk reading`

![How I work with Claude: read-only MCP connections in, written definitions and standing rules underneath, checked work out, with the guardrails that keep it safe](../assets/screens/diagram-ai-workbench.jpg)
*Diagram of how it works.*
*Diagram of how it works.*

## The problem

I work alone in the founder's office. The people asking for work are the CBO (chief business officer), the heads of our three business units, their managers and team leads, and the supply team. The data sits in four systems that don't agree with each other: the Postgres operational database, a BigQuery mirror behind the Looker Studio revenue dashboards, MongoDB behind the customer app, and Metabase on top. Calls and WhatsApp live with two more vendors. Most requests need a working tool, not a one-off answer, and every tool has to be kept right month after month.

An AI coding assistant writes code much faster than I do. Out of the box, though, it doesn't know our business. It doesn't know that a booking counts only when it has a hotel or activity price, that the booking date comes from the CRM and not the operations system, or that Postgres stores IST wall-clock time without a zone while MongoDB stores UTC. It forgets everything when the session ends. Given the wrong login, it could also write to a production system by accident.

So the question was never "can Claude write SQL". It was three narrower ones. How does each session start from what we already know? How is it kept away from what it must not touch? And how is its work checked before a business head sees a number?

## What it does

### Reach every source, read-only

- **Postgres**: the operational database (bookings, itineraries, the CRM's stage log and tasks, call logs) through the existing read-only analytics login.
- **MongoDB**: the customer app's backend and the itinerary builder's event log, through a read-only login.
- **BigQuery**: the revenue mirror the Looker Studio dashboards read, through a read-only service account pinned to the right region.
- **Metabase**: our BI layer, through a key that can write only into a sandbox collection. In practice I use it to check my numbers against what teams already see.
- **DoubleTick**: the WhatsApp Business platform's own MCP server, for bots and accounts. Every change comes back as a preview first and applies only after I say yes. I used it to diagnose and fix a live bot, described in [WhatsApp automation](whatsapp-automation.md).
- **Everything else through scripts**: the dialer's API, the hotel catalogue's API, the post-trip call database through Google's Cloud SQL connector, and Google Sheets and Slides through a service account. Anything that runs twice becomes a script with a docstring, so the next session reruns it instead of working it out again.

### Start every session from what we already know

- **An operating manual**: the project's instruction file, which Claude Code reads at the start of every session. It says which source is the truth for what (revenue from the BigQuery bookings table, row-level detail from Postgres). It holds the business rules: what counts as a booking, which date a sale belongs to, which deals are tests, how tax enters net booking value. It spells out the timezone trap in full. It lists naming traps, such as a production schema with a misleading name and a deprecated look-alike schema that is empty. Then comes one section per product: what it is, who uses it, its status, how it is deployed and where its record and traps are written up.
- **Operating instructions in the same file**: show me the SQL before any write; never run a delete, update or insert without my confirmation; ask me when a column's meaning is unclear instead of guessing; find the SQL behind a dashboard before trying to match it; write every new rule, correction or trap into the notes before the session ends, so each session leaves the knowledge base richer than it found it.
- **A numbered log of traps**: every cross-system surprise gets an entry with the symptom, the cause, the fix, the rule for next time and the script that proves it. Code comments and other notes cite entries by number, so a strange line of code points to the reason it exists. It runs to hundreds of entries now.
- **Catalogues of the data**: per source, the main tables with what each column means, how it joins and what to watch for. Since December 2026 there is also a generated reference of every schema, table, key and index, read from the database's own catalogue so that no customer data reaches it.
- **Memory of standing rules**: Claude Code's memory keeps the rules I have set, each with the reason it exists and how to apply it. They cover how decks, mails and sheets must read, deploying right after a change and checking the live page, fetching and merging before any production deploy, checking the source before repeating a claim (mine included), and running reviewer agents before a big deck. The index at the top is a list of one-line pointers. One rule sits above the rest: an index line is not a fact, so before saying anything about past work, open the record or search the past sessions.

### Keep it away from what it must not touch

- **Read-only logins wherever they exist.** Since October 2026 the company database refuses writes from analytics anyway. Our dashboards' own writes go to a separate store, connected under its own prefix so that adding it can never replace the main database address.
- **Show before write**: SQL or a pipeline goes on screen before any write and before any new Metabase card.
- **Mails stay drafts**: Claude drafts and I send. If the mail connector fails, the text comes back in the chat. Claude does not find another way into my mailbox.
- **No passwords**: I sign in once per site in the built-in browser. Claude never types a password.
- **A yes for every vendor change**: a change to a vendor's live system (a WhatsApp bot, seller accounts, the lead allocator) is previewed and needs my explicit approval each time, with a rollback written down before the change.
- **Secrets outside git**: credentials and the MCP configuration live in files git ignores. The Gemini key sits outside every repository.
- **Nothing to outsiders**: anything made for someone outside the company carries no company information.

### Run work without me

- **An evening tracker task**: a scheduled Claude task adds the day's changes, the issues I raised and the pending items to the shared tracker sheet. It may run only a fixed set of commands and touch only its own columns. When it thinks one of my statuses has changed, it writes a suggestion beside it instead of changing it.
- **One-off scheduled checks**: a task set for a given time reruns a check when conditions allow, for example from the office network, because the database accepts only allowlisted addresses, or once a month has closed. An earlier recurring task rebaked and redeployed the executive views.
- **Bulk reading with Gemini**: when thousands of calls or chats need reading, scripts send them to Gemini with fixed answer lists. A hand-labelled sample comes first, the instructions are tuned until the disagreements are real judgment calls, and the classes a deck will headline are spot-checked again afterwards. Customer text never goes through a free tier.

### Check the work before anyone sees it

- **Reviewer agents before big decks**: four agents read the rendered deck, the data and the code in parallel: a hostile statistician, a validator who rebuilds the numbers from lead-level rows, a stand-in for the CBO, and a reader who knows nothing about sales. A mock meeting runs on the revised deck. Agents' numbers are leads, not facts, so every challenged claim is rerun in my own code before a slide changes.
- **Testers and checkers**: before Ask Dory's sales data opened to leaders, tester agents asked questions cold while separate checker agents recomputed each answer from the database, round after round.
- **An audit brief for a second coding agent**: I wrote a brief for Codex to click through every tab, drill and export of the Supply dashboard and report anything broken, inconsistent or misleading, without changing anything.
- **Live checks after every deploy**: local launch configurations for testing, and a built-in browser where I have signed in once per site, so each change is checked on the live page, as a business head would see it, before I call it done.
- **Fix it everywhere**: when a check turns up a wrong number, it is fixed at the source in every dashboard that carries it, then reported with an example.

### Stay recoverable

- **Every edit is its own commit**, pushed straight away, and parallel sessions commit by path so one never sweeps up another's half-finished files.
- **A full private archive**: the workspace, the repositories and every Claude session transcript (with subagents and tool results), dated and read back after each refresh, plus a runbook for moving to a new machine. More on this in [Running the analytics function](analytics-operations.md).

### Turn it outward

- **Ask Dory**: the same idea pointed at leaders. It is our own MCP server, which the CBO and business heads connect to their own Claude. It reads the dashboards' own feeds, checks every number in a draft against what the look-ups returned, and logs every question for me to review. See [Ask Dory](ask-dory.md).

## How it works

- **Where it runs.** Claude Code runs on my laptop inside the analytics repository. The MCP servers are configured for that project only. Four are off-the-shelf packages for Postgres, MongoDB, BigQuery and Metabase; DoubleTick's is the vendor's hosted server, reached over HTTP with its own MCP key, which is separate from its public API key.
- **Who does what.** Claude writes and runs most of the queries, the Python, the page code and the first drafts of decks, sheets and mails. I decide what gets built and in what order, set the definitions with the business, read the results, and check every number that reaches leadership against the source the business already trusts.
- **Several sessions at once.** Separate sessions often work on different products in the same repository at the same time, and each can deploy. The standing rules make that safe: fetch and merge before any deploy, commit by path, deploy and then check live.
- **IST everywhere.** Every output is in Indian Standard Time. Both sides of any comparison are converted to zone-aware times first, because Python will compare a naive UTC value with a naive IST value without complaint and be wrong by five and a half hours.
- **Two models, two jobs.** Claude builds and reviews; Gemini reads text in bulk from scripts. Neither one's figures go out unchecked.
- **The network.** The company database accepts only allowlisted addresses, so some checks have to run from the office. Scheduled tasks wait for that.

## Hard parts

- **A tool that shows the wrong time.** The Postgres MCP client prints a timestamp stored without a zone as if it were UTC, with a "Z" on the end and shifted back by the IST offset. Early on I read one of those at face value and wrongly concluded a table was stored in UTC. The rule now: never read a naive timestamp off the MCP display; format it as text inside the query. That rule is in the trap log and the manual, so no session has to relearn it.
- **What a vendor's MCP can't do.** DoubleTick's MCP cannot reference the output of a bot step it did not create. Sending values to an existing step replaces all of them, and anything left out falls back to the saved API's sample values. So for the live bot fix I added new steps through the MCP instead of patching old ones, tried it on a separate test bot first and wrote down a one-save rollback. Previews also expire within minutes, so I ask for the yes right after the preview, not later.
- **Memory that outgrows itself.** The memory index is read at the start of every session and has a size limit. As rules piled up, I compressed it to one-line pointers and moved older entries into sub-indexes, without deleting a single record. The price is that an index line is lossy. Hence the rule to open the record before relying on it.
- **Parallel sessions, one set of live sites.** Each session deploys straight from its own checkout, and the host has no merge step. Once, a deploy from a checkout that was behind put old sign-in code back on several live dashboards for a few minutes. Since then every production deploy starts with a fetch and merge, and commits name their paths.
- **Rules learned the hard way.** Most standing rules exist because something went wrong once. A finished change sat undeployed, waiting for a word nobody knew they had to give. A session reached my mailbox through the browser when the mail connector failed. A label read by a model went into a draft before anyone had checked a sample. Each became a rule with its reason written beside it, so it holds in the next session and the one after.
- **Confident output.** An agent's mistakes read exactly like its findings. The first reviewer round on a shared deck found claims that would not have survived the room, including a "faster calls win more bookings" result that was really fresher leads. A single read by me had missed them. That is why reviewers challenge and my own code decides.

## How it evolved

- **April 2026**: the first operating manual. The booking definition was rebuilt from the Looker Studio SQL, the timezone rule written down, and the customer app's daily active count reconciled with GA4 under agreed filters.
- **July 2026**: a laptop move lost the notes, the git history and, for a while, a service-account key. The notes were rebuilt from July onward as a numbered log of traps and table catalogues, with a migration runbook and backup bundles.
- **August 2026**: the work moved to the company's Claude seat on the same machine, with chats and memory brought together in one place. A Gemini key was set up for bulk reading, and the first scheduled task rebaked and redeployed the executive views.
- **October 2026**: standing rules to deploy right after each change, check the live site, and fetch and merge before any deploy. The memory index was compressed to pointers with sub-indexes. One-off scheduled rechecks began, then the evening tracker task. The brand skill went in, so decks and pages follow the company's website and logo colours.
- **November 2026**: live checks in a built-in browser after every deploy. Gemini reading calibrated on a hand-read sample first. Ask Dory launched for leaders. DoubleTick's MCP connected, and one live bot fixed through it. Reviewer agents and a mock meeting before every big deck.
- **December 2026**: tester and checker agents for Ask Dory's sales data, a generated reference of every database table, and a full private archive of every session.

## My role

I chose the tools and where each one stops: which systems Claude can reach, with which logins, and what needs my yes. I wrote the manual, the trap log and the standing rules, and they are updated after every session. Claude did much of the typing: queries, scripts, page code and first drafts. The questions, the definitions, the checks, the decisions on what reaches leadership, and the relationships with the business heads, tech and vendors stayed with me. With this setup one person builds and runs more than a dozen live tools for sales and supply, alongside the studies and the plans.
