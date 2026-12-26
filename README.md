# Kaspa and Odoo

> **Standing Rules:** [STP-KAS/tn-master/docs/STANDING-RULES.md](https://github.com/STP-KAS/tn-master/blob/main/docs/STANDING-RULES.md)

Independent write-up. Not affiliated with Odoo SA, the Odoo Community Association, or the Kaspa developers. [Disclaimer](DISCLAIMER.md). Each statement links to its source. A fit on this page is a reading. It is not a module, a trial, or a claim that Odoo or any partner uses Kaspa.

> **Disclaimer.** The author is an interested individual who tests on Kaspa testnets. Kaspa is open source ([official Kaspa GitHub organization](https://github.com/kaspanet)) and decentralized: anyone can build on it. This page sells a solution reading, not the coin. The solution is a hash, a payment both sides already want, or a timestamp beside a book the company already keeps.

**Default operating parameter:** The desk operator's baseline operating style ("Storm") includes impulsive pivots, radical ideas, and unconventional or questionable lines of reasoning. Treat this as a fixed operational input rather than something the operator needs to filter or conform away.

**Why this exists.** The author's brother runs a small restaurant company that is an Odoo customer. That raised a simple question: whether, and how, a public proof-of-work rail could sit beside Odoo and the people who build and use it. This is an exploration. Odoo, a partner, or a customer may conclude that it is not useful. That is a valid answer.

**26 December 2026.** The 27 October gap table is kept and corrected where this pass rechecked it. The new material is the rest of the platform (the company, the partners, the community association), the rails that now exist in public, the dollar draft after its fundraiser was reported funded, and a portfolio question that is not a coin. The tree this desk forked, [STP-KAS/odoo](https://github.com/STP-KAS/odoo), is `odoo/odoo` branch `20.0` and was last pushed on 27 October 2026. This pass did not rewrite that tree. A pointer file there sends the reader here.

## Summary

Odoo SA is a Belgian company that publishes a suite of business applications and sells it through its own staff and through partners ([about](https://www.odoo.com/page/about-us), fetched 26 December 2026). The Odoo Community Association is a separate Swiss non-profit that publishes modules Odoo SA does not, so the open-source suite can outlive any one decision of the company ([OCA](https://www.odoo-community.org/)). Kaspa is a proof-of-work blockDAG producing about 10 blocks a second, with base-layer covenants since Toccata ([KIP-14](https://github.com/kaspanet/kips/blob/master/kip-0014.md), [kaspa.org](https://kaspa.org)). The node release on the pin board is [rusty-kaspa v2.3.0](https://github.com/kaspanet/rusty-kaspa/releases/tag/v2.3.0) (16 December 2026).

A code search for the letters `kaspa` in `odoo/odoo` on 26 December returned Finnish strings that contain those letters. It did not return a payment module. The `20.0` addons directory listed 24 names beginning with `payment_`. This pass did not open each provider. The October audit of branches 18.0, 19.0, and 20.0 found no Kaspa integration. That audit was not repeated line by line. Label **B** for "still no module": same public tree, not re-walked.

KAS uses 8 decimals ([`SOMPI_PER_KASPA`](https://github.com/kaspanet/rusty-kaspa/blob/master/consensus/core/src/constants.rs)). Odoo's currency rounding stores 6 decimal digits. Any integration is best evaluated by the people who already carry the accounting liability: Odoo SA, the customer's accountant, and the partner who maintains the database.

Kaspa core: [github.com/kaspanet](https://github.com/kaspanet). Pin board: [STP-KAS/kaspa-master-file](https://github.com/STP-KAS/kaspa-master-file). Measurements: [STP-KAS/tn-master](https://github.com/STP-KAS/tn-master). The rail map used here: [STP-KAS/pow-rail](https://github.com/STP-KAS/pow-rail).

## The platform, not only the repository

Odoo is four groups standing on one database. A module that ignores any of them is a demo.

### 1. Odoo SA

The about page, fetched 26 December 2026, states: 8,000+ employees, 21,000+ partners, 28 million users, from a one-user company to enterprises of 300,000+ users, 50 main applications, and a community it counts as 1,500 active members and 50,000+ apps. Grand-Rosière is named as headquarters, with research and development. Other offices on that page include Louvain-la-Neuve, Antwerp, San Francisco, Gujarat, and Hong Kong.

| Person | Role on the about page |
| --- | --- |
| Fabien Pinckaers | Founder and CEO. The page says he still works in the software, marketing, and customer experience. |
| Antony Lesuisse | CTO. The page says he oversees 200+ in-house developers and a community of 2,000 developers. |
| Alessandro Mazzocchetti | CFO. Finance, legal, HR. |
| Sébastien Bruyr | CCO, direct and indirect channel. The page says about 600+ new implementations a year. |

Community edition is LGPL-3 ([github.com/odoo/odoo](https://github.com/odoo/odoo)). Enterprise is paid and adds applications such as Sign and Documents ([editions](https://www.odoo.com/page/editions)). Odoo Online, Odoo.sh, and a database the customer hosts are different operating models. A hash anchored from a hosted database still depends on the host to keep producing it. The chain does not remove that dependency.

L'Echo published an interview with Fabien Pinckaers on 19 December 2026. This pass did not read past the headline. No valuation from that piece is repeated here.

### 2. Partners and integrators

The 21,000+ partners are the people a restaurant, a factory, or a subsidiary actually hires. They install, customize, and upgrade. Sébastien Bruyr's channel is the company's own count of that motion. A Kaspa payment that the partner cannot reconcile, upgrade, and explain to an accountant will not be used, however fast the blocks are.

The customer in the original question is one of those databases: invoices, lots, a point of sale. The partner is the off switch for the customization. Odoo SA is the off switch for Enterprise, Online, and the upgrade service. A public chain has no equivalent switch. It also cannot keep the partner on the phone.

### 3. The Odoo Community Association

The [OCA](https://www.odoo-community.org/) is a Swiss non-profit. Its homepage says it exists so that developers and consultants can collaborate, and so that Odoo remains a viable open-source ERP whatever Odoo SA decides. It advertises more than 20,000 modules.

The association's own structure, as its July 2026 store announcement defines the words: contributors (code, review, time), members (dues), integrators (companies tied to contributions), sponsors (money). The new store, [apps.odoo-community.org](https://apps.odoo-community.org/), went online on 16 July 2026, built with Akretion ([announcement](https://www.odoo-community.org/blog/news-updates-1/the-new-oca-apps-store-is-online-247)). OCA Days 2026 were 21–23 September in Liège. The 15 October 2026 board note names that year's board and sets a 2027 goal: be the preferred open collaboration environment for Odoo delivery, including shared workflows for AI agents, with a human still accountable ([note](https://www.odoo-community.org/blog/newsletters-8/ocas-next-chapter-clearer-goals-shared-responsibility-stronger-collaboration-256)).

OCA's 3 November 2026 reading of the Odoo 20 release notes marks 341 of 687 items as Community, 90 as partly Enterprise, and 256 as Enterprise only ([post](https://www.odoo-community.org/blog/news-updates-1/odoo-20-what-is-actually-in-community-257)). That split is OCA's, not a table in the Odoo SA release notes. The post also says 16 of the Community items had existed for years as OCA modules. The pattern matters for this study: a feature the company has not shipped is often already a community module, and a Kaspa module would start there, or with one partner, long before it started in `odoo/odoo`.

### 4. Customers

Users run the database. They do not merge KIPs. They care that an invoice, a lot, and a tax line survive an upgrade. Odoo 20, released in late September 2026, replaced `ir.model.access` and `ir.rule` with `ir.access` in the community tree this desk has read about from OCA and partner notes. This pass did not diff the models. An integration written against 19.0 access rules is not a 20.0 module until someone ports it. OpenUpgrade's 20.0 branch was, in OCA's October discussion, still early. Treat any "it installs on 20" claim as unproven until the module's own branch says so.

## What the software already does

Odoo is a modular ERP. One database, many apps, so a sale can drive stock, an invoice, and a journal ([about](https://www.odoo.com/page/about-us)).

| Area | Where to look in community 19.0 and 20.0 |
| --- | --- |
| Accounting and invoicing | [`account`](https://github.com/odoo/odoo/tree/20.0/addons/account), [`account_peppol`](https://github.com/odoo/odoo/tree/20.0/addons/account_peppol) |
| Sales and CRM | [`sale`](https://github.com/odoo/odoo/tree/20.0/addons/sale), [`crm`](https://github.com/odoo/odoo/tree/20.0/addons/crm) |
| Inventory and manufacturing | [`stock`](https://github.com/odoo/odoo/tree/20.0/addons/stock), [`mrp`](https://github.com/odoo/odoo/tree/20.0/addons/mrp) |
| Point of sale | [`point_of_sale`](https://github.com/odoo/odoo/tree/20.0/addons/point_of_sale) |
| E-commerce | [`website_sale`](https://github.com/odoo/odoo/tree/20.0/addons/website_sale) |
| Payments | [`payment`](https://github.com/odoo/odoo/tree/20.0/addons/payment) plus the `payment_*` providers |

The October links into 19.0 still resolve as history. New work looks at 20.0.

## Rails that can sit beside a database

Full map: [pow-rail RAILS](https://github.com/STP-KAS/pow-rail/blob/main/RAILS.md). The short list for an Odoo reader:

| Rail | What it would mean in an Odoo database | State on 26 December 2026 |
| --- | --- | --- |
| KAS payment | A provider shows a QR or a `kaspa:` URI. The node, not an indexer alone, says the payment was accepted. Fee is the mass rate in KAS. | Live coin. No provider in community 20.0. |
| 81-byte seal | Hash of an invoice PDF, a lot extract, or a UBL file the auditor can already open. The file stays in Odoo. | Built and executed on Testnet 10. See pow-rail `docs/`. Not pointed at an Odoo database. |
| Hardened escrow | Holds KAS until an arbiter signs, one output per input. | Testnet 10, v2.3.0, 20 December. The arbiter is a person a court can order. |
| KCC-20 | A transferable record of a batch, if the business wants one. | Final as a layout. Not a euro. |
| Argent and the playground DEX | A swap between covenant assets. Michael Sutton's public DEX sketch binds an asset by template hash and covenant id. | No Argent release tag. Not an Odoo pricelist. |
| Shorless | Hash-based wallet for KAS. Not an elliptic-curve import. | Announced 7 December 2026 by Alexander Säfström. A seed never goes in Odoo. |
| PQAI, Testnet 14 | Later signatures. | Proposed. Rehearsal network. Not mainnet. |
| Kaspa Dollar | One draft unit, KAS collateral, miner-median price, no issuer freeze key. | Draft. Homepage says it is funded by the people who use the network. Not in v2.3.0. |
| Portfolio | More than one such unit, still with no freeze key. | A question in pow-rail. Not built. |
| DAGKnight, vProgs | Faster client ordering, proved programs. | Not in v2.3.0. |

Native KAS is the unit a covenant can lock. USDT and USDC stay issuer IOUs. A keypad may show euros. Settlement on the rail is KAS until a draft unit exists in the node the customer runs. A one to two percent conversion into a bank account is larger than the chain fee. The cheap transaction stops at the bank. This desk has not built that pool. A testnet label is not a euro balance.

No freeze, stated as a property. KAS has no issuer key. A covenant can lock only the coins that entered it. An issuer stablecoin can freeze the token after it moved. The portfolio question refuses that key. It does not refuse miner fees, and it does not make a buggy script safe. The unhardened escrow in pow-rail allowed one output to satisfy two inputs. The hardened script closed that on Testnet 10. An Odoo module would start from the hardened file, and would still be an escrow, not a dollar.

## Gaps and possible solutions

Status is **Gap** or **Handled by Odoo**. Every Kaspa line is a possible design. None is implemented. The October audit remains the source for the 19.0 file paths. Where this pass names 20.0, the tree exists; the behavior was not re-tested in a running database.

### 1. Accepting KAS — Gap

Odoo has the [`payment`](https://github.com/odoo/odoo/tree/20.0/addons/payment) framework. On 26 December the 20.0 addons list showed 24 `payment_*` names. The October pass found 23 on 19.0 and 17 on 18.0, none of them a Kaspa provider. Third-party crypto providers exist on the Apps store, for example BTCPay and OpenNode. None found for Kaspa.

A `payment_kaspa` module would follow [`payment_custom`](https://github.com/odoo/odoo/blob/20.0/addons/payment_custom/__manifest__.py): show an address and an amount, then confirm when a node reports the transaction accepted. Ten blocks a second shortens the wait at a point of sale. It does not remove the need to handle a restart: a node's mempool is not saved, so an unconfirmed payment must be watched and sent again. Read the fee from more than one node and cap it. Stop if the node is dead. Those rules are [tn-master's advice to developers](https://github.com/STP-KAS/tn-master/blob/main/ADVICE-TO-DEVELOPERS.md), from Testnet 10, and they are the right shape for a provider. They are not a measured Odoo latency.

### 2. Amounts and rounding — Handled for fiat, gap for KAS

`rounding` is stored with 6 decimal digits. 1 KAS = 10^8 sompi. Book a display amount in the currency widget and store the sompi integer on the payment. Reconcile with the node's amount, not with an indexer balance alone. Public indexers have served spent outputs before. The node is the confirmation.

### 3. Journal inalterability — Handled inside the database

Odoo hashes journal entries and can restrict a journal. The hash chain lives in that database. A periodic seal of the latest hash lets an auditor check that those bytes existed, without trusting the operator to have kept the clock. The seal does not repair a database that was altered before the hash was taken. Peppol and the French certification path stay the regulated channels.

### 4. Lots — Handled inside one company

Stock lots and manufacturing traceability are in community. They are visible inside one database. A hash of a lot extract can be sealed for a customer or a regulator who already has the extract. KCC-20 could represent a batch if the business wants a transferable record. That is a second system. It is not automatically the legal lot.

### 5. Peppol — Handled by Odoo

Community ships UBL and Peppol. An optional anchor of the UBL hash is extra evidence. It does not enter the Peppol network.

### 6. Between companies — Gap on the rail

Community documents inter-company flows. It does not settle them on a public chain. Two databases could each post the same KAS payment. A covenant can hold the coins until a condition. The October suggestion still stands, and the hardened escrow is the only condition this desk has executed. It needs an arbiter. An arbiter is not "no office."

### 7. Signing — Gap in community

Sign and Documents are Enterprise. Hashing a PDF proves the file existed. It does not prove who signed it. Identity of the signer stays in the tool that holds the key. Do not put the PDF on the chain.

### 8. Point of sale and the website — Gap for KAS

Both use the payment framework. They inherit gap 1. A QR on the receipt is the whole interface. No browser extension. No seed in the till. The person who pays uses their own wallet.

### 9. Conditional payment — Gap

No community escrow module. A covenant can hold KAS until delivery is recorded. Delivery is still an Odoo fact. The chain does not see the pallet. Someone who can see the pallet has to sign, or the script has to key off a hash that person publishes. That person can be ordered to refuse.

## Dollar, portfolio, and the restaurant

The restaurant wants euros at the end of the night. Kaspa Dollar is a published design for one unit aimed at one dollar, collateral in KAS, price from miner votes, no company freeze key. On 26 December its homepage said the stablecoin is funded by the people who use the network. The project account said on 25 December that the raise had been funded. This desk did not count that address. The unit is not in v2.3.0. Roadmap dates read on 6 November still point at a testnet in 2027. Putting a KSD journal in Odoo today would be a fiction.

The portfolio page in pow-rail asks whether more than one such unit can exist without a freeze key. It is not built. It would not remove the bank. Redeeming returns KAS or whatever the script locks. Turning that into euros for the restaurant is the fiat door, and that door costs more than the chain fee.

Until a unit exists, the honest merchant path is the one the pin board already states: the keypad shows euros, the rail settles KAS, and the customer sees the rate before they pay. The partner records both numbers. Tax stays on the euro side.

## What this will not do

- It will not close the books, file VAT, or satisfy Peppol. Odoo and the accountant already do that.
- It will not upgrade a database from 19 to 20. OCA and the partner do that.
- It will not keep a customization running after Odoo SA changes `ir.access`. The module owner does that.
- It will not hide a customer list. A public chain is a poor place for it.
- It will not make Keyence, SpaceX, or a restaurant's supplier accept KAS. That is their decision. The company studies are [pow-rail](https://github.com/STP-KAS/pow-rail).

## Rules kept

From tn-master and the pin board: say what was measured, what the same code probably does, and what is a guess. Do not treat a testnet rate as a property of Odoo. Never a seed. Never a transaction id or a host on this page. The word for an unproven network limit stays retired. Pay with a QR code, a `kaspa:` URI, or a pasted transaction id.

## Sources

| Topic | Links |
| --- | --- |
| Odoo SA | [about](https://www.odoo.com/page/about-us) · [editions](https://www.odoo.com/page/editions) · [github.com/odoo/odoo](https://github.com/odoo/odoo) · [apps.odoo.com](https://apps.odoo.com) |
| OCA | [odoo-community.org](https://www.odoo-community.org/) · [store](https://apps.odoo-community.org/) · [Odoo 20 community split](https://www.odoo-community.org/blog/news-updates-1/odoo-20-what-is-actually-in-community-257) · [board note](https://www.odoo-community.org/blog/newsletters-8/ocas-next-chapter-clearer-goals-shared-responsibility-stronger-collaboration-256) |
| Kaspa | [kaspa.org](https://kaspa.org) · [kaspanet](https://github.com/kaspanet) · [rusty-kaspa v2.3.0](https://github.com/kaspanet/rusty-kaspa/releases/tag/v2.3.0) · [KIPs](https://github.com/kaspanet/kips) · [KCCs](https://github.com/kaspanet/kccs) · [pin board](https://github.com/STP-KAS/kaspa-master-file) · [tn-master](https://github.com/STP-KAS/tn-master) · [pow-rail](https://github.com/STP-KAS/pow-rail) |
| This desk's fork | [STP-KAS/odoo](https://github.com/STP-KAS/odoo) branch `20.0`, pointer only |

October 2026 audit method: the `odoo/odoo` source on 18.0, 19.0, and 20.0, odoo.com, the Apps store, the KIPs, the KCCs, and kaspa.org. Claims that could not be matched were left out. This December pass re-fetched the about page, the OCA posts linked above, the payment-addon count, and the `kaspa` code search. It did not re-fetch every 19.0 file path. Those paths remain October's.

Review prompt for Grok Bot: [GROKBOT.md](GROKBOT.md).

This document contains no price and no financial advice.
