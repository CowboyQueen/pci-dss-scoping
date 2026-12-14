# Company Profile: Pump Fiction Inc.

> Pump Fiction Inc. is a fictional company. All systems, data and sites are invented for this project.

## Who they are

Pump Fiction Inc. runs 30 fuel and convenience stores across the southeastern US. Every site is branded as Big Kahuna Petroleum, a fictional major oil brand. Pump Fiction owns and operates the stores, and Big Kahuna supplies the fuel, the brand and the payment network.

The company has about 350 employees. Most work in the stores, and about 30 work at the corporate office.

## How cards are taken

Pump Fiction takes card payments in three ways:

- **At the pump:** each store has 6 fuel dispensers with built-in card readers, so customers can pay without coming inside
- **In-store:** each store has 2 POS registers with PIN pads for fuel, snacks and other items
- **Online gift cards:** customers can buy Pump Fiction gift cards on the company website

The stores handle about 3 million card transactions a year.

## How payments are processed

Big Kahuna's payment network processes every card transaction. As a branded dealer, Pump Fiction must use POS and pump equipment that Big Kahuna has approved.

At each store, the pump card readers and the PIN pads send card data to a POS server in the back office. **Card data travels unencrypted on the store network** between the card readers and the POS server. The POS server then sends each transaction to Big Kahuna's network over an encrypted connection.

Pump Fiction believes the POS server does not keep full card numbers after a sale is approved. This has not been verified.

Online gift card sales use a payment page hosted by Big Kahuna. Customers click Buy on Pump Fiction's website and are sent to Big Kahuna's page to enter their card details. Pump Fiction's website never receives card data. However, the website controls the link that sends customers to the payment page.

## How IT is run

IT is split between a small internal team and a managed service provider.

**Pump Fiction IT,** 4 people at the corporate office:
- IT manager
- 2 help desk and systems administrators
- 1 security and compliance analyst who owns the PCI DSS program

The internal team runs corporate systems in Microsoft Azure and Microsoft 365, including email, accounting and fuel inventory, and the help desk for corporate staff. Sales and dispute reports that reach corporate show only the last four digits of card numbers.

**Royale Tech Solutions,** a fictional MSP, supports the store systems remotely:
- POS registers and POS servers
- Store networks, switches and firewalls
- Pump connections to the POS

Royale Tech connects to stores through a remote access tool. Royale Tech must use multi-factor authentication for all remote access. Pump Fiction remains responsible for PCI DSS compliance, even for work the MSP performs.

At each store, the firewall separates the card systems from everything else. Security cameras, guest Wi-Fi, the manager PC and the employee PC sit on separate networks, and the store manager PC has no access to POS back-office reports. Tank gauges sit on their own network and can only send tank levels to corporate. This segmentation has not yet been tested. An ATM at each store is owned and run by a separate third party on its own cellular line, with no connection to the store network.

