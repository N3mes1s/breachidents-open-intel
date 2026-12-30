# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-30` | Stories indexed: `232` | Tracked advisories: `78` (`23` standalone) | Reviewed defender refs: `215`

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

See all 19 documented multi-company vendor chains in [`indexes/chain-disclosures.md`](indexes/chain-disclosures.md) or [`data/chain-disclosures.json`](data/chain-disclosures.json).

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

- **2026-12-30** (Published) [Endowus](https://breachidents.com/incidents/endowus-dec-2026-nightfall-dlp-key-client-documents-breach): Singapore digital wealth adviser Endowus disclosed on December 29, 2026 that an intruder used DLP vendor Nightfall's access key on December 24 to download client personal and brokerage files from internal document storage while client apps, passwords, OTPs, and funds held safe. How they got in: Intruder used third-party vendor Nightfall's access key to download internal files. What stayed safe: Endowus app, website, passwords, OTPs, investments, and cash stayed unaffected.
- **2026-12-30** (Rev C) [Gem](https://breachidents.com/incidents/gem-dec-2026-platform-security-shutdown-credential-revocation#rev-revc): Archived Obsidian Security's Dec 28-29 Holiday Wave Incident Watch revealing multi-tenant abuse of Gem's Slack app (A018LF7GJF4) starting Dec 24 11:07:46 UTC (~11 min) from Dutch VPS 194.60.135.140 (VDSINA / SERVERS TECH FZCO, ASN 216071) using ApiApp/A018LF7GJF4 curl/7.88.1 instead of Gem's AWS slackclient/3.41.0 baseline, 6h 14m before Gem opened Statuspage incident bz2bq1fytchs, plus RIPE RDAP verification. Gem has not publicly confirmed the link.
- **2026-12-30** (Published) [Linktree](https://breachidents.com/incidents/linktree-dec-2026-intercom-account-unauthorized-access): Linktree published a Help Center notice updated December 30, 2026 confirming an unauthorized party accessed customer data inside Linktree's Intercom account in July 2026, five months before Intercom alerted Linktree on December 26; passwords, full card numbers, and chats stayed safe. How they got in: Unauthorized party accessed Linktree's Intercom account in Jul 2026; path withheld. What stayed safe: Linktree logins, passwords, full payment card numbers, and support chats stayed unaffected.
- **2026-12-30** (Published) [Nightfall AI](https://breachidents.com/incidents/nightfall-dec-2026-dlp-integration-keys-slack-drive-cascade): Attackers abused stolen Nightfall AI enterprise DLP integration keys on December 23 to 24, 2026 to hit multiple customer Slack and cloud storage tenants, exposing 4,507 staff records at Toss and client files at Endowus while Nightfall published zero public advisory. How they got in: Stolen customer DLP access keys abused across Slack & Drive; vendor entry withheld. What stayed safe: Endowus and Toss core apps, logins, OTPs, and customer funds stayed unaffected.
- **2026-12-30** (Published) [Toss (Viva Republica)](https://breachidents.com/incidents/toss-dec-2026-nightfall-dlp-key-4507-employees-breach): South Korean fintech Toss disclosed on December 27, 2026 that an attacker used a stolen Nightfall AI DLP access key between 04:47 and 09:30 KST on December 24 to view personal data of 4,507 affiliate and partner staff inside internal work tools while the consumer app held safe. How they got in: Attacker used stolen Nightfall access key in Toss work tools for 4h43m. What stayed safe: Toss consumer app, customer data, and core financial systems stayed unaffected.
- **2026-12-30** (Published) [Bittensor](https://breachidents.com/incidents/bittensor-dec-2026-risc0-forged-pq-migration-proofs): An attacker exploited under-constrained RISC Zero 3.1.0 circuits vendored inside Bittensor's post-quantum migration runtime to forge proofs and rebind six mainnet wallets to a single ML-DSA-65 key across blocks 9,832,964 to 9,833,874, draining roughly 229,000 TAO (~$38M) before a 06:22 UTC halt and emergency Runtime 606/607 upgrades. How they got in: Vendored risc0-zkvm 3.1.0 accepted forged proofs to rebind six wallets to one PQ key. What stayed safe: Legitimate PQ-bound accounts, signed bindings, and governance recovery stayed unaffected.
- **2026-12-30** (Published) [TOKIUM](https://breachidents.com/incidents/tokium-dec-2026-invoice-upload-access-control-470k-suppliers): An attacker registered an unauthorized account on TOKIUM's invoice upload portal on December 20 and exploited broken access control to pull all 5,703 registered enterprise tenants and 19,930 supplier rows, exposing an undetected September 16 breach that scraped roughly 470,000 supplier records across 420 clients. How they got in: Self-created upload account -> access-control flaw pulled all 5,703 tenants & ~470k rows. What stayed safe: Invoice PDF files, login passwords, personal emails, and other TOKIUM services stayed untouched.
- **2026-12-30** (Published) [Colopl](https://breachidents.com/incidents/colopl-dec-2026-josys-stolen-credentials-work-endpoints): Japanese game developer Colopl confirmed on December 15 that credentials stolen in the Josys SaaS breach were used to execute a malicious info-gathering program on corporate work endpoints by December 8, leaking internal filenames containing 146 employee names while file contents and game player data stayed safe. How they got in: Credentials stolen from upstream Josys executed malware on Colopl corporate endpoints. What stayed safe: Actual file contents and all Colopl game-service customer records stayed unaffected.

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
