# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-22` | Stories indexed: `153` | Tracked advisories: `33` (`15` standalone) | Reviewed defender refs: `105`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-22 UTC | Organizations documented: 7 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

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
| [`CVE-2026-114015`](https://breachidents.com/advisories#CVE-2026-114015) | [Apple (iOS & iPadOS)](https://breachidents.com/companies/apple-ios-ipados) | 2 | [Analysis](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day) |
| [`CVE-2026-145443`](https://breachidents.com/advisories#CVE-2026-145443) | [Apple (iOS & iPadOS)](https://breachidents.com/companies/apple-ios-ipados) | 1 | [Analysis](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day) |
| [`CVE-2026-145459`](https://breachidents.com/advisories#CVE-2026-145459) | [Apple (iOS & iPadOS)](https://breachidents.com/companies/apple-ios-ipados) | 3 | [Analysis](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day) |
| [`CVE-2017-10271`](https://breachidents.com/advisories/CVE-2017-10271) | [HMRC](https://breachidents.com/companies/hmrc) | 2 | [Analysis](https://breachidents.com/incidents/hmrc-dec-2026-weblogic-cve-2017-10271-8-5m-breach) |
| [`CVE-2026-131914`](https://breachidents.com/advisories/CVE-2026-131914) | [Idunno.AntiCsrf](https://breachidents.com/companies/idunno-anticsrf) | 4 | [Analysis](https://breachidents.com/incidents/idunno-anticsrf-nov-2026-cve-2026-131914-aspnet-deserialization-rce) |
| [`CVE-2026-152070`](https://breachidents.com/advisories/CVE-2026-152070) | [Acronis](https://breachidents.com/companies/acronis) | 2 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |
| [`CVE-2026-152079`](https://breachidents.com/advisories/CVE-2026-152079) | [Acronis](https://breachidents.com/companies/acronis) | 2 | [Analysis](https://breachidents.com/incidents/acronis-dec-2026-cpanel-backup-cve-2026-152079-152070-lpe) |
| [`CVE-2026-146857`](https://breachidents.com/advisories#CVE-2026-146857) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146859`](https://breachidents.com/advisories#CVE-2026-146859) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146868`](https://breachidents.com/advisories/CVE-2026-146868) | [Mitel](https://breachidents.com/companies/mitel) | 3 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146879`](https://breachidents.com/advisories#CVE-2026-146879) | [Mitel](https://breachidents.com/companies/mitel) | 2 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |
| [`CVE-2026-146888`](https://breachidents.com/advisories/CVE-2026-146888) | [Mitel](https://breachidents.com/companies/mitel) | 3 | [Analysis](https://breachidents.com/incidents/mitel-dec-2026-micollab-misa-2026-0015-eight-exploited-cves) |

### Recent Material Changes

- **2026-12-22** (Published) [Apple (iOS & iPadOS)](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day): On December 21, Apple released iOS 27.3.1 and iPadOS 27.3.1 to patch CVE-2026-145459, an actively exploited MobileBackup zero-day where a crafted SQLite database can trigger arbitrary code execution on versions before iOS 27.3. Co-reporter Maddie Stone of OpenAI and Bill Marczak of The Citizen Lab confirmed wild exploitation, while legacy iOS 18.7.13 and iPadOS 26.7.5 omitted the CVE. How they got in: Crafted SQLite database processed during iOS backup triggers arbitrary code execution (CVE-2026-145459). What stayed safe: iOS 27.3.1 and iPadOS 27.3.1 devices stayed protected; macOS and other Apple OS stayed unaffected.
- **2026-12-22** (Published) [Click (ClickDimensions)](https://breachidents.com/incidents/click-dec-2026-clickdimensions-entra-id-app-secrets-breach): Marketing automation provider Click (formerly ClickDimensions) took 77 of 89 regional platform components offline across the US, Canada, Europe, and Australia on December 21 and told customers to delete Microsoft Entra ID application client secrets after Huntress detected active secret abuse across 18 customer tenants. How they got in: Click shut down its platform for unusual activity while withholding how customer Entra ID secrets were obtained. Reported status: Huntress revoked abused secrets in monitored tenants; Click has not yet confirmed unaffected scope.
- **2026-12-22** (Published) [DexFi](https://breachidents.com/incidents/dexfi-dec-2026-safe-multisig-beacon-upgrade-lp-drain): DexFi confirmed on December 21 that unauthorized use of two administrative signing accounts let an attacker execute valid 2-of-3 Safe multisig transactions upgrading its shared vault beacon across eight chains, draining the majority of ~$1.62 million in TVL (~856.97 ETH bridged to Mainnet) while its ~$916,000 Base Bond Fund stayed intact. How they got in: Two valid Safe multisig owners signed malicious upgrades; how keys were stolen stays undisclosed. What stayed safe: DexFi Bond Fund Aave position on Base stayed intact and unaffected.
- **2026-12-22** (Rev B) [Ivanti](https://breachidents.com/incidents/ivanti-dec-2026-cloud-itsm-credential-database-m365-breach#rev-revb): Archived Microsoft Threat Intelligence's December 21 22:10 UTC attribution (@MsftSecIntel) formally tracking the downstream Ivanti Entra ID service-principal campaign as Storm-3429 active since December 19, assessing use of an agentic offensive framework (AOF) to automate Microsoft Graph reconnaissance, mailbox searches, and persistent application credentials without interactive sign-ins; also archived live December 22 06:43 UTC Statuspage telemetry showing all 13 Cloud ITSM pods still suspended past 27 hours across 22 hourly updates.
- **2026-12-22** (Published) [Kansas Department of Labor](https://breachidents.com/incidents/kdol-dec-2026-ai-unemployment-system-cyberattack): Kansas Governor Laura Kelly issued a State of Disaster Emergency and Executive Order 26-08 on December 21 as the Kansas Department of Labor's public unemployment portal remained offline two weeks after an AI-driven cyberattack that may have exposed claimant records dating back to July 1, 2018. How they got in: KDOL confirmed artificial intelligence was used for unauthorized UI access but withheld the technical entry vector. Reported status: No indications of altered claims, account takeovers, or fraudulent claims as of Dec 15.
- **2026-12-21** (Rev B) [Google Gemini CLI](https://breachidents.com/incidents/gemini-cli-dec-2026-workflow-run-fork-pr-secret-theft#rev-revb): Archived Genesis-Embodied-AI/genesis-world PR #4183 (commit 47bc1d02, merged Dec 21 22:55 UTC), disclosing the exact root cause behind Genesis's approval-gate bypass: a fork PR with intentionally invalid YAML in .github/workflows/gate.yml failed at parse time before GitHub's all_external_contributors approval gate, emitting a zero-job completed workflow_run with conclusion failure and display_title falling back to the attacker's "Ready - " PR title. PR #4183 adds an unprivileged verify-gate job checking listJobsForWorkflowRunAttempt for a real runner_id and started_at, while google-gemini/gemini-cli chained_e2e.yml (May 12, 9fe86435) and Issue #30958 remain unchanged on main.
- **2026-12-21** (Published) [Erie Indemnity](https://breachidents.com/incidents/erie-indemnity-dec-2026-sec-8k-policy-claims-exfiltration): Fortune 500 U.S. insurer Erie Indemnity Company disclosed in a December 21 SEC Form 8-K (Item 8.01, earliest event date December 16) that an unauthorized third party accessed its computer network and exfiltrated data including private or confidential Erie Insurance Exchange policy and claims records, while deferring materiality and noting only minor operational interruptions. How they got in: Unauthorized network access and data exfiltration confirmed; entry method and actor withheld. Reported status: Core business operations stayed online with only minor protective interruptions.
- **2026-12-21** (Published) [YAZIO](https://breachidents.com/incidents/yazio-dec-2026-analytics-environment-credentials-breach): Calorie-tracking app YAZIO disclosed in a December 2 Help Center notice and December 17 California Attorney General filing that an intruder used compromised technical credentials on November 15–16, 2026 to access an internal data analytics environment, exposing user emails, names, dates of birth, nutrition/fitness profiles, and invoice details (reported at 26.5 million users) while forcing Polar OAuth token revocation and leaving yazio.com on DMARC p=none. How they got in: Intruder entered an internal analytics environment with stolen technical credentials; origin withheld. What stayed safe: YAZIO passwords, full credit cards, bank accounts, and app data stayed untouched.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-22.md`](digests/daily/2026-12-22.md) and [`digests/weekly/2026-W52.md`](digests/weekly/2026-W52.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
