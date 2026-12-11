# Call quality: find the failure before blaming the seller

A seller says customers cannot hear them, or that calls keep dropping. A call marked “Answered” cannot settle that question. I built an investigation that follows the two call legs, the recording and the next attempt, so sales leaders and the dialer vendor can investigate the same evidence.

**My role:** analytical design, data preparation and diagnostic tooling for the Ozonetel call-quality investigation. **For:** sales leaders, sales operations and the telephony vendor.

## The problem

A cloud-dialer call connects the seller first and then the customer. Failure before the customer is dialled, a customer-side network error, a short pickup and an interrupted conversation are different events. Recording audio can also be incomplete without proving what either person heard live. Combining them into one “failed call” number obscures who can fix the problem.

## How I investigated it

1. **Reconstruct the call correctly.** Join call identifiers, seller/customer legs, start and end times, talk duration and status fields. For manual calls, the dialled number is the seller leg and the caller field identifies the customer; reversing those fields corrupts the matching.
2. **Compare like with like.** Compare each day over the same hours, with separate denominators for attempts, customers actually dialled and answered conversations. Allow a complete observation window before looking for a callback.
3. **Separate the failure modes.** Report seller-leg failures, customer-side network errors, pickup rate, very short pickups and conversations followed by an immediate redial separately.
4. **Follow the next attempt across channels.** Match the same seller and customer across Ozonetel and WhatsApp calls. A redial within three minutes is an investigation signal, not proof that the first call dropped.
5. **Check the audio and trace.** For selected cases, compare call-detail hangup information with the last audible speech on each recording channel and the transcript. Recording-channel labels and silence require interpretation; neither automatically proves a live network failure.
6. **Prepare evidence for escalation.** Assemble the relevant call identifiers and timing for the vendor, keeping customer conversation content out of the escalation material where it is not needed.

## What the work enables

| User | Decision supported |
| --- | --- |
| Business head / team lead | Distinguish a possible dialer problem from a follow-up question before coaching a seller. |
| Sales operations | Identify which failure mode and period need investigation, rather than treating all short calls alike. |
| Telephony vendor | Investigate a bounded set of calls with identifiers, timing and trace context. |
| Analyst | Reproduce comparisons using the same time window and the same call definitions. |

## Implementation

The investigation uses Postgres extracts, Python/pandas and local parquet snapshots. Historical extracts are split into bounded date ranges; later daily pulls replace the selected day and deduplicate call identifiers. Diagnostic steps work from the saved extracts rather than querying the database for every chart or case.

The supporting implementation includes `queries/ozonetel_audio_2026_12/pull.py`, `today_pull.py`, `trace_pull.py`, `today_check.py`, `tail_check.py` and `trace_cases.py`. These working-tree paths identify the source; private recordings, transcripts, customer numbers and vendor case records are not included in this portfolio.

## Related operating product

![Cloud-dialer adoption dashboard, shown with demo data](../assets/screens/adoption-ozonetel.jpg)

*The existing dialer-adoption dashboard provides operating context. This image is not an output of the audio investigation and does not establish a call-quality result. Names and figures use the portfolio’s demo data.*

[Dialer rollout and adoption](channel-adoption.md) · [Seller productivity and response](productivity-view.md) · [Research studies](research.md)

## What I can claim

The delivered work is a reproducible diagnostic workflow and an evidence path for vendor investigation. An immediate redial is a proxy; missing recording audio is not conclusive evidence of what happened live. Historical own-phone coverage also ends before the later dialer comparison period, so it cannot support a clean contemporaneous comparison. I do not claim a measured reduction in dropped calls or recovered revenue without a separate outcome study.

[All case studies](README.md) · [Back to the portfolio](../README.md)
