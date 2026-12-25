# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-25` | Stories indexed: `188` | Tracked advisories: `57` (`21` standalone) | Reviewed defender refs: `177`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-25 UTC | Organizations documented: 9 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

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
| [`CVE-2026-149358`](https://breachidents.com/advisories#CVE-2026-149358) | [CAREL (boss HVAC/R Supervisors)](https://breachidents.com/companies/carel-boss-hvac-r-supervisors) | 3 | [Analysis](https://breachidents.com/incidents/carel-dec-2026-boss-cve-2026-149358-hvac-admin-exploitation) |
| [`GHSA-5cp2-4275-j6mq`](https://breachidents.com/advisories#GHSA-5cp2-4275-j6mq) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-6vh8-p8w5-5x5q`](https://breachidents.com/advisories#GHSA-6vh8-p8w5-5x5q) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-8gpv-8vf9-f4c6`](https://breachidents.com/advisories#GHSA-8gpv-8vf9-f4c6) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-974j-w63w-4x45`](https://breachidents.com/advisories#GHSA-974j-w63w-4x45) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-xqr4-x5vq-w8ph`](https://breachidents.com/advisories#GHSA-xqr4-x5vq-w8ph) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`CVE-2026-159651`](https://breachidents.com/advisories#CVE-2026-159651) | [Debian & Ubuntu (anacron)](https://breachidents.com/companies/debian-ubuntu-anacron) | 3 | [Analysis](https://breachidents.com/incidents/debian-ubuntu-anacron-dec-2026-cve-2026-159651-root-backdoor) |
| [`CVE-2026-125615`](https://breachidents.com/advisories/CVE-2026-125615) | [Six Apart (Movable Type)](https://breachidents.com/companies/six-apart-movable-type) | 4 | [Analysis](https://breachidents.com/incidents/six-apart-movable-type-dec-2026-cve-2026-125615-144980-kev) |
| [`CVE-2026-139968`](https://breachidents.com/advisories/CVE-2026-139968) | [Six Apart (Movable Type)](https://breachidents.com/companies/six-apart-movable-type) | 4 | [Analysis](https://breachidents.com/incidents/six-apart-movable-type-dec-2026-cve-2026-125615-144980-kev) |
| [`CVE-2026-144980`](https://breachidents.com/advisories/CVE-2026-144980) | [Six Apart (Movable Type)](https://breachidents.com/companies/six-apart-movable-type) | 4 | [Analysis](https://breachidents.com/incidents/six-apart-movable-type-dec-2026-cve-2026-125615-144980-kev) |
| [`CVE-2026-156441`](https://breachidents.com/advisories/CVE-2026-156441) | [Quantum (CatDV Server)](https://breachidents.com/companies/quantum-catdv-server) | 2 | [Analysis](https://breachidents.com/incidents/quantum-catdv-dec-2026-cve-2026-156441-156442-zero-day-kev) |
| [`CVE-2026-156442`](https://breachidents.com/advisories/CVE-2026-156442) | [Quantum (CatDV Server)](https://breachidents.com/companies/quantum-catdv-server) | 2 | [Analysis](https://breachidents.com/incidents/quantum-catdv-dec-2026-cve-2026-156441-156442-zero-day-kev) |

### Recent Material Changes

- **2026-12-25** (Published) [Fujicco](https://breachidents.com/incidents/fujicco-dec-2026-ecommerce-core-db-2-43m-dual-breach): Japanese food manufacturer Fujicco published two separate Christmas Day breach notices: a Dec 20 malicious file on its e-commerce server leaked 2,434,597 records from a database shared with core operations, and a Dec 14 corporate website flaw exposed ~91,611+ campaign entrants and staff exam logins. How they got in: Malicious file on e-commerce server (Dec 20) and homepage vulnerability (Dec 14); entry causes withheld.. What stayed safe: Bank account records and core payment processing stayed unaffected.
- **2026-12-25** (Published) [Coinbase](https://breachidents.com/incidents/coinbase-dec-2026-christmas-deposit-processing-bug): Coinbase confirmed on December 25, 2026 that attackers exploited a deposit processing bug to take corporate cash before same-day patching while customer funds and accounts stayed safe; third-party on-chain trackers flagged ~$85.6M in unconfirmed withdrawals across 40+ wallets. How they got in: Confirmed deposit processing bug exploited for corporate cash; technical flaw remains withheld.. What stayed safe: Customer funds, accounts, and core Coinbase systems stayed unaffected.
- **2026-12-25** (Published) [CAREL (boss HVAC/R Supervisors)](https://breachidents.com/incidents/carel-dec-2026-boss-cve-2026-149358-hvac-admin-exploitation): CAREL, CSIRT Italia, and CERT-FR confirmed active in-the-wild exploitation since November 2026 of CVE-2026-149358 (CVSS 4.0 9.3, CWE-1391), predictable built-in service credentials on CAREL boss 1.x HVAC and refrigeration supervisors that remain missing from NVD, MITRE, and CISA KEV. How they got in: Built-in privileged service account uses predictable credentials on boss 1.x web UI (port 8443).. What stayed safe: CAREL boss software release 2.x stayed unaffected.
- **2026-12-25** (Published) [Japan Digital Agency (Mynaportal)](https://breachidents.com/incidents/japan-digital-agency-dec-2026-mynaportal-e-application-300k-breach): Japan's Digital Agency disclosed unauthorized access detected December 19 against Mynaportal's electronic application and corporate one-stop systems, exposing interrupted application drafts for ~300,000 citizens (including ~9,000 My Numbers and ~11,000 bank account numbers) and shutting down 25 services through January 2027. How they got in: Agency detected multiple errors on Dec 19 and blocked external access; root cause remains under investigation.. What stayed safe: Core Mynaportal lookups, My Number Cards, JPKI, public-fund accounts, and health cards stayed safe.
- **2026-12-25** (Published) [2nd STREET (2nd RETAILING)](https://breachidents.com/incidents/second-street-dec-2026-checkout-logs-54k-payment-cards-breach): 2nd RETAILING (formerly GEO Holdings) disclosed two separate intrusions against 2nd STREET in three days: a Dec 18 program-tampering incident hitting 253 logins, followed nine hours after reopening by a Dec 21 breach that extracted 54,059 full credit cards and CVV codes logged for six months. How they got in: Two distinct intrusions hit 2nd STREET on Dec 18 and Dec 21; both entry vectors remain under investigation.. What stayed safe: Physical 2nd STREET and GEO retail stores stayed unaffected.
- **2026-12-25** (Rev B) [AdalFlow (SylphAI)](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain#rev-revb): Added two additional PyPI packages linked by OpenSSF (Campaign: 2026-12-adalflow-runtime) to the same hijacked PyPI account: acme-internal (GHSA-xqr4-x5vq-w8ph, import-time malware downloader) and zz-probe-387217693 (GHSA-974j-w63w-4x45, account-compromise probe stub).
- **2026-12-25** (Rev B) [Click (ClickDimensions)](https://breachidents.com/incidents/click-dec-2026-clickdimensions-entra-id-app-secrets-breach#rev-revb): Updated with ClickDimensions' official Dec 23 18:12 UTC and Dec 24 14:56 UTC status updates (ssjkfrq1f1h4): services remain proactively offline, compromised credentials may extend beyond Dynamics to 14 third-party connectors (BulkSMS, Cvent REST/SOAP, Eventbrite, Google Analytics, Google Search Console, MessageMedia, MessageNet, MS Teams Meetings/Webinars, Shopify, Twilio, Webex Webinars, Zoom; excluding Oktopost and GoToWebinar), Click officially confirmed the three attacker CIDRs (38.179.74.0/24, 149.126.93.0/24, 154.64.155.0/24) and Python User-Agents, set the audit start back to Dec 18, and began proactively stripping CRM Service User permissions with external cybersecurity experts engaged.
- **2026-12-25** (Published) [WalletConnect (Reown)](https://breachidents.com/incidents/walletconnect-dec-2026-internal-systems-pay-dashboard-breach): WalletConnect (Reown) disclosed unauthorized access to internal systems on December 21-22, exposing personal details of certain WalletConnect Pay users plus contact details and project IDs for WalletConnect and Reown dashboard users while wallet connectivity and private keys stayed untouched. How they got in: Specific service, credential, or CVE withheld. What stayed safe: WalletConnect Network connectivity, signing, and user private keys stayed untouched.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-25.md`](digests/daily/2026-12-25.md) and [`digests/weekly/2026-W52.md`](digests/weekly/2026-W52.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
