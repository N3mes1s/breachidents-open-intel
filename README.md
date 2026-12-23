# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-23` | Stories indexed: `169` | Tracked advisories: `45` (`16` standalone) | Reviewed defender refs: `143`

## Browsable Indexes

- **[`indexes/chain-disclosures.md`](indexes/chain-disclosures.md)**: Citation-ready vendor supply-chain disclosure trackers (leading with the Yotpo e-commerce SaaS cascade) with permanent `#receipt-` links under CC BY 4.0.
- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Featured Vendor Disclosure Tracker: Yotpo e-commerce SaaS, 2026

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2026-12-23 UTC | Organizations documented: 7 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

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

See all 17 documented multi-company vendor chains in [`indexes/chain-disclosures.md`](indexes/chain-disclosures.md) or [`data/chain-disclosures.json`](data/chain-disclosures.json).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`CVE-2026-107101`](https://breachidents.com/advisories#CVE-2026-107101) | [Trellix (HX Endpoint Security)](https://breachidents.com/companies/trellix-hx-endpoint-security) | 2 | [Analysis](https://breachidents.com/incidents/trellix-hx-dec-2026-cve-2026-13403-zero-day-edr-takeover) |
| [`CVE-2026-107105`](https://breachidents.com/advisories#CVE-2026-107105) | [Trellix (HX Endpoint Security)](https://breachidents.com/companies/trellix-hx-endpoint-security) | 2 | [Analysis](https://breachidents.com/incidents/trellix-hx-dec-2026-cve-2026-13403-zero-day-edr-takeover) |
| [`CVE-2026-128050`](https://breachidents.com/advisories#CVE-2026-128050) | [NextGen Healthcare (Mirth Connect)](https://breachidents.com/companies/nextgen-healthcare-mirth-connect) | 2 | [Analysis](https://breachidents.com/incidents/nextgen-mirth-connect-dec-2026-cve-2026-128050-rce-exploitation) |
| [`CVE-2026-128061`](https://breachidents.com/advisories#CVE-2026-128061) | [NextGen Healthcare (Mirth Connect)](https://breachidents.com/companies/nextgen-healthcare-mirth-connect) | 1 | [Analysis](https://breachidents.com/incidents/nextgen-mirth-connect-dec-2026-cve-2026-128050-rce-exploitation) |
| [`CVE-2026-128062`](https://breachidents.com/advisories#CVE-2026-128062) | [NextGen Healthcare (Mirth Connect)](https://breachidents.com/companies/nextgen-healthcare-mirth-connect) | 1 | [Analysis](https://breachidents.com/incidents/nextgen-mirth-connect-dec-2026-cve-2026-128050-rce-exploitation) |
| [`CVE-2026-13403`](https://breachidents.com/advisories#CVE-2026-13403) | [Trellix (HX Endpoint Security)](https://breachidents.com/companies/trellix-hx-endpoint-security) | 2 | [Analysis](https://breachidents.com/incidents/trellix-hx-dec-2026-cve-2026-13403-zero-day-edr-takeover) |
| [`GHSA-j772-rfrg-8g2j`](https://breachidents.com/advisories#GHSA-j772-rfrg-8g2j) | [NextGen Healthcare (Mirth Connect)](https://breachidents.com/companies/nextgen-healthcare-mirth-connect) | 1 | [Analysis](https://breachidents.com/incidents/nextgen-mirth-connect-dec-2026-cve-2026-128050-rce-exploitation) |
| [`GHSA-3qrm-jmpj-x547`](https://breachidents.com/advisories#GHSA-3qrm-jmpj-x547) | [Milvus (PyMilvus)](https://breachidents.com/companies/milvus-pymilvus) | 1 | [Analysis](https://breachidents.com/incidents/pymilvus-dec-2026-ci-bot-pypi-trusted-publishing-stealer) |
| [`MAL-2026-22228`](https://breachidents.com/advisories#MAL-2026-22228) | [Milvus (PyMilvus)](https://breachidents.com/companies/milvus-pymilvus) | 1 | [Analysis](https://breachidents.com/incidents/pymilvus-dec-2026-ci-bot-pypi-trusted-publishing-stealer) |
| [`GHSA-h42g-x9f9-rgvr`](https://breachidents.com/advisories#GHSA-h42g-x9f9-rgvr) | [World Wide Web Consortium (W3C)](https://breachidents.com/companies/world-wide-web-consortium-w3c) | 1 | [Analysis](https://breachidents.com/incidents/w3c-dec-2026-nu-html-checker-ghsa-h42g-x9f9-rgvr-rce-breach) |
| [`CVE-2026-114015`](https://breachidents.com/advisories#CVE-2026-114015) | [Apple (iOS & iPadOS)](https://breachidents.com/companies/apple-ios-ipados) | 2 | [Analysis](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day) |
| [`CVE-2026-145443`](https://breachidents.com/advisories#CVE-2026-145443) | [Apple (iOS & iPadOS)](https://breachidents.com/companies/apple-ios-ipados) | 1 | [Analysis](https://breachidents.com/incidents/apple-dec-2026-ios-mobilebackup-cve-2026-145459-zero-day) |

### Recent Material Changes

- **2026-12-23** (Published) [Vimm's Lair (PentestCode AI Download Wave)](https://breachidents.com/incidents/vimms-lair-dec-2026-pentestcode-ai-agent-download-hijack): From December 20 to 22, 2026, a Russian-speaking operator used open-source AI agent PentestCode to compromise five major gaming and software download sites (Vimm's Lair, MyRealGames, Ziperto, Windows10Download, ETS2World) and steal accounts from MemuPlay and SoftDeluxe, caught only after leaving 3,062 working files open on port 8901. How they got in: SQLi, 7-Zip option injection, WP Rocket CVE-2026-125812 & auth bypass. What stayed safe: Non-Windows hosts stayed unaffected; Vimm's Lair download-server shells stayed blocked.
- **2026-12-23** (Published) [Yodeck](https://breachidents.com/incidents/yodeck-dec-2026-cloud-signage-file-converter-player-hijack): On December 19, 2026, an attacker exploited Yodeck's file conversion component to breach its AWS Ireland cloud platform (~350,000 licenses), push a malicious browser widget to customer digital signage Players, and expose account contact details, device locations, and third-party integrations. Passive Dec 23 DNS proves six official malware domains still resolve live on netcup GmbH and Cloudflare. How they got in: Crafted file uploaded to file conversion component; exact library/CVE withheld. What stayed safe: Payment card numbers and financial details stayed untouched.
- **2026-12-23** (Published) [Khaleej Times (DarkSword News CDN Wave)](https://breachidents.com/incidents/khaleej-times-dec-2026-darksword-coruna-news-cdn-ios-campaign): From November 28 to December 10, 2026, attackers rewrote all 37 CDN JavaScript files on Khaleej Times at the edge (leaving storage versions intact) and injected eight more news sites plus sabis.net with a 9-language Chrome-to-Safari lure and DarkSword iOS stealer. Passive Dec 23 DNS proves the core L.A.OJ kit host 2tk1o2d6xrebzjo.icu still resolves live to 93.152.209.21. How they got in: 4,794-byte edge prefix on all 37 Khaleej Times JS files; entry creds withheld. What stayed safe: iOS 26 devices stayed untouched; sibling publishers on the same CDN stayed unaffected.
- **2026-12-23** (Published) [itch.io](https://breachidents.com/incidents/itch-io-dec-2026-legacy-2015-database-api-key-replay-breach): On December 15, 2026, an attacker broke into an older itch.io server and stole an April 2015 database copy plus 2013 staging code. Eleven-year-old API keys, email verification links, download tokens, and payment-processor tokens still worked in production, forcing password disables on about 43,000 accounts. How they got in: Entry method on the legacy server holding the 2015 DB copy remains undisclosed. What stayed safe: Full payment card numbers and card security codes stayed untouched; post-April 2015 records stayed unaffected.
- **2026-12-23** (Rev F) [ScyllaDB](https://breachidents.com/incidents/scylladb-dec-2026-cloud-control-plane-cql-passwords-breach#rev-revf): Archived ScyllaDB's December 22 update and NebuSec's full forensic report unmasking the exact root cause (unauthenticated zero-day SSRF in an internet-facing internal Jenkins build monitor -> Jenkins admin token -> Groovy Script Console bulk credential decryption -> 17h pivot to production control plane -> AWS Secrets Manager, S3 Terraform state, private GitHub clones, reverted malicious PR, BYOA Dec 16 21:11Z–Dec 17 07:28Z sessions, and 11 breached customer clusters) plus the critical Saturday December 19 Wave 2 re-entry until 18:52 UTC from UltaHost Frankfurt IP 84.201.5.230 (independently RDAP-verified AS214036/DE) using credentials deleted from Jenkins before issuer revocation (36 GCP SA keys, EKS access entry, backdoor IAM user), expanding the BYOA hunt window from Dec 14 onward across all 5 primary attacker IPs.
- **2026-12-23** (Published) [Guitar Center](https://breachidents.com/incidents/guitar-center-dec-2026-legacy-api-key-ssrf-4m-payment-cards): On Black Friday (November 27, 2026), an attacker used an API key embedded in a legacy Guitar Center cloud app to reach internal search, chained SSRF in a public legacy proxy to dump eleven years of online orders (4,372,397 people), and stole the card encryption key. How they got in: Embedded API key in legacy cloud app chained with SSRF in a public legacy proxy to query transaction DB. What stayed safe: Card security codes stayed untouched.
- **2026-12-23** (Published) [NextGen Healthcare (Mirth Connect)](https://breachidents.com/incidents/nextgen-mirth-connect-dec-2026-cve-2026-128050-rce-exploitation): Less than 13 hours after CISA disclosed CVE-2026-128050 (CVSS 9.8) in Mirth Connect, BridgeLink, and Open Integration Engine on Dec 1, attackers abused default admin credentials to spawn shells from mcservice.exe, hunt AWS and AI API keys, and hit 177.4.12.11:8943. How they got in: Exposed Mirth/BridgeLink/OIE API with default admin password runs arbitrary channel scripts (CVE-2026-128050). What stayed safe: Mirth Connect 4.7.0, BridgeLink 26.3.1, and OIE 4.6.1 instances with rotated admin passwords held.
- **2026-12-23** (Published) [PromptLayer](https://breachidents.com/incidents/promptlayer-dec-2026-gcp-compromise-ai-api-keys-shutdown): Between December 18 and 19, 2026, an attacker breached PromptLayer's GCP production stack, stole DB credentials, the master API-key encryption key, and a GitHub token, cloned the DB twice to decrypt OpenAI and Anthropic keys, and forced the company to close permanently on December 22. How they got in: Likely custom provider integration flaw; exact bug class remains undisclosed. Reported status: No DB reads of saved prompts, versions, or datasets appeared on either recovered copy.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`data/chain-disclosures.json`](data/chain-disclosures.json): Citation-ready multi-company vendor chain disclosure timelines linking each organization to its latest material update and permanent receipt.
- [`digests/daily/2026-12-23.md`](digests/daily/2026-12-23.md) and [`digests/weekly/2026-W52.md`](digests/weekly/2026-W52.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
