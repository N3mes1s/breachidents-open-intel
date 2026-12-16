# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, reviewed defender references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-16` | Stories indexed: `109` | Tracked advisories: `8` (`3` standalone) | Reviewed defender refs: `14`

## Browsable Indexes

- **[`indexes/advisories.md`](indexes/advisories.md)**: Verified CVE, GHSA, and vendor advisory lookup linking canonical hubs, investigations, and SHA-256 receipts.
- **[`indexes/companies.md`](indexes/companies.md)**: Company breach dossiers and vendor review briefs across every documented organization.
- **[`indexes/topics.md`](indexes/topics.md)**: Attack-pattern taxonomy breakdown (`Server and web RCE`, `CI supply chain`, `Cloud supply chain`, `Leaked cloud key`, `API and secrets`, `Source-control account`, `Third-party vendor`, `Vector withheld`).

### Tracked Advisories Quick Reference

| Identifier | Organizations | Primary Archives | Canonical Link |
| --- | --- | ---: | --- |
| [`CVE-2026-105519`](https://breachidents.com/advisories#CVE-2026-105519) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis) | 1 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`CVE-2026-142748`](https://breachidents.com/advisories/CVE-2026-142748) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis), [Trend Micro](https://breachidents.com/companies/trend-micro), [Etherscan](https://breachidents.com/companies/etherscan) | 7 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`CVE-2026-145705`](https://breachidents.com/advisories#CVE-2026-145705) | [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis), [Etherscan](https://breachidents.com/companies/etherscan) | 1 | [Analysis](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign) |
| [`HCSEC-2026-64`](https://breachidents.com/advisories/HCSEC-2026-64) | [HashiCorp](https://breachidents.com/companies/hashicorp) | 4 | [Analysis](https://breachidents.com/incidents/hashicorp-dec-2026-github-bot-ci-release-keys) |
| [`CVE-2026-140097`](https://breachidents.com/advisories/CVE-2026-140097) | [Vite (LILITH_VITE_V3)](https://breachidents.com/companies/vite-lilith-vite-v3) | 3 | [Analysis](https://breachidents.com/incidents/vite-nov-2026-cve-2026-140097-lilith-ai-credential-stealer) |
| [`GHSA-p4f5-76q4-ffq7`](https://breachidents.com/advisories#GHSA-p4f5-76q4-ffq7) | [Vite (LILITH_VITE_V3)](https://breachidents.com/companies/vite-lilith-vite-v3) | 2 | [Analysis](https://breachidents.com/incidents/vite-nov-2026-cve-2026-140097-lilith-ai-credential-stealer) |
| [`ADV260002`](https://breachidents.com/advisories#ADV260002) | [Microsoft 365 (Exchange Online)](https://breachidents.com/companies/microsoft-365-exchange-online) | 2 | [Analysis](https://breachidents.com/incidents/microsoft-365-dec-2026-softseal-adv260002-spoofing) |
| [`CVE-2026-129514`](https://breachidents.com/advisories#CVE-2026-129514) | [Hex (hex.pm)](https://breachidents.com/companies/hex-hex-pm) | 1 | [Analysis](https://breachidents.com/incidents/hex-pm-nov-2026-ai-agent-binary-to-term-rce) |

### Recent Material Changes

- **2026-12-16** (Published) [Parking.sg (GovTech OGP)](https://breachidents.com/incidents/parking-sg-dec-2026-auth0-passwordless-bola-artex): An attacker running the open ARTEX AI pentest tool self-registered on an unused Auth0 email-OTP connection and queried six Parking.sg admin read routes missing server-side agency checks, exposing 47,820 parking sessions across 38,679 vehicles before a 66-minute token kill switch. How they got in: Unused Auth0 email-OTP signup issued a 2-hour JWT accepted by six unchecked admin read routes. What stayed safe: Motorist PII, payment cards, and admin accounts untouched; payout and edit routes stayed safe.
- **2026-12-16** (Published) [StreamAMG](https://breachidents.com/incidents/streamamg-dec-2026-legacy-site-hosting-breach): An attacker exploited an unnamed legacy website hosted by sports OTT provider StreamAMG to steal credentials into part of its wider hosting environment, downloading limited historical customer database data and forcing precautionary club streaming outages while exposing Wolves TV records. How they got in: Vulnerable legacy website hosted by StreamAMG leaked credentials into wider hosting. What stayed safe: Full payment card numbers, CVV codes, and bank details not accessed; Stripe and PayPal untouched.
- **2026-12-16** (Published) [Wolverhampton Wanderers (Wolves TV)](https://breachidents.com/incidents/wolves-tv-dec-2026-streamamg-supporter-data): Wolverhampton Wanderers warned current and former Wolves TV subscribers on December 15 that historical customer databases hosted by streaming provider StreamAMG were in scope of a December 4 hosting breach, exposing contact, billing, and card metadata while Stripe and PayPal held. How they got in: Attacker breached a legacy StreamAMG site and stole credentials into Wolves TV hosting. What stayed safe: Full card numbers, CVV, bank details, and core club systems not accessed; Stripe and PayPal safe.
- **2026-12-15** (Rev G) [Microsoft IIS (NemesIIS)](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign#rev-revg): Added Wiz Research's December 15 agentless post-exploitation analysis documenting compiled NemesIIS payloads across more than 6,000 cloud IIS VMs (~3,200 within 16 hours), a third exposed AI-agent operator (Grok Build composer-2.5 and grok-4.6 hitting 570 verified RCEs in under 90 minutes and queuing 25,000+ US /16 ranges), non-default.aspx compilation targets (wizard.aspx, webfeed.aspx, RD Web Access, and WCF .svc endpoints), zero-child-process HttpRuntime.s_autogenKeys theft (X-VulTriggered: True), and durable Temporary ASP.NET Files .compiled XML forensic hunting rules and IOCs.
- **2026-12-15** (Published) [Bex](https://breachidents.com/incidents/bex-dec-2026-github-actions-log-redactor-secret-leak): On December 15, attackers using maintainer account puncsky and GitHub App bex-co[bot] pushed malicious CI hooks to bex-co/bex, first POSTing kubeconfigs to 109.238.87.4:46001 and then patching scripts/lib/public_log.py to pass EXFILB64:: gzip+Base64 dumps straight into public GitHub Actions logs (~264,000 characters across four runs). Live 18:08 UTC checks confirm the redactor bypass and top-level ssh-hostkey.sh hook remain on main. How they got in: Unsigned direct pushes under puncsky and API commits under bex-co[bot]; initial credential theft path undisclosed. Reported status: Branch-restricted prod environments isolated bot branch runs; 30 deploy push runs had zero dumps.
- **2026-12-15** (Rev F) [Microsoft IIS (NemesIIS)](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign#rev-revf): Added Trend Micro's December 15 official disclosure (announces-20261215-01.html, updated 16:50 JST) as the second confirmed named victim in the NemesIIS & IIS2Bleed, 2026 chain after Etherscan (Dec 14): Partner Portal names, company names, email addresses, usernames, and login passwords leaked from one affected IIS server out of 50,000+ corporate assets evaluated, while core products, services, and contracts stayed unaffected.
- **2026-12-15** (Published) [Trend Micro](https://breachidents.com/incidents/trend-micro-dec-2026-nemesiis-iis-data-breach): Trend Micro disclosed on December 15 that attackers exploiting Microsoft IIS flaw NemesIIS (CVE-2026-142748) leaked Partner Portal customer data from one affected IIS server despite defenses across 50,000+ corporate assets, exposing names, company names, email addresses, usernames, and Partner Portal login passwords. How they got in: CVE-2026-142748 exploited on an affected Microsoft IIS server tied to the Partner Portal. What stayed safe: Core products, services, and customer contracts stayed unaffected.
- **2026-12-15** (Rev E) [Intersolve](https://breachidents.com/incidents/intersolve-dec-2026-partner-incident-platform-outage#rev-reve): Archived Intersolve's full 18-update Statuspage API timeline through December 15 (14:00 CET / 13:00 UTC) and live summary.json component matrix: internal card-data analysis finished Dec 7 (external validation ongoing), Red Cross VISA grocery cards and Amsterdam OVM passes returned Dec 11 at 09:00 CET, phased wallet restoration began Dec 14, and on Dec 15 loyalty technical infrastructure became ready for customer reconnection alongside phased Museumkaart return at first museums while gift-card sales and redemptions stay offline all week and all 9 Statuspage components remain in major outage. Added exclusive passive Dec 15 DNS proof showing _dmarc.intersolve.com tightened from p=none to p=quarantine while _dmarc.intersolve.nl remains p=none, plus a full six-check investigative vector dive.

## Machine-Readable Datasets & Schemas

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Standalone multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`data/advisory-references.json`](data/advisory-references.json): Complete tracked advisory catalog (both standalone hubs and single-disclosure references).
- [`data/defender-references.json`](data/defender-references.json): Explicitly reviewed detection scripts and indicators with scope limitations and SHA-256 source receipts.
- [`digests/daily/2026-12-16.md`](digests/daily/2026-12-16.md) and [`digests/weekly/2026-W51.md`](digests/weekly/2026-W51.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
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
