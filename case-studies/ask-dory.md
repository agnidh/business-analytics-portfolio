# Ask Dory: an MCP server for Claude

Ask Dory is an MCP server that lets the CBO and the business heads ask business questions in their own Claude and get answers built from the same numbers and rules as our dashboards, with every number checked before they see it.

`Status: Live since November 2026` · `Users: CBO, business heads; analytics in the admin page` · `Stack: Python on Vercel, MCP over HTTP with OAuth sign-in, Neon Postgres, Vercel cron`

![The admin page inbox: usage tiles, then one question opened to the answer the leader saw, each look-up behind it and the actions to take.](../assets/screens/ask-dory-inbox.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

The business heads and the CBO ran their part of the company from the dashboards, but every question the dashboards did not already answer came back to me, because they had no way to reach the data behind them. "This hotel has bad feedback. Why?" needs guest comments from one dashboard, sales from another and the hotel's contract status from a third, so the CBO waited for me.

Pointing an AI assistant at the data was not enough. Our numbers only make sense with their definitions: what counts as a booking, which date a sale belongs to, what "negative" means on a hotel, which seller a deal is credited to. With no glossary of those terms, an assistant given raw data jumbles them and answers confidently and wrongly, with a different number from the dashboard the leader saw that morning.

Zepto Tech's post "How Zepto Enables Seamless Shopping through AI" (on their TechXPress blog), about putting a company's own services inside an AI assistant through MCP, showed the shape: an MCP server leaders plug into their own Claude. I read it alongside research on MCP architectures and on stopping assistants from making things up. Two ideas carried straight over: check the person's context before answering, and show data as it is instead of having the AI retype it.

## The design idea: the leader's Claude thinks, our server reads and checks

The leaders already used Claude at work. So their own Claude does the reasoning, with no model bill on our side, while every number it uses comes from a dashboard's own data and rules, and every draft is checked against what the look-ups returned before the leader sees it. Every question and verdict lands in a register I read, so the system is corrected from real use instead of guesses.

## What it does

### Ask in your own Claude

- **A fixed path**: start the question, look up, calculate, check the draft, show it, ask for a verdict, usually in a handful of calls.
- **Basis first**: before any table, the answer says what it counts (bookings by booking date, or trips by travel date), the period and its comparison. A part month is set against the same days of the previous month.
- **One name per metric**: words with two meanings in our business ("contracted", "booked", a hotel's "NPS") come back with the default meaning and one line naming the other.
- **Judgment kept apart**: Claude's own reasoning goes under "My read:", and every answer ends with its source, its data time and "Was this right?"
- **Honest about gaps, and read only**: a topic that isn't wired in is named as unconnected, never as "no data", and logged. Asked to change a target or a CRM record, it says where that is done.

### What it answers

- **Guest feedback and NPS**, from the [NPS pipeline](nps-intelligence.md): destination NPS with whether promoters or detractors moved it, hotel and activity negative rates, guest comments word for word, and the upcoming check-ins that pull NPS down most.
- **Supply**: the Supply dashboard's data with its own filters, quotes and quote-to-sold, and hotel categories and contracts on the deal's date.
- **Sales**: bookings, revenue, target, conversion, funnel and margin by destination and business unit, and seller and team-lead numbers from the [BU sales dashboards](sales-dashboards.md), with totals taken from the dashboards, never added up by Claude.
- **Calling, leads and capacity**: calling on new leads from seller up to business unit, the lead plan against allocation, Seller Config and BU2 productivity.

### Keep the answer honest

- **Number check**: every number in a draft must match one the look-ups returned, rounded only behind "about", and sit next to the right destination or seller.
- **One calculator**: derived numbers come from one calculate call on look-up values; counts come from the tools' totals, never from Claude counting rows.
- **Quotes word for word**: every quoted passage must appear in what the look-ups returned.
- **Wording flags**: trips taken called "sold", a hotel's "NPS", jargon without a plain meaning, a "main complaint" with no count. An unsupported "because" gets a note, not a block.
- **Trust labels and golden questions**: each answer is Verified, Dashboard-matched or Draft. Answered questions on closed periods replay nightly against today's code and data, so a change that breaks an old answer shows up by morning.

### Improve from every answer (the admin page)

- **Every question as a card**: who asked, the trust label, the verdict, the leader's correction in their words, and every look-up behind the answer.
- **Corrections become rules**: I save a good answer as an approved answer for similar questions, or turn a correction into a rule for every future question. Nothing a leader types changes the system until I accept it.
- **Every gap logged**: each question Ask Dory couldn't fully answer, who asked and what was missing. Gaps decide what gets connected.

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

- **No AI on our server.** One serverless function on Vercel holds the rules and look-ups and serves the MCP endpoint, a small OAuth sign-in (dashboard email and password, allowlist only) and the admin page.
- **The dashboards are the source.** Ask Dory writes no sales SQL; it calls each dashboard's own data feed with a key accepted on read requests only.
- **Fresh copies.** Feedback and supply data are copied into our own store on a schedule and sales feeds are kept warm, so slow builds don't make a leader wait. A stale copy is never used.
- **Every look-up tied to a question.** The data tools refuse to run without a registered question, and everything is stored in our own Neon Postgres store.
- **Rules that travel with the data.** IST throughout; destination numbers by the deal's destination up to yesterday, seller numbers by everything the seller sold, live, and the answer says which.

## Hard parts

- **One word, two meanings.** The NPS data counts trips taken and the Supply data counts sales, and early answers called the first "most sold". "Contracted" meant a live flag in one place and an old rate card in another. Every metric got one glossary name and definition, the basis line went to the top of every answer, and the answer check flags the wording when the two are mixed.
- **Numbers drift between data and prose.** A model comparing numbers rounds, adds rows and occasionally writes one destination's number next to another's name, hence the number check, the calculator and the wrong-row block. Causes were harder: in a cold test an answer explained complaints with a reason the data never gave, but blocking every "because" would make answers stiff. The agreed line: check facts, keep thinking free, label it "My read".
- **"No data" when only Ask Dory lacked it.** In the first demo the CBO asked how many Gold (contracted) hotels were sold in Vietnam. Ask Dory had only feedback tools then, so it logged a gap, and its wording suggested the company had no such data. Now every result names its source, "the data doesn't have it" is forbidden, and gaps drive what I build. Hotel categories went in straight after; later, a business head's gap on one seller's calling was connected the same day.
- **Staying one source of truth.** Reading the dashboards' feeds showed where pages disagreed: two showed different contracted hotels for the same month, each from its own stale copy of the catalogue. I fixed both at the source and moved every surface to the status on the deal's date.
- **Testing answers a model writes.** Unit tests cover the code, not the reading. So I ran cold tests through a fresh Claude with only Ask Dory connected and audited every answer against raw data. Before sales went live, Claude tester agents asked questions while separate checker agents recomputed each answer from Postgres, over four rounds.

## How it evolved

- **November 2026**: a five-layer design (sign-in, rulebook and glossary, data tools on the dashboards' code, the register, the admin page); the first version live with guest feedback and supply.
- **November 2026**: hotel categories and the name Ask Dory after the CBO's first demo hit a gap.
- **November 2026**: the answer guards, after a wrong answer about contracted hotels, then two rounds of fixes from my own re-tests; access for the CBO and the business heads.
- **December 2026**: sales, leads and sellers connected from the Leadership view, the three BU dashboards, Lead allocation and Seller Config; then calling on new leads.

## My role

I took the CBO's ask, chose the design and built it end to end: the tools on the dashboards' data, the sign-in, the guards, the register and the admin page. I tested it with cold runs and with Claude agents as testers and checkers, and I run it: who has access, reading every question and verdict, turning corrections into rules, and wiring in each gap the leaders hit.
