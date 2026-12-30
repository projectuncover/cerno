# PII (Personally Identifiable Information)

Search for indexed references to personally identifiable information (PII), privacy controls, data classification, and information-governance documentation within an authorized domain.

## What you will find

- Public privacy and data-protection documentation.
- References to PII classification, handling, retention, and governance.
- Customer- and employee-data protection statements.

The queries identify documentation and exposure indicators, not personal records or individual identifiers.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
3. Run the query in the selected search engine.
4. Review only non-sensitive page metadata and public documentation.
5. If results suggest personal data may be exposed, do not open, download, copy, or retain the records. Report the potential exposure through the asset owner's approved process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, discovering publicly indexed files or pages that contain personally identifiable information (PII) may indicate a privacy breach, inadequate data handling, or unintended disclosure. The severity depends on the sensitivity, volume, identifiability, and accessibility of the information: references to privacy policies or data-classification terms are generally P5/Informational, while limited exposure of real personal data may range from P4/Low to P3/Medium. Broad exposure of highly sensitive or directly identifying personal records may reach P2/High or P1/Critical. Final severity depends on the program's rules and the demonstrated impact. A search result alone is not proof of exposure; do not open, collect, or retain personal records.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Results may be incomplete, stale, or unrelated. See [CONTRIBUTING.md](../CONTRIBUTING.md) to suggest additions or corrections.
