# Tracewire Core Engine

![Tracewire console: transaction states, the incident queue and one open case](assets/console.webp)

**An operations console for bank ATM, card and digital-channel teams.**

A customer says the ATM gave no cash but the account was debited. Tracewire puts every message from that transaction into one case, shows where it broke, and says how much money is at stake and who is short: the customer or the bank.

> This repository is a public showcase. The product source code is private and is not published here.

## The problem

One failed withdrawal leaves records in several systems: the ATM, the middleware, the card switch and core banking. Each keeps its own log and its own clock. To answer a single dispute, someone has to collect those logs and line them up by hand.

## Why it is different

- **It solves an expensive, everyday problem.** The answer to one failed withdrawal is split across four systems. Tracewire joins the records and shows where it broke, the exact amount, and who is short.
- **It tells similar failures apart.** A double debit, short cash, a late reversal and a missing reversal each need a different fix, so each gets its own status.
- **Every result has proof.** Each finding links to the messages it came from.
- **It has the controls a bank expects.** One person raises a change and another approves it, customer data is masked, and later edits to the audit trail can be detected.

### Why there is no AI in the money decisions

I kept AI out of the money decisions on purpose. A bank has to prove every result, so each one comes from fixed rules and links to its evidence. The same data always gives the same answer.

## What it does

| Area | What it does |
|---|---|
| Transaction tracing | Joins the messages from each system into one case with a clear status, from settled to "debited, no cash, no reversal". |
| Money at risk | Finds double debits, wrong amounts, short cash with no reversal, and cash paid with no matching debit. Each case shows the exact amount. |
| Instant payments | Flags transfers stuck in pending and transfers that received two different final answers. |
| Channel health | Warns when an issuer starts timing out or an OTP gateway stops delivering. |
| OTP rerouting | Suggests a working gateway, with the expected load and cost, before anyone approves the change. |
| SMS alert complaints | Checks why a customer is not getting SMS alerts, then drafts the customer reply and the internal note. |
| Dispute evidence | Exports a signed evidence pack for the dispute team. |

## One case, start to finish

![An open case: the ATM request, the debit, and 30 seconds with no reply](assets/incident.webp)

The debit reached core banking within a second. The ATM and the switch then waited 30 seconds and timed out, and no reversal followed. The customer is short PKR 25,000. Each finding links to the messages behind it.

## SMS alert complaints

![An SMS alert complaint with the finding, the customer reply and the internal note](assets/sms-complaint.webp)

Here the ATM alerts arrived, but the alerts for money sent and received were never created. The draft says plainly that the fault is on the bank's side, so the customer is not told to go and check their phone.

## Controls

- Nobody can approve their own change.
- Card, account, phone and national ID numbers are masked on screen.
- Every action goes into the audit trail.
- When a data feed goes quiet, Tracewire reports the feed. It does not mark those transactions as failed.

## Testing

- 136 automated tests passing.
- In simulated outages, an issuer failure was flagged within two minutes and a stopped OTP gateway within three.

## Status

Working product, tested on synthetic data only. No bank uses it yet, and results on live bank data have not been measured. I am looking for a bank or payments team to try it on their own scenarios.

All names, accounts and amounts in the screenshots are made up.

## Contact

For a demo, message me on LinkedIn: **[linkedin.com/in/ehsan-ali-shah](https://www.linkedin.com/in/ehsan-ali-shah)**

## License

Copyright (c) 2026 Ehsan Ali Shah. All rights reserved. See [LICENSE](LICENSE).
