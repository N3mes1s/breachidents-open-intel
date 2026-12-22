# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-22` | Stories indexed: `149` | Tracked advisories: `30` (`15` standalone) | Reviewed defender refs: `99`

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
| [`CVE-2017-10271`](https://breachidents.com/advisories/CVE-2017-10271) | [HMRC](https://breachidents.com/companies/hmrc) | 2 | [Analysis](https://breachidents.com/incidents/hmrc-dec-2026-weblogic-cve-2017-10271-8-5m-breach) |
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

### Recent Material Changes

- **2026-12-21** (Rev B) [Google Gemini CLI](https://breachidents.com/incidents/gemini-cli-dec-2026-workflow-run-fork-pr-secret-theft#rev-revb): Archived Genesis-Embodied-AI/genesis-world PR #4183 (commit 47bc1d02, merged Dec 21 22:55 UTC), disclosing the exact root cause behind Genesis's approval-gate bypass: a fork PR with intentionally invalid YAML in .github/workflows/gate.yml failed at parse time before GitHub's all_external_contributors approval gate, emitting a zero-job completed workflow_run with conclusion failure and display_title falling back to the attacker's "Ready - " PR title. PR #4183 adds an unprivileged verify-gate job checking listJobsForWorkflowRunAttempt for a real runner_id and started_at, while google-gemini/gemini-cli chained_e2e.yml (May 12, 9fe86435) and Issue #30958 remain unchanged on main.
- **2026-12-21** (Published) [Erie Indemnity](https://breachidents.com/incidents/erie-indemnity-dec-2026-sec-8k-policy-claims-exfiltration): Fortune 500 U.S. insurer Erie Indemnity Company disclosed in a December 21 SEC Form 8-K (Item 8.01, earliest event date December 16) that an unauthorized third party accessed its computer network and exfiltrated data including private or confidential Erie Insurance Exchange policy and claims records, while deferring materiality and noting only minor operational interruptions. How they got in: Unauthorized network access and data exfiltration confirmed; entry method and actor withheld. Reported status: Core business operations stayed online with only minor protective interruptions.
- **2026-12-21** (Published) [YAZIO](https://breachidents.com/incidents/yazio-dec-2026-analytics-environment-credentials-breach): Calorie-tracking app YAZIO disclosed in a December 2 Help Center notice and December 17 California Attorney General filing that an intruder used compromised technical credentials on November 15–16, 2026 to access an internal data analytics environment, exposing user emails, names, dates of birth, nutrition/fitness profiles, and invoice details (reported at 26.5 million users) while forcing Polar OAuth token revocation and leaving yazio.com on DMARC p=none. How they got in: Intruder entered an internal analytics environment with stolen technical credentials; origin withheld. What stayed safe: YAZIO passwords, full credit cards, bank accounts, and app data stayed untouched.
- **2026-12-21** (Published) [Ivanti](https://breachidents.com/incidents/ivanti-dec-2026-cloud-itsm-credential-database-m365-breach): Ivanti proactively suspended all 13 global Cloud ITSM pods on December 21 at 03:22 UTC with no restoration estimate after attackers accessed a database of customer integration credentials and Nomios UK SOC observed stolen Microsoft Entra application secrets authenticating into customer Microsoft 365 tenants from Tencent Cloud IPs without passwords or MFA. How they got in: Ivanti claims automated AI tooling (ARTEX) abused product features without a zero-day, but withheld exact entry. What stayed safe: 75 non-ITSM Ivanti Cloud pods stayed unaffected and untouched.
- **2026-12-21** (Rev E) [ScyllaDB](https://breachidents.com/incidents/scylladb-dec-2026-cloud-control-plane-cql-passwords-breach#rev-reve): Archived CEO Dor Laor's December 19–21 incident blog updates (confirming 11 customers had cluster data read and were directly notified, detection from unexpected security-group entries around Dec 18 09:00 UTC, FBI/INCD/hosting notifications, and an upcoming public NebuSec forensic report) alongside Statuspage Updates #13–#14 (Dec 21 17:58–18:08 UTC) re-enabling new account sign-ups and resolving incident 8fs1nfq141x0 after 79h 17m.
- **2026-12-21** (Published) [Google Gemini CLI](https://breachidents.com/incidents/gemini-cli-dec-2026-workflow-run-fork-pr-secret-theft): Just 16 days after GitHub blocked pull_request_target by default on public repositories, two back-to-back waves of unmerged fork pull requests (massimotest2028 and nespresso2020) abused workflow_run checkout chains and unapproved Vercel/Netlify previews across 19 open-source projects, stealing Gemini CLI's live GEMINI_API_KEY inside an 812-byte public artifact and dumping Genesis's private Nyx plugin metadata while nodejs.org confirmed zero secrets leaked. How they got in: Attacker rewrote npm, Python build-backend, and preview commands executed automatically before merge. What stayed safe: Node.js secrets and fork-protected builds stayed untouched.
- **2026-12-21** (Published) [Voya Financial](https://breachidents.com/incidents/voya-dec-2026-vpro-online-portal-financial-advisors-breach): Voya Financial disclosed in a December 21 SEC Form 8-K (Item 8.01) that an unauthorized party accessed two online portals discovered October 29, 2026, taking personal information of a significant number of financial advisors while customer funds stayed secure. Cross-referencing Voya Financial Advisors' December 15 California AG sample notice names the Voya for Professionals (VPro) portal, pins an October 26–27 extraction window, and confirms names and Social Security numbers were stolen. How they got in: Entry method withheld; Voya added access restrictions and authentication controls after containment. What stayed safe: Customer funds, account access, and core operations stayed untouched.
- **2026-12-21** (Published) [HMRC](https://breachidents.com/incidents/hmrc-dec-2026-weblogic-cve-2017-10271-8-5m-breach): UK tax agency HMRC deferred patching a known 2017 Oracle WebLogic RCE (CVE-2017-10271) on a legacy data-center server pending a migration that slipped, letting attackers steal 8.5 million contact records undetected for 55 days until NCSC alerted HMRC in January 2024. How they got in: Attacker exploited CVE-2017-10271 after HMRC deferred patching for a slipped migration. What stayed safe: Taxpayer accounts and Coherence systems stayed untouched.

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
