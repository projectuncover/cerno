# Backups

Search for indexed directory listings and pages that mention backup files on a domain in an authorized assessment.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, an indexed reference to a backup or directory listing is not sufficient to establish a vulnerability (P5/Informational). An unintentionally accessible backup containing non-sensitive operational material may be P4/Low or P3/Medium. Exposure of personal data, confidential business information, database contents, credentials, or cryptographic material can raise the severity to P2/High or P1/Critical, depending on sensitivity, volume, and reuse potential. Assessment should rely on minimal non-sensitive evidence; do not download or inspect backup contents.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
