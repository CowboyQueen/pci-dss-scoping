# Segmentation: Pump Fiction Inc.

> Pump Fiction Inc. is a fictional company. All systems, data and sites are invented for this project.

## Summary

The store firewall is the only thing keeping cameras, guest Wi-Fi, staff computers and tank gauges out of PCI DSS scope. That segmentation has never been tested. Until a test proves it works, an assessor can treat every store network as part of the cardholder data environment (CDE).

## Store network segments

| Segment | What is on it | Scope | Allowed to reach the CDE |
|---|---|---|---|
| CDE | Pump card readers, PIN pads, registers, POS server, store switches | CDE | Not applicable |
| Cameras | Security cameras and recorder | Out of scope pending test | No |
| Guest Wi-Fi | Customer devices | Out of scope pending test | No |
| Staff | Manager PC and employee PC | Out of scope pending test | No |
| Fuel systems | Tank gauge | Connected-to | No. Can send tank levels to corporate only |

## Traffic the firewall must allow

| From | To | Why |
|---|---|---|
| POS server | Big Kahuna payment network | Card transactions over an encrypted connection |
| Royale Tech remote access tool | CDE systems | Remote support. MFA required |
| Patch and device management tool | CDE systems | Software updates |
| Entra ID | CDE systems | User logins |
| Endpoint protection and log collection | CDE systems | Protection and monitoring |
| POS server | Corporate accounting | Daily sales totals with last four digits only |
| Tank gauge | Corporate fuel inventory | Tank levels |

Everything else into the CDE is denied by default.

## How to test it

PCI DSS Requirement 11.4.5 requires a penetration test of segmentation controls at least once every 12 months and after any change to them. The tester must be qualified and independent of the team that manages the firewall.

1. **Pick sample stores.** Start with 3 of the 30 stores. A sample is only acceptable if the assessor or Big Kahuna agrees to it and every store is confirmed to use the same firewall template, for example by comparing rule exports from all 30.
2. **Test from each out-of-scope segment.** Connect a test laptop to the camera, guest Wi-Fi and staff segments. Try to reach every CDE address with a full port scan and ping sweep.
3. **Test from the fuel systems segment.** Confirm the tank gauge can reach corporate fuel inventory and nothing in the CDE.
4. **Check the allowed rules.** Confirm each rule in the table above exists, is as narrow as possible, and has a business reason on file.
5. **Record the results.** Save scan output, firewall rule exports and screenshots as evidence.

**Pass:** no out-of-scope segment can reach any CDE system on any port.
**Fail:** any connection from an out-of-scope segment reaches the CDE. That segment moves into scope until the rule is fixed and retested.

## Keeping it working

- Review firewall rule sets at least every 6 months (Req 1.2.7)
- Retest segmentation after any firewall or network change
- Royale Tech manages the firewalls, so the responsibility matrix must say who changes rules and who approves them
