# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-17` | Stories indexed: `120` | Tracked advisories: `16` (`4` standalone) | Reviewed defender refs: `48`

## Browsable Indexes

- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`CVE-2026-133146`](https://breachidents.com/advisories#CVE-2026-133146) | [Ping Identity (PingAM)](https://breachidents.com/companies/ping-identity-pingam) | 2 | [Analysis](https://breachidents.com/incidents/ping-identity-dec-2026-pingam-cve-2026-133146-registration-privesc) |
| [`CVE-2026-151754`](https://breachidents.com/advisories#CVE-2026-151754) | [Barracuda Networks (Email Security Gateway)](https://breachidents.com/companies/barracuda-networks-email-security-gateway) | 3 | [Analysis](https://breachidents.com/incidents/barracuda-dec-2026-esg-cve-2026-151754-log-command-injection) |
| [`CVE-2026-154269`](https://breachidents.com/advisories#CVE-2026-154269) | [Drupal Core (JSON:API)](https://breachidents.com/companies/drupal-core-json-api) | 4 | [Analysis](https://breachidents.com/incidents/drupal-dec-2026-jsonapi-cve-2026-154269-access-bypass) |
| [`CVE-2026-120017`](https://breachidents.com/advisories#CVE-2026-120017) | [SAP (NetWeaver AS ABAP)](https://breachidents.com/companies/sap-netweaver-as-abap) | 2 | [Analysis](https://breachidents.com/incidents/sap-dec-2026-netweaver-cve-2026-120017-saml-auth-bypass) |
| [`CVE-2026-63278`](https://breachidents.com/advisories#CVE-2026-63278) | [MikeOSS (Open Legal Products)](https://breachidents.com/companies/mikeoss-open-legal-products) | 3 | [Analysis](https://breachidents.com/incidents/mikeoss-dec-2026-libreoffice-cve-2026-63278-api-keys) |
| [`CVE-2026-105519`](https://breachidents.com/advisories#CVE-2026-105519) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis) | 1 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`CVE-2026-142748`](https://breachidents.com/advisories/CVE-2026-142748) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis), [Trend Micro](https://breachidents.com/companies/trend-micro), [Etherscan](https://breachidents.com/companies/etherscan) | 7 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`CVE-2026-145705`](https://breachidents.com/advisories/CVE-2026-145705) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis), [Etherscan](https://breachidents.com/companies/etherscan) | 3 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`CVE-2026-142383`](https://breachidents.com/advisories#CVE-2026-142383) | [Fortinet (FortiWeb)](https://breachidents.com/companies/fortinet-fortiweb) | 3 | [Analysis](https://breachidents.com/incidents/fortinet-dec-2026-fortiweb-cve-2026-142383-auth-bypass) |
| [`CVE-2026-131524`](https://breachidents.com/advisories#CVE-2026-131524) | [Cisco (Secure Firewall ASA & FTD)](https://breachidents.com/companies/cisco-secure-firewall-asa-ftd) | 3 | [Analysis](https://breachidents.com/incidents/cisco-dec-2026-asa-ftd-vpn-rce-cve-2026-131524) |
| [`CVE-2026-131525`](https://breachidents.com/advisories#CVE-2026-131525) | [Cisco (Secure Firewall ASA & FTD)](https://breachidents.com/companies/cisco-secure-firewall-asa-ftd) | 1 | [Analysis](https://breachidents.com/incidents/cisco-dec-2026-asa-ftd-vpn-rce-cve-2026-131524) |
| [`HCSEC-2026-64`](https://breachidents.com/advisories/HCSEC-2026-64) | [HashiCorp](https://breachidents.com/companies/hashicorp) | 4 | [Analysis](https://breachidents.com/incidents/hashicorp-dec-2026-github-bot-ci-release-keys) |

### Recent Material Changes

- **2026-12-17** (Rev B) [Barracuda Networks (Email Security Gateway)](https://breachidents.com/incidents/barracuda-dec-2026-esg-cve-2026-151754-log-command-injection#rev-revb): Archived CISA KEV 2026.12.17 (20:04:47 UTC) adding CVE-2026-151754 with a three-day December 20 BOD 26-04 deadline and forensicTriage set to Yes, alongside MITRE CISA ADP's 18:50:48 UTC update flipping Exploitation from "none" to "active" roughly 23 hours after Barracuda's initial disclosure.
- **2026-12-17** (Rev B) [Drupal Core (JSON:API)](https://breachidents.com/incidents/drupal-dec-2026-jsonapi-cve-2026-154269-access-bypass#rev-revb): Archived CISA KEV 2026.12.17 (20:04:47 UTC) adding CVE-2026-154269 (CWE-862, dueDate 2026-12-20, forensicTriage No under BOD 26-04), alongside live 20:18–20:20 UTC verification proving both MITRE CVE.org (HTTP 404 CVE_RECORD_DNE) and NIST NVD 2.0 (totalResults: 0) still had zero CVE record over 26 hours after Drupal confirmed active wild exploitation.
- **2026-12-17** (Published) [Ping Identity (PingAM)](https://breachidents.com/incidents/ping-identity-dec-2026-pingam-cve-2026-133146-registration-privesc): On December 17, Ping Identity disclosed CVE-2026-133146 (SECADV202609, CVSS 4.0 9.5 Critical with exploitMaturity ATTACKED) across eight PingAM release trains (7.0.0–8.1.1), where unhardened self-hosted deployments exposing self-service registration in the top-level realm let attackers register a reserved identity for temporary elevated access. CISA added the flaw to KEV at 20:04 UTC with a December 20 deadline and mandatory forensic triage even while CISA ADP and NVD still listed Exploitation as none. How they got in: Self-service registration collides with a reserved PingAM identity. What stayed safe: Hardened deployments with top-level registration closed stayed unaffected and safe.
- **2026-12-17** (Published) [SAP (NetWeaver AS ABAP)](https://breachidents.com/incidents/sap-dec-2026-netweaver-cve-2026-120017-saml-auth-bypass): Active automated attacks are exploiting CVE-2026-120017 (CVSS 10.0, SAP Note 3849308), an improper SAML 2.0 cryptographic signature check in SAP NetWeaver AS ABAP that lets unauthenticated attackers post unsigned responses to impersonate DDIC and SAP* without touching the corporate identity provider. CISA added the flaw to KEV on December 16 with a December 19 BOD 26-04 deadline and mandatory forensic triage, while SAP's MITRE CNA and NVD CPE records omit SAP_BASIS 804 and 918 listed by Onapsis. How they got in: Unsigned SAMLResponse forged to ABAP ACS or ICF endpoint. What stayed safe: Patched ABAP systems and off-internet SAML hosts stayed unaffected and safe.
- **2026-12-17** (Published) [Lowe's (lowes.com)](https://breachidents.com/incidents/lowes-dec-2026-cdn-react-webrtc-card-skimmer): On December 15, an unknown attacker modified React (react@18.3.1.js) on Lowe's own Akamai CDN (www.lowescdn.com) for ~9.5 hours, injecting a 316-character loader from topadi.com that streamed an RSA-encrypted WebRTC checkout skimmer stealing card numbers, CVVs, and customer PII while hiding from browser Network tabs. Because the file carried a 1-year Cache-Control header and zero SRI, browsers cached the tampered bundle; passive OSINT unmasks the NameSilo loader and signaling CNAMEs on Hong Kong dingzhi888/dingzhi999 hosts. How they got in: Unknown how attacker modified first-party react@18.3.1.js on www.lowescdn.com. Reported status: Masked saved cards ignored, file restored clean Dec 15, and DMARC p=reject enforced.
- **2026-12-17** (Published) [Barracuda Networks (Email Security Gateway)](https://breachidents.com/incidents/barracuda-dec-2026-esg-cve-2026-151754-log-command-injection): On December 16, Barracuda Networks and Mandiant disclosed CVE-2026-151754 (CVSS 4.0 9.2, MNDT-2026-0059), an actively exploited unauthenticated OS command injection flaw in Barracuda Email Security Gateway web mail-log processing where attackers already gained root, planted persistent files, and erased logs. On December 17 at 20:04 UTC, CISA added CVE-2026-151754 to KEV with a December 20 BOD 26-04 deadline and mandatory forensic triage after flipping CISA ADP from Exploitation "none" to "active" at 18:50 UTC. How they got in: Unauth web endpoint executed crafted mail-log metadata as OS commands. What stayed safe: Other Barracuda products and off-internet ESG admin planes stayed unaffected and safe.
- **2026-12-17** (Published) [Drupal Core (JSON:API)](https://breachidents.com/incidents/drupal-dec-2026-jsonapi-cve-2026-154269-access-bypass): On December 16, the Drupal Security Team confirmed active in-the-wild exploitation of SA-CORE-2026-020 (CVE-2026-154269), an unauthenticated Critical (17/25) information-disclosure flaw in core JSON:API forcing a rare one-off backport for end-of-life Drupal 10 (10.6.24) across 128,000+ reporting sites. On December 17 at 20:04 UTC, CISA added CVE-2026-154269 (CWE-862) to KEV with a December 20 BOD 26-04 deadline even while MITRE CVE.org still returns HTTP 404 and NVD returns zero records 26 hours post-disclosure. How they got in: Unauthenticated filter, sort & config queries bypassed access checks. What stayed safe: Sites outside JSON API, stored content, and server execution stayed untouched and safe.
- **2026-12-17** (Rev C) [Woolworths Group](https://breachidents.com/incidents/woolworths-dec-2026-14m-customer-breach-180m-ecommerce-shutdown#rev-revc): Archived iTnews's December 16 reporting on SecurityDiscovery researcher Volodymyr Diachenko finding stolen Woolworths data on an unauthenticated Python HTTP server for 3–4 days (file-name timestamps starting December 1, pet-telehealth hashed passwords and pet-insurance claim images, and BIG W, Everyday Market, and Everyday Rewards parcel-tracking records, emailed to Woolworths on December 8 with no reply) alongside Woolworths' confirmed statement that it obtained an interim NSW Supreme Court injunction while calling online leak claims unverified.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`digests/daily/2026-12-17.md`](digests/daily/2026-12-17.md) and [`digests/weekly/2026-W51.md`](digests/weekly/2026-W51.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
