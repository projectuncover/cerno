# PHI (Protected Health Information)

Search for indexed references to protected health information (PHI), healthcare privacy controls, clinical-data governance, and related documentation within an authorized domain.

## What you will find

- Public policies and documentation that mention PHI.
- References to patient-information privacy and data protection.
- Clinical-data governance, access-control, and retention documentation.

The queries focus on terminology and governance references. They are not intended to locate patient files, medical histories, diagnoses, or other individual-level health records.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
3. Run the query in the selected search engine.
4. Review only non-sensitive page metadata and public policy documentation.
5. If results suggest health information may be exposed, do not open, download, copy, or retain the material. Report the potential exposure through the asset owner's approved process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, discovering publicly indexed material that may contain Protected Health Information (PHI) can indicate a serious privacy and data-protection issue. The severity depends on the sensitivity and volume of the health information, how readily identifiable the patients are, and the potential impact on affected individuals: references to healthcare policies or PHI terminology are generally P5/Informational, while limited exposure of actual patient information may range from P3/Medium to P2/High. Broad exposure of identifiable medical records or highly sensitive health information may reach P1/Critical. Final severity depends on the program's rules and the demonstrated impact. A search result alone is not proof of exposure; do not open, collect, or retain patient information.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Results may be incomplete, stale, or unrelated. See [CONTRIBUTING.md](../CONTRIBUTING.md) to suggest additions or corrections.
