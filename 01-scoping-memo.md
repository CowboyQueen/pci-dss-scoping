# PCI DSS Scoping Memo: Pump Fiction Inc.

> Pump Fiction Inc. is a fictional company. All systems, data and sites are invented for this project.

**To:** CEO and CFO
**From:** Security and Compliance Analyst, Pump Fiction IT
**Date:** December 14, 2026
**Standard:** PCI DSS v4.0.1

## Bottom line

Card data travels unencrypted across the network in all 30 stores, so every store is part of our PCI DSS scope. That scope stays as small as it is only because a store firewall keeps cameras, guest Wi-Fi and staff computers apart from the card systems, and that separation has never been tested. My top recommendation is to move to point-to-point encryption, which would shrink our store scope sharply.

**Decision needed:** approve budget for an outside segmentation test, and authorize IT to open the point-to-point encryption discussion with Big Kahuna.

## Why it matters

A card breach at our stores could bring card brand fines passed through by Big Kahuna, the cost of a forensic investigation and reissued cards, and a breach of our dealer agreement, which requires us to stay PCI DSS compliant.

## What is in scope

I reviewed 26 systems and sorted each one by how it relates to card data. The full list with a reason for every decision is in `03-system-inventory.csv`.

| Category | Count | Examples |
|---|---|---|
| Cardholder data environment | 7 | 180 pump readers, 60 registers, 60 PIN pads, 30 POS servers, store switches and firewalls |
| Connected-to or security-impacting | 9 | Royale Tech's remote access tool, Entra ID, endpoint protection, accounting, website |
| Third-party service providers | 4 | Big Kahuna payment network and payment page, Royale Tech as a company |
| Out of scope once segmentation is tested | 4 | Cameras, guest Wi-Fi, manager and employee PCs |
| Out of scope under stated conditions | 2 | ATM, if it has no store network connection. Corporate email, if reports and dispute documents never carry full card numbers |

Royale Tech appears twice on purpose. The company is a service provider we must oversee, and its remote access tool is a separate system that can reach our card systems.

Today the stores most likely need **SAQ D**, the longest self-assessment, and online gift cards need **SAQ A**, the shortest.

## The three biggest risks

1. **Untested segmentation.** If the firewall lets any camera or staff computer reach the card systems, those devices fall into scope across all 30 stores.
2. **Possible stored card data.** We believe the POS servers delete card data after a sale is approved, but nobody has checked. Keeping card numbers raises our risk and our requirements. Keeping full magnetic stripe data or PIN data after approval is prohibited outright, and would be a serious finding on its own.
3. **Outside access to card systems.** Royale Tech can reach every POS server remotely. We need proof that its access uses multi-factor authentication, plus a written agreement on which PCI requirements Royale Tech covers.

## Recommendation: point-to-point encryption

With a validated point-to-point encryption solution, card data is encrypted inside the pump reader and PIN pad and only decrypted inside the solution provider's secure decryption environment. Our store network and POS servers would never see a readable card number.

| | Today | With P2PE |
|---|---|---|
| Store self-assessment | SAQ D | SAQ P2PE |
| Store network and POS servers in scope | Yes | No |
| Impact of a store network breach | Readable card data exposed | Encrypted data only |

Two conditions apply. Every card device must be part of the validated solution, including the outdoor pump readers, or SAQ P2PE does not apply. And we would still have a smaller set of requirements to meet, such as protecting the devices from tampering and managing the solution provider. Big Kahuna controls our approved equipment, so the first step is asking which validated solutions it supports and at what cost.

## Next steps

| Action | Owner | Due | Requirement |
|---|---|---|---|
| Scan POS servers for stored card numbers, magnetic stripe data and PIN data | Security and Compliance with Royale Tech | January 15, 2027 | 3.2.1 and 3.3.1 |
| Confirm MFA on all Royale Tech remote access | IT Manager | January 15, 2027 | 8.4.3 |
| Confirm all 30 stores use the same firewall template, and agree the 3-store sample with our assessor or Big Kahuna | Security and Compliance | January 15, 2027 | 11.4.5 |
| Run a segmentation penetration test at the sample stores, and retest after any firewall change | Security and Compliance with an outside tester | January 29, 2027 | 11.4.5 |
| Collect Royale Tech's AOC and sign a responsibility matrix | IT Manager | January 31, 2027 | 12.8 |
| Collect Big Kahuna's AOC and confirm our merchant level and required SAQ | Security and Compliance | January 31, 2027 | 12.8 |
| Request validated P2PE options and pricing from Big Kahuna | IT Manager | February 26, 2027 | Not applicable |
