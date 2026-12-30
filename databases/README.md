# Databases

Search for indexed SQL files, database references, and pages that mention database dumps or common database technologies.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, identifying a database technology, SQL file reference, or database-related page is normally reconnaissance (P5/Informational). An unintentionally exposed database artifact or administrative interface may be P4/Low or P3/Medium if it reveals non-sensitive structure or limited information. Unauthorized access to live records, sensitive datasets, or database administration functions may range from P2/High to P1/Critical, depending on confidentiality, integrity, scale, and access level. A database fingerprint or indexed filename alone does not demonstrate access or impact.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
