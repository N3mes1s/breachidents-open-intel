# Evidence & Dataset Methodology

Every record exported from [breachidents.com](https://breachidents.com) follows strict separation between verified disclosures and unknowns:

1. **Four evidence states:**
   - `confirmed`: Directly stated in a primary vendor disclosure, regulatory filing, or official advisory.
   - `inferred`: Supported by technical correlation across multiple facts, never presented as confirmed vendor admission.
   - `withheld`: The vendor confirmed an incident but has not publicly disclosed how the attacker first entered.
   - `observed`: Passive public-record infrastructure observation (DNS, certificate transparency, public repositories). Never upgrades a withheld vendor claim.
2. **Affirmative safety boundaries:** A record sets `safetyBoundaryConfirmed: true` only when frontmatter explicitly marks the boundary confirmed AND passes fail-closed wording checks against hedges, speculation, or pending investigations.
3. **SHA-256 deduplication:** Standalone advisory records in `data/advisories.json` deduplicate identical primary disclosures across linked stories by SHA-256 digest and require at least two distinct primary disclosures.
4. **Why uncurated raw indicator feeds are excluded:** Incident narratives frequently reference vendor URLs, documentation endpoints, and historical artifacts alongside attacker infrastructure. Raw indicator exports are withheld until defensive indicator classification and false-positive filtering are explicitly reviewed.
5. **Corrections:** Submit factual corrections or newly published primary disclosures to `security@breachidents.com` or review https://breachidents.com/about#corrections.
