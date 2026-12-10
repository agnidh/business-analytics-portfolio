# Ask Dory: an MCP server for Claude

Ask Dory is an MCP server that lets the CBO and the business heads ask business questions in their own Claude and get answers built from the same numbers and rules as our dashboards.

`Status: Live since November 2026` · `Users: CBO, business heads; analytics in the control room` · `Stack: Python on Vercel, MCP over HTTP with OAuth sign-in, Neon Postgres, Vercel cron`

![The control room inbox: usage tiles, then one question opened to the answer the leader saw, each look-up behind it and the actions to take.](../assets/screens/ask-dory-inbox.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

By November 2026 the leadership team had a lot of dashboards. Each had its own sign-in, its own tabs and its own small print. The CBO's questions rarely fit one page. "This hotel has bad feedback. Why?" needs guest comments from one dashboard, sales from another and the hotel's contract status from a third. So the questions came to me, and the CBO waited for the answer.

The obvious fix was a chatbot on top of the database. I didn't want that. A model writing its own SQL would skip the business rules the dashboards already encode: what counts as a booking, which date a sale belongs to, that hotels have a negative rate and not an NPS. It would give a different number from the dashboard the leader had looked at that morning, and nobody would know which one to trust. It would also put an AI bill on our side for every question.

The leaders already used Claude at work. That changed the question. Could their own Claude do the thinking, while every number it used came from a dashboard's own data and rules? And could I see every question and answer, so I could correct the system instead of guessing how it was used?

A business problem first. The business heads and the CBO ran their part of the company from the dashboards, but every question the dashboards did not already answer came back to me, because they had no way to reach the data behind them. Pointing an AI assistant at that data was not enough. Our numbers only make sense with their definitions: what counts as a booking, which date a sale belongs to, what "negative" means on a hotel, which seller a deal is credited to. With no glossary of those terms, an assistant given a folder of data jumbles them and answers confidently and wrongly. So the job was to give leaders their own way to ask, with our definitions and rules built in, reading the same numbers the dashboards show.

Then background research on how to build it. Zepto Tech's post "How Zepto Enables Seamless Shopping through AI" (on their TechXPress blog), about putting a company's own services inside an AI assistant through MCP, showed the shape: an MCP server leaders plug into their own Claude. I read it alongside research on MCP architectures and on how to stop an assistant from making things up. Two of its ideas carried straight over: check the person's context before answering (our first step on every question), and show data as it is instead of having the AI retype it. The rest came from watching how our leaders actually ask questions, and from every answer they marked wrong.

## What it does

### Ask a question in your own Claude

- **Plain questions, plain answers**: a leader types the question the way they would ask me. Claude follows a fixed path: start the question, look the numbers up, calculate anything derived, check the draft, show it, ask for a verdict. Most questions take a handful of calls.
- **Basis line first**: before any table the answer says what it counts (booked by booking date, or trips taken by travel date), the period, and the period it is compared with, or that nothing is being compared.
- **Like-for-like comparisons by default**: a part month is compared with the same days of the previous month, a full month with the full previous month. Part months are never set beside full ones.
- **Glossary and term notes**: every metric has one name and one definition. Words that carry two meanings in our business ("contracted", "booked", a hotel's "NPS") come back with the default meaning and one line naming the other.
- **Source footer**: every answer ends with the source in plain words, the time the data is as of, and "numbers and quotes checked".
- **Judgment kept apart**: Claude's own reasoning is welcome, but it goes under "My read:" so the reader can tell judgment from data.
- **Verdict on every answer**: the answer ends with "Was this right? Yes, no, or tell me what to change." The reply is stored with the question.
- **"Not connected yet", never "no data"**: if a topic isn't wired in, Ask Dory says so, names what is connected, and logs the gap.
- **Read only**: asked to change a seller's capacity, a target or a CRM record, it says it can't, names where that is done and can show the current state.

### What it can answer

- **Guest feedback and NPS** (from the [NPS pipeline](nps-intelligence.md)): destination NPS for any period against the same days of the previous month, with whether promoters or detractors moved it and how much one response moves the score; hotel and activity negative rates (never called NPS); guest comments word for word with the trip, the seller and the sold itinerary; for a named hotel, the longer view against the destination average and a plain "how sure we can be".
- **What to fix first in supply**: hotels and activities with check-ins coming up that guests rate worse than their destination, ranked by how much they pull NPS down.
- **Supply**: the Supply dashboard's main data with its own filters. Sold files, stays, room nights, sold value, cost and margin, by hotel, city, supplier, supplier type, star, room, meal, month or destination; quotes and quote-to-sold; booked or travelled basis.
- **Hotel categories and contracts**: which hotels of each category were in first cuts and sold itineraries, with the category taken on the deal's date; a hotel's tag history; which hotels were contracted in a period and what sold while they were.
- **Hotel conversion**: per hotel, deals it was quoted to and bookings sold with it, with a minimum number of quotes before a hotel is ranked.
- **Sales by destination and business unit**: bookings, revenue, average order value, target, achievement, what is needed per day, conversion, funnel shares at the same lead age, lead score mix, first response time, margin and discount. (BU1, BU2 and BU3 are our business units, each a group of destinations.)
- **Sellers and team leads**: the live numbers from the [BU sales dashboards](sales-dashboards.md), with team-lead and destination totals taken from the dashboards, not added up by Claude.
- **Calling on new leads**: per seller, team lead, destination or business unit: leads called, call attempts, connected leads, talk time, why dials failed. The like-for-like number across periods is the share connected on the lead's first working day, and a seller is set against their team and destination.
- **Leads and capacity**: the lead plan against leads allocated, carry-over from last month, leads waiting, seller capacity on comparable days, and the Seller Config state with recent change requests.
- **Productivity for BU2**: response time, asks left unanswered for a day, productive time against an eight-hour day.
- **NPS splits**: couples against groups, by supplier type and by DMC (the local ground handler).

### Keep the answer honest

- **Number check**: every number in a draft must match a number the look-ups returned for that question. Rounding is allowed only when the answer says "about".
- **Calculator**: derived numbers (differences, ratios, shares) come from one calculate call whose inputs must be look-up values. Counts come from the tools' totals, never from Claude counting rows.
- **Right number, right row**: a line that names one destination or seller but carries a number the look-ups gave for another is blocked.
- **Quote check**: every quoted passage must appear word for word in what the look-ups returned.
- **Wording flags**: trips taken called "sold", a hotel's "NPS", internal jargon without a plain meaning, and a "main complaint" with no count behind it.
- **Cause sentences noted**: a "because" with no number, quote or label behind it gets a gentle note. It doesn't block, so Claude can still reason.
- **Trust label**: each recorded answer is Verified (followed an approved answer), Dashboard-matched (every number from the tools) or Draft (something combined or estimated).
- **Golden questions**: answered questions on closed periods are replayed every night against today's code and data, so a change that breaks an old answer shows up the next morning.

### Review it and teach it (control room)

- **Inbox**: tiles for questions asked, share of answers marked Yes, share Verified, corrections waiting and gaps logged; then every question as a card with who asked, when, its trust label and the leader's verdict.
- **Question detail**: the leader's correction in their words, the answer exactly as shown, and every look-up behind it with its filters, rows returned, time taken and any error.
- **Act on it**: save the answer as an approved answer (it is offered for similar questions later), turn the correction into a rule for every future question, mark the correction accepted or rejected with a note.
- **To review**: only the questions with a correction waiting.
- **Rules and approved answers**: add a rule in a sentence or two, and switch any rule or approved answer off and on.
- **Gaps**: every question Ask Dory couldn't fully answer, who asked and what was missing. This list is the roadmap.
- **People**: who may sign in, as an asker or as analytics, and switch a person off; a button to refresh the feedback data now.

Nothing a leader types changes the system. A correction waits in the queue until I accept it and turn it into a rule or an approved answer.

An answer has this shape (placeholders in braces, nothing real):

```
Q: Why did {destination}'s NPS drop this month?

Basis: feedback date. Period: this month so far, against the same days of last month.

{destination} NPS (promoters minus detractors): {now}, against {before}.
Fewer promoters moved it; the detractor share hardly changed.
One response moves the score by about {step} points, so the base is small.

Most repeated written complaint: "{guest's words, quoted exactly}" ({k} of {n} negative ratings).

My read: {Claude's judgment, labelled as judgment}

Source: post-trip feedback, as on the Supply dashboard · data as of {time} IST · numbers and quotes checked.
Was this right? Yes, no, or tell me what to change.
```


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/ask-dory-to-review.jpg"><img src="../assets/screens/ask-dory-to-review.jpg" alt="A leader's correction waits for review, with the rule it becomes typed in beside it."></a><br><sub>A leader's correction waits for review, with the rule it becomes typed in beside it.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/ask-dory-rules.jpg"><img src="../assets/screens/ask-dory-rules.jpg" alt="Rules and approved answers that shape every future answer, each one switchable on or off."></a><br><sub>Rules and approved answers that shape every future answer, each one switchable on or off.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/ask-dory-gaps.jpg"><img src="../assets/screens/ask-dory-gaps.jpg" alt="Questions Ask Dory could not fully answer, who asked, and what was missing."></a><br><sub>Questions Ask Dory could not fully answer, who asked, and what was missing.</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/diagram-ask-dory.jpg"><img src="../assets/screens/diagram-ask-dory.jpg" alt="How Ask Dory answers a question"></a><br><sub>How Ask Dory answers a question</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **No AI on our server.** The leader's own Claude does the reasoning. The server holds rules and look-ups, so there is no model bill on our side and the answers use Claude's full ability.
- **One serverless function** on Vercel serves the MCP endpoint, the sign-in and the control room. Sign-in is a small OAuth server (PKCE, dynamic client registration, refresh tokens): each person connects with their own dashboard email and password, and only people on the allowlist get in.
- **The dashboards are the source.** Ask Dory never writes its own sales SQL. It calls each dashboard's own data feed with a service key that the dashboards accept on read requests only. The key lives on the servers, never in a browser or a link. Seller Config is read from our store, not from its page, because loading that page applies due changes.
- **Refresh.** Feedback and supply data are copied into our own store on a schedule: supply every half hour in working hours, a full refresh every two hours, a sales warm-up every quarter hour so slow dashboard builds don't make a leader wait. A look-up uses a stored copy only while it is fresh; otherwise it fetches live.
- **The register.** Every question, look-up (tool, filters, rows, time, and the numbers and texts it returned), answer, verdict and gap is stored in our own Neon Postgres store. The company database is read-only for analytics, so nothing is written there.
- **Every look-up needs a question.** The data tools refuse to run without the question's number, so every data pull is tied to a registered question.
- **Rules that travel with the data.** Everything is in IST. Destination numbers count a booking by the deal's destination up to yesterday (the Leadership view's basis); seller numbers count everything the seller sold, live (the BU dashboards' basis), and the answer says which in one line. Discount is floored at zero and the answer says so. Hotel categories and contract status are taken on the deal's date from the hotel catalogue's change log. Fewer than ten responses is a small sample and is not ranked.
- **Access.** The CBO first, then the business heads. Everyone currently sees every business unit.

## Hard parts

- **One word, two meanings.** The NPS data counts trips taken; the Supply data counts sales. Early answers called the first "most sold". "Contracted" meant a live flag in one place and an old rate card in another. I gave every metric one glossary name and definition, put the basis line at the top of every answer, added term notes with a default meaning, and made the answer check flag the wording when the two get mixed.
- **Numbers drift between data and prose.** Asked to compare, a model rounds, adds rows and occasionally writes one destination's number next to another's name. The answer check matches every number to what the look-ups returned, derived numbers go through one calculator call, and a number written next to the wrong row blocks the answer. Totals come from the tools, so a team total always includes the team lead's own sales the way the dashboard counts it.
- **Causes nobody measured.** In a cold test, an answer explained guest complaints with a reason the data never gave. Blocking every "because" would have made answers stiff and less useful. The agreed line: check facts, keep thinking free. Claude's reasoning goes under "My read:", and an unsupported cause sentence gets a note instead of a block.
- **"No data" when only Ask Dory lacked it.** In the first demo the CBO asked how many Gold (contracted) hotels were sold in Vietnam. Ask Dory had only feedback tools then, so it logged a gap: correct, but no answer, and its wording suggested the company had no such data. Now every result names its source, the rules forbid "the data doesn't have it", and the gap list drives what I build next. Hotel categories went in straight after. Later, a business head's question about one seller's calling was logged as a gap, and calling on new leads was connected the same day.
- **Staying one source of truth.** Reading the dashboards' own feeds keeps Ask Dory's numbers equal to the pages, but it surfaced places where the pages disagreed with each other. Building it, I found two dashboards showing different contracted hotels for the same month because each held its own stale copy of the catalogue. I fixed both at the source, then moved every surface to the status on the deal's date. Smaller traps: on the first of the month "month to date up to yesterday" is the whole previous month; a stored copy once froze live numbers at the day's first fetch; a seller's numbers include sales in other destinations, so Ask Dory names the destination's own number first and won't crown a seller for one destination.
- **Testing answers a model writes.** Unit tests cover the code but not the reading. So I ran cold tests: each question asked through a fresh Claude with only Ask Dory connected, the way a leader would, and every answer audited against raw data. Before sales went live, Claude agents played testers across several rounds while separate checker agents recomputed each answer from Postgres. Golden questions replay nightly on closed periods only, because rolling windows move every day.

## How it evolved

- **November 2026: design.** A five-layer design (sign-in and limits, rulebook and glossary, data tools on the dashboards' code, the register, the control room). Scope: the CBO first, every topic checked against its dashboard before opening it to anyone else.
- **November 2026: first version live** with guest feedback and supply, the register and the control room. After the CBO's first demo hit a gap, hotel categories were added, the product was renamed Ask Dory, and answers began to name their source.
- **November 2026: supply on the main data** with the Supply dashboard's own filters; "sold" fixed to the booking date; like-for-like periods.
- **November 2026: answer guards** (glossary, term notes, number check, calculator, golden questions) after a wrong answer about contracted hotels. Then two rounds from my own re-tests: plain words instead of dashboard jargon, counts behind every "main complaint", far fewer calls per question, quotes checked word for word, "My read" for judgment, and contract status on the date from the catalogue's change log.
- **November 2026: first wave of access**, the CBO and the business heads.
- **December 2026: sales, leads and sellers connected** through the read-only service key on the Leadership view, the three BU dashboards, the Lead allocation dashboard and our Seller Config store, after four rounds of tester and checker agents. The same week the Claude app connector was made tolerant of two typing slips seen when a business head first connected.
- **December 2026: lead plan against allocations**, carry-over leads, **calling on new leads** in every destination, and hotel categories renamed to the catalogue's own labels.

## My role

I took the CBO's ask, chose the design (the leader's Claude thinks, our server only reads and checks), and built it end to end: the tools on top of the dashboards' data, the sign-in, the guards, the register and the control room. I tested it with cold runs and with Claude agents as testers and checkers, and I run it: who has access, reading every question and verdict, turning corrections into rules, and wiring in each gap the leaders hit.
