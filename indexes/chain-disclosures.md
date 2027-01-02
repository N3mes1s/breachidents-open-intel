# Vendor Chain Disclosure Trackers

Snapshot date (UTC): `2027-01-02` | Documented multi-company chains: `23` | License: `CC BY 4.0`

Each table tracks independently documented organizations linked through reviewed supply-chain relationships on [breachidents.com/chains](https://breachidents.com/chains). Link evidence (`confirmed link` vs `inferred link`) and source tiers (`primary receipt`, `archived secondary note`, `story only`) are preserved explicitly.

### Yotpo e-commerce SaaS, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 9 | Canonical chain: https://breachidents.com/chains#chain-yotpo-2026-saas-cascade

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

### ScyllaDB Cloud control plane Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-scylladb-2026-cloud-control-plane-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [ScyllaDB](https://breachidents.com/companies/scylladb) (origin) | Dec 18, 2026 | Jenkins creds, private GitHub repos, AWS Secrets Manager CQL passwords, 11 customer clusters & Wave 2 IAM/GCP keys | Internal resource names, exact build-monitor software name/CVE, and individual identities of the 11 breached customer organizations. | Rev G (Jan 1, 2027) | [NebuSec Independent Forensic Report](https://breachidents.com/incidents/scylladb-dec-2026-cloud-control-plane-cql-passwords-breach#receipt-sc-nebusec-report) (primary receipt) |
| [Crypto.com](https://breachidents.com/companies/crypto-com) (confirmed link) | Dec 31, 2026 | Upstream ScyllaDB Cloud cluster access -> Crypto.com Exchange customer transaction data | Does not state the number of affected Exchange accounts, exact transaction fields or date ranges exposed, whether the cluster ran in | Initial filing | [Crypto.com (@cryptocom)](https://breachidents.com/incidents/cryptocom-dec-2026-scylladb-exchange-transaction-data-exposure#receipt-cc-x-notice) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-scylladb-2026-cloud-control-plane-cascade) (CC BY 4.0; preserve canonical and receipt links).

### Xchanging Italy (DXC) financial reporting hub Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-xchanging-italy-2026-financial-reporting-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Xchanging Italy (DXC Technology)](https://breachidents.com/companies/xchanging-italy-dxc-technology) (origin) | Dec 21, 2026 | Xchanging Italy document-exchange files (client PII, codice fiscale, ID numbers, fund info) | Initial entry path withheld by vendor | Initial filing | [Saxo SIM S.p.A.](https://breachidents.com/incidents/xchanging-italy-oct-2026-dxc-financial-document-exchange-breach#receipt-xch-saxo-notice) (primary receipt) |
| [Saxo SIM](https://breachidents.com/companies/saxo-sim) (confirmed link) | Dec 21, 2026 | Names, codice fiscale, birth dates, residences & ID doc numbers (current & former clients) | Does not quantify how many current and former Saxo SIM clients were affected, specify how old the closed-account records were, or state | Initial filing | [Saxo SIM S.p.A.](https://breachidents.com/incidents/saxo-sim-dec-2026-xchanging-italy-regulatory-reporting-breach#receipt-sx-notice) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-xchanging-italy-2026-financial-reporting-cascade) (CC BY 4.0; preserve canonical and receipt links).

### Isoskèle (La Poste) data marketing Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 4 | Canonical chain: https://breachidents.com/chains#chain-isoskele-2026-data-marketing-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Isoskèle](https://breachidents.com/companies/isoskele) (origin) | Dec 24, 2026 | Synced client contact databases -> Nice Airport, Canal+, and Seine-Saint-Denis beneficiaries | Initial entry path withheld by vendor | Initial filing | [The Media Leader FR](https://breachidents.com/incidents/isoskele-dec-2026-la-poste-data-marketing-cyberattack-cascade#receipt-is-tml) (primary receipt) |
| [Département de la Seine-Saint-Denis](https://breachidents.com/companies/departement-de-la-seine-saint-denis) (confirmed link) | Dec 23, 2026 | Contact details and APA, PCH, and Améthyste benefit types for social-aid beneficiaries | Does not publish total impacted beneficiary headcount or include a direct communiqué on seinesaintdenis.fr (none published as of Dec 30). | Initial filing | [DPO Partage](https://breachidents.com/incidents/seine-saint-denis-dec-2026-isoskele-social-aid-beneficiaries-breach#receipt-ssd-dpo) (primary receipt) |
| [Aéroports de la Côte d'Azur](https://breachidents.com/companies/aeroports-de-la-cote-d-azur) (confirmed link) | Dec 24, 2026 | Online customer names, dates of birth, contact details, and client reference numbers at Isoskèle | Does not specify total affected online customer counts or exact dates when Isoskèle's systems were accessed. | Initial filing | [Aéroports de la Côte d'Azur (Nice Airport)](https://breachidents.com/incidents/aeroports-cote-azur-dec-2026-isoskele-passenger-data-breach#receipt-na-notice) (primary receipt) |
| [Canal+](https://breachidents.com/companies/canal) (confirmed link) | Dec 29, 2026 | Subscriber names, postal addresses, email addresses, and phone numbers held at Isoskèle | Does not state how many Canal+ subscribers were impacted or when Isoskèle notified Canal+. | Initial filing | [Clubic](https://breachidents.com/incidents/canal-plus-dec-2026-isoskele-subscriber-contact-data-breach#receipt-cp-clubic) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-isoskele-2026-data-marketing-cascade) (CC BY 4.0; preserve canonical and receipt links).

### Nightfall AI DLP integration keys Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 3 | Canonical chain: https://breachidents.com/chains#chain-nightfall-2026-dlp-integration-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Nightfall AI](https://breachidents.com/companies/nightfall-ai) (origin) | Dec 27, 2026 | Nightfall DLP Slack & storage keys -> Toss (4,507 staff), Endowus client docs, multi-tenant Slack | Initial entry path withheld by vendor | Initial filing | [Obsidian Security Incident Watch](https://breachidents.com/incidents/nightfall-dec-2026-dlp-integration-keys-slack-drive-cascade#receipt-nf-obsidian) (primary receipt) |
| [Toss (Viva Republica)](https://breachidents.com/companies/toss-viva-republica) (confirmed link) | Dec 27, 2026 | Toss internal workplace tools -> 4,507 affiliate and partner employee PII records viewed | Does not publish the blocked attacker IP list or specify whether Toss's Slack and Google Drive logs saw file downloads beyond directory | Initial filing | [The Elec](https://breachidents.com/incidents/toss-dec-2026-nightfall-dlp-key-4507-employees-breach#receipt-ts-thelec) (primary receipt) |
| [Endowus](https://breachidents.com/companies/endowus) (confirmed link) | Dec 29, 2026 | Internal document storage files holding client PII, broker account numbers, and funding sources | Does not publish total affected client count, the exact internal storage product (such as Google Drive or SharePoint), or exact UTC | Initial filing | [Endowus Important Notices](https://breachidents.com/incidents/endowus-dec-2026-nightfall-dlp-key-client-documents-breach#receipt-en-notice) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-nightfall-2026-dlp-integration-cascade) (CC BY 4.0; preserve canonical and receipt links).

### Josys SaaS API integration keys Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-josys-2026-integration-key-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Josys](https://breachidents.com/companies/josys) (origin) | Dec 4, 2026 | Customer-registered external API integration keys -> downstream Colopl endpoint execution | Initial entry path withheld by vendor | Initial filing | [Josys Inc. News](https://breachidents.com/incidents/josys-dec-2026-saas-api-integration-keys-breach#receipt-jo-notice) (primary receipt) |
| [Colopl](https://breachidents.com/companies/colopl) (confirmed link) | Dec 15, 2026 | Subset of corporate work endpoints -> internal filenames leaked (146 employee names) | Does not name which external connected platform or device-management tool accepted the stolen Josys credential, state how many corporate | Initial filing | [Colopl, Inc. News](https://breachidents.com/incidents/colopl-dec-2026-josys-stolen-credentials-work-endpoints#receipt-co-notice) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-josys-2026-integration-key-cascade) (CC BY 4.0; preserve canonical and receipt links).

### Wetu travel itinerary platform Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-wetu-2026-itinerary-platform-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Wetu](https://breachidents.com/companies/wetu) (origin) | Dec 28, 2026 | Exposed error log, 3,616 operator accounts (1,523 closed), 18 API keys, 91,770 itineraries, 78,000 bookings, and login-email changes | Does not yet list unique affected customer organizations, exact attacker IPs, how many login emails were altered, or how long the | Initial filing | [Wetu Knowledgebase](https://breachidents.com/incidents/wetu-dec-2026-error-log-api-keys-3616-operators-breach#receipt-wt-updates) (primary receipt) |
| [Connections](https://breachidents.com/companies/connections) (confirmed link) | Dec 30, 2026 | Customer names, email addresses, travel dates, destinations, flight and hotel bookings, and scheduled activities stored in Wetu | See full investigation for open scope questions | Initial filing | [Aviation24.be (citing Belga, HLN, De Morgen)](https://breachidents.com/incidents/connections-dec-2026-wetu-itinerary-customer-data-breach#receipt-cn-av24) (archived secondary note) |

Source: [breachidents.com](https://breachidents.com/chains#chain-wetu-2026-itinerary-platform-cascade) (CC BY 4.0; preserve canonical and receipt links).

### QuickFetch WebRTC supply-chain skimmers, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 4 | Canonical chain: https://breachidents.com/chains#chain-quickfetch-2026-webrtc-skimmer-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [QuickFetch (WebRTC Skimmer Campaign)](https://breachidents.com/companies/quickfetch-webrtc-skimmer-campaign) (origin) | Dec 22, 2026 | Cloud-hosted third-party vendor scripts across S3, Azure, and GCP delivering WebRTC checkout card skimmers | Initial entry path withheld by vendor | Rev B (Dec 26, 2026) | [Sansec Forensics Team](https://breachidents.com/incidents/quickfetch-dec-2026-webrtc-supply-chain-skimmer-campaign#receipt-qf-sansec) (primary receipt) |
| [Lowe's (lowes.com)](https://breachidents.com/companies/lowe-s-lowes-com) (confirmed link) | Dec 16, 2026 | Shopper payment cards, expiry, CVV, names, addresses, phones, and emails on lowes.com checkout | Initial entry path withheld by vendor | Rev B (Dec 26, 2026) | [Report URI Security Blog (Scott Helme)](https://breachidents.com/incidents/lowes-dec-2026-cdn-react-webrtc-card-skimmer#receipt-lw-report-uri) (primary receipt) |
| [DigiCert](https://breachidents.com/companies/digicert) (confirmed link) | Dec 22, 2026 | DigiCert shopping-cart payment cards, CVVs, names, addresses, phones, and emails through OneLink | Initial entry path withheld by vendor | Initial filing | [Sansec Forensics Team](https://breachidents.com/incidents/digicert-dec-2026-transperfect-onelink-quickfetch-card-skimmer#receipt-dc-sansec) (primary receipt) |
| [Supré (Cotton On Group)](https://breachidents.com/companies/supre-cotton-on-group) (confirmed link) | Dec 24, 2026 | 32,000+ Supré shoppers' payment cards, CVVs, and contact details through tampered SkyGlue JS | See full investigation for open scope questions | Initial filing | [ABC News (quoting Supré & Dvuln)](https://breachidents.com/incidents/supre-dec-2026-skyglue-quickfetch-webrtc-card-skimmer#receipt-sp-abc-news) (archived secondary note) |

Source: [breachidents.com](https://breachidents.com/chains#chain-quickfetch-2026-webrtc-skimmer-cascade) (CC BY 4.0; preserve canonical and receipt links).

### OutSystems retained cloud backup breach Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-outsystems-2026-backup-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [OutSystems](https://breachidents.com/companies/outsystems) (origin) | Dec 15, 2026 | Retained OutSystems cloud database backup files holding structured grant applications and PII | Initial entry path withheld by vendor | Initial filing | [Research Council of Norway](https://breachidents.com/incidents/outsystems-dec-2026-retained-cloud-backup-data-breach#receipt-os-fr-dec18) (primary receipt) |
| [Research Council of Norway](https://breachidents.com/companies/research-council-of-norway) (confirmed link) | Dec 15, 2026 | Retained OutSystems database backups holding 7y Skattefunn and Apr–Sep 11 structured grant records | Does not list exact per-field counts (such as how many Norwegian national ID numbers were entered inside form fields) or whether OutSystems | Initial filing | [Research Council of Norway](https://breachidents.com/incidents/forskningsradet-dec-2026-outsystems-zombie-backup-breach#receipt-fr-dec18) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-outsystems-2026-backup-cascade) (CC BY 4.0; preserve canonical and receipt links).

### Checkin.com / GetID, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-checkin-getid-2026-kyc-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Checkin.com / GetID](https://breachidents.com/companies/checkin-com-getid) (origin) | Dec 20, 2026 | Support-uploaded KYC full names, personal ID numbers, and unexpired document numbers in dev cluster | Initial entry path withheld by vendor | Initial filing | [Checkin.com / GetID Customer Notice (published in full by @Razer_Rollbit)](https://breachidents.com/incidents/checkin-getid-dec-2026-dev-cluster-kyc-support-data-breach#receipt-cg-vendor-notice) (primary receipt) |
| [Rollbit](https://breachidents.com/companies/rollbit) (confirmed link) | Dec 20, 2026 | Potential match to 1 Rollbit-linked individual's name, personal ID number, and unexpired document number at GetID | Whether Rollbit plans to suspend or replace Checkin.com / GetID, whether the potentially matched individual has been contacted directly | Initial filing | [Rollbit Co-Founder (@Razer_Rollbit on X)](https://breachidents.com/incidents/rollbit-dec-2026-getid-checkin-kyc-dev-breach#receipt-rb-x-disclosure) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-checkin-getid-2026-kyc-cascade) (CC BY 4.0; preserve canonical and receipt links).

### AU10TIX, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 3 | Canonical chain: https://breachidents.com/chains#chain-au10tix-2026-idv-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [AU10TIX](https://breachidents.com/companies/au10tix) (origin) | Dec 5, 2026 | Identity verification documents and selfies across multiple AU10TIX customer tenants (including Saxo Bank) | The vulnerability class, how the initial verification links were acquired, the access start date, the list of affected customer | Rev B (Dec 19, 2026) | [AU10TIX Blog](https://breachidents.com/incidents/au10tix-nov-2026-verification-link-cross-tenant-breach#receipt-au-dec5-notice) (primary receipt) |
| [Saxo Bank](https://breachidents.com/companies/saxo-bank) (confirmed link) | Dec 12, 2026 | Onboarding passport/ID scans, selfies, signatures, dates of birth, and Dutch BSN numbers at AU10TIX | Named downstream customers (Saxo Bank confirmed separately to its clients), affected Saxo customer count, and the technical vulnerability | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/saxo-bank-dec-2026-au10tix-kyc-id-document-breach) (story only) |
| [Coinbase](https://breachidents.com/companies/coinbase) (confirmed link) | Dec 18, 2026 | Customer names, dates of birth, government ID numbers, and links to ID images and selfies at AU10TIX | Total count of affected Coinbase customers, the exact date AU10TIX notified Coinbase, and the underlying AU10TIX vulnerability class. | Initial filing | [California Attorney General (Coinbase, Inc.)](https://breachidents.com/incidents/coinbase-dec-2026-au10tix-kyc-identity-breach#receipt-cb-ca-oag) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-au10tix-2026-idv-cascade) (CC BY 4.0; preserve canonical and receipt links).

### Bazaarvoice AWS integration, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-bazaarvoice-2026-aws-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Bazaarvoice](https://breachidents.com/companies/bazaarvoice) (origin) | Nov 25, 2026 | Single Bazaarvoice AWS environment holding affected client consumer names, emails, IPs, cities, and order metadata | Initial entry path withheld by vendor | Initial filing | [Bazaarvoice Official Press Notice (Lauren Venticinque)](https://breachidents.com/incidents/bazaarvoice-nov-2026-aws-integration-retail-cascade#receipt-bv-notice) (primary receipt) |
| [Officeworks](https://breachidents.com/companies/officeworks) (confirmed link) | Dec 19, 2026 | Customer email addresses, order IDs, and customer-nominated nicknames held by Bazaarvoice | The compromised third-party integration partner's identity and the full list of impacted retailers. | Initial filing | [ABC News Australia (Brianna Morris-Grant, quoting Officeworks customer email)](https://breachidents.com/incidents/officeworks-dec-2026-bazaarvoice-customer-review-breach#receipt-ow-abc) (archived secondary note) |

Source: [breachidents.com](https://breachidents.com/chains#chain-bazaarvoice-2026-aws-cascade) (CC BY 4.0; preserve canonical and receipt links).

### NemesIIS & IIS2Bleed, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 3 | Canonical chain: https://breachidents.com/chains#chain-nemesiis-2026-iis-campaign

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Microsoft IIS (NemesIIS)](https://breachidents.com/companies/microsoft-iis-nemesiis) (origin) | Dec 11, 2026 | 123 working web shells on 81 US gov servers plus 532 fileless IIS loaders across 56 countries and 23 internal networks (ntds.dit, LSASS, Graph mail, cloud keys) | Post-patch wild exploitation counts or Microsoft's internal binary diff details. | Rev H (Dec 17, 2026) | [Searchlight Cyber Research (Adam Kues)](https://breachidents.com/incidents/nemesiis-dec-2026-iis-rce-artex-global-campaign#receipt-nm-slcyber-writeup-dec09) (primary receipt) |
| [Etherscan](https://breachidents.com/companies/etherscan) (confirmed link) | Dec 14, 2026 | Some Etherscan ASP.NET/IIS servers; exact services, secrets, and data scope under investigation | Which specific servers or services were compromised, which CVE succeeded on each host, the first exploitation timestamp, and what data or | Initial filing | [Etherscan Statuspage API](https://breachidents.com/incidents/etherscan-dec-2026-nemesiis-iis2bleed-server-breach#receipt-es-status-q6ybsk24b2rw) (primary receipt) |
| [Trend Micro](https://breachidents.com/companies/trend-micro) (confirmed link) | Dec 15, 2026 | One affected Microsoft IIS server leaked Partner Portal names, company names, emails, usernames, and login passwords (count and password format withheld) | How many total IIS servers were affected prior to containment, the exact compromised hostname, and the timestamp when exploitation occurred | Initial filing | [Trend Micro Japan Official Announcement](https://breachidents.com/incidents/trend-micro-dec-2026-nemesiis-iis-data-breach#receipt-tm-announce-jp) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-nemesiis-2026-iis-campaign) (CC BY 4.0; preserve canonical and receipt links).

### StreamAMG sports OTT hosting, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-streamamg-2026-ott-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [StreamAMG](https://breachidents.com/companies/streamamg) (origin) | Dec 15, 2026 | Part of StreamAMG's wider hosting environment and historical customer databases (including Wolves TV account contact, billing address, email, and card metadata) | Name of the vulnerable legacy website, CVE or flaw class exploited, exact credential type stolen, and full list of other affected sports | Initial filing | [Wolverhampton Wanderers FC (wolves.co.uk)](https://breachidents.com/incidents/streamamg-dec-2026-legacy-site-hosting-breach#receipt-sa-wolves-notice) (primary receipt) |
| [Wolverhampton Wanderers (Wolves TV)](https://breachidents.com/companies/wolverhampton-wanderers-wolves-tv) (confirmed link) | Dec 15, 2026 | Historical Wolves TV subscriber databases (contact details, billing addresses, subscription history, service emails, card-add IP, and card metadata) | Total count of notified Wolves TV subscribers, exact date range of the historical databases, and exact files downloaded. | Initial filing | [Wolverhampton Wanderers FC (wolves.co.uk)](https://breachidents.com/incidents/wolves-tv-dec-2026-streamamg-supporter-data#receipt-wv-notice) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-streamamg-2026-ott-cascade) (CC BY 4.0; preserve canonical and receipt links).

### LG CNS & LG Group, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 3 | Canonical chain: https://breachidents.com/chains#chain-lg-cns-2026-cloudpc-cascade

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [LG CNS](https://breachidents.com/companies/lg-cns) (origin) | Dec 7, 2026 | Shared Cloud PC (VDI) environment serving multiple LG Group affiliates | Initial entry path withheld by vendor | Rev C (Dec 14, 2026) | [JoongAng Ilbo (quoting LG CNS Dec 7 statement)](https://breachidents.com/incidents/lg-cns-dec-2026-cloudpc-vdi-intrusion#receipt-lgcns-joongang-notice) (archived secondary note) |
| [LG Electronics](https://breachidents.com/companies/lg-electronics) (confirmed link) | Dec 7, 2026 | Corporate Cloud PC (VDI) desktop access and internal employee workflows | Initial entry path withheld by vendor | Initial filing | [JoongAng Ilbo](https://breachidents.com/incidents/lg-electronics-dec-2026-lgcns-cloudpc-cutoff#receipt-lge-joongang-25485199) (archived secondary note) |
| [LG Energy Solution](https://breachidents.com/companies/lg-energy-solution) (inferred link) | Dec 7, 2026 | Global corporate and plant network cutoff halting all 11 manufacturing subsidiaries | Initial entry path withheld by vendor | Rev C (Dec 7, 2026) | [South Korea FSS DART](https://breachidents.com/incidents/lg-energy-solution-dec-2026-global-plant-shutdown#receipt-lges-dart-20261207800244) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-lg-cns-2026-cloudpc-cascade) (CC BY 4.0; preserve canonical and receipt links).

### APEXX Global to Ryanair and Jet2, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 3 | Canonical chain: https://breachidents.com/chains#chain-apexx-2026

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [APEXX Global](https://breachidents.com/companies/apexx-global) (origin) | Dec 11, 2026 | APEXX database holding ~500k Ryanair passengers, ~75k Jet2 customers (23 payment details), and ~100 Virgin Atlantic customers | Initial entry path withheld by vendor | Rev B (Dec 13, 2026) | [BBC News (Lucy Hooker & Claire Keenan)](https://breachidents.com/incidents/apexx-dec-2026-payment-orchestration-database-breach#receipt-ax-bbc-statements) (archived secondary note) |
| [Jet2](https://breachidents.com/companies/jet2) (confirmed link) | Dec 11, 2026 | Limited personal data for ~75,000 Jet2 customers plus payment details for 23 customers | See full investigation for open scope questions | Initial filing | [BBC News](https://breachidents.com/incidents/jet2-dec-2026-apexx-passenger-payment-breach#receipt-j2-bbc-notice) (archived secondary note) |
| [Ryanair](https://breachidents.com/companies/ryanair) (confirmed link) | Dec 11, 2026 | Names, contact details, and booking reference numbers for roughly 500,000 Ryanair passengers | See full investigation for open scope questions | Initial filing | [BBC News](https://breachidents.com/incidents/ryanair-dec-2026-apexx-passenger-booking-breach#receipt-ry-bbc-notice) (archived secondary note) |

Source: [breachidents.com](https://breachidents.com/chains#chain-apexx-2026) (CC BY 4.0; preserve canonical and receipt links).

### Deployteq, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 3 | Canonical chain: https://breachidents.com/chains#chain-deployteq-2026-supply-chain

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Deployteq](https://breachidents.com/companies/deployteq) (origin) | Dec 1, 2026 | Involved platform servers rebuilt from scratch; possible exposure of customer integration secrets and recipient data still under investigation | Initial entry path withheld by vendor | Rev B (Dec 13, 2026) | [Deployteq NL Status Page](https://breachidents.com/incidents/deployteq-dec-2026-platform-cyberattack-messaging-outage#receipt-dt-nl-notice) (primary receipt) |
| [Transavia](https://breachidents.com/companies/transavia) (confirmed link) | Dec 2, 2026 | Outbound transactional email pipeline (booking confirmations, check-in notices, and boarding-pass emails) tied to Deployteq | Which specific Transavia API or CRM credentials were stored inside Deployteq or whether any were accessed. | Initial filing | [Security.NL (quoting Transavia)](https://breachidents.com/incidents/transavia-dec-2026-deployteq-boarding-pass-outage#receipt-tr-securitynl) (archived secondary note) |
| [Amsterdam Airport Schiphol](https://breachidents.com/companies/amsterdam-airport-schiphol) (confirmed link) | Dec 3, 2026 | Schiphol email confirmations, app push notifications, and security time-slot confirmation emails routed through Deployteq | Whether Schiphol’s per-flight passenger subscriptions or push credentials were exposed. | Initial filing | [Security.NL (citing Luchtvaartnieuws / Schiphol)](https://breachidents.com/incidents/schiphol-dec-2026-deployteq-app-push-messaging-outage#receipt-sc-securitynl) (archived secondary note) |

Source: [breachidents.com](https://breachidents.com/chains#chain-deployteq-2026-supply-chain) (CC BY 4.0; preserve canonical and receipt links).

### Pipedream, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-pipedream-2026-supply-chain

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Pipedream](https://breachidents.com/companies/pipedream) (origin) | Dec 4, 2026 | Copy of some code in Pipedream’s dev environment (Dec 2) plus a limited number of customer workspaces and stored static API keys (Dec 3), including a small number of Perplexity Slack keys | Vulnerability classes and CVEs for both flaws, whether Dec 2’s copied code helped find the Dec 3 Workspace Invitation bug, exact | Rev D (Dec 13, 2026) | [Pipedream Statuspage API](https://breachidents.com/incidents/pipedream-dec-2026-stored-static-api-keys-shutdown#receipt-pd-dec5-update) (primary receipt) |
| [Perplexity](https://breachidents.com/companies/perplexity) (confirmed link) | Dec 4, 2026 | Static API keys stored on upstream vendor Pipedream for Computer connectors, including a small number of Perplexity customers’ Slack API keys (all affected customers contacted by Dec 5 02:03Z) | The exact clock time of "last night," how Perplexity detected the misuse, and which specific connectors were disabled. | Rev B (Dec 5, 2026) | [Perplexity Statuspage API](https://breachidents.com/incidents/perplexity-dec-2026-pipedream-computer-connectors-keys#receipt-px-statement) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-pipedream-2026-supply-chain) (CC BY 4.0; preserve canonical and receipt links).

### TanStack to GitHub, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 3 | Canonical chain: https://breachidents.com/chains#chain-tanstack-nx-github-2026

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [TanStack](https://breachidents.com/companies/tanstack) (origin) | May 11, 2026 | 84 versions across 42 TanStack Router and Start npm packages; install-time credential stealer exfiltrating cloud, GitHub, npm, and SSH secrets | Does not enumerate every downstream organization that installed one of the 84 versions during the 4.5-hour window before npm finished | Initial filing | [TanStack Blog](https://breachidents.com/incidents/tanstack-may-2026-oidc-cache-poisoning-npm#receipt-ts-postmortem) (primary receipt) |
| [Nx Console](https://breachidents.com/companies/nx-console) (confirmed link) | May 18, 2026 | Contributor gh CLI token, nrwl/nx-console release pipeline, and ~6,000 VS Code and Cursor editor activations stealing local credentials and dropping cat.py persistence | Does not name individual downstream corporate victims hit by v18.95.0 (GitHub independently confirmed its own compromise). | Initial filing | [Nx Blog](https://breachidents.com/incidents/nx-console-may-2026-vscode-extension-supply-chain#receipt-nx-postmortem) (primary receipt) |
| [GitHub](https://breachidents.com/companies/github) (confirmed link) | May 19, 2026 | ~4,300 GitHub-internal repos (incl. GHES signing key and LB/cache configs), 11 internal repos' Actions secrets, internal Slack/API queries, and limited customer-provided admin/support data | Does not name the attacker, disclose the exact number of enterprise customers notified on December 10, or name the third-party review firm. | Initial filing | [The GitHub Blog](https://breachidents.com/incidents/github-may-2026-nx-console-internal-repos-ghes-key#receipt-gh-dec10-update) (primary receipt) |

Source: [breachidents.com](https://breachidents.com/chains#chain-tanstack-nx-github-2026) (CC BY 4.0; preserve canonical and receipt links).

### NHN Cloud, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 2 | Canonical chain: https://breachidents.com/chains#chain-nhn-cloud-hypervisor-2026

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [NHN Cloud](https://breachidents.com/companies/nhn-cloud) (origin) | Dec 6, 2026 | Gwangju GPU containers, hypervisor, ops API, and downstream NHN PAYCO (~6.06M member records) | Initial entry path withheld by vendor | Rev C (Dec 8, 2026) | [BigGo Finance (reporting NHN Cloud Dec 6 Notice)](https://breachidents.com/incidents/nhn-cloud-nov-2026-gwangju-gpu-driver-hypervisor-breach#receipt-nhn-gwangju-disclosure) (archived secondary note) |
| [NHN PAYCO](https://breachidents.com/companies/nhn-payco) (confirmed link) | Dec 8, 2026 | ~5.7M personal members and ~360,000 merchants (plaintext DOB, gender, nationality, CI plus encrypted names, addresses, phones, bank accounts) | See full investigation for open scope questions | Initial filing | [Yonhap News (AKR20261208112051017)](https://breachidents.com/incidents/nhn-payco-dec-2026-nhn-cloud-hypervisor-member-data-breach#receipt-payco-yonhap) (archived secondary note) |

Source: [breachidents.com](https://breachidents.com/chains#chain-nhn-cloud-hypervisor-2026) (CC BY 4.0; preserve canonical and receipt links).

### Fireworks AI, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 6 | Canonical chain: https://breachidents.com/chains#chain-fireworks-2026-supply-chain

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Notion](https://breachidents.com/companies/notion) (confirmed link) | Nov 9, 2026 | AI Insights chat transcripts for fewer than 1% of workspaces | See full investigation for open scope questions | Rev C (Dec 3, 2026) | [Investigation record (no archived receipt)](https://breachidents.com/incidents/notion-nov-2026-fireworks-ai-insights) (story only) |
| [Render](https://breachidents.com/companies/render) (confirmed link) | Nov 10, 2026 | Render’s internal Notion AI Insights chat transcripts | See full investigation for open scope questions | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/render-nov-2026-notion-workspace-exposure) (story only) |
| [Uber](https://breachidents.com/companies/uber) (confirmed link) | Nov 10, 2026 | Vendor cloud bucket holding 149,346 driver license images, extracted text, names, DOBs and addresses | See full investigation for open scope questions | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/uber-oct-2026-fireworks-driver-bucket) (story only) |
| [Cursor](https://breachidents.com/companies/cursor) (confirmed link) | Nov 13, 2026 | 2025 trace bucket (<0.01% credentials), internal SaaS, marketplace cache (Anthropic.claude-code 2.1.312/313) | See full investigation for open scope questions | Rev B (Nov 13, 2026) | [Investigation record (no archived receipt)](https://breachidents.com/incidents/cursor-oct-2026-claude-code-extension) (story only) |
| [Fireworks AI](https://breachidents.com/companies/fireworks-ai) (inferred link) | Nov 17, 2026 | Eval secrets, customer datasets, and every billing record made before Oct 30; spread to Uber, Cursor, Notion, Render and Seiko Epson | Withholds the third-party cloud provider's name and does not list individual affected customers. | Rev D (Dec 3, 2026) | [Fireworks AI Security Bulletins](https://breachidents.com/incidents/fireworks-oct-2026-supply-chain-cascade#receipt-fireworks-bulletins-nov17) (primary receipt) |
| [Seiko Epson](https://breachidents.com/companies/seiko-epson) (confirmed link) | Dec 1, 2026 | Employee Notion AI inputs and responses from Oct 5–24, 2026 (potentially including customer and business-partner personal information) | See full investigation for open scope questions | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/seiko-epson-dec-2026-notion-fireworks-ai) (story only) |

Source: [breachidents.com](https://breachidents.com/chains#chain-fireworks-2026-supply-chain) (CC BY 4.0; preserve canonical and receipt links).

### Aqua Security Trivy, 2026 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 4 | Canonical chain: https://breachidents.com/chains#chain-trivy-2026-supply-chain

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Aqua Security Trivy](https://breachidents.com/companies/aqua-security-trivy) (origin) | Mar 20, 2026 | Open-source trivy-action, setup-trivy, Trivy v0.69.4 (plus Mar 22 Docker Hub 0.69.5/0.69.6 and internal repos), cascading into Checkmarx, LiteLLM, and the European Commission AWS account | See full investigation for open scope questions | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/aqua-trivy-mar-2026-supply-chain-cascade) (story only) |
| [Checkmarx](https://breachidents.com/companies/checkmarx) (confirmed link) | Mar 23, 2026 | Checkmarx GitHub repos, kics-github-action and ast-github-action, OpenVSX/VS Code DevAssist extensions, KICS Docker image, Jenkins AST Scanner 2026.5.09, and limited infected workstations | See full investigation for open scope questions | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/checkmarx-mar-2026-trivy-actions-cascade) (story only) |
| [LiteLLM](https://breachidents.com/companies/litellm) (confirmed link) | Mar 24, 2026 | PyPI releases litellm==1.82.7 (tampered proxy_server.py) and litellm==1.82.8 (litellm_init.pth auto-exec + proxy_server.py) stealing env vars, SSH, cloud, Kubernetes, and DB secrets | Initial entry path inferred, not vendor-confirmed | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/litellm-mar-2026-pypi-pth-stealer) (story only) |
| [European Commission](https://breachidents.com/companies/european-commission) (confirmed link) | Mar 27, 2026 | AWS cloud backend for europa.eu web hosting, 91.7 GB compressed data across 42 Commission clients and at least 29 other EU entities, including 51,992 outbound email files (2.22 GB) and website DBs | See full investigation for open scope questions | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/european-commission-mar-2026-aws-trivy) (story only) |

Source: [breachidents.com](https://breachidents.com/chains#chain-trivy-2026-supply-chain) (CC BY 4.0; preserve canonical and receipt links).

### Salesloft Drift, 2025 Disclosure Timeline

Snapshot: 2027-01-02 UTC | Organizations documented: 3 | Canonical chain: https://breachidents.com/chains#chain-salesloft-drift-2025

| Company | Disclosed | Documented impact | Unresolved | Latest material update | Supporting source |
| --- | --- | --- | --- | --- | --- |
| [Salesloft Drift](https://breachidents.com/companies/salesloft-drift) (origin) | Aug 20, 2025 | Salesloft GitHub repos, Drift AWS environment secrets, Drift OAuth access and refresh tokens, and downstream customer Salesforce tenants including Cloudflare and Zscaler | See full investigation for open scope questions | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/salesloft-drift-aug-2025-oauth-cascade) (story only) |
| [Zscaler](https://breachidents.com/companies/zscaler) (confirmed link) | Aug 30, 2025 | Names, business emails, titles, phone numbers, regional details, Zscaler product licensing and commercial info, and plain-text support case header fields (subject, description, resolution note) | See full investigation for open scope questions | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/zscaler-aug-2025-salesloft-drift-crm) (story only) |
| [Cloudflare](https://breachidents.com/companies/cloudflare) (confirmed link) | Sep 2, 2025 | Salesforce Case subjects, freeform ticket correspondence, and requester contact info; 104 Cloudflare API tokens found in text and proactively rotated with zero misuse observed | See full investigation for open scope questions | Initial filing | [Investigation record (no archived receipt)](https://breachidents.com/incidents/cloudflare-aug-2025-salesloft-drift-cases) (story only) |

Source: [breachidents.com](https://breachidents.com/chains#chain-salesloft-drift-2025) (CC BY 4.0; preserve canonical and receipt links).
