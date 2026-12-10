# My Claude and MCP workbench

The working setup behind the rest of this portfolio: Claude Code connected to our data systems through MCP, starting every session from a written operating manual, a numbered log of traps and a set of standing rules, so that one analyst can build and run tools for the whole sales and supply organisation.

`Status: In use since April 2026` · `Users: me; leaders reach part of it through Ask Dory` · `Stack: Claude Code, MCP servers for Postgres, MongoDB, BigQuery, Metabase and DoubleTick, Python, git, Vercel, Gemini for bulk reading`

![How I work with Claude: read-only MCP connections in, written definitions and standing rules underneath, checked work out, with the guardrails that keep it safe](../assets/screens/diagram-ai-workbench.jpg)
*Diagram of how it works.*
*Diagram of how it works.*

## The problem

I work alone in the founder's office, for sales and supply leaders from the CBO down to team leads. The data sits in four systems that don't agree (Postgres, a BigQuery mirror behind the Looker Studio revenue dashboards, MongoDB behind the customer app, Metabase on top), and calls and WhatsApp live with two vendors. Most requests need a working tool, not a one-off answer, and every tool has to stay right month after month.

An AI coding assistant writes code much faster than I do. Out of the box, though, it doesn't know that a booking counts only with a hotel or activity price, or that Postgres stores IST wall-clock time while MongoDB stores UTC. It forgets everything when the session ends. With the wrong login, it could write to production by accident.

## The design idea: knowledge in, limits around, checks out

So the question was never "can Claude write SQL". It was three narrower ones. How does each session start from what we already know? How is it kept away from what it must not touch? And how is its work checked before a business head sees a number?

## What it does

### Reach every source, read-only

- **Four MCP servers on read-only logins**: Postgres, MongoDB, BigQuery and Metabase, whose key writes only to a sandbox and which I use to check my numbers against what teams already see.
- **DoubleTick's own MCP server** for WhatsApp bots and accounts, where every change comes back as a preview first. I used it to diagnose and fix a live bot ([WhatsApp automation](whatsapp-automation.md)).
- **Scripts for the rest**: the dialer and hotel catalogue APIs, the post-trip call database, Google Sheets and Slides. Anything that runs twice becomes a script that a later session reruns instead of rediscovering.

### Start every session from what we already know

- **An operating manual**, read at the start of every session: which source is the truth for what, the business rules, the timezone and naming traps, and one section per product. Its instructions: show the SQL before any write, never delete or update without my yes, ask when a column's meaning is unclear, and write every new rule or trap into the notes before the session ends.
- **A numbered log of traps**, now hundreds of entries, each with its symptom, cause, fix and the script that proves it. Code comments cite entries by number, so a strange line points to its reason.
- **Data catalogues** per source, plus a reference of every table, key and index generated from the database's own catalogue, so no customer data reaches it.
- **Standing rules in memory**, each with its reason. One sits above the rest: an index line is not a fact, so open the record before saying anything about past work.

### Keep it away from what it must not touch

- **Read-only logins and show before write**: SQL goes on screen before any write or new Metabase card. Since October 2026 the company database refuses analytics writes anyway.
- **A yes for every vendor change**: a WhatsApp bot, seller accounts or the lead allocator change only after a preview and my explicit approval, with a rollback written down first.
- **Mails stay drafts, passwords stay mine**: Claude drafts and I send; I sign in once per site and Claude never types a password. Secrets never enter git, and nothing made for outsiders carries company information.

### Run work without me

- **An evening tracker task** adds the day's changes, issues and pending items to the shared tracker. It may run only a fixed set of commands and touch only its own columns; where it thinks one of my statuses changed, it writes a suggestion beside it.
- **Scheduled rechecks** for checks that need the office network or a closed month.
- **Bulk reading with Gemini**, calibrated first on a hand-labelled sample until the disagreements are real judgment calls, then spot-checked again on the classes a deck will headline. Customer text never goes through a free tier.

### Check the work before anyone sees it

- **Reviewer agents before big decks**: a hostile statistician, a validator who rebuilds the numbers from lead-level rows, a stand-in for the CBO and a reader who knows nothing about sales, then a mock meeting. Every challenged claim is rerun in my own code.
- **Testers and checkers**: before [Ask Dory](ask-dory.md), our MCP server for leaders, opened its sales data, tester agents asked questions while checker agents recomputed each answer.
- **A second coding agent as auditor**: Codex, briefed to click through every tab, drill and export of the Supply dashboard and report anything broken or misleading, changing nothing.
- **Live checks after every deploy**, in a built-in browser, on the page a business head sees.

## How it works

- **Where it runs.** Claude Code on my laptop, with MCP servers configured for the analytics repository only.
- **Who does what.** Claude writes and runs most of the queries, code and first drafts. I decide what gets built, set the definitions and check every number that reaches leadership against a source the business already trusts.
- **Several sessions at once.** Sessions work on different products in the same repository and each can deploy, but the host has no merge step. Once, a checkout that was behind put old sign-in code back on several live dashboards for a few minutes; since then every deploy starts with fetch and merge.
- **IST everywhere.** Both sides of any comparison become zone-aware first, because Python compares naive UTC with naive IST without complaint.
- **Two models, two jobs.** Claude builds and reviews; Gemini reads text in bulk. Neither one's figures go out unchecked.

## Hard parts

- **A tool that shows the wrong time.** The Postgres MCP client prints a timestamp stored without a zone as if it were UTC, with a "Z" and shifted back by the IST offset. Early on I read one at face value and wrongly concluded a table was stored in UTC. Now naive timestamps are formatted as text inside the query, never read off the display.
- **What a vendor's MCP can't do.** DoubleTick's MCP can't reference the output of a step it didn't create, and sending values to an existing step replaces all of them. So for the live bot fix I added new steps, tried them on a test bot first and wrote down a one-save rollback. Previews expire within minutes, so I ask for the yes right after one.
- **Confident output.** An agent's mistakes read exactly like its findings. The first reviewer round on a shared deck caught a "faster calls win more bookings" claim that was really fresher leads, which my own single read had missed. So reviewers challenge, and my own code decides.
- **Rules learned the hard way.** Most standing rules exist because something went wrong once: a finished change sat undeployed, waiting for a word nobody knew they had to give; a session reached my mailbox through the browser when the mail connector failed. Each became a rule with its reason beside it.

## How it evolved

- **April 2026**: the first operating manual, with the booking definition rebuilt from the Looker Studio SQL and the timezone rule.
- **July 2026**: a laptop move lost the notes and the git history; they came back as a numbered trap log and catalogues, with a migration runbook and backups.
- **August 2026**: the work moved to the company's Claude seat; Gemini for bulk reading; the first scheduled task.
- **October 2026**: the deploy, check-live and fetch-and-merge rules; the memory index compressed to pointers; the evening tracker task.
- **November 2026**: live checks in a built-in browser; Ask Dory launched; DoubleTick's MCP connected, and a live bot fixed through it; reviewer agents before big decks.
- **December 2026**: tester and checker agents for Ask Dory's sales data, a generated table reference, and a private archive of every session.

## My role

I chose the tools and where each one stops: which systems Claude can reach, with which logins, and what needs my yes. I wrote the manual, the trap log and the standing rules, and every session adds to them. Claude did much of the typing; the questions, definitions, checks, decisions on what reaches leadership, and the relationships with business heads, tech and vendors stayed with me. With this setup one person builds and runs more than a dozen live tools for sales and supply, alongside the studies and the plans.
