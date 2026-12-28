# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-28` | Stories indexed: `204` | Tracked advisories: `62` (`23` standalone) | Reviewed defender refs: `193`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-28 UTC | Organizations documented: 9 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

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
| [`CVE-2026-0740`](https://breachidents.com/advisories#CVE-2026-0740) | [WordPress Plugins (OpenCode Campaign)](https://breachidents.com/companies/wordpress-plugins-opencode-campaign) | 1 | [Analysis](https://breachidents.com/incidents/wordpress-file-upload-dec-2026-opencode-ai-university-firewall-campaign) |
| [`CVE-2026-13001`](https://breachidents.com/advisories#CVE-2026-13001) | [WordPress Plugins (OpenCode Campaign)](https://breachidents.com/companies/wordpress-plugins-opencode-campaign) | 1 | [Analysis](https://breachidents.com/incidents/wordpress-file-upload-dec-2026-opencode-ai-university-firewall-campaign) |
| [`CVE-2026-15748`](https://breachidents.com/advisories#CVE-2026-15748) | [WordPress Plugins (OpenCode Campaign)](https://breachidents.com/companies/wordpress-plugins-opencode-campaign) | 1 | [Analysis](https://breachidents.com/incidents/wordpress-file-upload-dec-2026-opencode-ai-university-firewall-campaign) |
| [`CVE-2026-32475`](https://breachidents.com/advisories#CVE-2026-32475) | [WordPress Plugins (OpenCode Campaign)](https://breachidents.com/companies/wordpress-plugins-opencode-campaign) | 1 | [Analysis](https://breachidents.com/incidents/wordpress-file-upload-dec-2026-opencode-ai-university-firewall-campaign) |
| [`CVE-2026-5718`](https://breachidents.com/advisories#CVE-2026-5718) | [WordPress Plugins (OpenCode Campaign)](https://breachidents.com/companies/wordpress-plugins-opencode-campaign) | 1 | [Analysis](https://breachidents.com/incidents/wordpress-file-upload-dec-2026-opencode-ai-university-firewall-campaign) |
| [`CVE-2026-149358`](https://breachidents.com/advisories/CVE-2026-149358) | [CAREL (boss HVAC/R Supervisors)](https://breachidents.com/companies/carel-boss-hvac-r-supervisors) | 3 | [Analysis](https://breachidents.com/incidents/carel-dec-2026-boss-cve-2026-149358-hvac-admin-exploitation) |
| [`GHSA-5cp2-4275-j6mq`](https://breachidents.com/advisories#GHSA-5cp2-4275-j6mq) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-6vh8-p8w5-5x5q`](https://breachidents.com/advisories#GHSA-6vh8-p8w5-5x5q) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-8gpv-8vf9-f4c6`](https://breachidents.com/advisories#GHSA-8gpv-8vf9-f4c6) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-974j-w63w-4x45`](https://breachidents.com/advisories#GHSA-974j-w63w-4x45) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-xqr4-x5vq-w8ph`](https://breachidents.com/advisories#GHSA-xqr4-x5vq-w8ph) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`CVE-2026-159651`](https://breachidents.com/advisories#CVE-2026-159651) | [Debian & Ubuntu (anacron)](https://breachidents.com/companies/debian-ubuntu-anacron) | 3 | [Analysis](https://breachidents.com/incidents/debian-ubuntu-anacron-dec-2026-cve-2026-159651-root-backdoor) |

### Recent Material Changes

- **2026-12-28** (Published) [HaloPSA](https://breachidents.com/incidents/halopsa-dec-2026-halo2shell-unauth-rce-global-cloud-shutdown): On Dec 27, 2026, Halo Service Solutions pulled its entire global hosted HaloPSA cloud offline across six regions after a public no-login RCE chain (Halo2Shell) hit /api/tickets and a second endpoint (/api/kbarticle/vote), followed by a second wave of confirmed critical flaws. Hosted patching targets 06:30 UTC Dec 28 with anonymous access disabled, while self-hosted MSP servers must apply WAF blocks or go offline until patch files drop. How they got in: Public Halo2Shell chain abuses /api/tickets SQL lookup into admin API key & wkhtmltoimage RCE. Reported status: No evidence of breach in Halo WAF logs; anonymous & unauth endpoints disabled on return.
- **2026-12-28** (Rev E) [Blackboard](https://breachidents.com/incidents/blackboard-dec-2026-global-lms-security-shutdown#rev-reve): Upgraded from Vector withheld to confirmed SAML SSO configuration flaw (API and secrets) after archiving CEO Matthew Pittinsky's Dec 27 6:30 PM ET letter (blackboard.com/outage-updates) and the 7:00 PM EST Statuspage release: reveals actual shutdown began Dec 26 at 2:30 AM EST, confirms directly affected institutions have been contacted with zero data access outside that subset, notes credential rotation and independent forensics, pulls the 12/31 SAML signed-assertion enforcement (signing both Response and Assertion) into the emergency release, and starts 24-36h Stage/Test-to-Production restoration.
- **2026-12-27** (Rev D) [Blackboard](https://breachidents.com/incidents/blackboard-dec-2026-global-lms-security-shutdown#rev-revd): Archived Blackboard's Dec 27 1:06 PM EST (18:06 UTC) Statuspage shift from investigating to identified (~35h offline): first explicit confirmation of unauthorized access and remediating vulnerabilities, projecting a 24-36 hour phased service restoration starting later Sunday for most customers, and disclosing that directly affected customers plus certain unaffected customers and partners must apply configuration changes before access is restored.
- **2026-12-27** (Published) [Credit Saison](https://breachidents.com/incidents/credit-saison-dec-2026-monitoring-builtin-id-5919-tokens-breach): Credit Saison disclosed on December 27, 2026 that an incompletely disabled built-in ID let an intruder into an internal monitoring server on November 28, fail a December 1 cloud-credential plugin attempt, and pull logs holding 5,919 tokens and 1,562 customer IDs across Saison and UC Card. Zero card numbers, PINs, or CVVs leaked, while passive DNS reveals contracted UC Card still publishes DMARC p=none ahead of December 28 breach emails. How they got in: Incomplete disablement of built-in ID opened internal monitoring server on Nov 28. Reported status: Cloud credential plugin failed; zero card numbers, PINs, or CVVs leaked; saisoncard DMARC reject.
- **2026-12-27** (Rev D) [Frappe Cloud](https://breachidents.com/incidents/frappe-cloud-dec-2026-artex-ai-agent-credential-breach#rev-revd): Archived Frappe Cloud's Dec 28 01:30 IST (Dec 27 20:00 UTC) update (~20h45m after cutoff) confirming active f4-virginia sites are back online on a new server with rotated database passwords, instructing tenants to inspect Dec 26 data (not yet verified complete), and mandating a full re-rotation of all user passwords, encryption keys, and connected API keys even if rotated prior to Dec 27 04:46 IST.
- **2026-12-27** (Rev B) [Springer Nature](https://breachidents.com/incidents/springer-nature-dec-2026-cybersecurity-incident-platform-shutdown#rev-revb): Archived Springer Nature AG & Co. KGaA's official Berlin corporate press release issued Dec 27 at 21:20 CET (20:20 UTC, 81h+ into the blackout) through EQS News (ISIN DE000SPG1003, EQS News ID 2459188) confirming websites remain suspended, no evidence research records were impacted, and phased access restoration is anticipated starting in the coming week.
- **2026-12-27** (Rev C) [Blackboard](https://breachidents.com/incidents/blackboard-dec-2026-global-lms-security-shutdown#rev-revc): Archived Blackboard's Dec 27 12:36 PM EST (17:36 UTC) Statuspage API JSON ~32 hours into the blackout: all 44/67 SaaS and US Gov Cloud components remain in major outage, Anthology dropped its earlier 24-hour timing estimate without a confirmed restoration time, reiterated identifying an isolated subset of LMS customers, and scheduled its next update later Sunday afternoon US time.
- **2026-12-27** (Rev D) [PointClickCare](https://breachidents.com/incidents/pointclickcare-dec-2026-senior-care-ehr-christmas-security-shutdown#rev-revd): Archived PointClickCare's Dec 27 12:49 PM EST (17:49 UTC) ACTION REQUIRED alert ("Senior Care EHR Messaging Disruption Resolved - ACTION REQUIRED") on Integrated Messaging Service across all 22 shards plus US and Canada Integrated Partners, directing facilities to coordinate with Pharmacy, Lab, Radiology, and inbound referral teams to resend and process all messages sent from 5:00 AM EST on Dec 25 onward.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-28.md`](digests/daily/2026-12-28.md) and [`digests/weekly/2026-W53.md`](digests/weekly/2026-W53.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
