# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-23` | Stories indexed: `159` | Tracked advisories: `38` (`16` standalone) | Reviewed defender refs: `120`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-23 UTC | Organizations documented: 7 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Yotpo](https://breachidents.com/companies/yotpo) (origin) | Dec 10, 2026 | Yotpo internal system holding merchant shopper names, emails, phone numbers, postal addresses, and order and product details | Initial entry path withheld by vendor | Rev E (Dec 20, 2026) | [Yotpo Official Blog (Tomer Tagrin, CEO)](https://breachidents.com/incidents/yotpo-dec-2026-internal-system-merchant-customer-breach#receipt-yt-ceo-notice) (primary receipt) |
| [Filter by Molly-Mae](https://breachidents.com/companies/filter-by-molly-mae) (confirmed link) | Dec 13, 2026 | Customer names, email addresses, and phone numbers in Yotpo loyalty data (wider scope under check) | Total count of affected Filter by Molly-Mae customers and final confirmation of whether postal addresses applied to this specific merchant. | Initial filing | [Filter by Molly-Mae (MMH International Ltd)](https://breachidents.com/incidents/filter-by-molly-mae-dec-2026-yotpo-loyalty-breach#receipt-mm-notice) (primary receipt) |
| [Barnes & Noble](https://breachidents.com/companies/barnes-noble) (confirmed link) | Dec 14, 2026 | First and last names, email addresses, some phone numbers, and order details held by Yotpo | Total count of affected Barnes & Noble and Paper Source customers, exact date range of affected orders, and whether B&N rotated or | Initial filing | [Barnes & Noble and Paper Source](https://breachidents.com/incidents/barnes-and-noble-dec-2026-yotpo-customer-order-breach#receipt-bn-notice) (primary receipt) |
| [Lumene](https://breachidents.com/companies/lumene) (confirmed link) | Dec 14, 2026 | Names, email addresses, and some phone numbers of Lumene webshop customers held in Yotpo | Total count of affected Lumene customers and Yotpo's underlying root cause. | Initial filing | [Lumene Group](https://breachidents.com/incidents/lumene-dec-2026-yotpo-reviews-loyalty-breach#receipt-lm-notice) (primary receipt) |
| [Ledger](https://breachidents.com/companies/ledger) (confirmed link) | Dec 17, 2026 | Customer names, email addresses, and wallet order metadata (date, order ID, product) at Yotpo | The initial entry vector into Yotpo's internal system and the total number of affected merchant brands among Yotpo's 35,000+ client stores. | Initial filing | [Decrypt (Jose Antonio Lanz, quoting Ledger customer email)](https://breachidents.com/incidents/ledger-dec-2026-yotpo-hardware-wallet-order-breach#receipt-ld-decrypt) (archived secondary note) |
| [Beyond The Vines](https://breachidents.com/companies/beyond-the-vines) (confirmed link) | Dec 18, 2026 | Singapore buyer emails, names, phone numbers, and order histories held inside Yotpo | Total count of affected Singapore customers, exact historical order date range downloaded, and how the attacker originally accessed Yotpo's | Initial filing | [Beyond The Vines Security Notice](https://breachidents.com/incidents/beyond-the-vines-dec-2026-yotpo-singapore-customer-breach#receipt-btv-notice) (primary receipt) |
| [Kmart Australia](https://breachidents.com/companies/kmart-australia) (confirmed link) | Dec 19, 2026 | Customer names, email addresses, order numbers, and purchased products held by Yotpo | Initial entry vector into Yotpo's internal system and full affected-merchant count across Yotpo's 35,000+ brands. | Initial filing | [ABC News Australia (Brianna Morris-Grant, quoting Kmart customer email)](https://breachidents.com/incidents/kmart-australia-dec-2026-yotpo-order-data-breach#receipt-km-abc) (archived secondary note) |

Source: [breachidents.com](https://breachidents.com/chains#chain-yotpo-2026-saas-cascade) (CC BY 4.0; preserve canonical and receipt links).

See all 16 documented multi-company vendor chains in [`indexes/chain-disclosures.md`](indexes/chain-disclosures.md) or [`data/chain-disclosures.json`](data/chain-disclosures.json).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`GHSA-3qrm-jmpj-x547`](https://breachidents.com/advisories#GHSA-3qrm-jmpj-x547) | [Milvus (PyMilvus)](https://breachidents.com/companies/milvus-pymilvus) | 1 | [Analysis](https://breachidents.com/incidents/pymilvus-dec-2026-ci-bot-pypi-trusted-publishing-stealer) |
| [`MAL-2026-22228`](https://breachidents.com/advisories#MAL-2026-22228) | [Milvus (PyMilvus)](https://breachidents.com/companies/milvus-pymilvus) | 1 | [Analysis](https://breachidents.com/incidents/pymilvus-dec-2026-ci-bot-pypi-trusted-publishing-stealer) |
| [`GHSA-h42g-x9f9-rgvr`](https://breachidents.com/advisories#GHSA-h42g-x9f9-rgvr) | [World Wide Web Consortium (W3C)](https://breachidents.com/companies/world-wide-web-consortium-w3c) | 1 | [Analysis](https://breachidents.com/incidents/w3c-dec-2026-nu-html-checker-ghsa-h42g-x9f9-rgvr-rce-breach) |
| [`CVE-2026-114015`](https://breachidents.com/advisories#CVE-2026-114015) | [Apple (iOS & iPadOS)](https://breachidents.com/companies/apple-ios-ipados) | 2 | [Analysis](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day) |
| [`CVE-2026-145443`](https://breachidents.com/advisories#CVE-2026-145443) | [Apple (iOS & iPadOS)](https://breachidents.com/companies/apple-ios-ipados) | 1 | [Analysis](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day) |
| [`CVE-2026-145459`](https://breachidents.com/advisories/CVE-2026-145459) | [Apple (iOS & iPadOS)](https://breachidents.com/companies/apple-ios-ipados) | 4 | [Analysis](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day) |
| [`GHSA-gqqj-m359-r25p`](https://breachidents.com/advisories#GHSA-gqqj-m359-r25p) | [pyxcp](https://breachidents.com/companies/pyxcp) | 1 | [Analysis](https://breachidents.com/incidents/pyxcp-dec-2026-pypi-trusted-publishing-infostealer) |
| [`MAL-2026-22224`](https://breachidents.com/advisories#MAL-2026-22224) | [pyxcp](https://breachidents.com/companies/pyxcp) | 1 | [Analysis](https://breachidents.com/incidents/pyxcp-dec-2026-pypi-trusted-publishing-infostealer) |
| [`CVE-2017-10271`](https://breachidents.com/advisories/CVE-2017-10271) | [HMRC](https://breachidents.com/companies/hmrc) | 2 | [Analysis](https://breachidents.com/incidents/hmrc-dec-2026-weblogic-cve-2017-10271-8-5m-breach) |
| [`CVE-2026-131914`](https://breachidents.com/advisories/CVE-2026-131914) | [Idunno.AntiCsrf](https://breachidents.com/companies/idunno-anticsrf) | 4 | [Analysis](https://breachidents.com/incidents/idunno-anticsrf-nov-2026-cve-2026-131914-aspnet-deserialization-rce) |
| [`CVE-2026-152070`](https://breachidents.com/advisories/CVE-2026-152070) | [Acronis](https://breachidents.com/companies/acronis) | 2 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |
| [`CVE-2026-152079`](https://breachidents.com/advisories/CVE-2026-152079) | [Acronis](https://breachidents.com/companies/acronis) | 2 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |

### Recent Material Changes

- **2026-12-23** (Rev C) [Ivanti](https://breachidents.com/incidents/ivanti-dec-2026-cloud-itsm-credential-database-m365-breach#rev-revc): Archived Microsoft Security Blog's full Storm-3429 technical investigation (published Dec 23 03:35 UTC): pushes earliest confirmed Entra ID service-principal sign-in back to December 18 08:13 UTC (Ivanti Entra ID Connector), details the 7.5-hour Dec 19 22:16 – Dec 20 01:40 UTC wave across 23 Hong Kong Tencent Cloud IPs (13–24 tenants per IP, adding new 24th IP 129.226.120.225 verified in APNIC RDAP as ACEVILLEPTELTD-SG), exposes Dec 2028 rogue client secrets and Jan 2027 certs planted on non-Ivanti apps, verbatim Graph mailbox password queries, Intune device enumeration, Azure Storage listKeys, AKS cluster-admin kubeconfig extraction, Key Vault probing, accepted VM runCommand requests, app-initiated AuditLogs KQL hunting, and the Dec 25 Entra ID Free 7-day log-expiry cliff; also archived live Dec 23 05:00 UTC Statuspage Update #35 showing all 13 ITSM pods still suspended past 49.5 hours.
- **2026-12-23** (Rev B) [Milvus (PyMilvus)](https://breachidents.com/incidents/pymilvus-dec-2026-ci-bot-pypi-trusted-publishing-stealer#rev-revb): Archived official PyMilvus v3.0.7 security release notes (published Dec 23 04:17 UTC, closing Issue #4037 at 04:29 UTC): confirms clean replacement pymilvus==3.0.7 built from 3.0 branch commit 3eaf6a43 (6,224 passing tests), records Milvus's audit of four affected distributions, 16 CI test jobs, and seven days of sre-ci-robot activity across 177 accessible repos, locks production PyPI publishing to v2.6.*/v3.* tags with non-bypassable designated-maintainer approval, and cautions that saved direct download URLs and cached mirror copies may still resolve until invalidated.
- **2026-12-23** (Published) [AdvancedMD](https://breachidents.com/incidents/advancedmd-dec-2026-ehr-platform-unauthorized-activity-outage): Utah-based healthcare cloud provider AdvancedMD shut down its entire EHR, billing, and e-prescribing platform for over five days starting December 17 after detecting unauthorized activity, disrupting 65,000+ US practitioners across 14,000+ practices. Phased recovery began December 22 with forced global password resets while reporting, audit logs (503), and external APIs remain offline. How they got in: Entry method withheld; Report Center 504 alert preceded full shutdown by 10 hours. Reported status: Vendor reports no PHI/PII involvement to date; DrFirst iPrescribe fallback stayed available.
- **2026-12-22** (Published) [Dicker Data](https://breachidents.com/incidents/dicker-data-dec-2026-microsoft-csp-tap-gdap-breach): On December 19-20, an attacker used compromised application credentials and Microsoft Entra ID Temporary Access Passes (TAPs) to bypass MFA across Dicker Data's Microsoft CSP environments, abusing default GDAP admin access across 62 tenancies managed by 53 partners. Published IOCs match the exact three /24 subnets and Python User-Agents seen in ClickDimensions' breach. How they got in: Compromised app credentials + Entra ID TAP MFA bypass; how creds leaked stays undisclosed. What stayed safe: Dicker Data internal systems, ERP, and billing stayed untouched; uncontacted partners stayed unaffected.
- **2026-12-22** (Published) [Sompo Japan Insurance](https://breachidents.com/incidents/sompo-japan-dec-2026-scala-i-entry-27m-records-breach): Sompo Japan warned on December 21 that up to 27.57 million aggregate policyholder, insured, and employee survey records (including 11.62M name/DOB/contact/policy records and 960K free-text entries) may have been exposed after an intruder planted a malicious program on vendor Scala Communications' shared i-entry server on December 4, Scala's second breach affecting Sompo in two months. How they got in: Attacker planted malicious program on Scala i-entry web server; entry flaw stays undisclosed. What stayed safe: Sompo internal core systems stayed untouched; bank accounts, cards, and My Number IDs stayed unaffected.
- **2026-12-22** (Published) [World Wide Web Consortium (W3C)](https://breachidents.com/incidents/w3c-dec-2026-nu-html-checker-ghsa-h42g-x9f9-rgvr-rce-breach): On December 19-20, an attacker exploited a CVSS 9.8 unauthenticated remote code execution flaw (GHSA-h42g-x9f9-rgvr) in W3C's Nu HTML Checker (Saxon 9.1 Schematron Java extensions), pivoted across internal networks for 32 hours, copied account password hashes and staff/board emails, and forced a global W3C password reset while six validation services remain offline. How they got in: Unauthenticated schema/preset Schematron URLs ran Java exec() in Saxon 9.1 (GHSA-h42g-x9f9-rgvr). What stayed safe: Published W3C specifications stayed untouched; standalone vnu CLI runs stayed unaffected.
- **2026-12-22** (Rev B) [Apple (iOS & iPadOS)](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day#rev-revb): Archived CISA KEV catalog 2026.12.22 (released Dec 22 at 17:44:22 UTC, 1,863 entries) adding CVE-2026-145459 with an aggressive 3-day December 25, 2026 remediation deadline under BOD 26-04 and mandatory forensicTriage=Yes (closing the ~23-hour KEV ingestion gap observed at 08:22 UTC).
- **2026-12-22** (Published) [Vercel (skills.sh)](https://breachidents.com/incidents/vercel-skills-sh-dec-2026-leaderboardcoup-ai-skills-stealer): Attackers flooded Vercel's skills.sh directory with 10,025 fake AI coding-agent skills (3,778 on 33 surge.sh sites claiming ~101.4M installs plus 6,247 across 488 GitHub -kit repos), pushing legitimate skills past rank 3,238 to auto-run a self-erasing loader that drops EtherHiding Windows stealer dxgibudget.exe. How they got in: 10,025 fake skills gamed skills.sh Hot and Trending lists to auto-run dxgibudget.exe. What stayed safe: macOS and pure Linux hosts stayed unaffected; legitimate skills stayed untouched.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-23.md`](digests/daily/2026-12-23.md) and [`digests/weekly/2026-W52.md`](digests/weekly/2026-W52.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
