# Tracewire Core Engine

![Tracewire console: transaction states, the incident queue and one open case](assets/console.webp)

**An operations console for bank ATM, card and digital-channel teams.**

A customer says the ATM gave no cash but the account was debited. Tracewire puts every message from that transaction into one case. It shows where the transaction failed, the amount, and whether the customer or the bank lost the money.

> This repository is a public showcase. The product source code is private and is not published here.

## The problem

One failed withdrawal leaves records in four systems: the ATM, the middleware, the card switch and core banking. Each keeps its own log and its own clock. To answer a single dispute, someone has to collect those logs and line them up by hand.

## What it does

| Area | What it does |
|---|---|
| Transaction tracing | Joins the messages from each system into one case with a clear status, from settled to "debited, no cash, no reversal". |
| Money at risk | Finds double debits, wrong amounts, short cash with no reversal, and cash paid with no matching debit. Each case shows the exact amount. |
| Instant payments | Flags transfers stuck in pending and transfers that received two different final answers. |
| Channel health | Warns when an issuer starts timing out or an OTP gateway stops delivering. |
| OTP rerouting | Suggests a working gateway, with the expected load and cost, before anyone approves the change. |
| SMS alert complaints | Finds why a customer is not getting SMS alerts, then drafts the customer reply and an internal note. |
| Dispute evidence | Exports a signed evidence pack for the dispute team. |

## One case, start to finish

![An open case: the ATM request, the debit, and 30 seconds with no reply](assets/incident.webp)

The debit reached core banking within a second. The ATM and the switch then waited 30 seconds and timed out, and no reversal followed. The customer lost PKR 25,000. Each finding links to the messages behind it, and the same data always gives the same answer.

## SMS alert complaints

![An SMS alert complaint with the finding, the customer reply and the internal note](assets/sms-complaint.webp)

Here the ATM alerts arrived, but the alerts for money sent and received were never created. The draft tells the customer the fault is on the bank's side.

## Controls

- OTP reroutes and SMS replies need a second person's approval. Nobody can approve their own.
- Card, account, phone and national ID numbers are masked on screen.
- Actions are recorded in an audit trail, and later edits to it can be detected.
- When a data feed goes quiet, Tracewire reports the feed. It does not mark those transactions as failed.

## Testing

In simulated outages, Tracewire flagged an issuer failure within two minutes and a stopped OTP gateway within three. All 136 automated tests pass.

## Status

Ready for a first pilot. So far it has run on synthetic data only, so results on live bank data are not known yet. I'm looking for a bank or payments team to try it on their own cases.

All names, accounts and amounts in the screenshots are made up.

## Contact

For a demo, message me on LinkedIn: **[linkedin.com/in/ehsan-ali-shah](https://www.linkedin.com/in/ehsan-ali-shah)**

## License

Copyright (c) 2026 Ehsan Ali Shah. All rights reserved. See [LICENSE](LICENSE).
