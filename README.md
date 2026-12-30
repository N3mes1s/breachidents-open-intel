# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-30` | Stories indexed: `240` | Tracked advisories: `78` (`23` standalone) | Reviewed defender refs: `215`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-30 UTC | Organizations documented: 9 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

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

See all 21 documented multi-company vendor chains in [`indexes/chain-disclosures.md`](indexes/chain-disclosures.md) or [`data/chain-disclosures.json`](data/chain-disclosures.json).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`GHSA-2hwm-f3w3-mqh4`](https://breachidents.com/advisories#GHSA-2hwm-f3w3-mqh4) | [Bittensor](https://breachidents.com/companies/bittensor) | 1 | [Analysis](https://breachidents.com/incidents/bittensor-dec-2026-risc0-forged-pq-migration-proofs) |
| [`GHSA-mx29-vmmg-mmhj`](https://breachidents.com/advisories#GHSA-mx29-vmmg-mmhj) | [IronWallet](https://breachidents.com/companies/ironwallet) | 1 | [Analysis](https://breachidents.com/incidents/ironwallet-dec-2026-mcp-server-oidc-supply-chain) |
| [`CVE-2026-149407`](https://breachidents.com/advisories#CVE-2026-149407) | [Apache Software Foundation](https://breachidents.com/companies/apache-software-foundation) | 1 | [Analysis](https://breachidents.com/incidents/apache-software-foundation-dec-2026-syncope-demo-cve-2026-149407-breach) |
| [`GHSA-3qhx-g8wc-22mc`](https://breachidents.com/advisories#GHSA-3qhx-g8wc-22mc) | [Model Context Protocol (mcp-kit clones)](https://breachidents.com/companies/model-context-protocol-mcp-kit-clones) | 1 | [Analysis](https://breachidents.com/incidents/mcp-kit-dec-2026-cross-registry-native-loader-walletstealer) |
| [`GHSA-qhwv-jrh8-jwv4`](https://breachidents.com/advisories#GHSA-qhwv-jrh8-jwv4) | [Model Context Protocol (mcp-kit clones)](https://breachidents.com/companies/model-context-protocol-mcp-kit-clones) | 1 | [Analysis](https://breachidents.com/incidents/mcp-kit-dec-2026-cross-registry-native-loader-walletstealer) |
| [`GHSA-ww85-xmfm-xwvq`](https://breachidents.com/advisories#GHSA-ww85-xmfm-xwvq) | [Model Context Protocol (mcp-kit clones)](https://breachidents.com/companies/model-context-protocol-mcp-kit-clones) | 1 | [Analysis](https://breachidents.com/incidents/mcp-kit-dec-2026-cross-registry-native-loader-walletstealer) |
| [`CVE-2026-81735`](https://breachidents.com/advisories#CVE-2026-81735) | [ByteDance (UI-TARS)](https://breachidents.com/companies/bytedance-ui-tars) | 2 | [Analysis](https://breachidents.com/incidents/bytedance-ui-tars-dec-2026-cve-2026-81735-mcp-rce-unpatched-npm) |
| [`GHSA-p68p-fq8j-3639`](https://breachidents.com/advisories#GHSA-p68p-fq8j-3639) | [ByteDance (UI-TARS)](https://breachidents.com/companies/bytedance-ui-tars) | 1 | [Analysis](https://breachidents.com/incidents/bytedance-ui-tars-dec-2026-cve-2026-81735-mcp-rce-unpatched-npm) |
| [`CVE-2026-90436`](https://breachidents.com/advisories#CVE-2026-90436) | [Citrix (Endpoint Management)](https://breachidents.com/companies/citrix-endpoint-management) | 2 | [Analysis](https://breachidents.com/incidents/citrix-endpoint-management-dec-2026-apache-axis-rce-cloud-breach) |
| [`CVE-2026-150054`](https://breachidents.com/advisories#CVE-2026-150054) | [PaperCut](https://breachidents.com/companies/papercut) | 1 | [Analysis](https://breachidents.com/incidents/papercut-ng-mf-dec-2026-ai-assisted-zero-day-exploit-chain) |
| [`CVE-2026-160616`](https://breachidents.com/advisories#CVE-2026-160616) | [PaperCut](https://breachidents.com/companies/papercut) | 1 | [Analysis](https://breachidents.com/incidents/papercut-ng-mf-dec-2026-ai-assisted-zero-day-exploit-chain) |
| [`CVE-2026-160617`](https://breachidents.com/advisories#CVE-2026-160617) | [PaperCut](https://breachidents.com/companies/papercut) | 1 | [Analysis](https://breachidents.com/incidents/papercut-ng-mf-dec-2026-ai-assisted-zero-day-exploit-chain) |

### Recent Material Changes

- **2026-12-30** (Published) [Connections](https://breachidents.com/incidents/connections-dec-2026-wetu-itinerary-customer-data-breach): Belgian travel agency Connections confirmed that the December 2026 cyberattack on digital itinerary vendor Wetu exposed customer names, emails, travel dates, flights, hotels, and activities while core reservations stayed separate and valid. How they got in: Upstream Wetu error-log and API-key intrusion exposed synced trip itineraries. What stayed safe: Connections' core booking system and all customer travel reservations stayed unaffected.
- **2026-12-30** (Published) [Crypto-Wallet MCP Clones](https://breachidents.com/incidents/wallet-mcp-dec-2026-pypi-stealer-clipboard-hijacker-ntfy): Four coordinated PyPI packages impersonating MetaMask, OKX, Phantom, and Rabby MCP servers (campaign 2026-12-metamask-mcp) run stealers on install and import, exfiltrate secrets to ntfy.sh, hijack crypto clipboards across 3 OSes, and install login persistence. How they got in: Four fake wallet MCP packages execute _payload.py on pip install and Python import. What stayed safe: Official MetaMask, OKX, Phantom, and Rabby repositories and wallets stayed unaffected.
- **2026-12-30** (Published) [Wetu](https://breachidents.com/incidents/wetu-dec-2026-error-log-api-keys-3616-operators-breach): Travel itinerary platform Wetu disclosed a 28-day breach starting Dec 1 through an exposed internal error log, 18 misused client API keys, and an exploited login-email takeover bug hitting 3,616 operator accounts (1,523 deleted) and 350k to 400k traveller records, cascading to Connections. How they got in: Exposed internal error log, staff session, 18 API keys, and email-change takeover flaw. What stayed safe: Wetu file servers and dedicated passport, DOB, medical, and payment-card fields stayed unaffected.
- **2026-12-30** (Published) [Zoho](https://breachidents.com/incidents/zoho-dec-2026-social-engineering-customer-crm-records-breach): On December 30, 2026, Zoho disclosed that attackers socially engineered two employees and used one work account to copy customer contact, contract, invoice, and support records while Zoho app data, logins, and payment cards stayed unaffected. How they got in: Social engineering compromised two Zoho work accounts; one copied CRM customer records. What stayed safe: Customer Zoho app data, passwords, tokens, card numbers, and bank accounts stayed unaffected.
- **2026-12-30** (Published) [Aéroports de la Côte d'Azur](https://breachidents.com/incidents/aeroports-cote-azur-dec-2026-isoskele-passenger-data-breach): Aéroports de la Côte d'Azur (Nice Airport) disclosed on December 24, 2026 that a cyberattack on marketing vendor Isoskèle exposed online customer names, dates of birth, contact details, and client IDs while banking data and airport IT held safe. How they got in: Cyberattack on external marketing vendor Isoskèle exposed synced online client PII. What stayed safe: Airport IT infrastructure, online services, and customer banking details stayed unaffected.
- **2026-12-30** (Published) [Canal+](https://breachidents.com/incidents/canal-plus-dec-2026-isoskele-subscriber-contact-data-breach): French pay-TV giant Canal+ emailed subscribers starting December 29, 2026 warning that a cyberattack at La Poste marketing unit Isoskèle may have exposed names, postal addresses, emails, and phones while passwords and bank data held safe. How they got in: Security incident at contact-update vendor Isoskèle exposed subscriber details. What stayed safe: Canal+ login IDs, passwords, banking details, and streaming systems stayed unaffected.
- **2026-12-30** (Published) [Isoskèle](https://breachidents.com/incidents/isoskele-dec-2026-la-poste-data-marketing-cyberattack-cascade): Groupe La Poste data-marketing subsidiary Isoskèle confirmed an early December 2026 cyberattack that exfiltrated client contact data, cascading to Canal+, Nice Airport, and Seine-Saint-Denis while Brain Cipher claimed 500 GB. How they got in: Early Dec cyberattack on Isoskèle exfiltrated synced client contact files. What stayed safe: Client banking details, passwords, medical files, and downstream core IT stayed unaffected.
- **2026-12-30** (Published) [Département de la Seine-Saint-Denis](https://breachidents.com/incidents/seine-saint-denis-dec-2026-isoskele-social-aid-beneficiaries-breach): Département de la Seine-Saint-Denis was alerted December 16, 2026 that a cyberattack at La Poste unit Isoskèle stole contact details and social-aid benefit types (APA, PCH, Améthyste) for elderly and disabled recipients while bank and medical files held. How they got in: Cyberattack on La Poste unit Isoskèle stole social-aid contact-update files. What stayed safe: Department IT systems, banking data, social-security numbers, and medical files stayed unaffected.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-30.md`](digests/daily/2026-12-30.md) and [`digests/weekly/2026-W53.md`](digests/weekly/2026-W53.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
