# Assessment Path: Pump Fiction Inc.

> Pump Fiction Inc. is a fictional company. All systems, data and sites are invented for this project.

## Summary

Pump Fiction most likely needs **SAQ D for Merchants** for its stores today, and **SAQ A** for online gift cards. P2PE would move the stores to **SAQ P2PE**, which has far fewer requirements. Big Kahuna, as the brand that processes Pump Fiction's cards, has the final say on which validation it accepts.

## Merchant level

Pump Fiction handles about 3 million card transactions a year across all card brands. At that volume it is likely a **Level 2 merchant**, which usually means validating with a self-assessment questionnaire (SAQ) instead of a full onsite assessment. Some card brands expect a Level 2 SAQ to be completed with a QSA or a trained internal assessor. Pump Fiction should confirm its level and requirements with Big Kahuna.

## Which SAQ fits each channel

| Channel | Best fit today | Why |
|---|---|---|
| Pump and in-store | SAQ D for Merchants | Card data travels unencrypted across a store network with a POS server, remote access and other connected systems. Storage after approval is not verified, which rules out the simpler SAQs |
| Online gift cards | SAQ A | All card entry happens on Big Kahuna's hosted page. Pump Fiction's website only controls the link |

**Why not SAQ C?** SAQ C fits merchants with a payment system on an internet-connected network that does not store card data. Pump Fiction might qualify after it confirms the POS server stores nothing after approval. Until then, it cannot claim eligibility.

**Why not SAQ B-IP?** SAQ B-IP is only for standalone payment terminals that connect straight to the processor. Pump Fiction's readers send card data through a POS server.

## What would change with P2PE

If Pump Fiction moved to a PCI-listed point-to-point encryption (P2PE) solution, card data would be encrypted inside the pump readers and PIN pads and only decrypted inside the solution provider's secure decryption environment. The store network, POS server and switches would never see readable card data.

| | Today | With P2PE |
|---|---|---|
| Store SAQ | SAQ D | SAQ P2PE |
| Store network in CDE | Yes | No |
| POS server in CDE | Yes | No |
| Segmentation test needed to shrink scope | Yes | Much less depends on it |

**Conditions for SAQ P2PE:**
- Every card-present device must be part of the validated solution, including the outdoor pump readers. Some solutions do not cover unattended pump devices, so this must be confirmed before choosing one.
- Pump Fiction still keeps a smaller set of requirements, such as inspecting devices for tampering, following the solution's instruction manual, and managing the solution provider.
- Big Kahuna must approve the solution, since it controls the approved POS and pump equipment.
