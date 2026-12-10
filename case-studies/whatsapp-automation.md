# WhatsApp bots I designed

One WhatsApp journey for every lead, from the first message to the trip, designed end to end as a single system across the sales and operations numbers: details confirmed in seconds, a first plan before any seller calls, chats and calls routed to the right seller, no-response nudges in the seller's name, the missed-call apology I built, and the operations flows after the sale. Every bot is read, fixed and watched through MCP.

`Status: Live (flows I designed; most built in DoubleTick by the marketing team, the account admin and the vendor's account manager; the missed-call reply bot built by me; sales WhatsApp company-wide since September 2026; bot reading and fixing through DoubleTick's MCP since November 2026)` · `Users: sellers, team leads and managers, operations and support agents, the marketing team that built most customer flows in DoubleTick` · `Stack: DoubleTick Bot Studio, DoubleTick public API and MCP server, CRM and lead-module webhooks, Python, Postgres webhook mirror`

![One WhatsApp journey from the first message to the trip: what the customer receives, the bot logic and every branch behind it, and where each step lands.](../assets/screens/diagram-bot-journey.jpg)
*Diagram of how it works.*
*Diagrams are drawn from the live bot definitions. Names, numbers and phone numbers are left out.*

## The problem

Most of the conversation with a couple happens on WhatsApp. Until mid 2026 sellers chatted from their own phones. After an unanswered call, the system sent the seller a pre-filled link to open and send from a personal number. When I traced that automation from its source code, nothing recorded whether the customer ever got the message.

The company moved customer chats to DoubleTick on company numbers for sales, operations, support and HR. That made three jobs: an account for every seller with the right role, manager and calling licence; bots for the moments when no seller is there; and a way to know what each bot actually did. The last was the hardest: I designed the flows, but most were built in DoubleTick's visual builder by other people, and nothing outside the builder recorded what they did. Failures were quiet: a run counts as "completed" even when its key step failed, so the builder could show zero failures while customers got nothing.

## The design idea: one journey that hands back to the seller

Each bot covers a moment when no seller is there: an enquiry at night, a customer who doesn't pick up, a missed WhatsApp call, an issue on the trip. And each one hands the customer back to their own seller. Nurturing stops the moment a seller sends an itinerary. Nudges go out in the seller's name. Chats and calls ring the lead's owner first. Because a bot nobody can read is a bot nobody can trust, every one of them also had to be readable outside the builder, run by run.

## What it does

### Before a seller has the lead

- **Lead confirmation**: seconds after an enquiry, the customer gets their own details back (destination, dates, travellers, nights) with Looks Perfect and Needs Correction buttons. A lead-form enquiry that confirms gains a point of lead score.
- **Correction form**: Needs Correction opens a short form inside WhatsApp, and a second bot writes the answers back to the lead. It also takes the form the voice bot sends when it can't get through.
- **Quick Plan**: a first itinerary built automatically from the confirmed details and sent as a PDF, before any seller calls. Trips with children, Maldives and Mauritius wait for the seller instead.
- **Learning messages**: up to three over the following day, most with a matching email, from how we rank the destination's places to the plan in the app. They stop the moment a seller sends an itinerary or the lead moves on.
- **Off-hours reply and polite decline**: an enquiry out of hours hears when the team will call. A lead marked not serviceable is told we specialise in couple travel; in practice that reaches mostly solo travellers.
- **The voice bot**: a vendor's bot makes the first call on new enquiries. I read its rules from its own call records and made the dashboards' first-call clocks leave out the tasks it closes, so sellers aren't timed against a bot.

### Beside the seller

- **Intro on allocation**: the seller's name, the planned call time and a Call Now button that rings that seller.
- **Chat assignment**: a chat rings and shows only to its owner. When a customer opens a conversation, a bot asks the lead module for the lead's seller and assigns the chat. DoubleTick's account manager built it; I fixed it through the MCP.
- **No-response nudge**: each time a seller closes a call task as "no response", the customer gets a WhatsApp in that seller's name with a button to call back. The last try closes the lead in the CRM.
- **Call routing**: a WhatsApp call to the sales number rings the chat's owner, then the team lead. An unowned chat is first assigned to the lead's seller.
- **Missed-call apology**: an unanswered WhatsApp call gets an immediate "Sorry, our travel expert couldn't take your call. We'll get back to you shortly." I built this missed-call reply bot myself.
- **Videos at the right stage**: the CEO and a highlight from the couple's own itinerary at Itinerary Sent, the heads of sales and operations in customisation, each pair only while the lead is still at that stage.

### After the sale

- **Operations and HR lines**: new chats go to agents in turn. An operations call rings the chat's owner if online, then their manager, then the team.
- **Out of hours**: one reply with the round-the-clock number for problems on the trip; a customer at customisation who writes at night hears "we'll reach out in the morning", or can ask for a support agent.
- **Closing the loop**: when operations closes an issue, the customer taps resolved or not resolved, and "not resolved" goes to the operations manager. A support chat ends with a Happy, Neutral or Sad rating.

### Read and fix bots through MCP

- **The connection**: DoubleTick's MCP server, connected in November 2026 to my Claude setup and to a small Python client for scripts.
- **Reads**: every active bot's steps, triggers and branches, every template's words, and each run's log down to every API request and condition. A script prints each bot as a numbered step list; the diagrams on this page come from it.
- **Writes behind a preview**: nothing changes until I confirm the preview. On a live bot I used it once, for the chat-assignment fix, after testing the change on a separate bot.

### Watch and review every bot

- **Runs rebuilt from chat logs**: every bot step leaves a system line in the chat, and a collector rebuilds each run (worked, failed, what happened after) from event metadata only, never message text.
- **Failed sends counted directly**: per template in ten-minute buckets, since some failures carry no code. After an outage, a list of the customers whose messages failed, so the team can re-send.
- **Adoption and reply times**: whether sellers actually work in DoubleTick is measured on the [adoption dashboard](channel-adoption.md); reply times and unanswered messages feed the [productivity view](productivity-view.md).
- **Message slips**, found by reading every bot and template word for word through the MCP for the lead journey review, each with a one-line fix for whoever maintains that flow: a learning message no step led to, an email carrying another's body, a branch naming the wrong destination.
- **Two gaps to their owners**: the lead form pre-fills trip length and date, which is why so many customers tap Needs Correction; and replies that arrive before a seller has the lead reach nobody, while a failed learning message is still marked as sent.


### In pictures

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/diagram-bot-lead-confirmation.jpg"><img src="../assets/screens/diagram-bot-lead-confirmation.jpg" alt="Lead confirmation: seconds after an enquiry the couple confirms or corrects its brief, then gets a first itinerary before any seller calls"></a><br><sub>Lead confirmation: seconds after an enquiry the couple confirms or corrects its brief, then gets a first itinerary before any seller calls</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/diagram-bot-follow-ups.jpg"><img src="../assets/screens/diagram-bot-follow-ups.jpg" alt="Follow-ups by stage: timed messages and the seller's no-response nudge, each stopping as soon as the lead moves on"></a><br><sub>Follow-ups by stage: timed messages and the seller's no-response nudge, each stopping as soon as the lead moves on</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/screens/diagram-bot-calls.jpg"><img src="../assets/screens/diagram-bot-calls.jpg" alt="WhatsApp calls ring the chat's owner, then the seller's manager; a missed incoming call gets an apology within seconds"></a><br><sub>WhatsApp calls ring the chat's owner, then the seller's manager; a missed incoming call gets an apology within seconds</sub></td>
<td width="50%" valign="top"><a href="../assets/screens/diagram-bot-chat-assignment.jpg"><img src="../assets/screens/diagram-bot-chat-assignment.jpg" alt="The chat-assignment bot after my fix: a seller check before the assignment, so a reply that comes before allocation waits cleanly"></a><br><sub>The chat-assignment bot after my fix: a seller check before the assignment, so a reply that comes before allocation waits cleanly</sub></td>
</tr>
</table>

*Demo data: names are invented and every number is randomised. Layout, features and logic are real.*

## How it works

- **Numbers.** Separate WhatsApp numbers for sales, operations, support and HR. Phone calls to the sales number go to the cloud dialer; WhatsApp chats and calls go to DoubleTick.
- **Triggers.** Events inside DoubleTick (a conversation opened or closed, an incoming call), and webhooks from the lead module (each new enquiry) and the CRM (a no-response close, a stage reached).
- **Look-ups and memory.** Bots ask the lead module for a lead's stage and seller and call DoubleTick's assign API. They mark what they have sent on the customer, so a trigger that fires twice never sends twice.
- **Data.** Every message and call event lands in a Postgres mirror that tech runs, in IST wall-clock time without a zone, so every comparison with another source converts both sides first.
- **Guard rails.** The account scripts change an existing account only if its phone is on that run's list, and never delete. MCP writes need a preview and my confirmation, and every live change has a rollback written down before the save.

## Hard parts

- **A bot that failed quietly most of the time.** The vendor said our API "returns null" in the chat-assignment bot. A week of chat system logs showed most runs failing, but the API was right: customers tapped the confirmation buttons seconds after the form, opening a conversation before the lead had a seller. The bot called the assign step with an empty seller and left the chat unowned, while the builder showed no failed runs. I matched each failed run to the CRM's allocation time and built the fix on a separate bot through the MCP: a "seller found?" check that stops cleanly and lets the CRM's allocation sync assign the chat later. The live bot got the same two steps with its trigger untouched, and the following live runs showed no failed assignments.
- **Editing a live flow through a tool that hides things.** The MCP can't use the response of an existing API step, and sending values to an existing step replaces all of them, so the fix added new steps instead of patching old ones. Webhook triggers built in the web builder show no link in a read. I learned each quirk on the test bot, not the live one.
- **Failure counts that mean the opposite.** One afternoon two learning messages failed with Meta's catch-all error for over an hour, while the bot's failure count stayed at zero and marked those leads as sent. The reverse happens too: the after-hours bot and my own apology bot log "failed" runs for events they were never meant to act on, and once that noise reached a team mail. Now I count failures from the chat list and open a sample of runs before reporting one.
- **Who owns a chat.** Ownership comes from only two places: a seller opening WhatsApp from the CRM, or the New-stage nudge. So a seller who reached a customer by phone and never opened WhatsApp from the CRM left an unowned chat, and the following nudge's Call Now button rang nobody. I mapped ownership from the owner stamp on each message, since the webhook's assignment events undercount, and took the cause and the options to the CBO.
- **Accounts keyed on phone numbers.** DoubleTick identifies members by phone, and its API can't change a member's name, email or phone. Matching on names once mapped a seller onto a departed namesake's account, so provisioning now matches on phone and pins namesakes by hand. Later a seller saw chats that weren't theirs; a scan of every account traced it to joiners created outside the scripts with the wrong channel role, and one approved script moved exactly those.

## How it evolved

- **May to July 2026**: the first routing and assignment flows went in during the pilot; the voice bot started calling new enquiries in May.
- **August 2026**: Maldives and New Zealand moved to DoubleTick, and I started a log of vendor issues.
- **September 2026**: accounts for the whole sales team from the roster through the API; the missed-call reply bot; the no-response nudge, once tech built the CRM webhook I asked for; the whole sales team on DoubleTick.
- **October 2026**: how bots fire and chats get owners measured, with a deck on unowned chats for the CBO.
- **November 2026**: confirmation, Quick Plan, learning messages and the videos went live; I connected DoubleTick's MCP and fixed the chat-assignment bot through it.
- **December 2026**: a missed-sends list after a short outage, joiners' roles fixed, and the full journey review read through the MCP.

## My role

I designed the bot flows end to end: the journeys, their triggers, branches and messages. Most were built in DoubleTick by others: the customer-facing flows by the marketing team, the routing, operations and support bots by the colleague who administers the account and the vendor's account manager. I built the missed-call reply bot myself, and diagnosed and fixed the chat-assignment bot through the MCP. I ran the DoubleTick side of the sales rollout, connected DoubleTick's MCP so every bot can be read, and safely changed, from Claude and from scripts, and built the checks that tell us when a bot misbehaves.
