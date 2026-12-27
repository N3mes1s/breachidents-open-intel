# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-27` | Stories indexed: `197` | Tracked advisories: `62` (`21` standalone) | Reviewed defender refs: `181`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-27 UTC | Organizations documented: 9 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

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
| [`CVE-2026-149358`](https://breachidents.com/advisories#CVE-2026-149358) | [CAREL (boss HVAC/R Supervisors)](https://breachidents.com/companies/carel-boss-hvac-r-supervisors) | 3 | [Analysis](https://breachidents.com/incidents/carel-dec-2026-boss-cve-2026-149358-hvac-admin-exploitation) |
| [`GHSA-5cp2-4275-j6mq`](https://breachidents.com/advisories#GHSA-5cp2-4275-j6mq) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-6vh8-p8w5-5x5q`](https://breachidents.com/advisories#GHSA-6vh8-p8w5-5x5q) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-8gpv-8vf9-f4c6`](https://breachidents.com/advisories#GHSA-8gpv-8vf9-f4c6) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-974j-w63w-4x45`](https://breachidents.com/advisories#GHSA-974j-w63w-4x45) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-xqr4-x5vq-w8ph`](https://breachidents.com/advisories#GHSA-xqr4-x5vq-w8ph) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`CVE-2026-159651`](https://breachidents.com/advisories#CVE-2026-159651) | [Debian & Ubuntu (anacron)](https://breachidents.com/companies/debian-ubuntu-anacron) | 3 | [Analysis](https://breachidents.com/incidents/debian-ubuntu-anacron-dec-2026-cve-2026-159651-root-backdoor) |

### Recent Material Changes

- **2026-12-27** (Rev B) [Estore (ShopServe)](https://breachidents.com/incidents/estore-shopserve-dec-2026-unauthorized-access-platform-shutdown#rev-revb): Archived Estore's Dec 27 (09:30 JST / 00:30 UTC) status update at 65.5 hours into the blackout: root-cause investigation and scope assessment continue with still no reopening ETA, while Estore began emailing merchant contacts download methods for unshipped orders placed since June 1, 2026 and instructing missing recipients to check spam folders and email sp@estore.co.jp with their Shop ID, amplifying phishing risk because _dmarc.estore.co.jp remains on monitoring-only DMARC p=none.
- **2026-12-27** (Rev B) [PointClickCare](https://breachidents.com/incidents/pointclickcare-dec-2026-senior-care-ehr-christmas-security-shutdown#rev-revb): Archived PointClickCare's Dec 26 6:56 PM EST and 9:48 PM EST MONITORING updates confirming the Senior Care EHR platform is now partially available for many customers after ~41 hours offline while remaining environments and third-party partner integrations continue phased restoration with intermittent delays; initial vector and PHI impact remain withheld.
- **2026-12-26** (Rev B) [Blackboard](https://breachidents.com/incidents/blackboard-dec-2026-global-lms-security-shutdown#rev-revb): Archived Blackboard's 4:24 PM and 4:48 PM EST updates correcting the status board from 2/67 to 44/67 components in major outage (confirming all regional SaaS clusters, US Gov Cloud, SafeAssign, BB Annotate, Grades Journey v2, SIS Central, UAS v2, and Mobile Services have been down since 04:47 EST), stating an isolated subset of LMS customers is believed impacted, and warning restoration will take a minimum of an additional 24 hours.
- **2026-12-26** (Rev B) [Launchnodes (Lido)](https://breachidents.com/incidents/launchnodes-lido-dec-2026-validator-infrastructure-compromise#rev-revb): Archived Lido Research topic #12340 posts #5 through #7 (Dec 26 16:14-18:31 UTC) reconciling the full exit scope (1,144 exiting validators holding 259,596 ETH / ~2.75% of Lido stake, 1,089 offline holding 182,897 ETH, 704 consolidations targeting index 2369879, final exit Jan 12, 2027 over ~17 days) and Lido's ~421 ETH Monte Carlo impact breakdown (70th pct, ~424 ETH EV, 418 ETH median, incl. ~45 ETH participation drag across ~9.52M ETH of other Lido stake; <1 day / 0.17% of annual rewards; 6,800+ stETH reserve fund; protocol-locked withdrawal credentials).
- **2026-12-26** (Published) [Blackboard](https://breachidents.com/incidents/blackboard-dec-2026-global-lms-security-shutdown): On Dec 26, 2026 at 4:47 AM EST, Anthology's Blackboard pulled its global SaaS LMS offline over a security incident. Twelve hours later, Blackboard corrected its status page to 44/67 components in major outage across every SaaS region and US Gov Cloud, estimated an isolated subset of customers impacted, and warned restoration will take at least 24 more hours. How they got in: Security incident forced global Blackboard LMS shutdown (36h+); entry vector withheld. Reported status: 23/67 companion services (Ally, Support, Dev Portal) up; DMARC p=reject held.
- **2026-12-26** (Published) [PointClickCare](https://breachidents.com/incidents/pointclickcare-dec-2026-senior-care-ehr-christmas-security-shutdown): Healthcare SaaS provider PointClickCare proactively took its Senior Care EHR platform and 31 connected clinical services offline Dec 25 after detecting suspicious activity, confirming a security incident Dec 26 at 2:04 PM EST. At 9:48 PM EST (~41 hours in), PointClickCare moved to MONITORING as partial platform access returned for many facilities. How they got in: Suspicious activity triggered Senior Care EHR security shutdown; vector withheld. Reported status: Behavioral Health stayed operational; partial EHR access returned Dec 26 9:48 PM EST.
- **2026-12-26** (Published) [Japan AMED](https://breachidents.com/incidents/amed-dec-2026-ars-grant-review-156k-files-breach): Japan's medical research agency AMED disclosed on Dec 25, 2026 that a Dec 18 intrusion into its Online Review System (ARS) exfiltrated roughly 156,000 medical R&D grant files and exposed peer reviewer records. Separate platforms A-POST and AMS stayed unaffected, yet amed.go.jp runs monitoring-only DMARC p=none. How they got in: Unknown malicious file placed on ARS on Dec 18; exact entry vector withheld. Reported status: Separate platforms A-POST and AMS stayed unaffected; no secondary abuse confirmed yet.
- **2026-12-26** (Published) [Gem](https://breachidents.com/incidents/gem-dec-2026-platform-security-shutdown-credential-revocation): Recruiting SaaS provider Gem took all seven platform services offline on Dec 24, 2026 after a security incident, ending every active user session and revoking all API and ATS/Slack integration credentials. Over 48 hours later on Dec 26, app.gem.com still returns HTTP 503 with no public status update since Dec 24. How they got in: Security incident triggered full shutdown and token wipe; entry vector withheld. Reported status: Status page online; DMARC p=quarantine enforced; direct customer outreach active.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-27.md`](digests/daily/2026-12-27.md) and [`digests/weekly/2026-W52.md`](digests/weekly/2026-W52.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
