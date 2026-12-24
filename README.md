# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-24` | Stories indexed: `175` | Tracked advisories: `49` (`20` standalone) | Reviewed defender refs: `155`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-24 UTC | Organizations documented: 9 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Yotpo](https://breachidents.com/companies/yotpo) (origin) | Dec 10, 2026 | Yotpo internal system holding merchant shopper names, emails, phone numbers, postal addresses, and order and product details | Initial entry path withheld by vendor | Rev G (Dec 24, 2026) | [Yotpo Official Blog (Tomer Tagrin, CEO)](https://breachidents.com/incidents/yotpo-dec-2026-internal-system-merchant-customer-breach#receipt-yt-ceo-notice) (primary receipt) |
| [Filter by Molly-Mae](https://breachidents.com/companies/filter-by-molly-mae) (confirmed link) | Dec 13, 2026 | Customer names, email addresses, and phone numbers in Yotpo loyalty data (wider scope under check) | Total count of affected Filter by Molly-Mae customers and final confirmation of whether postal addresses applied to this specific merchant. | Initial filing | [Filter by Molly-Mae (MMH International Ltd)](https://breachidents.com/incidents/filter-by-molly-mae-dec-2026-yotpo-loyalty-breach#receipt-mm-notice) (primary receipt) |
| [Barnes & Noble](https://breachidents.com/companies/barnes-noble) (confirmed link) | Dec 14, 2026 | First and last names, email addresses, some phone numbers, and order details held by Yotpo | Total count of affected Barnes & Noble and Paper Source customers, exact date range of affected orders, and whether B&N rotated or | Initial filing | [Barnes & Noble and Paper Source](https://breachidents.com/incidents/barnes-and-noble-dec-2026-yotpo-customer-order-breach#receipt-bn-notice) (primary receipt) |
| [Lumene](https://breachidents.com/companies/lumene) (confirmed link) | Dec 14, 2026 | Names, email addresses, and some phone numbers of Lumene webshop customers held in Yotpo | Total count of affected Lumene customers and Yotpo's underlying root cause. | Initial filing | [Lumene Group](https://breachidents.com/incidents/lumene-dec-2026-yotpo-reviews-loyalty-breach#receipt-lm-notice) (primary receipt) |
| [Ledger](https://breachidents.com/companies/ledger) (confirmed link) | Dec 17, 2026 | Customer names, email addresses, and wallet order metadata (date, order ID, product) at Yotpo | The initial entry vector into Yotpo's internal system and the total number of affected merchant brands among Yotpo's 35,000+ client stores. | Initial filing | [Decrypt (Jose Antonio Lanz, quoting Ledger customer email)](https://breachidents.com/incidents/ledger-dec-2026-yotpo-hardware-wallet-order-breach#receipt-ld-decrypt) (archived secondary note) |
| [Beyond The Vines](https://breachidents.com/companies/beyond-the-vines) (confirmed link) | Dec 18, 2026 | Singapore buyer emails, names, phone numbers, and order histories held inside Yotpo | Total count of affected Singapore customers, exact historical order date range downloaded, and how the attacker originally accessed Yotpo's | Initial filing | [Beyond The Vines Security Notice](https://breachidents.com/incidents/beyond-the-vines-dec-2026-yotpo-singapore-customer-breach#receipt-btv-notice) (primary receipt) |
| [Kmart Australia](https://breachidents.com/companies/kmart-australia) (confirmed link) | Dec 19, 2026 | Customer names, email addresses, order numbers, and purchased products held by Yotpo | Initial entry vector into Yotpo's internal system and full affected-merchant count across Yotpo's 35,000+ brands. | Initial filing | [ABC News Australia (Brianna Morris-Grant, quoting Kmart customer email)](https://breachidents.com/incidents/kmart-australia-dec-2026-yotpo-order-data-breach#receipt-km-abc) (archived secondary note) |
| [IKEA](https://breachidents.com/companies/ikea) (confirmed link) | Dec 21, 2026 | Names, nicknames, and email addresses of ~935,000 Belgian IKEA Family reviewers (pre-Sep 2024) | Global aggregate customer headcount across all 31 Ingka Group markets. | Initial filing | [Ingka Group Official Newsroom (ingka.com)](https://breachidents.com/incidents/ikea-dec-2026-yotpo-935k-belgian-reviews-data-breach#receipt-ikea-ingka) (primary receipt) |
| [Casio](https://breachidents.com/companies/casio) (confirmed link) | Dec 22, 2026 | 1,350,867 JP, US, and UK shopper records (emails, names, phone numbers) synced to Yotpo | Per-country breakdown among Japan, the US, and the UK, exact historical date span of synced shopper records, and how attackers entered | Initial filing | [Casio Computer Co., Ltd. Corporate Release (casio.co.jp)](https://breachidents.com/incidents/casio-dec-2026-yotpo-1-35m-customer-records-breach#receipt-casio-jp-notice) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-yotpo-2026-saas-cascade) (CC BY 4.0; preserve canonical and receipt links).

See all 17 documented multi-company vendor chains in [`indexes/chain-disclosures.md`](indexes/chain-disclosures.md) or [`data/chain-disclosures.json`](data/chain-disclosures.json).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`CVE-2026-125615`](https://breachidents.com/advisories/CVE-2026-125615) | [Six Apart (Movable Type)](https://breachidents.com/companies/six-apart-movable-type) | 4 | [Analysis](https://breachidents.com/incidents/six-apart-movable-type-dec-2026-cve-2026-125615-144980-kev) |
| [`CVE-2026-144980`](https://breachidents.com/advisories/CVE-2026-144980) | [Six Apart (Movable Type)](https://breachidents.com/companies/six-apart-movable-type) | 4 | [Analysis](https://breachidents.com/incidents/six-apart-movable-type-dec-2026-cve-2026-125615-144980-kev) |
| [`CVE-2026-156441`](https://breachidents.com/advisories/CVE-2026-156441) | [Quantum (CatDV Server)](https://breachidents.com/companies/quantum-catdv-server) | 2 | [Analysis](https://breachidents.com/incidents/quantum-catdv-dec-2026-cve-2026-156441-156442-zero-day-kev) |
| [`CVE-2026-156442`](https://breachidents.com/advisories/CVE-2026-156442) | [Quantum (CatDV Server)](https://breachidents.com/companies/quantum-catdv-server) | 2 | [Analysis](https://breachidents.com/incidents/quantum-catdv-dec-2026-cve-2026-156441-156442-zero-day-kev) |
| [`CVE-2026-107101`](https://breachidents.com/advisories#CVE-2026-107101) | [Trellix (HX Endpoint Security)](https://breachidents.com/companies/trellix-hx-endpoint-security) | 2 | [Analysis](https://breachidents.com/incidents/trellix-hx-dec-2026-cve-2026-13403-zero-day-edr-takeover) |
| [`CVE-2026-107105`](https://breachidents.com/advisories#CVE-2026-107105) | [Trellix (HX Endpoint Security)](https://breachidents.com/companies/trellix-hx-endpoint-security) | 2 | [Analysis](https://breachidents.com/incidents/trellix-hx-dec-2026-cve-2026-13403-zero-day-edr-takeover) |
| [`CVE-2026-128050`](https://breachidents.com/advisories#CVE-2026-128050) | [NextGen Healthcare (Mirth Connect)](https://breachidents.com/companies/nextgen-healthcare-mirth-connect) | 2 | [Analysis](https://breachidents.com/incidents/nextgen-mirth-connect-dec-2026-cve-2026-128050-rce-exploitation) |
| [`CVE-2026-128061`](https://breachidents.com/advisories#CVE-2026-128061) | [NextGen Healthcare (Mirth Connect)](https://breachidents.com/companies/nextgen-healthcare-mirth-connect) | 1 | [Analysis](https://breachidents.com/incidents/nextgen-mirth-connect-dec-2026-cve-2026-128050-rce-exploitation) |
| [`CVE-2026-128062`](https://breachidents.com/advisories#CVE-2026-128062) | [NextGen Healthcare (Mirth Connect)](https://breachidents.com/companies/nextgen-healthcare-mirth-connect) | 1 | [Analysis](https://breachidents.com/incidents/nextgen-mirth-connect-dec-2026-cve-2026-128050-rce-exploitation) |
| [`CVE-2026-13403`](https://breachidents.com/advisories#CVE-2026-13403) | [Trellix (HX Endpoint Security)](https://breachidents.com/companies/trellix-hx-endpoint-security) | 2 | [Analysis](https://breachidents.com/incidents/trellix-hx-dec-2026-cve-2026-13403-zero-day-edr-takeover) |
| [`GHSA-j772-rfrg-8g2j`](https://breachidents.com/advisories#GHSA-j772-rfrg-8g2j) | [NextGen Healthcare (Mirth Connect)](https://breachidents.com/companies/nextgen-healthcare-mirth-connect) | 1 | [Analysis](https://breachidents.com/incidents/nextgen-mirth-connect-dec-2026-cve-2026-128050-rce-exploitation) |
| [`GHSA-3qrm-jmpj-x547`](https://breachidents.com/advisories#GHSA-3qrm-jmpj-x547) | [Milvus (PyMilvus)](https://breachidents.com/companies/milvus-pymilvus) | 1 | [Analysis](https://breachidents.com/incidents/pymilvus-dec-2026-ci-bot-pypi-trusted-publishing-stealer) |

### Recent Material Changes

- **2026-12-24** (Published) [KFC Japan](https://breachidents.com/incidents/kfc-japan-dec-2026-cloud-analytics-17-45m-app-prepaid-pin-breach): KFC Japan disclosed on December 23 that unauthorized access to an external vendor's cloud data analytics service led to data extraction targeting up to 17.45 million app members, including prepaid KFC Card numbers and PINs, plus employee records, while credit cards stayed safe. How they got in: Unauthorized access to unnamed external cloud data-analytics vendor (Dec 18). What stayed safe: Credit cards, login passwords, and mobile ordering stayed unaffected.
- **2026-12-24** (Published) [IKEA](https://breachidents.com/incidents/ikea-dec-2026-yotpo-935k-belgian-reviews-data-breach): Ingka Group and IKEA Belgium confirmed that third-party product-reviews vendor Yotpo's December 2026 internal-system breach exposed names and email addresses of roughly 935,000 Belgian IKEA Family customers who left reviews before August 31, 2024, while bank cards and IKEA stores stayed untouched. How they got in: Unauthorized download from Yotpo internal systems holding IKEA review records. What stayed safe: Customer bank card details and IKEA core storefronts stayed unaffected.
- **2026-12-24** (Rev G) [Yotpo](https://breachidents.com/incidents/yotpo-dec-2026-internal-system-merchant-customer-breach#rev-revg): Expanded the Yotpo SaaS supply-chain cascade to nine linked stories by adding IKEA (Ingka Group / IKEA Belgium) as the eighth confirmed downstream brand following December 21 confirmations of roughly 935,000 exposed Belgian IKEA Family reviewers (pre-August 31, 2024 names and email addresses, bank cards untouched) alongside Yotpo's December 17 mandatory MFA rollout.
- **2026-12-24** (Rev F) [Yotpo](https://breachidents.com/incidents/yotpo-dec-2026-internal-system-merchant-customer-breach#rev-revf): Expanded the Yotpo SaaS supply-chain cascade to eight linked stories by adding Casio Computer Co., Ltd. as the seventh confirmed downstream brand following Casio's December 22 bilingual disclosures confirming 1,350,867 potentially exposed Japan, US, and UK customer records (emails, names, phone numbers), December 14 Yotpo notification, December 17 Japan PPC filing, and untouched Casio systems and payment cards.
- **2026-12-24** (Published) [Beta Bionics](https://breachidents.com/incidents/beta-bionics-dec-2026-sec-8k-it-file-exfiltration-breach): Automated insulin-delivery maker Beta Bionics (Nasdaq: BBNX) disclosed in a December 23 SEC Form 8-K that unauthorized access to corporate IT systems discovered November 4 led to file exfiltration and regulatory notifications, while iLet medical devices and patient safety stayed unaffected. How they got in: Unauthorized corporate IT access determined Nov 4; exact entry method withheld in 8-K. What stayed safe: iLet medical products, patient safety, manufacturing, and financial systems stayed unaffected.
- **2026-12-24** (Published) [Casio](https://breachidents.com/incidents/casio-dec-2026-yotpo-1-35m-customer-records-breach): Casio Computer Co., Ltd. disclosed on December 22 that third-party product-reviews vendor Yotpo's internal-system breach potentially exposed 1,350,867 customer records across its Japan, US, and UK online stores, while Casio's own systems, passwords, and payment cards stayed untouched. How they got in: Unauthorized access to Yotpo servers holding synced Casio JP/US/UK store data. What stayed safe: Casio core systems, online checkout, and customer payment cards stayed untouched.
- **2026-12-23** (Published) [Six Apart (Movable Type)](https://breachidents.com/incidents/six-apart-movable-type-dec-2026-cve-2026-125615-144980-kev): On December 23, 2026, CISA added two actively exploited Six Apart Movable Type flaws (CVE-2026-125615 CVSS 9.8 unauthenticated mt-wizard.cgi OS command injection affecting all versions back to 3.3 plus PowerCMS, and CVE-2026-144980 Data API info leak affecting all versions back to 5.1) to KEV with a 72-hour December 26 deadline. How they got in: CVE-2026-125615 (CVSS 9.8) & CVE-2026-144980 Data API leak. What stayed safe: Movable Type 9.3.3 and Movable Type Cloud Edition stayed protected; deleted mt-wizard.cgi hosts stayed immune.
- **2026-12-23** (Published) [Quantum (CatDV Server)](https://breachidents.com/incidents/quantum-catdv-dec-2026-cve-2026-156441-156442-zero-day-kev): On December 23, 2026, CISA added two actively exploited Quantum CatDV Server zero-days (CVE-2026-156441 CVSS 9.1 unauthenticated admin account creation and CVE-2026-156442 CVSS 7.7 authenticated SQL injection) to KEV with a 72-hour December 26 deadline and mandatory forensic triage after confirmed exploitation against a customer running CatDV Server 10.8.0. How they got in: CVE-2026-156441 creates unauthenticated CatDV admin accounts (<10.8.1). What stayed safe: CatDV Server 10.8.1 and isolated internal instances stayed unaffected.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-24.md`](digests/daily/2026-12-24.md) and [`digests/weekly/2026-W52.md`](digests/weekly/2026-W52.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
- [`schemas/`](schemas/): JSON Schemas (Draft 2020-12) validating all machine-readable datasets.
- [`checksums.sha256`](checksums.sha256): Deterministic SHA-256 verification manifest covering every file in this snapshot.

## Live Feeds and Endpoints

- Full investigations and interactive attack diagrams: https://breachidents.com
- Advisory directory: https://breachidents.com/advisories
- Live editorial changelog: https://breachidents.com/changes
- Updates RSS feed: https://breachidents.com/updates.xml
- Updates JSON feed: https://breachidents.com/updates.json
- LLM / agent index: https://breachidents.com/llms.txt
- Corrections and vendor disclosure tips: https://breachidents.com/about#corrections (`security@breachidents.com`)

## Scope and Exclusions

This companion repository intentionally excludes raw third-party archived HTML/PDF files, malware samples, internal authoring case IDs, and unreviewed raw indicator lists. See [`METHODOLOGY.md`](METHODOLOGY.md) and [`DATA-LICENSE.md`](DATA-LICENSE.md).
