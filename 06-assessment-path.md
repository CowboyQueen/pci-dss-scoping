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

**Payment page scripts (6.4.3 and 11.6.1)**

We left 6.4.3 and 11.6.1 out of the matrix because the January 2025 SAQ A update removed them and replaced them with an eligibility requirement to confirm the site isn't vulnerable to script attacks. PCI SSC's follow-up FAQ clarified that this criterion applies to embedded iframes rather than pure redirects, and Pump Fiction redirects customers to Big Kahuna's hosted page. Even so, the page with our Buy button is still in scope because if someone tampered with that link or injected a script, they could send customers to a fake checkout page. To prove it's protected, I'd lock down site and DNS changes behind MFA and change approvals, enforce a strict Content Security Policy, and run automated monitoring that alerts if the redirect target or scripts ever change.

**Why not SAQ C?** SAQ C requires an isolated payment application on a single-store LAN with no electronic card storage. Pump Fiction hasn't verified POS server storage, hasn't tested store segmentation, and has an MSP connecting remotely across 30 sites. SAQ D is the honest starting point until they prove segmentation or move every card device to validated P2PE.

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
