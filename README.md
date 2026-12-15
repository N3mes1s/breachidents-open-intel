# breachidents-open-intel

Structured, citation-backed security incident timelines, standalone advisory references, and verified engineering digests published by [breachidents.com](https://breachidents.com).

Snapshot date (UTC): `2026-12-15` | Stories indexed: `103` | Standalone advisories: `3`

## What is in this repository

- [`data/incidents.json`](data/incidents.json): Structured index of every published incident with entry-path evidence states (`confirmed`, `inferred`, `withheld`), confirmed vs reported safety boundaries, canonical URLs, and SHA-256 fingerprinted primary source links.
- [`data/advisories.json`](data/advisories.json): Multi-disclosure advisory and CVE reference records deduplicated strictly by underlying document SHA-256.
- [`digests/daily/2026-12-15.md`](digests/daily/2026-12-15.md) and [`digests/weekly/2026-W51.md`](digests/weekly/2026-W51.md): Source-supported engineering digests where every factual sentence binds to a timestamped primary receipt.
- [`schemas/`](schemas/): JSON Schemas (Draft 2020-12) validating all machine-readable datasets.
- [`checksums.sha256`](checksums.sha256): Deterministic SHA-256 verification manifest covering every file in this snapshot.

## Tracked standalone advisories

- [`CVE-2026-142748`](https://breachidents.com/advisories/CVE-2026-142748): 2 documented stories, 5 distinct SHA-256 archived primary disclosures
- [`CVE-2026-140097`](https://breachidents.com/advisories/CVE-2026-140097): 1 documented story, 3 distinct SHA-256 archived primary disclosures
- [`HCSEC-2026-64`](https://breachidents.com/advisories/HCSEC-2026-64): 1 documented story, 4 distinct SHA-256 archived primary disclosures

## Live feeds and machine-readable endpoints

- Full investigations and interactive attack diagrams: https://breachidents.com
- Live editorial changelog: https://breachidents.com/changes
- Updates RSS feed: https://breachidents.com/updates.xml
- Updates JSON feed: https://breachidents.com/updates.json
- LLM / agent index: https://breachidents.com/llms.txt
- Corrections and vendor disclosure tips: https://breachidents.com/about#corrections (`security@breachidents.com`)

## Scope and exclusions

This companion repository intentionally excludes raw third-party archived HTML/PDF files, malware samples, internal authoring case IDs, and unreviewed raw indicator lists. See [`METHODOLOGY.md`](METHODOLOGY.md) and [`DATA-LICENSE.md`](DATA-LICENSE.md).
