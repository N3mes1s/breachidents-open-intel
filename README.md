# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-27` | Stories indexed: `202` | Tracked advisories: `62` (`23` standalone) | Reviewed defender refs: `189`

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
| [`CVE-2026-149358`](https://breachidents.com/advisories/CVE-2026-149358) | [CAREL (boss HVAC/R Supervisors)](https://breachidents.com/companies/carel-boss-hvac-r-supervisors) | 3 | [Analysis](https://breachidents.com/incidents/carel-dec-2026-boss-cve-2026-149358-hvac-admin-exploitation) |
| [`GHSA-5cp2-4275-j6mq`](https://breachidents.com/advisories#GHSA-5cp2-4275-j6mq) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-6vh8-p8w5-5x5q`](https://breachidents.com/advisories#GHSA-6vh8-p8w5-5x5q) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-8gpv-8vf9-f4c6`](https://breachidents.com/advisories#GHSA-8gpv-8vf9-f4c6) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-974j-w63w-4x45`](https://breachidents.com/advisories#GHSA-974j-w63w-4x45) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`GHSA-xqr4-x5vq-w8ph`](https://breachidents.com/advisories#GHSA-xqr4-x5vq-w8ph) | [AdalFlow (SylphAI)](https://breachidents.com/companies/adalflow-sylphai) | 1 | [Analysis](https://breachidents.com/incidents/adalflow-dec-2026-pypi-import-pth-stealer-supply-chain) |
| [`CVE-2026-159651`](https://breachidents.com/advisories#CVE-2026-159651) | [Debian & Ubuntu (anacron)](https://breachidents.com/companies/debian-ubuntu-anacron) | 3 | [Analysis](https://breachidents.com/incidents/debian-ubuntu-anacron-dec-2026-cve-2026-159651-root-backdoor) |

### Recent Material Changes

- **2026-12-27** (Published) [Maybank Singapore](https://breachidents.com/incidents/maybank-singapore-dec-2026-maybank2u-web-cyberattack-227k-transfers): On Dec 27, 2026, Maybank Singapore confirmed a cybersecurity incident on Maybank2u SG Web detected Dec 24 that exposed ~1,160 customers to unauthorized activity and cost 138 customers S$227,000 in unauthorized transfers. Web banking stays dark with S$800 app caps while mobile apps, cards, and ATMs hold. How they got in: Attack path into Maybank2u SG web banking undisclosed; MAS, CSA, and police reviewing. Reported status: Mobile apps, cards, ATMs, and branches stayed open while Maybank pledged full reimbursement.
- **2026-12-27** (Rev C) [Frappe Cloud](https://breachidents.com/incidents/frappe-cloud-dec-2026-artex-ai-agent-credential-breach#rev-revc): Archived Frappe Cloud's Dec 27 18:45 IST (13:15 UTC) update confirming f4-virginia remains down past 14 hours (exceeding its 4-8h estimate with no confirmed return time) while Frappe inspects server data, tries to recover changes made after the last backup, offers offsite-backup restores on new sites, and adds a dashboard bulk Reset all user passwords action.
- **2026-12-27** (Published) [Open Mercato](https://breachidents.com/incidents/open-mercato-dec-2026-maintainer-ci-32-secrets-public-logs): On Dec 26, 2026, a compromised maintainer account opened short-lived PRs across six Open Mercato and Loredesk repositories, printing 32 stored CI secrets (npm tokens covering 99 packages, release App key, Apple/Tauri signing keys, and SSH key) into public Actions logs while AWS denied all 17 OIDC role attempts. How they got in: Hijacked maintainer write access pushed unreviewed PR workflows reading 32 CI secrets. Reported status: AWS denied all 17 OIDC role attempts, deployment SSH failed, and Homebrew tap stayed untouched.
- **2026-12-27** (Published) [Springer Nature](https://breachidents.com/incidents/springer-nature-dec-2026-cybersecurity-incident-platform-shutdown): Academic publisher Springer Nature proactively suspended core systems on December 24 after a cybersecurity incident, leaving Nature, SpringerLink, BioMed Central, Palgrave, and SNAPP (1,000+ journals) returning HTTP 503 Backend is unhealthy past 72 hours while external archives stay reachable. How they got in: Cybersecurity incident forced precautionary shutdown; root cause withheld. Reported status: Research Square preprints, customer support, PubMed Central, and arXiv copies stayed online.
- **2026-12-27** (Rev B) [ZeroTier](https://breachidents.com/incidents/zerotier-dec-2026-control-plane-controller-keys-mfa-breach#rev-revb): Archived ZeroTier's Dec 27 (03:00 UTC) Update #2 (PAFJ5FI) attributing initial root cause to a previously unknown zero-day vulnerability in the Legacy Central codebase (now patched; exact CVE still withheld), explicitly clearing ZeroTier-hosted root servers, self-hosted controllers, ZeroTier One source and binaries (ruling out a client supply-chain attack), ZeroTier Quantum, and E2E traffic, and confirming raised network limits so customers can run old and new networks side by side during migration.
- **2026-12-27** (Published) [Electrolux Australia](https://breachidents.com/incidents/electrolux-australia-dec-2026-five-store-hybridws-card-skimmer): Unauthorized third-party supplier access placed an inline WebSocket card skimmer (__hybridWs) on five Australian Electrolux online stores from Sep 1 to Dec 25, 2026, potentially exposing 18,000 customers while five sibling ANZ stores on the same Optimizely DXP tenant stayed clean. How they got in: Unauthorized access through an unnamed supplier injected inline skimmer code on five stores.. Reported status: No evidence of core database breach; five sibling ANZ stores and main corporate sites stayed clean.
- **2026-12-27** (Published) [Nexi (Nexi Payments S.p.A.)](https://breachidents.com/incidents/nexi-dec-2026-42000-payment-transactions-cvv-theft): European payments processor Nexi confirmed unauthorized Dec 10 access to one system stole payment card data across ~42,000 transactions, including CVV security codes in a limited subset, while withholding the entry vector and running monitoring-only DMARC p=none on nexi.it. How they got in: Unauthorized access to one Nexi system detected Dec 10; entry vector and host remain withheld.. Reported status: Strong customer authentication (app notifications and biometrics) blocks standalone reuse on SCA rails.
- **2026-12-27** (Rev B) [Frappe Cloud](https://breachidents.com/incidents/frappe-cloud-dec-2026-artex-ai-agent-credential-breach#rev-revb): Archived Frappe Cloud's Dec 27 update reporting unauthorized access discovered on N. Virginia server f4-virginia, forcing Frappe to power the server off on Dec 27 at 04:46 IST (Dec 26 23:16 UTC) with hosted sites offline for an estimated 4 to 8 hours while telling customers not to drop or migrate affected sites.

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
