# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-19` | Stories indexed: `133` | Tracked advisories: `28` (`13` standalone) | Reviewed defender refs: `72`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-19 UTC | Organizations documented: 6 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Yotpo](https://breachidents.com/companies/yotpo) (origin) | Dec 10, 2026 | Yotpo internal system holding merchant shopper names, emails, phone numbers, postal addresses, and order and product details | Initial entry path withheld by vendor | Rev D (Dec 19, 2026) | [Yotpo Official Blog (Tomer Tagrin, CEO)](https://breachidents.com/incidents/yotpo-dec-2026-internal-system-merchant-customer-breach#receipt-yt-ceo-notice) (primary receipt) |
| [Filter by Molly-Mae](https://breachidents.com/companies/filter-by-molly-mae) (confirmed link) | Dec 13, 2026 | Customer names, email addresses, and phone numbers in Yotpo loyalty data (wider scope under check) | Total count of affected Filter by Molly-Mae customers and final confirmation of whether postal addresses applied to this specific merchant. | Initial filing | [Filter by Molly-Mae (MMH International Ltd)](https://breachidents.com/incidents/filter-by-molly-mae-dec-2026-yotpo-loyalty-breach#receipt-mm-notice) (primary receipt) |
| [Barnes & Noble](https://breachidents.com/companies/barnes-noble) (confirmed link) | Dec 14, 2026 | First and last names, email addresses, some phone numbers, and order details held by Yotpo | Total count of affected Barnes & Noble and Paper Source customers, exact date range of affected orders, and whether B&N rotated or | Initial filing | [Barnes & Noble and Paper Source](https://breachidents.com/incidents/barnes-and-noble-dec-2026-yotpo-customer-order-breach#receipt-bn-notice) (primary receipt) |
| [Lumene](https://breachidents.com/companies/lumene) (confirmed link) | Dec 14, 2026 | Names, email addresses, and some phone numbers of Lumene webshop customers held in Yotpo | Total count of affected Lumene customers and Yotpo's underlying root cause. | Initial filing | [Lumene Group](https://breachidents.com/incidents/lumene-dec-2026-yotpo-reviews-loyalty-breach#receipt-lm-notice) (primary receipt) |
| [Ledger](https://breachidents.com/companies/ledger) (confirmed link) | Dec 17, 2026 | Customer names, email addresses, and wallet order metadata (date, order ID, product) at Yotpo | The initial entry vector into Yotpo's internal system and the total number of affected merchant brands among Yotpo's 35,000+ client stores. | Initial filing | [Decrypt (Jose Antonio Lanz, quoting Ledger customer email)](https://breachidents.com/incidents/ledger-dec-2026-yotpo-hardware-wallet-order-breach#receipt-ld-decrypt) (archived secondary note) |
| [Kmart Australia](https://breachidents.com/companies/kmart-australia) (confirmed link) | Dec 19, 2026 | Customer names, email addresses, order numbers, and purchased products held by Yotpo | Initial entry vector into Yotpo's internal system and full affected-merchant count across Yotpo's 35,000+ brands. | Initial filing | [ABC News Australia (Brianna Morris-Grant, quoting Kmart customer email)](https://breachidents.com/incidents/kmart-australia-dec-2026-yotpo-order-data-breach#receipt-km-abc) (archived secondary note) |

Source: [breachidents.com](https://breachidents.com/chains#chain-yotpo-2026-saas-cascade) (CC BY 4.0; preserve canonical and receipt links).

See all 14 documented multi-company vendor chains in [`indexes/chain-disclosures.md`](indexes/chain-disclosures.md) or [`data/chain-disclosures.json`](data/chain-disclosures.json).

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

- **2026-12-19** (Rev B) [ScyllaDB](https://breachidents.com/incidents/scylladb-dec-2026-cloud-control-plane-cql-passwords-breach#rev-revb): Archived ScyllaDB's December 19 10:56 UTC Statuspage update (7th update on 8fs1nfq141x0) confirming that cloud.scylladb.com and the public API remain offline during final security work while customer clusters keep serving traffic, that all personal API access tokens for ScyllaDB Cloud accounts were revoked (requiring regeneration for automation/CI), and that all ScyllaDB Cloud portal and ScyllaDB University account passwords were reset as a precaution.
- **2026-12-19** (Published) [Kmart Australia](https://breachidents.com/incidents/kmart-australia-dec-2026-yotpo-order-data-breach): Kmart Australia warned shoppers in a late-night notice reported December 19 that third-party reviews vendor Yotpo's breach exposed names, email addresses, order numbers, and products purchased, while phone numbers, addresses, passwords, and payment details stayed untouched. How they got in: Unauthorized access to Yotpo internal system holding synced Kmart Australia review and order records. What stayed safe: Customer phone numbers, addresses, passwords, payment details, and Kmart account information stayed untouched.
- **2026-12-19** (Rev D) [Yotpo](https://breachidents.com/incidents/yotpo-dec-2026-internal-system-merchant-customer-breach#rev-revd): Expanded the Yotpo SaaS supply-chain cascade with Kmart Australia as the fifth confirmed downstream brand (sixth chain organization) following Kmart's December 19 customer warning confirming exposed names, email addresses, order numbers, and purchased products alongside a wider Australian retail wave including David Jones, Bonds, Kathmandu, and Rip Curl.
- **2026-12-19** (Published) [Officeworks](https://breachidents.com/incidents/officeworks-dec-2026-bazaarvoice-customer-review-breach): Australian retailer Officeworks notified customers that the Bazaarvoice AWS integration breach exposed shopper email addresses, order IDs, and customer-nominated nicknames while confirming no passwords, credit cards, or payment details were accessed. How they got in: Compromised third-party integration accessed Bazaarvoice AWS environment holding synced Officeworks review records. What stayed safe: Customer passwords, credit card details, payment information, and Officeworks core systems stayed untouched.
- **2026-12-19** (Published) [Bazaarvoice](https://breachidents.com/incidents/bazaarvoice-nov-2026-aws-integration-retail-cascade): Product-reviews platform Bazaarvoice confirmed an attacker abused a compromised third-party integration between October 15 and October 22 to exfiltrate consumer order and review data from a single AWS environment, triggering a December 9 leak and downstream notices including Officeworks. How they got in: Compromised third-party integration entered one AWS env; partner name withheld. What stayed safe: Bazaarvoice services stayed up; other cloud envs, passwords, IDs, and cards untouched.
- **2026-12-19** (Rev B) [AU10TIX](https://breachidents.com/incidents/au10tix-nov-2026-verification-link-cross-tenant-breach#rev-revb): Expanded the AU10TIX 2026 IDV cascade with Coinbase as a second confirmed downstream victim after Coinbase's December 18 California Attorney General filing (sb24-634701) confirmed exposed names, dates of birth, government ID numbers, and viewable ID/selfie links, documented permanent AU10TIX termination, and independently established the exact October 19 to November 25 (37-day) exposure window omitted from AU10TIX's December 5 update.
- **2026-12-19** (Published) [Coinbase](https://breachidents.com/incidents/coinbase-dec-2026-au10tix-kyc-identity-breach): Coinbase disclosed on December 18 that the AU10TIX identity-verification platform breach exposed names, dates of birth, government ID numbers, and links to ID images and selfies for a small group of customers between October 19 and November 25, prompting Coinbase to terminate AU10TIX. How they got in: Attacker exploited a cross-tenant vulnerability in vendor AU10TIX's identity verification systems. What stayed safe: Coinbase systems, customer funds, SSNs, credit cards, bank accounts, and passwords stayed untouched.
- **2026-12-19** (Published) [ScyllaDB](https://breachidents.com/incidents/scylladb-dec-2026-cloud-control-plane-cql-passwords-breach): An attacker used unauthorized credentials to enter ScyllaDB's internal dev/test environment on December 16–17, pivoted into the ScyllaDB Cloud control plane, read stored customer CQL passwords, and opened firewall rules for two Netherlands-hosted IPs. How they got in: Attacker entered internal dev/test with unauthorized credentials; how credentials were obtained is withheld. Reported status: ScyllaDB database software stayed unaffected; NebuSec found no active control-plane persistence after rebuild.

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
