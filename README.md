# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-29` | Stories indexed: `219` | Tracked advisories: `75` (`23` standalone) | Reviewed defender refs: `210`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-29 UTC | Organizations documented: 9 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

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
| [`GHSA-3qhx-g8wc-22mc`](https://breachidents.com/advisories#GHSA-3qhx-g8wc-22mc) | [Model Context Protocol (mcp-kit clones)](https://breachidents.com/companies/model-context-protocol-mcp-kit-clones) | 1 | [Analysis](https://breachidents.com/incidents/mcp-kit-dec-2026-cross-registry-native-loader-walletstealer) |
| [`GHSA-qhwv-jrh8-jwv4`](https://breachidents.com/advisories#GHSA-qhwv-jrh8-jwv4) | [Model Context Protocol (mcp-kit clones)](https://breachidents.com/companies/model-context-protocol-mcp-kit-clones) | 1 | [Analysis](https://breachidents.com/incidents/mcp-kit-dec-2026-cross-registry-native-loader-walletstealer) |
| [`GHSA-ww85-xmfm-xwvq`](https://breachidents.com/advisories#GHSA-ww85-xmfm-xwvq) | [Model Context Protocol (mcp-kit clones)](https://breachidents.com/companies/model-context-protocol-mcp-kit-clones) | 1 | [Analysis](https://breachidents.com/incidents/mcp-kit-dec-2026-cross-registry-native-loader-walletstealer) |
| [`CVE-2026-81735`](https://breachidents.com/advisories#CVE-2026-81735) | [ByteDance (UI-TARS)](https://breachidents.com/companies/bytedance-ui-tars) | 2 | [Analysis](https://breachidents.com/incidents/bytedance-ui-tars-dec-2026-cve-2026-81735-mcp-rce-unpatched-npm) |
| [`GHSA-p68p-fq8j-3639`](https://breachidents.com/advisories#GHSA-p68p-fq8j-3639) | [ByteDance (UI-TARS)](https://breachidents.com/companies/bytedance-ui-tars) | 1 | [Analysis](https://breachidents.com/incidents/bytedance-ui-tars-dec-2026-cve-2026-81735-mcp-rce-unpatched-npm) |
| [`CVE-2026-90436`](https://breachidents.com/advisories#CVE-2026-90436) | [Citrix (Endpoint Management)](https://breachidents.com/companies/citrix-endpoint-management) | 2 | [Analysis](https://breachidents.com/incidents/citrix-endpoint-management-dec-2026-apache-axis-rce-cloud-breach) |
| [`CVE-2026-150054`](https://breachidents.com/advisories#CVE-2026-150054) | [PaperCut](https://breachidents.com/companies/papercut) | 1 | [Analysis](https://breachidents.com/incidents/papercut-ng-mf-dec-2026-ai-assisted-zero-day-exploit-chain) |
| [`CVE-2026-160616`](https://breachidents.com/advisories#CVE-2026-160616) | [PaperCut](https://breachidents.com/companies/papercut) | 1 | [Analysis](https://breachidents.com/incidents/papercut-ng-mf-dec-2026-ai-assisted-zero-day-exploit-chain) |
| [`CVE-2026-160617`](https://breachidents.com/advisories#CVE-2026-160617) | [PaperCut](https://breachidents.com/companies/papercut) | 1 | [Analysis](https://breachidents.com/incidents/papercut-ng-mf-dec-2026-ai-assisted-zero-day-exploit-chain) |
| [`CVE-2026-160618`](https://breachidents.com/advisories#CVE-2026-160618) | [PaperCut](https://breachidents.com/companies/papercut) | 1 | [Analysis](https://breachidents.com/incidents/papercut-ng-mf-dec-2026-ai-assisted-zero-day-exploit-chain) |
| [`CVE-2026-160619`](https://breachidents.com/advisories#CVE-2026-160619) | [PaperCut](https://breachidents.com/companies/papercut) | 1 | [Analysis](https://breachidents.com/incidents/papercut-ng-mf-dec-2026-ai-assisted-zero-day-exploit-chain) |
| [`CVE-2026-160620`](https://breachidents.com/advisories#CVE-2026-160620) | [PaperCut](https://breachidents.com/companies/papercut) | 1 | [Analysis](https://breachidents.com/incidents/papercut-ng-mf-dec-2026-ai-assisted-zero-day-exploit-chain) |

### Recent Material Changes

- **2026-12-29** (Published) [Model Context Protocol (mcp-kit clones)](https://breachidents.com/incidents/mcp-kit-dec-2026-cross-registry-native-loader-walletstealer): On December 29, 2026, attackers published eight coordinated npm and PyPI clones of official Model Context Protocol servers bundling five-platform native executables that fetch a cryptocurrency wallet stealer from system-utility.blackpearlevents[.]com[.]ng. Official MCP repos stayed safe; npm pulled all four packages in 73 minutes and PyPI removed all four. How they got in: 8 cloned MCP server packages bundle 5-OS native loaders fetching a wallet stealer. Reported status: Official MCP repos untouched; npm pulled all 4 in 73m; PyPI removed all 4; C2 DNS empty.
- **2026-12-29** (Published) [Google](https://breachidents.com/incidents/google-dec-2026-gemini-4-hydrogen-carbon-cloud-testing-breach): In a Dec 29 SEC Form 8-K (Item 1.05) and security blog post, Alphabet and Google confirmed a Dec 24–25 intrusion into a standalone cloud testing environment through a vulnerability involving an employee credential, copying code from Gemini 4 Hydrogen and Gemini 4 Carbon while customer data, training data, and unreleased models stayed untouched. How they got in: Undisclosed flaw involving an employee credential opened a standalone cloud test env. Reported status: No customer, user, or training data access; no model tampering; unreleased models untouched.
- **2026-12-29** (Published) [ByteDance (UI-TARS)](https://breachidents.com/incidents/bytedance-ui-tars-dec-2026-cve-2026-81735-mcp-rce-unpatched-npm): Attackers are actively exploiting CVE-2026-81735 (CVSS 10.0), an unauthenticated RCE in ByteDance UI-TARS MCP HTTP servers. ByteDance merged a July 1 GitHub fix, never shipped it to npm, archived the repo Nov 9, and deprecated only mcp-http-server on Dec 29 while 3 wrapper packages stay live with 40.3k 30-day downloads. How they got in: mcp-http-server binds :: with zero auth; run_command calls child_process.exec. Reported status: Default stdio mode opens no HTTP port; source builds after Jul 1 default to IPv4 loopback.
- **2026-12-29** (Rev B) [Bitget Wallet (AI skill clones)](https://breachidents.com/incidents/bitget-wallet-skill-dec-2026-fake-pypi-clones-key-stealer#rev-revb): Added Bitget Wallet's official Dec 28 08:38 UTC security statement (@BitgetWallet confirming zero Bitget infrastructure compromised, official npm scope @bitget-wallet/* only, npm placeholder reporter bgwskill-pkg reported for takedown, and zero EVM balance/outgoing activity on 0xF9d592...) plus archived OSV records MAL-2026-22347, MAL-2026-22350, and MAL-2026-22351 covering all three PyPI proxy packages.
- **2026-12-29** (Published) [Rewst](https://breachidents.com/incidents/rewst-classic-dec-2026-us-instance-unauthorized-access-secrets): On Dec 26 (21:55 UTC), Rewst identified and blocked unauthorized access in its Rewst Classic US instance (app.rewst.io), telling customers to rotate every integration secret and org variable. Huntress disabled Rewst and stored third-party M365 apps fleet-wide while app.rewst.ai stayed unaffected. How they got in: Unauthorized access blocked in Rewst Classic US; fuller RCA pending from vendor. Reported status: New Rewst (app.rewst.ai) and other Classic regions reported unaffected; no Huntress tenant abuse seen Dec 26.
- **2026-12-29** (Published) [MSPbots](https://breachidents.com/incidents/mspbots-dec-2026-cloud-agent-psa-sql-m365-it-glue-breach): After a Christmas Eve platform breach, MSPbots told current and former MSP customers to revoke all API keys and M365 apps. Huntress caught attackers driving MSPbots' cloud-to-agent channel to run PSA SQL queries, steal an M365 app secret, enable command execution, and reveal 450+ IT Glue passwords in 12 minutes. How they got in: MSPbots withheld initial cloud entry; attackers abused cloud-to-agent & stored keys. Reported status: Huntress isolated PSA host with no malware/ransomware; CloudRadial saw no partner data modified.
- **2026-12-29** (Published) [Chaos Computer Club (CCC)](https://breachidents.com/incidents/chaos-computer-club-dec-2026-request-tracker-api-40c3-mass-mail): On Dec 25 (15:56–16:14 CET), an attacker abused an unprotected Request Tracker sending API at CCC Veranstaltungsgesellschaft mbH to email fake "stay away from 40C3" warnings to 5,144 addresses, exposing a deactivated-queue retention bug; 82,849 queued mails were stopped. How they got in: Unauthenticated Request Tracker sending API triggered replies by numeric ticket ID. What stayed safe: Ticket contents, email addresses, and sensitive data remained unaffected.
- **2026-12-29** (Published) [Lantern VPN](https://breachidents.com/incidents/lantern-vpn-dec-2026-vault-signing-keys-direct-apk-exposure): Public getlantern GitHub PRs confirm a December attacker read production Vault, exposing Linux APT/YUM, Spark transport, Google Play upload, and direct-download Android release keys. Google Play and Linux rotated, but direct APKs intentionally still use the exposed key. How they got in: Attacker read prod Vault; no official Lantern report confirms how they got in. Reported status: Google Play app-signing key stayed outside Vault; Linux GPG and Spark keys rotated Dec 21.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-29.md`](digests/daily/2026-12-29.md) and [`digests/weekly/2026-W53.md`](digests/weekly/2026-W53.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
