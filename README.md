# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-18` | Stories indexed: `125` | Tracked advisories: `20` (`4` standalone) | Reviewed defender refs: `58`

## Browsable Indexes

- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`CVE-2026-152070`](https://breachidents.com/advisories#CVE-2026-152070) | [Acronis](https://breachidents.com/companies/acronis) | 1 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |
| [`CVE-2026-152079`](https://breachidents.com/advisories#CVE-2026-152079) | [Acronis](https://breachidents.com/companies/acronis) | 1 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |
| [`CVE-2026-152654`](https://breachidents.com/advisories#CVE-2026-152654) | [SonicWall SMA 1000](https://breachidents.com/companies/sonicwall-sma-1000) | 1 | [Analysis](https://breachidents.com/incidents/sonicwall-dec-2026-sma1000-cve-2026-152654-rest-api-bypass) |
| [`CVE-2026-138442`](https://breachidents.com/advisories#CVE-2026-138442) | [ServiceNow](https://breachidents.com/companies/servicenow) | 1 | [Analysis](https://breachidents.com/incidents/servicenow-dec-2026-ai-platform-cve-2026-138442-sandbox-escape) |
| [`HCSEC-2026-64`](https://breachidents.com/advisories/HCSEC-2026-64) | [HashiCorp](https://breachidents.com/companies/hashicorp) | 5 | [Analysis](https://breachidents.com/incidents/hashicorp-dec-2026-github-bot-ci-release-keys) |
| [`CVE-2026-133146`](https://breachidents.com/advisories#CVE-2026-133146) | [Ping Identity (PingAM)](https://breachidents.com/companies/ping-identity-pingam) | 2 | [Analysis](https://breachidents.com/incidents/ping-identity-dec-2026-pingam-cve-2026-133146-registration-privesc) |
| [`CVE-2026-151754`](https://breachidents.com/advisories#CVE-2026-151754) | [Barracuda Networks (Email Security Gateway)](https://breachidents.com/companies/barracuda-networks-email-security-gateway) | 3 | [Analysis](https://breachidents.com/incidents/barracuda-dec-2026-esg-cve-2026-151754-log-command-injection) |
| [`CVE-2026-154269`](https://breachidents.com/advisories#CVE-2026-154269) | [Drupal Core (JSON:API)](https://breachidents.com/companies/drupal-core-json-api) | 4 | [Analysis](https://breachidents.com/incidents/drupal-dec-2026-jsonapi-cve-2026-154269-access-bypass) |
| [`CVE-2026-120017`](https://breachidents.com/advisories#CVE-2026-120017) | [SAP (NetWeaver AS ABAP)](https://breachidents.com/companies/sap-netweaver-as-abap) | 2 | [Analysis](https://breachidents.com/incidents/sap-dec-2026-netweaver-cve-2026-120017-saml-auth-bypass) |
| [`CVE-2026-63278`](https://breachidents.com/advisories#CVE-2026-63278) | [MikeOSS (Open Legal Products)](https://breachidents.com/companies/mikeoss-open-legal-products) | 3 | [Analysis](https://breachidents.com/incidents/mikeoss-dec-2026-libreoffice-cve-2026-63278-api-keys) |
| [`CVE-2026-105519`](https://breachidents.com/advisories#CVE-2026-105519) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis) | 1 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`CVE-2026-142748`](https://breachidents.com/advisories/CVE-2026-142748) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis), [Trend Micro](https://breachidents.com/companies/trend-micro), [Etherscan](https://breachidents.com/companies/etherscan) | 7 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |

### Recent Material Changes

- **2026-12-18** (Published) [Deloitte](https://breachidents.com/incidents/deloitte-dec-2026-us-payroll-records-breach): Deloitte LLP notified U.S. personnel and state attorneys general on December 11 that an unauthorized third party accessed internal payroll records on September 21, 2026, exposing names, Social Security numbers, birth dates, bank account and routing numbers, corporate card numbers, and pay details. BleepingComputer reported nearly 390,000 employees affected, Vermont recorded 150 residents, and Deloitte's California letter reveals single-bureau Experian monitoring while leaving the entry vector withheld. How they got in: Unauthorized third-party access to internal U.S. payroll records; entry undisclosed. Reported status: Client systems stated unaffected by Deloitte; card expiry dates and CVV codes stayed excluded.
- **2026-12-18** (Published) [Acronis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe): Acronis and Canada's Cyber Centre confirmed limited wild exploitation of two new CVSS 8.8 local privilege escalation flaws (CVE-2026-152079 OS command injection and CVE-2026-152070 log collection auth bypass) in Acronis Backup for cPanel & WHM, forcing newer 1.9.4 servers to downgrade to 1.9.3.1039 while MITRE semver JSON falsely marks 1.9.4 unaffected. How they got in: Low-priv Linux hosting accounts abuse CWE-78 command injection or CWE-863 log flaw. What stayed safe: Acronis Backup for Plesk (build 1.8.13.666) and patched cPanel 1.9.3.1039 builds stayed safe.
- **2026-12-18** (Published) [SonicWall SMA 1000](https://breachidents.com/incidents/sonicwall-dec-2026-sma1000-cve-2026-152654-rest-api-bypass): SonicWall warned on December 17 of suspected wild exploitation attempts targeting CVE-2026-152654 (SNWLID-2026-0024, CVSS 9.8, CWE-288), an unauthenticated management REST API bypass in SMA 1000 12.4.x appliances allowing config changes and root OS takeover over SSH, while SMA 1000 12.5.x and SMA 100 Series stay unaffected. How they got in: Unauthenticated CWE-288 bypass on SMA 1000 12.4.x REST API enabling root SSH takeover. What stayed safe: SMA 1000 12.5.x builds and SMA 100 Series appliances stayed unaffected and safe.
- **2026-12-18** (Published) [ServiceNow](https://breachidents.com/incidents/servicenow-dec-2026-ai-platform-cve-2026-138442-sandbox-escape): ServiceNow disclosed CVE-2026-138442 (CVSS 4.0 9.3, CWE-470) on December 17, an unauthenticated script sandbox escape in ServiceNow AI Platform allowing arbitrary code execution. ServiceNow's MITRE CNA record confirms limited pre-patch exploitation and direct victim notices while its parallel KB3241765 advisory claims zero evidence of malicious exploitation. How they got in: Unauthenticated CWE-470 script sandbox escape executing arbitrary code on instances. What stayed safe: Patched W46+ and W48 ServiceNow builds and updated hosted cloud instances stayed safe.
- **2026-12-18** (Published) [Ledger](https://breachidents.com/incidents/ledger-dec-2026-yotpo-hardware-wallet-order-breach): Hardware wallet maker Ledger notified customers on December 17 that unauthorized access to an internal Yotpo system exposed customer names, emails, and wallet order details, while Ledger storefronts, payment data, devices, and 24-word recovery phrases stayed untouched. How they got in: Unauthorized access to Yotpo internal system holding synced Ledger review records. What stayed safe: Ledger website, payment data, hardware devices, software, and recovery phrases stayed safe.
- **2026-12-18** (Rev C) [Yotpo](https://breachidents.com/incidents/yotpo-dec-2026-internal-system-merchant-customer-breach#rev-revc): Expanded the Yotpo SaaS supply-chain cascade with Ledger as the fourth confirmed downstream victim following Ledger's December 17 customer notification confirming exposed names, emails, and hardware-wallet order metadata, Yotpo suspension, credential rotation, and CNIL filing while Ledger devices and 24-word recovery phrases stayed safe.
- **2026-12-17** (Rev B) [Redis](https://breachidents.com/incidents/redis-dec-2026-ci-github-actions-signing-key-breach#rev-revb): Archived Redis's December 17 23:26 UTC release-review closure confirming zero software modification across Redis Open Source, Redis Software, Redis Cloud, Redis modules, official Docker Hub images, client libraries, external package registries (crates.io, PyPI, npm, Maven Central), and Terraform provider v2.21.0 (all 13 platform binaries rebuilt byte-for-byte from tagged source). Added Redis's confirmation that GitHub held public module workflows for approval (none approved), that the jsonpath_rs crates.io token never reached attacker jobs and was revoked Dec 16, that APT/RPM re-signed packages pass new KMS checks and reject the old key, and that new Redis releases remain paused during build-pipeline restoration.
- **2026-12-17** (Rev H) [HashiCorp](https://breachidents.com/incidents/hashicorp-dec-2026-github-bot-ci-release-keys#rev-revh): Archived HashiCorp's December 17 (20:22 UTC HCSEC-2026-64 / 20:25 UTC Statuspage 01M9W3KK98B4ENHPNQQ8FFCM7A) investigation closure for HCP Terraform: HashiCorp found no evidence that customer data was accessed through a compromise of the HCP Terraform platform or its cryptographic systems across any region, explained that the 133-hour precautionary shutdown followed two overlapping paths (Dec 5 internal CI activity and suspected malicious use of customer API tokens within existing permissions across a small subset of directly notified customer organizations), and confirmed HCP Terraform never stores plaintext API tokens (authenticating strictly with one-way HMAC-SHA512 hashes).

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
