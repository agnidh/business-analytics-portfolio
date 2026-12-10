# In-house sales CRM: from dialer mockups to a live CRM

The in-house CRM that every seller, team lead and manager now works in, grown from my mockups for a dialer inside the itinerary builder: tech built it, and I designed the first screens, specified and tested it, rolled it out and moved our dashboards onto it.

`Status: Live for every destination since September 2026 (built and run by the tech team); first mockups June 2026; spec handed to product November 2026` · `Users: sellers, team leads, managers and business heads (the CRM); CBO, business heads, tech and product teams (mockups, test cases and specs)` · `Stack: tech's CRM inside the itinerary builder on Postgres, with the Ozonetel cloud dialer and DoubleTick; my side in HTML and JavaScript mockups made with Claude, SQL, Python and Google Sheets`

![Design direction A: one prioritised call list, missed calls first, then overdue, due now and later today](../assets/screens/crm-mockup-call-list.jpg)
*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## The problem

Until mid 2026 a seller's day ran across tools that did not talk to each other. Leads, stages and call tasks lived in Freshworks, a bought CRM. Itineraries were built and priced in the itinerary builder (IB), the in-house tool. Calls went out from sellers' own phones and were logged afterwards by a call-tracking app, Callyzer. Chats ran on personal WhatsApp.

No single list told a seller whom to call next. Tasks sat in Freshworks. A missed call from a customer sat on the seller's phone. A callback the customer had asked for sat in a note, or in the seller's head. Notes, call history and the itinerary were in different places, so getting ready for one call meant opening several screens.

And the calls themselves happened outside the system. The CRM recorded that a call task was closed, not whether a call was made or from which phone, so a task could be closed with no call behind it, and what was said on the call never reached the record. When the company decided to move sales calling to a cloud dialer on one company number, the open question was where that dialer would sit in a seller's screen, and what the screen around it should do.

## What it does

### Mockups: three directions and the decisions in them

In June 2026, with Claude's help, I made the first mockups for a dialer inside IB: a clickable page called the Seller Workbench, a task dashboard for one seller's day. I sent it to the CBO (chief business officer) as "Dialler Mockups for the IB" on 25 June. The three directions share the same tasks, summary tiles, task drawer and outcome form. Only the layout of the day changes.

- **A, call list**: one prioritised list, read top to bottom. Missed inbound calls get their own band at the top, latest first. Below them come bands for overdue, due now, soon and later today, each sorted by due time. A row shows the time (or how late the task is), the deal, its stage, the call attempt number, badges for a missed call and for a customer-requested callback, the deal value and an urgency pill.
- **B, stage board**: the same tasks as columns, one per open stage, each with a count and the value in play. Cards carry the due time in their urgency colour and open in a pop-up.
- **C, day planner**: a timeline of today and the next days with a live "now" line. A time rail shows how far each task is from now, and each card opens in place with Call and Log outcome buttons.
- **Summary tiles**: missed calls to return first, tasks due today, overdue right now, customer callbacks, and the pipeline value in play. Each tile is also a filter. Click it and every view shows only those tasks, with a link back to all.
- **Task drawer**: a task opens to everything needed before the call. Trip facts (departure city, travel date, enquiry date, which call this is), the seller's notes, a task history (tasks created, calls not answered, missed inbound calls, callbacks requested, itineraries shared, connected calls with their length) and previous call transcripts, each with a one-line summary that opens turn by turn. If the customer called and was missed, a banner says how many times and when. At the foot: the customer's number, Log outcome, and Call now through the central dialer.
- **Log outcome**: three choices. No response schedules the next attempt by itself. Callback requested asks for the date and time the customer gave and creates a callback task for then. Call done shows the stage move it will make and lets the seller override it, to any stage including booked or lost. Save stays off until an outcome is picked, and a short confirmation says what happens next.
- **Urgency logic**: a task is ranked by its due time alone, not by deal value or stage. It is overdue once the time has passed, due now within half an hour, soon within two hours, today for the rest of the day and upcoming after that. Missed calls rank above all of it.

The decisions built into the mockup:

- **The home screen is a list of calls, not a list of deals.** A seller's day is a run of calls, so the first screen answers "who do I call now?"
- **The customer who calls us comes first.** A missed inbound call outranks every task, because that customer is trying to reach us.
- **Calls start from the task.** Call now dials through the central dialer and opens the outcome form as the call is placed, so every outcome is logged against a call made from the system.
- **The outcome sets the next step.** No response schedules another attempt. A callback becomes a task at the customer's time. A completed call at New moves the lead to Create Itinerary, and at Itinerary Sent moves it to Customisation. At other stages the lead stays put unless the seller moves it.
- **System tasks and customer callbacks look different.** A callback is a promise made to a customer, so it carries its own badge and its own tile.
- **Context sits on the task.** Notes, history and transcripts are in the drawer, so the seller doesn't open other tools before dialling.

I forwarded the mockups to the tech lead as "the first cut" on 20 July, shared them with the BU2 business head on 21 July (BU1, BU2 and BU3 are the business units, grouped by destination), and re-sent them to the CBO on request on 5 August.

### From mockup to the built CRM

Tech built the CRM, inside IB, on the company's Postgres database. My mockups were its seed. The first build was a call-list page in IB for the dialer pilot in August, and the full CRM followed. What carried over:

- **The task as the unit of work**: call tasks with due and overdue states, each carrying its attempt number, the same "Call #N" the mockup showed.
- **The three outcomes**: no response, callback requested and call done, as in the mockup's outcome form.
- **Calling from the task**: the CRM places calls through the Ozonetel cloud dialer.
- **A numbered call cadence**: a new lead gets a fixed run of call tasks, and a lead with an itinerary another. When the seller logs no response on the last one, the CRM closes the lead.
- **Stage moves that follow the call**: in the live CRM, New to Create Itinerary and Itinerary Sent to Customisation are made by the system, not by hand. They are the two moves the mockup tied to a completed call.
- **The day planner**: direction C's day view is a page in the CRM.
- **Notes and history on the task**: one click from the task row.
- **Missed calls**: tech's first prototype had no alert for a missed inbound call, which the mockup had put first. I flagged it in August and asked in September for a "missed calls not called back" filter. The CRM's call-logs page now counts missed calls and calls not called back.

In late August, before go-live, I reviewed tech's prototype:

- **The review**: I clicked through the clickable prototype, read its screen inventory and its field and permissions list, and set them against the summer's stage, task and call records. The result was a ranked list of recommendations, each with the problem today kept apart from what the fix would change, and every impact given as a share, not a raw count.
- **The recommendations, in order**: a note field during the call and in the outcome form; a much shorter lost-reason list; eligibility no longer a lost reason once a lead reaches Customisation; a no-response gate; a block on closing a call task with no call behind it; a minimum real conversation before a lead moves forward; no "itinerary sent" without a PDF; "mark lost" available from every stage.
- **Notes tied to the call**: the walkthrough corrected my first read. Notes were one click away, not buried, but they were cut off from the call and its outcome, while the prototype's own WhatsApp message generator leaned on notes more than on anything else.
- **Lost reasons cut down with the CBO**: the long list merged into a few reasons with no catch-all "Other". Vague reasons (plan postponed, just exploring, not looking for a package) became one.
- **Passport as a field, not a lost reason**: a mandatory passport-validity question before a new lead can move on, so a couple without a valid passport, and not applying for one, is closed before anyone builds an itinerary.
- **No-response gate on real dials**: "unreachable" locked until a set number of real dialer attempts on new and itinerary-sent leads. The task already carries its attempt number, so the gate needs no new counter on screen.

### The specification sheets

After go-live, the business heads kept a shared sheet, "CRM development", for what the CRM should do next. The BU2 business head owned it and the BU1 business head commented on it. I gave my suggestions there in tabs of my own, built by scripts from the CRM's own data. Each item is set out as stage, the problem we are solving, the feature we want and execution remarks.

- **The Final tab (later v1), item by item**:
  - Leads in Customisation, Hot Potential or Commitment with no next task: two solutions side by side, a morning job that creates the day's tasks, or leads that turn red after a set number of days in a stage.
  - A call task marked done with no call: it can't be completed unless a dialer call or a DoubleTick log exists for that lead in the task window, with inbound customer messages counted too.
  - Itineraries made on leads already lost: the builder blocks a PDF on a lost lead.
  - Itinerary Sent with no PDF: at least one itinerary before the lead can move to Itinerary Sent.
  - Customisation after one PDF: two or more itineraries before the move. PDFs made within half an hour count as one, and a lead moved over from another destination starts counting again.
  - No redial after a missed first call: the dialer redials within two minutes, or the CRM creates a redial task.
  - A manager view with a team-lead level on every page.
  - A destination filter on the call-logs page for business heads, with more than one destination at a time and the counts at the top following the filter.
  - The destination filter lists only the main destinations, taken from the single clean destination field, not from the free-text place names typed on the lead. Destinations become a fixed list in the CRM, like stages and lost reasons.
  - An hourly alert when any of the above is missed: a team lead sees overdue tasks seller by seller, a manager team lead by team lead, with a history of past alerts. Sample notifications with made-up names, whose numbers add up between the two, and a benchmark against HubSpot and Salesforce, neither of which schedules an alert hourly without custom code.
- **Task-slot analysis**: the morning job needed a time for its tasks. I read, hour by hour across a normal week, when the CRM's own tasks already fall due and when sellers actually dial. I proposed a late-afternoon hour when few tasks fall due, sellers dial less and customers answer at least as often, and sized how many tasks the job would create per seller.
- **v2, the ideal seller journey**: after the first review with the CBO, a short version for the CBO and all business heads to present from. Stage by stage: the ideal, how the CRM may do it, and one data point per row for the last full month and the current month to date, so the size of each problem sits next to the fix.
- **Rules that run across every stage**: a time the customer gives on a call or in chat becomes a task at that time. Every PDF gets a checklist of what the customer asked for against what that PDF contains. Stage moves follow the work: a PDF sent moves the lead to Itinerary Sent, a second PDF to Customisation.
- **More ideas from chats and calls**: a seller's promise in chat ("I'll send it within the hour") becomes a task that closes when it's done; company details sent after the first call, since some customers ask whether we are genuine; and a passport question on the ad lead form.
- **Data points from calls and chats**: call transcripts and WhatsApp text read with simple word rules, each rule checked against a sample of calls read in full. A rule that didn't hold up on that check was left out.
- **Tries before "no response", stage by stage**: how many calls a lead must get before it can be closed as no response at each stage, with the WhatsApp the customer receives when it closes. Behind it, a "marked lost too soon" workbook (lead by lead, by destination, by reason, with how it was counted), and a check that the dashboards' existing "marked lost too soon" flag follows the same rule.
- **Lost reasons by stage**: a tab with the new reason list and the stages where each reason may appear, from the study in [Research](research.md).
- **A remarks column on every table**, so decisions could be written in during the meeting.
- **The review and the hand-off**: at the CBO's review, five items went ahead: tasks from what the customer says, a double dial after a missed first call, PDF sent moves the lead to Itinerary Sent, a second PDF moves it to Customisation, and a set slot for system tasks. Two were dropped (a next-call prompt after every call, documents moving a lead to Commitment). The PDF checklist was already being built by tech. The hourly alert, the no-response WhatsApp and the tries in Customisation went on hold. The approved items and the lost-reason tab went to the product team in a sheet of their own.

### Testing

- **The dialer's login inside IB**: a cloud dialer that lives in a browser tab has to survive what sellers do with tabs. In June I tested how its login behaves in eight everyday cases: switching leads in a tab, closing and reopening tabs, closing the browser, leaving it idle for an hour, refreshing, opening IB in a second tab, switching tabs, and restarting the laptop. On 20 July I sent them to the tech lead as test cases, together with the mockups.
- **The first build against its mockup**: before the dialer pilot in August, I checked IB's new call-list page against the approved mockup and sent the gaps to the CBO and the testing sheet. Marking a call done didn't move the deal, there were no notes or call history, and the list was a flat table instead of a priority queue. The pilot went ahead with them to be fixed later.
- **The prototype walkthrough**: the stage bar did nothing before Customisation, so any gate had to live in the outcome form. Due times could be edited freely on screen, so "sellers can't move due times" had to be enforced on the server. Forward moves could not be undone by a seller, only by a manager. The call log showed each call's length, so a minimum-conversation rule could be checked from data the CRM already keeps. Notifications fired only for new and overdue tasks.
- **Seller training**: the problems sellers hit when they were trained on the new CRM, sent to tech as one list: stage changes with no call, the order of the hot and commitment stages, an empty day planner, due and overdue tasks not visible, a blank itinerary-builder link in tasks, a WhatsApp button that opened the wrong chat, the lost reasons, the tag showing who made an itinerary version, and notes.
- **The data after go-live**: the CRM wrote a second stage row in the same second as a "lost" row, so lost leads showed up on a "waiting for an itinerary" flag. Lost now wins the tie. Later checks found ghost deals from a sync and leads the CRM had closed that the stage log still showed as open (both under "Dashboards moved onto it").

### Rollout and adoption

I ran the CRM's rollout to the sales team.

- **Destination by destination**: Maldives and New Zealand, the two destinations that had piloted the cloud dialer, moved to the new CRM first on 7 September with their history already migrated. Every other destination followed by mid-September, and Japan started on it when it launched in October.
- **Training feedback as one list**: what sellers hit in training went to tech as a single list (above), and what managers needed as another: call logs limited to a manager's own teams, a filter for missed calls not called back, and deals with no real owner hidden.
- **WhatsApp tied to the CRM**: the no-response follow-up needed the CRM to call DoubleTick's webhook when a seller logs no response. I raised it and tech built and tested it. Sellers are asked to start chats from the CRM, which makes the lead's owner the chat's owner. The bots are in [WhatsApp automation on DoubleTick](whatsapp-automation.md).
- **Measured adoption**: the [adoption dashboard](channel-adoption.md) checks every completed CRM call task for a call behind it (through the dialer, from a personal phone, or none) and every lead that reached Itinerary Sent for a DoubleTick message from our side. It goes from the whole company down to one seller, with the gap placed on the team lead or seller who holds it.
- **The CRM's state on the dashboards**: from October the daily plan's Commitment and Hot Potential lists came from the CRM's live state, and every live flag went to the lead's owner in the CRM. What a team lead saw on the dashboards was the CRM's own record.

### Dashboards moved onto it

- **A map of the new system**: every table the new CRM writes, set against what our dashboards read from Freshworks, metric by metric: works as is, needs a rewrite, or blocked until tech changes something.
- **One clear ask per gap**: the sold-itinerary pointer was empty on new deals, which blocked revenue, margin and incentives, so the ask to tech was one line, with proof that the prices themselves already flowed. Logged call outcomes had no link to the actual call. Call tasks carried free-text titles instead of the numbered call cadence our first-response and "marked without a call" rules read, so those rules had to be rebuilt on task outcomes. The call log ran behind. The owner was missing on part of the stage history.
- **Fixed on our side where we could**: the new deal record had no phone number, so I resolved it through a join to the customer identity table we already read. While the call link stayed empty, call metrics came from the dialer's own log.
- **A booked definition**: the booking-confirmed event was hardly ever logged in the new system, so I defined a booking there as a deal that reaches the partial-payment stage.
- **No double counting**: history for the first destinations existed in both CRMs. The rule: split by destination and event date, keep the old CRM for the past and the new one from cutover, and dedupe on the deal ID. The two ID ranges (migrated and native) plus the date bound keep it one to one. I wrote up a source adapter that would serve new-CRM rows in the shape the dashboards already expect, phased so money metrics waited for tech's fix.
- **Stage history carried over**: the new CRM's stage events also reach the stage log the dashboards already read, so the funnel, lost-by-stage and journey metrics carried across the switch.
- **Owner changes from the event log**: a reassignment shows up in the new CRM's event log at once but in the stage log only at the lead's next stage move. The adoption dashboard reads reassignments from the event log, and every live flag goes to the lead's current owner, not to whoever last clicked a stage.
- **WhatsApp from the new CRM's feed**: the BU dashboards and the adoption dashboard read DoubleTick message events from a table the new CRM's integration fills.
- **Closed means closed**: when the CRM had closed a lead that the stage log still showed as open, the read layer adds the missing "lost" event. The CRM's current stage is the answer to "where is this lead now"; the stage log is its history.
- **Duplicates from a sync filtered out**: a CRM sync created ghost copies of lost deals, which then showed up as new leads needing a call. One read-only rewrite on every database connection removes them from every dashboard (more in [Running the analytics function](analytics-operations.md)).


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/crm-mockup-stage-board.jpg"><img src="../assets/screens/crm-mockup-stage-board.jpg" alt="Design direction B: the same tasks as a stage board, with value in play per stage"></a><br><sub>Design direction B: the same tasks as a stage board, with value in play per stage</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/crm-mockup-day-planner.jpg"><img src="../assets/screens/crm-mockup-day-planner.jpg" alt="Design direction C: a day planner with a live 'now' line"></a><br><sub>Design direction C: a day planner with a live 'now' line</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/crm-mockup-task-drawer.jpg"><img src="../assets/screens/crm-mockup-task-drawer.jpg" alt="A task opened: trip details, notes, task history, past call transcripts and one-click calling through the dialer"></a><br><sub>A task opened: trip details, notes, task history, past call transcripts and one-click calling through the dialer</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/crm-mockup-log-outcome.jpg"><img src="../assets/screens/crm-mockup-log-outcome.jpg" alt="Logging a call outcome, so the next task and stage follow from what happened on the call"></a><br><sub>Logging a call outcome, so the next task and stage follow from what happened on the call</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **The mockups.** A single clickable HTML file, made with Claude, running on invented data with no back end, so the CBO, the tech lead and a business head could click through a seller's day before any code was written.
- **The CRM.** Tech's system, inside IB, on the company's Postgres. A lead moves through a sales pipeline: New, Create Itinerary, Itinerary Sent, Customisation, Hot Potential, Commitment, then a partial and a full payment stage, or Lost. Each early stage has its own run of call tasks, and outcomes are logged per attempt. Lost reasons come from a fixed value list, and some appear only at certain stages.
- **Who moves what.** The system makes the moves that follow a task or a payment: New to Create Itinerary, Itinerary Sent to Customisation, Commitment to booked, and the no-response close. Sellers make the rest by hand, including every move out of Customisation, Hot Potential and Commitment other than the booking.
- **Calls and chats.** Calls go through the Ozonetel cloud dialer, which records them and keeps transcripts. Chats go through DoubleTick on one company number. The CRM posts events to DoubleTick, and its integration writes DoubleTick's message events back to a table we read.
- **Owners.** A reassignment is kept in the CRM's event log. The stage log records the owner only at each stage move.
- **Time.** The new CRM stores true UTC; Freshworks stored IST wall-clock time without a zone. Every read converts both to zone-aware IST before any comparison.
- **Read only.** I read the CRM's tables through read-only logins and never write to it. Some of its tables sit behind a second read-only login, not the one our main dashboards use.
- **Definitions written down.** A booking is a deal that reaches the partial-payment stage. A connected call is one of 30 seconds or more, the same rule as the dashboards. "Lost too soon" counts every call to the lead, picked up or not. PDFs made close together count as one, following the business head's rule.
- **Sheets that people edit.** The spec lives in a Google Sheet owned by a business head and edited by several people. My tabs are built by scripts, but before touching a tab I check who changed it last. If it was a person, I edit cells in place and fold their edits into the script, instead of rebuilding the tab over their work.

## Hard parts

- **A dialer in a browser tab.** A cloud dialer's login lives in the browser, and sellers switch leads, open IB twice, leave it idle and restart their laptops. If any of those drops the login, the seller can't call from the task. I wrote those everyday cases down and tested them before tech built the page, so every build could be checked against the same list.
- **Automatic labels that hide a person.** The lost reason "no response (automatic)" looks like the system's doing. In fact it fires the second a person closes the stage's last call task as no response, so it measures sellers running out the CRM's call tasks. The reverse trap came later: my first v2 draft said every stage move was made by hand, because the log's source field always reads "CRM". The changed-by field showed that the system makes a large share of the moves. I corrected the sheet before it was presented.
- **Who owns the lead.** On a stage event, the owner is whoever moved the stage. In the new CRM, reassignments live only in an event log until the next move. Flags and drills go to the CRM's current owner, so a lead moved to another seller stops counting against the first.
- **Two systems, one lead.** After cutover, a lead the new CRM had closed was reopened in the old one and sat on a seller's live list for weeks. Others were closed in the new CRM without the stage log hearing of it. The rule now: when the two disagree about a lead the new CRM has closed, it is closed.
- **A pointer, not the prices.** Revenue, margin and incentives looked blocked for new deals. Tracing it end to end showed the prices did flow; only the pointer to the sold itinerary version was empty. That turned a vague "pricing is missing" into a one-line ask, and tech set the pointer within about a week.
- **A spec people present from.** The first review with the CBO didn't land, and the business heads needed something they could present from. The rewrite kept a few words a cell and one data point per row. A rule that would have blocked closing a call without a next call time became a prompt, because the customer may be the one ending the call. A benchmark I had added to every row went back to the one item it was asked for, the hourly alert.

## How it evolved

- **June 2026**: the first mockups for a dialer inside IB, made with Claude: the Seller Workbench in three directions. Sent to the CBO on 25 June. The dialer's login tested in everyday browser cases.
- **July 2026**: on 20 July the mockups went to the tech lead as "the first cut", with eight test cases for the dialer's login inside IB. On 21 July they went to the BU2 business head.
- **August 2026**: on 5 August the mockups were re-sent to the CBO on request, and IB's first call-list page was checked against them before the dialer pilot. Late in the month, tech's prototype was reviewed with ranked recommendations and the lost-reason list was cut down with the CBO.
- **September 2026**: Maldives and New Zealand moved to the new CRM on 7 September, every destination by mid-month. Gap map and asks to tech; the sold-version pointer set; seller-training fixes and manager requests sent; the no-response hook built by tech; lost made to win same-second ties.
- **October 2026**: Japan started on the CRM. The daily plan's Commitment and Hot Potential lists switched to the CRM's live state; live flags credited to the CRM's current owner; reassignments read from the event log; ghost deals from a CRM sync filtered out of every dashboard.
- **November 2026**: lost reasons proposed stage by stage; the Final tab (v1) and v2 with the business heads; the task-slot analysis; the hourly alert design; tries before "no response" with the "marked lost too soon" workbook; the CBO's review and the approved items handed to product; leads closed in the CRM but open in the stage log fixed on every dashboard.
- **December 2026**: two more ideas drafted for the CBO. One hides customers' phone numbers from sellers so calls and chats stay on the company's platforms. The other flags a lead when the customer is active in the app close to their call task, sized from the app's own logs.

## My role

Tech built and runs the CRM. I made the first mockups for the dialer inside IB, with Claude's help, and those mockups were the seed of the CRM. I wrote and ran the test cases for the dialer's login, checked the first build and tech's prototype against the mockups and against real sales data, and wrote my specification tabs in the business heads' sheet with a data point behind every row. I rolled the CRM out to the sales team, measured its adoption, and moved our dashboards onto it without double counting.
