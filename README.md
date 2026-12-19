# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-19` | Stories indexed: `128` | Tracked advisories: `28` (`13` standalone) | Reviewed defender refs: `69`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-19 UTC | Organizations documented: 5 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Yotpo](https://breachidents.com/companies/yotpo) (origin) | Dec 10, 2026 | Yotpo internal system holding merchant shopper names, emails, phone numbers, postal addresses, and order and product details | Initial entry path withheld by vendor | Rev C (Dec 18, 2026) | [Yotpo Official Blog (Tomer Tagrin, CEO)](https://breachidents.com/incidents/yotpo-dec-2026-internal-system-merchant-customer-breach#receipt-yt-ceo-notice) (primary receipt) |
| [Filter by Molly-Mae](https://breachidents.com/companies/filter-by-molly-mae) (confirmed link) | Dec 13, 2026 | Customer names, email addresses, and phone numbers in Yotpo loyalty data (wider scope under check) | Total count of affected Filter by Molly-Mae customers and final confirmation of whether postal addresses applied to this specific merchant. | Initial filing | [Filter by Molly-Mae (MMH International Ltd)](https://breachidents.com/incidents/filter-by-molly-mae-dec-2026-yotpo-loyalty-breach#receipt-mm-notice) (primary receipt) |
| [Barnes & Noble](https://breachidents.com/companies/barnes-noble) (confirmed link) | Dec 14, 2026 | First and last names, email addresses, some phone numbers, and order details held by Yotpo | Total count of affected Barnes & Noble and Paper Source customers, exact date range of affected orders, and whether B&N rotated or | Initial filing | [Barnes & Noble and Paper Source](https://breachidents.com/incidents/barnes-and-noble-dec-2026-yotpo-customer-order-breach#receipt-bn-notice) (primary receipt) |
| [Lumene](https://breachidents.com/companies/lumene) (confirmed link) | Dec 14, 2026 | Names, email addresses, and some phone numbers of Lumene webshop customers held in Yotpo | Total count of affected Lumene customers and Yotpo's underlying root cause. | Initial filing | [Lumene Group](https://breachidents.com/incidents/lumene-dec-2026-yotpo-reviews-loyalty-breach#receipt-lm-notice) (primary receipt) |
| [Ledger](https://breachidents.com/companies/ledger) (confirmed link) | Dec 17, 2026 | Customer names, email addresses, and wallet order metadata (date, order ID, product) at Yotpo | The initial entry vector into Yotpo's internal system and the total number of affected merchant brands among Yotpo's 35,000+ client stores. | Initial filing | [Decrypt (Jose Antonio Lanz, quoting Ledger customer email)](https://breachidents.com/incidents/ledger-dec-2026-yotpo-hardware-wallet-order-breach#receipt-ld-decrypt) (archived secondary note) |

Source: [breachidents.com](https://breachidents.com/chains#chain-yotpo-2026-saas-cascade) (CC BY 4.0; preserve canonical and receipt links).

See all 13 documented multi-company vendor chains in [`indexes/chain-disclosures.md`](indexes/chain-disclosures.md) or [`data/chain-disclosures.json`](data/chain-disclosures.json).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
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
| [`CVE-2026-152654`](https://breachidents.com/advisories#CVE-2026-152654) | [SonicWall SMA 1000](https://breachidents.com/companies/sonicwall-sma-1000) | 1 | [Analysis](https://breachidents.com/incidents/sonicwall-dec-2026-sma1000-cve-2026-152654-rest-api-bypass) |

### Recent Material Changes

- **2026-12-18** (Rev B) [Acronis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe#rev-revb): Archived CISA KEV catalog 2026.12.18 (released Dec 18 19:46:51 UTC) adding both CVE-2026-152079 and CVE-2026-152070 with a January 1, 2027 federal remediation deadline (forensicTriage: No) plus CISA ADP's 21:20 UTC flip from Exploitation: none to active, confirming Acronis's MITRE CNA JSON STILL omits vulnerable branch 1.9.4 (lessThan 1.9.3.1039 with defaultStatus unaffected).
- **2026-12-18** (Rev B) [Mitel](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves#rev-revb): Archived CISA KEV catalog 2026.12.18 (released Dec 18 19:46:51 UTC) adding all eight exploited Mitel CVEs with an emergency 3-day Monday December 21 federal remediation deadline and mandatory BOD 26-04 forensic triage (forensicTriage: Yes) on seven of the eight flaws (excluding CVE-2026-146879), plus CISA ADP's 21:21 UTC flip from Exploitation: none to active on CVE-2026-146868. Auto-promoted /advisories/CVE-2026-146868 and /advisories/CVE-2026-146888 into standalone advisory hubs.
- **2026-12-18** (Published) [Quest Diagnostics](https://breachidents.com/incidents/quest-diagnostics-dec-2026-quanum-lsm-2-45m-patient-breach): Quest Diagnostics disclosed in a December 18 SEC Form 8-K (Item 8.01) that an unauthorized party accessed its Quanum Lab Services Manager (LSM) portal, discovered October 21, 2026, exposing demographics, Social Security numbers, lab tests ordered, diagnosis codes, results, and health insurance IDs for approximately 2.45 million individuals. Quest filed under Item 8.01 claiming no material business impact while withholding the entry vector; passive RDAP places Quanum on Oracle infrastructure separate from Quest's Azure corporate domain. How they got in: Unauthorized access to Quanum Lab Services Manager (LSM); entry undisclosed. What stayed safe: Core clinical laboratory operations and patient testing stayed operational and safe.
- **2026-12-18** (Published) [FreshBooks](https://breachidents.com/incidents/freshbooks-dec-2026-accounting-platform-security-shutdown): FreshBooks took its entire cloud accounting platform offline on December 17 at 9:21 AM ET across all ten status components, including invoicing, payments, payroll, expenses, mobile apps, and support, labeling the shutdown emergency maintenance for nearly 26 hours before admitting a security threat on December 18. By late December 18 the platform remained down heading into the weekend while FreshBooks stated it saw no indication customer account data was impacted. How they got in: Security threat targeting FreshBooks systems; entry undisclosed. Reported status: Customer account data reported unaffected to date; full forensic review ongoing.
- **2026-12-18** (Published) [Mitel](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves): Mitel confirmed on December 17 in MISA-2026-0015 Revision 3.0 that attackers are actively exploiting eight vulnerabilities across MiCollab and MiVoice Business SVI, led by CVSS 9.9 arbitrary file upload (CVE-2026-146868) and CVSS 9.0 AWV command injection (CVE-2026-146888), while patching seven companion bugs including two CVSS 10.0 flaws. Lupovis caught attackers dropping webshells in /home/e-smith/awc/slides/, yet zero of the eight CVEs are in CISA KEV and CISA ADP still marks all five enriched records Exploitation: none. How they got in: 8 exploited flaws (CVSS 9.9 upload, 9.0 cmd injection, hard-coded creds). What stayed safe: Patched MiCollab 10.3 HF1 and MiVB SVI R2.1.0.9-06 builds and internal-only AWV interfaces stayed safe.
- **2026-12-18** (Rev B) [Fortinet (FortiWeb)](https://breachidents.com/incidents/fortinet-dec-2026-fortiweb-cve-2026-142383-auth-bypass#rev-revb): Archived Fortinet PSIRT's December 18 FG-IR-26-280 update (published 42–45 hours after CISA KEV and one day before CISA's December 19 deadline): flipped Known Exploited from No to Yes, added an official workaround (disable HTTP/HTTPS on internet-facing interfaces), added a STIX export, and released five official attacker IOC IPs (23.165.56.137, 45.148.124.127, 144.124.230.104, 116.202.171.167, 179.184.27.8). Added live Dec 18 RDAP mapping proving zero overlap with Lava Security's 10 earlier wild IPs, spanning Infocrest Systems (ARIN), TrafficTransitSolution (DE), VDSINA/Servers Tech FZCO (NL), Hetzner (DE), and Telefônica Brasil (BR), plus five reviewed indicator defenderReferences.
- **2026-12-18** (Published) [Deloitte](https://breachidents.com/incidents/deloitte-dec-2026-us-payroll-records-breach): Deloitte LLP notified U.S. personnel and state attorneys general on December 11 that an unauthorized third party accessed internal payroll records on September 21, 2026, exposing names, Social Security numbers, birth dates, bank account and routing numbers, corporate card numbers, and pay details. BleepingComputer reported nearly 390,000 employees affected, Vermont recorded 150 residents, and Deloitte's California letter reveals single-bureau Experian monitoring while leaving the entry vector withheld. How they got in: Unauthorized third-party access to internal U.S. payroll records; entry undisclosed. Reported status: Client systems stated unaffected by Deloitte; card expiry dates and CVV codes stayed excluded.
- **2026-12-18** (Published) [Acronis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe): Acronis and Canada's Cyber Centre confirmed limited wild exploitation of two new CVSS 8.8 local privilege escalation flaws (CVE-2026-152079 OS command injection and CVE-2026-152070 log collection auth bypass) in Acronis Backup for cPanel & WHM, forcing newer 1.9.4 servers to downgrade to 1.9.3.1039 while MITRE semver JSON falsely marks 1.9.4 unaffected. How they got in: Low-priv Linux hosting accounts abuse CWE-78 command injection or CWE-863 log flaw. What stayed safe: Acronis Backup for Plesk (build 1.8.13.666) and patched cPanel 1.9.3.1039 builds stayed safe.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-19.md`](digests/daily/2026-12-19.md) and [`digests/weekly/2026-W51.md`](digests/weekly/2026-W51.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
