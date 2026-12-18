# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-18` | Stories indexed: `128` | Tracked advisories: `28` (`5` standalone) | Reviewed defender refs: `69`

## Browsable Indexes

- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`CVE-2026-152070`](https://breachidents.com/advisories#CVE-2026-152070) | [Acronis](https://breachidents.com/companies/acronis) | 2 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |
| [`CVE-2026-152079`](https://breachidents.com/advisories#CVE-2026-152079) | [Acronis](https://breachidents.com/companies/acronis) | 2 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |
| [`CVE-2026-146857`](https://breachidents.com/advisories#CVE-2026-146857) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146859`](https://breachidents.com/advisories#CVE-2026-146859) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146868`](https://breachidents.com/advisories#CVE-2026-146868) | [Mitel](https://breachidents.com/companies/mitel) | 3 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146879`](https://breachidents.com/advisories#CVE-2026-146879) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146888`](https://breachidents.com/advisories#CVE-2026-146888) | [Mitel](https://breachidents.com/companies/mitel) | 3 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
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
- [`digests/daily/2026-12-18.md`](digests/daily/2026-12-18.md) and [`digests/weekly/2026-W51.md`](digests/weekly/2026-W51.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
