# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-17` | Stories indexed: `113` | Tracked advisories: `11` (`4` standalone) | Reviewed defender refs: `28`

## Browsable Indexes

- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`CVE-2026-105519`](https://breachidents.com/advisories#CVE-2026-105519) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis) | 1 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`CVE-2026-142748`](https://breachidents.com/advisories/CVE-2026-142748) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis), [Trend Micro](https://breachidents.com/companies/trend-micro), [Etherscan](https://breachidents.com/companies/etherscan) | 7 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`CVE-2026-145705`](https://breachidents.com/advisories/CVE-2026-145705) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis), [Etherscan](https://breachidents.com/companies/etherscan) | 3 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`CVE-2026-142383`](https://breachidents.com/advisories#CVE-2026-142383) | [Fortinet (FortiWeb)](https://breachidents.com/companies/fortinet-fortiweb) | 3 | [Analysis](https://breachidents.com/incidents/fortinet-dec-2026-fortiweb-cve-2026-142383-auth-bypass) |
| [`CVE-2026-131524`](https://breachidents.com/advisories#CVE-2026-131524) | [Cisco (Secure Firewall ASA & FTD)](https://breachidents.com/companies/cisco-secure-firewall-asa-ftd) | 3 | [Analysis](https://breachidents.com/incidents/cisco-dec-2026-asa-ftd-vpn-rce-cve-2026-131524) |
| [`CVE-2026-131525`](https://breachidents.com/advisories#CVE-2026-131525) | [Cisco (Secure Firewall ASA & FTD)](https://breachidents.com/companies/cisco-secure-firewall-asa-ftd) | 1 | [Analysis](https://breachidents.com/incidents/cisco-dec-2026-asa-ftd-vpn-rce-cve-2026-131524) |
| [`HCSEC-2026-64`](https://breachidents.com/advisories/HCSEC-2026-64) | [HashiCorp](https://breachidents.com/companies/hashicorp) | 4 | [Analysis](https://breachidents.com/incidents/hashicorp-dec-2026-github-bot-ci-release-keys) |
| [`CVE-2026-140097`](https://breachidents.com/advisories/CVE-2026-140097) | [Vite (LILITH_VITE_V3)](https://breachidents.com/companies/vite-lilith-vite-v3) | 3 | [Analysis](https://breachidents.com/incidents/vite-nov-2026-cve-2026-140097-lilith-ai-credential-stealer) |
| [`GHSA-p4f5-76q4-ffq7`](https://breachidents.com/advisories#GHSA-p4f5-76q4-ffq7) | [Vite (LILITH_VITE_V3)](https://breachidents.com/companies/vite-lilith-vite-v3) | 2 | [Analysis](https://breachidents.com/incidents/vite-nov-2026-cve-2026-140097-lilith-ai-credential-stealer) |
| [`ADV260002`](https://breachidents.com/advisories#ADV260002) | [Microsoft 365 (Exchange Online)](https://breachidents.com/companies/microsoft-365-exchange-online) | 2 | [Analysis](https://breachidents.com/incidents/microsoft-365-dec-2026-softseal-adv260002-spoofing) |
| [`CVE-2026-129514`](https://breachidents.com/advisories#CVE-2026-129514) | [Hex (hex.pm)](https://breachidents.com/companies/hex-hex-pm) | 1 | [Analysis](https://breachidents.com/incidents/hex-pm-nov-2026-ai-agent-binary-to-term-rce) |

### Recent Material Changes

- **2026-12-17** (Rev H) [Microsoft IIS (NemesIIS)](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign#rev-revh): Added December 16 primary government and vendor confirmations for companion flaw IIS2Bleed (CVE-2026-145705, CWE-125, CVSS 7.5 Windows HTTP.sys out-of-bounds read leaking privileged server heap memory): Microsoft MSRC revision 1.1 confirmed reliable evidence of active exploitation while leaving its machine-readable exploited flag set to No, CISA added CVE-2026-145705 to KEV 2026.12.16 (due December 19, CISA ADP SSVC Active / Automatable), and Siemens SADP flagged 20 industrial, building, and rail product families.
- **2026-12-16** (Published) [Fortinet (FortiWeb)](https://breachidents.com/incidents/fortinet-dec-2026-fortiweb-cve-2026-142383-auth-bypass): Attackers are actively exploiting Fortinet FortiWeb CVE-2026-142383 (FG-IR-26-280, CVSS 9.8, CWE-22), an unauthenticated GUI path-confusion bypass that reaches internal fwbcgi to create persistent rogue administrators that survive firmware upgrades. Within two hours of exposure, intruders stole full config backups and TLS private keys, decrypted stored credentials, and rewrote WAF server pools to proxy directly into internal apps while CISA set a December 19 KEV forensic triage deadline. How they got in: Unauthenticated %3f traversal bypasses login and forges Cgiinfo admin. What stayed safe: Patched FortiWeb releases (8.0.6+ and 7.x fixes) and internal-only admin GUIs stayed safe.
- **2026-12-16** (Published) [Redis](https://breachidents.com/incidents/redis-dec-2026-ci-github-actions-signing-key-breach): On December 16, Redis disclosed that an attacker breached a test-results service on December 13, read stored credentials, and used compromised engineer GitHub tokens on December 14 to push secret-dumping workflows across nine public and internal repos, stealing 8.4 MB of backups from 26 entry-level databases and compromising the legacy packages.redis.io signing key. Primary GitHub API forensics recover the exact two-stage hex-dump and self-committing API exfil commits targeting memtier_benchmark's Build environment. How they got in: Attacker entered a Redis test-results service Dec 13 to steal keys; entry method undisclosed. What stayed safe: Official Redis client libraries unaffected; higher Redis Cloud tiers stayed untouched and safe.
- **2026-12-16** (Published) [Cisco (Secure Firewall ASA & FTD)](https://breachidents.com/incidents/cisco-dec-2026-asa-ftd-vpn-rce-cve-2026-131524): On December 16, Cisco PSIRT disclosed CVE-2026-131524 (CVSS 10.0, CWE-122), an actively exploited unauthenticated heap buffer overflow in the ASA and FTD VPN web server allowing root code execution with zero workarounds across 133 ASA and 60 FTD releases. Although quietly patched in September 2026 grouped hardening builds, CISA added it to KEV with a December 19 deadline and forensic triage mandate while four companion SSL VPN flaws require December builds. How they got in: Unauthenticated HTTP request overflows internal buffer in ASA/FTD VPN web server (CWE-122). What stayed safe: Cisco Secure FMC unaffected; appliances with SSL VPN and IKEv2 client services disabled stayed safe.
- **2026-12-16** (Published) [Julia Programming Language (JuliaLang)](https://breachidents.com/incidents/julialang-dec-2026-cryptic-ci-sealing-key-secrets-breach): On December 16, JuliaLang maintainers disclosed a wide-scale compromise of cryptic-protected CI secrets after a reused May 2026 base CI sealing key leaked in SciML benchmarks output and a test repo contained a checked-in sealing key. Primary GitHub Actions forensics on SciML/SciMLBenchmarksOutput uncover 21 attacker runs on December 7 (10:33–12:03 UTC) probing self-hosted runners, ntfy.sh exfil, and AWS OIDC signing roles before turbopuffer caught the intrusion. How they got in: Reused May base CI cryptic key leaked in SciML benchmarks output plus checked-in test-repo key. What stayed safe: AWS Bedrock calls blocked; PyPI packages, Julia binaries, and R2 artifacts stayed untouched.
- **2026-12-16** (Rev C) [InterNetX (AutoDNS)](https://breachidents.com/incidents/internetx-dec-2026-autodns-registrar-dns-manipulation#rev-revc): Archived InterNetX's December 16 14:53–14:54 CET Statuspage updates (pkfjn56191q3) ending a five-day status silence: numbered AutoDNS logins (x.cloud.autodns.com) resumed after 7.5 days offline, while the ticket system, Control Panel, and all 23 disrupted components (21 partial, 2 major on ISAC UI and API) stayed restricted nine days into the incident. Added a six-check investigative vector audit and Dec 16 passive DNS/RDAP proof showing x.cloud.autodns.com on separate InterNetX space (85.236.56.251) and DMARC still at p=none on both domains.
- **2026-12-16** (Rev B) [Bex](https://breachidents.com/incidents/bex-dec-2026-github-actions-log-redactor-secret-leak#rev-revb): Archived GitHub API revert commit 720b1be740 (Dec 16, 10:05:39 UTC), deleting all 78 implanted lines across scripts/cluster-diagnose.sh, scripts/lib/public_log.py, scripts/lib/ssh-hostkey.sh, and scripts/restore-openbao.sh after 23 hours 54 minutes on main and confirming for the first time that the attacker pushed 64453c172c using a stolen puncsky OAuth token with forged authorship. Also verified that 720b1be740 itself landed unsigned directly on main, scheduled workflows stayed active, and Socket Issue 516 remained open with zero maintainer comments at 12:05 UTC.
- **2026-12-16** (Published) [Parking.sg (GovTech OGP)](https://breachidents.com/incidents/parking-sg-dec-2026-auth0-passwordless-bola-artex): An attacker running the open ARTEX AI pentest tool self-registered on an unused Auth0 email-OTP connection and queried six Parking.sg admin read routes missing server-side agency checks, exposing 47,820 parking sessions across 38,679 vehicles before a 66-minute token kill switch. How they got in: Unused Auth0 email-OTP signup issued a 2-hour JWT accepted by six unchecked admin read routes. What stayed safe: Motorist PII, payment cards, and admin accounts untouched; payout and edit routes stayed safe.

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
