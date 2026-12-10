# WhatsApp automation on DoubleTick

The WhatsApp bot flows I designed for the company's sales, operations and support numbers, the templates and integrations behind them, and the tooling I use to set up the sales team's accounts, read every bot, and find and fix what breaks.

`Status: Live (flows I designed; most built in DoubleTick by the marketing team, the account admin and the vendor's account manager; the missed-call reply bot built by me; sales WhatsApp company-wide since September 2026; bot reading and fixing through DoubleTick's MCP since November 2026)` · `Users: sellers, team leads and managers, operations and support agents, the marketing team that built most customer flows in DoubleTick` · `Stack: DoubleTick Bot Studio, DoubleTick public API and MCP server, CRM and lead-module webhooks, Python, Postgres webhook mirror`

![Lead confirmation: seconds after an enquiry the couple confirms or corrects its brief, then gets a first itinerary before any seller calls](../assets/screens/diagram-bot-lead-confirmation.jpg)
*Diagram of how it works.*
*Diagrams are drawn from the live bot definitions. Names, numbers and phone numbers are left out.*

## The problem

Most of the conversation with a couple happens on WhatsApp. Until mid 2026 sellers chatted from their own phones. The follow-up after an unanswered call was a pre-filled link the system sent to the seller, who had to open it and press send from a personal number. When I traced that automation from its source code, nothing recorded whether the customer ever got the message, and an enquiry for a destination outside its list got a message with an empty video link.

The company moved customer chats to DoubleTick, a WhatsApp Business platform, on company numbers for sales, operations, support and HR. That made three jobs. Every seller needed an account with the right role, reporting manager and calling licence. Bots had to cover the moments when no seller is there: an enquiry at night, a customer who doesn't pick up, a missed WhatsApp call, an issue on the trip. And someone had to know, at any moment, what each bot actually did.

That last part was harder than it sounds. I designed the flows: the journeys, what triggers each one, its branches and its messages. But most of them were built in DoubleTick's visual builder by other people, as the tool's creator records show: the marketing team, a colleague who administers the account, and DoubleTick's account manager. Nothing outside the builder recorded what each built flow actually did. Failures were quiet. A bot run counts as "completed" even when its key step failed, and a failed message does not fail the run, so the builder's own failure count could read zero while customers were getting nothing.

## What it does

### Before a seller has the lead

- **Lead confirmation**: seconds after an enquiry from the lead form, the website, a referral or an inbound call, the customer gets their own details back (destination, dates, travellers, nights) with two buttons, Looks Perfect and Needs Correction. If there is no tap in half an hour, it asks once more. A lead-form enquiry that taps Looks Perfect gains a point of lead score. Campaign leads skip the question; app, Instagram and WhatsApp leads get none.
- **Correction form**: Needs Correction opens a short form inside WhatsApp. A second bot writes the answers back to the lead through the lead module's API, and the lead's score goes up a point. The same bot takes the form the voice bot sends when it can't get through.
- **Quick Plan**: a first suggested itinerary, built automatically from the confirmed details and sent as a PDF with a Review & Customise button into the app, before any seller calls. If the customer never answers, a plan still goes out after an hour, with an Update Details button. Quick Plans cover Bali, Thailand, Vietnam, New Zealand and Japan; trips with children, Maldives and Mauritius get a thank-you instead and wait for the seller.
- **Polite decline**: a lead the lead module marks as not serviceable, with children or an odd number of adults, is told the company specialises in couple travel. In practice it reaches mostly solo travellers.
- **Learning messages**: up to three messages over the next day, most with a matching email: how we rank the destination's places, which activities are worth it and which to skip, then the plan in the app. The first two go only where they have been written for the destination. They stop the moment a seller sends an itinerary or the lead moves on, and a message due at night waits until morning.
- **Off-hours reply**: an enquiry outside office hours is told when the team will call and gets a link to browse itineraries meanwhile (sent by the lead module).

### Beside the seller

- **Intro on allocation**: when a lead is given to a seller, the customer gets the seller's name, the planned call time and a Call Now button that rings that seller on WhatsApp (sent by the CRM).
- **Chat assignment**: a WhatsApp chat rings and shows only to its owner. When a customer opens a conversation, a bot asks the lead module for the lead's seller and assigns the chat. Sellers are also asked to start every chat from the CRM, which sets the owner. DoubleTick's account manager built this bot; I fixed it through the MCP (see Hard parts).
- **No-response nudge**: each time a seller closes a call task as "no response", the customer gets a WhatsApp in that seller's name with a button to call them back. Before an itinerary it says the seller tried to reach them and hands the chat to the lead's owner; after an itinerary it says an itinerary has been shared. The last try closes the lead in the CRM.
- **WhatsApp call routing**: a call to the sales number rings the chat's owner, then the seller's team lead. If the chat has no owner yet, the bot finds the lead's seller and assigns the chat first.
- **Missed-call apology**: when a customer's WhatsApp call goes unanswered, a short message goes out right away: "Sorry, our travel expert couldn't take your call. We'll get back to you shortly." This is the missed-call reply bot, and I built it myself.
- **Videos after the itinerary**: two short videos a few hours apart, the CEO on how the company plans trips and then a highlight from the couple's own itinerary, only while the lead is still at Itinerary Sent.
- **Videos in customisation**: two more, from the head of sales on the work behind each itinerary and from the head of operations on why the cheapest quote can mean a weaker trip, only while the lead is still in customisation.

### After the sale

- **Operations chat assignment**: a new chat on the operations number goes to the next operations agent in turn.
- **Operations call routing**: a WhatsApp call rings the chat's owner if they are online, then their manager, then the operations team in turn.
- **Outside working hours**: a message to the operations line out of hours gets one reply with the round-the-clock number for problems on the trip.
- **Customisation after hours**: on the operations number, a customer whose trip is at the customisation stage and who writes in the evening or at night hears "we'll reach out in the morning", with two buttons: wait, or chat with a support agent. At most once an hour.
- **Issue closure check**: when operations closes an issue, the customer taps Issue resolved or Issue not resolved; "not resolved" tells them it is going to the operations manager.
- **Support menu and survey**: a support chat is assigned in turn and offers a menu (new booking, existing booking, on-trip escalation, tax query, can't reach anyone) before a person takes over. When the chat closes, the customer rates it Happy, Neutral or Sad, and can reopen it by replying.
- **HR line**: chats and calls to the HR number go to the HR team in turn.

### Templates

- **Approved messages**: any message that opens a conversation must be a template Meta has approved. Ours cover confirmation, Quick Plan, learning messages, the seller intro, nudges, the apology, the itinerary link, the videos and operations notices. Most are utility templates; two of the learning messages are marketing.
- **Four kinds of button**: a reply (Looks Perfect), a form inside WhatsApp (Update Details), a link into the app (Review & Customise, View in App), or a WhatsApp call to the seller (Talk to an Expert, Call Now).
- **Who writes them**: I designed the messages as part of each flow. In DoubleTick, the marketing team created most of the sales templates and a few came from other colleagues. I read every one, word for word, into the journey review.

### The voice bot

- A vendor's voice bot makes the first call on new enquiries, within minutes during the day. Its call plan depends on the lead's score and arrival time: a low-score lead gets several tries in set time slots and usually reaches a seller only once it qualifies, while a higher-score lead gets one call and then goes to a seller whatever happens. It confirms the destination and party size and asks when the travel expert should call.
- When it can't get through, a WhatsApp template invites the customer to share their availability in a form, and that form flows back into the lead through the correction-form bot.
- I didn't build it. I read its rules from its own call and enrolment records rather than from a specification, and I made the dashboards' first-call clocks leave out the call tasks it closes, so sellers are not timed against the bot.

### Accounts from the roster

- **Plan, dry run, apply, verify**: a script matches the month's roster to DoubleTick's member list by phone and writes a plan and a review workbook. The runner applies it in phases (corrections, team leads, sellers, calling licences), asks for an explicit go before writing, logs every call, and checks the live team member by member afterwards.
- **Follow-on tools**: a batch adder for training batches, a role migration that moved every sales account to a new seller role by walking the reporting chain, a fix for joiners created outside the scripts with the wrong channel role, and a monthly mapping of every seller to that month's team lead.
- The full story, with the identity traps, is in the [adoption case study](channel-adoption.md).

### Reading and managing bots through the MCP

- **The connection**: DoubleTick offers an MCP server (Model Context Protocol, a standard way for an AI assistant such as Claude to call a product's tools). I connected it in November 2026 with its own key, since the public API key is refused, both in the project's Claude configuration and in a small Python client for scripts.
- **Three tools**: find a tool, run a read, run a write. A write comes back first as a preview with a confirmation token that expires within minutes; nothing changes until I confirm it.
- **Reads**: every active bot's steps, triggers and branches; every template's words and buttons; a bot's run history; and each run's log, with every API request and response and each condition's input and result. A summary script prints each bot as a numbered step list. The diagrams on this page were drawn from it.
- **Writes**: used on a live bot once, for the chat-assignment fix, after building and testing the change on a separate bot.

### Checking the bots

- **Runs from chat logs**: every bot step leaves a system line in the chat's message log. A collector reads every chat where a customer wrote since a given date and rebuilds each run of a bot: worked, failed, and what happened next. It keeps event metadata only, never message text.
- **Failed-send counter**: counts failed template sends per template in ten-minute buckets from the chat list alone, by error code or error count, since some failures carry no code.
- **Missed-sends list**: for an outage window, the customers whose messages failed and whether anything later reached them, as a workbook the team can re-send from. It stays internal.
- **Run checker**: reads every run of a bot since a given time through the MCP, to confirm a fix holds.
- **Adoption**: whether sellers actually work in DoubleTick is measured on the [adoption dashboard](channel-adoption.md). A lead that reached Itinerary Sent counts when someone on our side sent it at least one DoubleTick message; bot messages don't count.
- **Elsewhere**: WhatsApp data also feeds the [productivity view](productivity-view.md) (reply times, unanswered messages), the sales dashboards (a PDF sent on DoubleTick counts as an itinerary sent) and "last contact" on leads in customisation.

### The journey review and its fixes

- **Message slips**: one destination's first learning message was written in two bots but no step led to it; one destination's second email carried the first email's body; a rarely used branch named the wrong destination; and two templates repeated a word where the template's fixed text met the bot's text. I listed each with its one-line fix for whoever maintains that flow in DoubleTick.
- **Failed sends not retried**: a failed learning message is still marked as sent, so that customer never gets it. Suggested fix: a retry step.
- **Replies before a seller has the lead reach nobody**: a customer who writes before allocation has no chat owner to see it. Suggested fix: a holding owner, such as the destination's team lead.
- **The lead form's defaults**: the ad platform's lead form pre-fills the trip length and travel date, which is why so many customers tap Needs Correction. Marketing owns that form.
- **My own bot**: the apology bot logs harmless errors on sellers' outgoing calls, which it is never meant to answer. The one-setting fix is noted.

### Proposed, not built

- **Itinerary-open alerts**: a PDF sent as a file reports nothing when the customer opens it. Only a tap on a template's link button fires an event. I wrote a one-page plan to put the PDF behind a button, route the click into a bot that alerts the seller from a non-sales number, and test it first on the Quick Plan's existing button. Not built.
- **Response-time escalations**: I checked whether DoubleTick can push an event when a chat breaches its response time. It sends one only for escalation levels and carries no timestamp or agent, so a breach time is better computed from the message feed we already have.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/diagram-bot-follow-ups.jpg"><img src="../assets/screens/diagram-bot-follow-ups.jpg" alt="Follow-ups by stage: timed messages and the seller's no-response nudge, each stopping as soon as the lead moves on"></a><br><sub>Follow-ups by stage: timed messages and the seller's no-response nudge, each stopping as soon as the lead moves on</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/diagram-bot-calls.jpg"><img src="../assets/screens/diagram-bot-calls.jpg" alt="WhatsApp calls ring the chat's owner, then the seller's manager; a missed incoming call gets an apology within seconds"></a><br><sub>WhatsApp calls ring the chat's owner, then the seller's manager; a missed incoming call gets an apology within seconds</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/diagram-bot-chat-assignment.jpg"><img src="../assets/screens/diagram-bot-chat-assignment.jpg" alt="The chat-assignment bot after my fix: a seller check before the assignment, so a reply that comes before allocation waits cleanly"></a><br><sub>The chat-assignment bot after my fix: a seller check before the assignment, so a reply that comes before allocation waits cleanly</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

**Numbers.** Separate WhatsApp numbers for sales, operations, support and HR. One sales number does two jobs: phone calls to it go to the cloud dialer, WhatsApp chats and calls go to DoubleTick.

**Triggers.** Three kinds. Events inside DoubleTick: a conversation opened or closed, an incoming WhatsApp call. Webhooks from our own systems: the lead module posts each new enquiry with its details and source; the CRM posts when a seller closes a call task as no response, and when a lead reaches Itinerary Sent or customisation. And DoubleTick's own call events, posted back into a bot.

**Look-ups and memory.** Bots call the lead module's API for a lead's stage and seller, and DoubleTick's assign API to hand over a chat. They remember what they have sent as attributes on the customer ("confirmation sent", "learning message two sent"), so a trigger that fires twice never sends twice. Timers and "wait until nine in the morning" steps handle timing.

**Data.** Every DoubleTick message and call event lands in a Postgres mirror through a webhook that the tech team runs. Bot runs can also be read from chat logs and through the MCP. The mirror stores IST wall-clock time without a zone, so every comparison with another source converts both sides first.

**Who designed and who built what.** I designed the flows: the journeys, triggers, branches and messages. DoubleTick's creator records show who built each one in the tool. The marketing team built the confirmation, Quick Plan, correction-form, learning and itinerary-video flows and created most templates; another colleague built the customisation videos. A colleague who administers the account built the call routing, no-response nudge, operations, support, HR and after-hours bots. DoubleTick's account manager built the chat-assignment bot and the operations call routing. I built the missed-call reply bot myself and fixed the chat-assignment bot through the MCP, and I own the account provisioning, the MCP connection, the checks above and the journey review.

**Guard rails.** The provisioning runner refuses to change an existing account unless its phone is on an explicit list for that run, and never deletes. MCP writes need a preview and my confirmation. Every change to a live bot comes with a rollback written down before the save.

## Hard parts

- **A bot that failed quietly most of the time.** The vendor told us our API "returns null" in the chat-assignment bot. I read every chat's system log for a week of runs. Most runs failed, but the API was right. Since the confirmation flow went live, customers tapped its buttons seconds after the form, the tap opened a conversation, and the bot asked for a seller before the lead had one. It then called the assign step with an empty seller, which emailed an error to the account owner and left the chat without an owner, while the builder still showed no failed runs. I checked each failed run against the CRM's allocation time, then built the fix on a separate bot through the MCP: a "seller found?" check in front of the assignment, which stops cleanly when there is no seller yet and lets the CRM's allocation sync assign the chat later. The live bot got the same two steps with its trigger and old steps untouched, and the next live runs showed no failed assignments. The business gap remains: a customer who replies at night waits for allocation.
- **Editing a live flow through a tool that hides things.** The MCP cannot use the response of an existing API step, only of a step added through it, which is why the fix asks the lead module twice. Sending values to an existing API step replaces all of them, and any field left out falls back to the saved API's sample values, so I never patch one partially. Webhook triggers built in the web builder show no link in a read although runs flow through them, so an edit must never "reconnect" one. I learned each of these on the test bot, not on the live one.
- **Failure counts that mean the opposite of what they say.** One afternoon two learning messages failed with Meta's catch-all error for over an hour. The bot's failure count stayed at zero and it marked those leads as sent, so they would never get the message. I counted failures from the chat list instead. The reverse also happens: the after-hours bot and my own apology bot show "failed" runs that are events they were never meant to act on, such as daytime messages or sellers' outgoing calls. Once, that noise went into a team mail before anyone checked. Now I open a sample of runs and confirm a customer actually missed something before reporting a failure.
- **A leak that wasn't.** Measuring how the bots fire, I saw many nudges going to leads already marked Lost. It looked like a leak. It is by design: the nudge fires on the seller's last no-response, and the same action closes the lead a few seconds earlier. Reading the trigger before the stage kept me from reporting a defect that did not exist. The flip side is real, though: customers answer those nudges after the lead closes, and nobody owns those replies. The productivity view now tags them instead of counting them against the old seller.
- **Who owns a chat.** A chat rings only its owner, and ownership comes from only two places: a seller opening WhatsApp from the CRM, or the New-stage nudge assigning it. The after-itinerary nudge, the apology and customer messages don't assign. So a seller who reached a customer by phone and never opened WhatsApp from the CRM left an unowned chat, and the Call Now button in the next nudge rang nobody. The webhook's "chat assigned" events undercount, so I mapped ownership from the owner stamp on each message instead, and took the cause and the fix options to the CBO.
- **Accounts keyed on phone numbers.** DoubleTick identifies every member by phone, and its API cannot change a member's name, email or phone. Matching on names once mapped a seller onto a departed namesake's account, and the dialer and DoubleTick held different numbers for the same person. The plan now matches on phone, pins namesakes by hand and prefers the number DoubleTick already has. Later, a seller got pop-ups for chats that were not theirs. A scan of every account found the cause: joiners created outside the scripts with a channel role that sees unassigned chats and cannot make calls. One script moved exactly those accounts after approval.

## How it evolved

- **May to July 2026**: the first flows went into DoubleTick during pilot testing: call routing on the sales number, built by the colleague who administers the account, and chat assignment, built by DoubleTick's account manager. The voice bot started calling new enquiries in May.
- **August 2026**: Maldives and New Zealand moved to DoubleTick. I started a log of vendor issues: team leads who could not see their team's chats, WhatsApp calls that did not ring the seller, groups that needed Meta's verified badge.
- **September 2026**: I traced the old follow-up automation from its source and wrote down its gaps. I built accounts for the whole sales team from the roster through the API, with calling licences, then a training batch and a role migration. I built the missed-call reply bot. The no-response nudge depended on the CRM firing a webhook when a seller logs no response; I raised it, tech built it, and the nudge went live. Operations after-hours, chat assignment and call routing bots went live, and the whole sales team moved to DoubleTick. I agreed a priority list of open issues with the vendor.
- **October 2026**: I measured how each bot fires and how a chat gets its owner, and built a deck on unowned chats for the CBO. A shared issue tracker with the vendor replaced chasing in group chats. The vendor offered its MCP connector.
- **November 2026**: lead confirmation, Quick Plan, the correction form, learning messages and the itinerary and customisation videos went live, built in DoubleTick mostly by the marketing team; the after-hours customisation reply and the issue closure check went live too. I diagnosed the chat-assignment failures, connected DoubleTick's MCP, tested the fix on a separate bot and put it live. I traced a burst of failed template sends, moved the New Zealand team under its new team lead, and wrote the itinerary-open alert proposal.
- **December 2026**: a missed-sends list after a short outage in which every message failed; joiners' channel roles fixed; every seller mapped to the December team leads. I read every bot and template through the MCP for the lead journey review and listed the message fixes for whoever maintains each flow.

## My role

I designed the bot flows: the journeys, what triggers each one, its branches and its messages. Most of them were built in DoubleTick by others: the customer-facing flows by the marketing team, and the routing, operations and support bots by the colleague who administers the account and the vendor's account manager. I built the missed-call reply bot myself, and I diagnosed the chat-assignment bot and fixed it through the MCP. I also ran the DoubleTick side of the sales rollout: accounts for the whole team from the roster through the API, the vendor issue list and its priorities, and the checks that tell us when a bot misbehaves. I connected DoubleTick's MCP so every bot can be read, and changed safely, from Claude and from scripts. And I measured how the bots fire, and found and reported their faults.
