# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-20` | Stories indexed: `140` | Tracked advisories: `29` (`14` standalone) | Reviewed defender refs: `79`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-20 UTC | Organizations documented: 7 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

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

See all 15 documented multi-company vendor chains in [`indexes/chain-disclosures.md`](indexes/chain-disclosures.md) or [`data/chain-disclosures.json`](data/chain-disclosures.json).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`CVE-2026-131914`](https://breachidents.com/advisories/CVE-2026-131914) | [Idunno.AntiCsrf](https://breachidents.com/companies/idunno-anticsrf) | 4 | [Analysis](https://breachidents.com/incidents/idunno-anticsrf-nov-2026-cve-2026-131914-aspnet-deserialization-rce) |
| [`CVE-2026-152070`](https://breachidents.com/advisories/CVE-2026-152070) | [Acronis](https://breachidents.com/companies/acronis) | 2 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |
| [`CVE-2026-152079`](https://breachidents.com/advisories/CVE-2026-152079) | [Acronis](https://breachidents.com/companies/acronis) | 2 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |
| [`CVE-2026-146857`](https://breachidents.com/advisories#CVE-2026-146857) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146859`](https://breachidents.com/advisories#CVE-2026-146859) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146868`](https://breachidents.com/advisories/CVE-2026-146868) | [Mitel](https://breachidents.com/companies/mitel) | 3 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146879`](https://breachidents.com/advisories#CVE-2026-146879) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146888`](https://breachidents.com/advisories/CVE-2026-146888) | [Mitel](https://breachidents.com/companies/mitel) | 3 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-155111`](https://breachidents.com/advisories#CVE-2026-155111) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-155112`](https://breachidents.com/advisories#CVE-2026-155112) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-155117`](https://breachidents.com/advisories#CVE-2026-155117) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-142383`](https://breachidents.com/advisories/CVE-2026-142383) | [Fortinet (FortiWeb)](https://breachidents.com/companies/fortinet-fortiweb) | 4 | [Analysis](https://breachidents.com/incidents/fortinet-dec-2026-fortiweb-cve-2026-142383-auth-bypass) |

### Recent Material Changes

- **2026-12-20** (Rev C) [FreshBooks](https://breachidents.com/incidents/freshbooks-dec-2026-accounting-platform-security-shutdown#rev-revc): Archived FreshBooks Statuspage incidents JSON (Dec 20 22:54 UTC) confirming main incident dt5v35rvyq3f resolved at 5:53 PM ET (22:53 UTC, 80h 31m after initial shutdown) with all ten original core services operational and data export functionality restored in the 20:54 UTC FAQ update, while FreshBooks added a brand-new 11th Statuspage component (FreshBooks MCP) and immediately placed it into standalone critical major_outage incident xgxr1t2kl0vz ("FreshBooks - MCP") at 5:54 PM ET alongside disabled AI Invoice builder and automatic bank categorization.
- **2026-12-20** (Published) [Rollbit](https://breachidents.com/incidents/rollbit-dec-2026-getid-checkin-kyc-dev-breach): Rollbit co-founder Razer published a full December 2026 breach email from KYC vendor GetID / Checkin.com disclosing a December 17 development-cluster intrusion and platform flaw that triangulated a potential match to one Rollbit-linked individual's name and unexpired ID number. How they got in: Unauthorized dev-cluster access and cross-tenant flaw at KYC vendor Checkin.com / GetID. Reported status: Rollbit's own systems untouched; GetID reports no ID photos, selfies, emails, or financial data.
- **2026-12-20** (Published) [Checkin.com / GetID](https://breachidents.com/incidents/checkin-getid-dec-2026-dev-cluster-kyc-support-data-breach): Identity verification vendor Checkin.com / GetID notified customers of a December 17 breach in its development cluster, where an attacker viewed KYC data uploaded for support tickets and exploited a platform flaw to reach other tenants' full names, personal IDs, and document numbers. How they got in: Unauthorized dev-cluster access chained with an undisclosed cross-tenant platform vulnerability. Reported status: Production and sandbox reported not breached; no ID images, selfies, emails, or auth data exposed.
- **2026-12-20** (Rev B) [FreshBooks](https://breachidents.com/incidents/freshbooks-dec-2026-accounting-platform-security-shutdown#rev-revb): Archived FreshBooks Statuspage Update #16 (Dec 20 09:32 AM ET / 14:32 UTC, moving incident dt5v35rvyq3f to monitoring after 72h 11m offline, restoring login and FreshBooks Support while moving nine components to degraded_performance) alongside FreshBooks's official December 20 Incident FAQ (Zendesk article 51288418846861, edited 17:09 UTC) confirming engagement of independent cybersecurity experts, ongoing account-data completeness checks, continued partner payment processing, and four features kept offline: MCP connections to ChatGPT and Claude, AI Invoice builder, data export functionality, and automatic bank expense categorization.
- **2026-12-20** (Rev D) [ScyllaDB](https://breachidents.com/incidents/scylladb-dec-2026-cloud-control-plane-cql-passwords-breach#rev-revd): Archived ScyllaDB Cloud Statuspage Update #12 (Dec 20 16:34 UTC) confirming ScyllaDB has replaced all host keys across ScyllaDB Cloud, is now replacing customer nodes platform-wide as an additional precaution, and is keeping new account creation unavailable until further notice.
- **2026-12-20** (Rev B) [GMO Internet (Onamae.com & ConoHa WING)](https://breachidents.com/incidents/gmo-internet-dec-2026-onamae-conoha-shared-hosting-rebuild#rev-revb): Archived GMO Internet's December 20 16:00 JST (07:00 UTC) final restoration report confirming 100% web-server recovery at 15:30 JST after a seven-day shutdown, full OS reinstallation with latest software, an earlier pre-December 12 06:00 JST clean-backup cutoff (nearly 14 hours earlier than the 19:50 JST detection time), ongoing display fixes for customized sites, formal closure of periodic updates, and explicit withholding of technical root-cause details.
- **2026-12-20** (Published) [Government of Alberta](https://breachidents.com/incidents/alberta-dec-2026-dev-test-systems-350k-citizens-breach): The Government of Alberta disclosed that an intruder breached government systems and leaked personal records online for an estimated 350,000 individuals including names, birthdates, addresses, Alberta Health Care numbers, and SINs after officials confirmed real citizen data sat inside development and testing systems. How they got in: Intruder breached Alberta dev/test systems holding real PII; entry path withheld. Reported status: Core online services stayed largely available with brief hardening windows; scope review ongoing.
- **2026-12-20** (Published) [CSG Systems (CSG Forte)](https://breachidents.com/incidents/csg-forte-dec-2026-cyberattack-payment-billing-shutdown): Billing and payments provider CSG Systems confirmed a cyberattack and FBI collaboration as its CSG Forte payment gateway kept 26 of 30 card, ACH, settlement, and API components degraded past 73 hours and halted customer bill printing at utilities including DC Water. How they got in: CSG confirmed a cyberattack and FBI response; entry vector and data scope withheld. Reported status: Four Forte support and E2EE components stayed operational; DC Water saw no data compromise yet.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-20.md`](digests/daily/2026-12-20.md) and [`digests/weekly/2026-W51.md`](digests/weekly/2026-W51.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
