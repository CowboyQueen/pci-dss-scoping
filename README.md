# PCI DSS Scoping and SOC 2 Overlap: Pump Fiction Inc.

I scoped PCI DSS v4.0.1 for a 30-store fuel retailer across three payment channels and found that 33 of 41 key PCI DSS requirements can reuse SOC 2 evidence.

> Pump Fiction Inc. is a fictional company. All systems, data and sites are invented for this project.

This is Project 7 of Get Hired Month from the GRC Engineering Club.

![Store network segments](diagrams/05-store-network-sharing.svg)

## The job

I built this for the Security GRC Analyst role at Euronet. [View the job posting on Workable](https://apply.workable.com/j/EF21EBA22E). The link may expire once the role is filled. The posting asks for audit readiness, evidence for SOC and PCI assessments, and working with technical teams to close control gaps.

The club brief uses a fictional online store. I went with a chain of 30 branded fuel stations instead. Euronet works in card-present payments like ATMs and point-of-sale, and fuel retail is where I did my own PCI DSS work. Pump Fiction also sells gift cards online, so the project still has an e-commerce channel.

Every Pump Fiction store has an ATM that a third party owns and runs. I scoped it out of Pump Fiction's PCI DSS scope only under a stated condition: it runs on its own cellular line with no connection to the store network. Deciding who owns a payment device and what it connects to is the same question Euronet answers for every ATM it places in someone else's store.

## What it proves

I can scope PCI DSS v4.0.1 for a merchant, mark the cardholder data environment and the segmentation boundary, and back up every decision with a reason. I can also pick the right self-assessment questionnaire and show where PCI DSS and SOC 2 can share evidence.

## What I built

Files are numbered in the order I suggest reading them.

| File | What it is |
|---|---|
| `01-scoping-memo.md` | One-page memo to leadership |
| `02-data-flow.md` | Card data flow for all three payment channels, the store network segments, and a scope decision flowchart |
| `03-system-inventory.csv` | 26 systems with the scope and reason for each one |
| `04-pci-soc2-overlap.csv` | 41 key PCI DSS requirements mapped to SOC 2 criteria and shared evidence |
| `05-segmentation.md` | The segmentation boundary and how to test it |
| `06-assessment-path.md` | Merchant level, which SAQ fits each channel, and what P2PE would change |
| `00-company-profile.md` | Background on the company and how it takes cards |
| `diagrams/` | Graphviz DOT source files and SVG exports for every diagram |

Out of the 41 key requirements in the overlap matrix, 33 can reuse SOC 2 evidence. 9 reuse it as is. 24 reuse it with something added, usually a set frequency, a deadline or a narrower CDE scope. The other 8 are PCI only, like segmentation testing, ASV scans and checking card readers for tampering.

My [GRC Evidence Collector](https://github.com/CowboyQueen/grc-evidence-collector) already automates evidence collection from AWS and GitHub. The same approach could gather shared evidence like change records and access settings once for both audits.

## How to read it

Start with the scoping memo. Then look at the diagrams in the data flow file. The inventory has the reason behind every scope decision, and the overlap matrix shows which evidence can be collected once for both audits. The company profile is there if you want background on Pump Fiction.

After editing a diagram, rebuild it with `dot -Tsvg diagrams/01-estate-overview.dot -o diagrams/01-estate-overview.svg`.

## What I would do differently in production

I would verify everything with evidence instead of assumptions. That means firewall rule exports from all 30 stores, a data discovery scan on the POS servers, and talking with store staff about how they actually take payments.

I would also get the AOCs from Big Kahuna and Royale Tech first, since those decide which requirements belong to them. The 3-store segmentation sample would need sign-off from the assessor or acquirer. The overlap matrix covers 41 key requirements, and a full program would map all of them with links to the actual evidence files.

## What I learned

I was surprised by how many systems are in scope without ever touching a card. Entra ID never sees a card number, but it controls who can log in to the POS server. I started asking what could change the security of the card data, not just where the card data goes.

Royale Tech runs the store systems, but Pump Fiction still owns PCI compliance. Outsourcing the work does not outsource the responsibility, so the company is listed as a service provider and its remote access tool is listed again as a connected system.

The ATM taught me the opposite lesson. A payment device sitting inside the store is not automatically in scope. What matters is who owns it and what it connects to, and that decision has to be written down with its condition.

I first marked the cameras and staff computers out of scope because they were segmented. A reviewer pushed back, and they were right. Segmentation only counts once it has been tested, so those devices are out of scope pending a test.

The same review pointed out that P2PE only shrinks scope if every card device is part of the solution, including the outdoor pump readers. Pump readers are unattended devices, and not every P2PE solution covers them.

The overlap matrix showed me how much of the work is shared. A team planning for both audits could collect most of its evidence once.

