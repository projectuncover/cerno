# Documents

Search for indexed document references, including document and spreadsheet content and Google Docs links.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, discovering an indexed document or spreadsheet is not automatically a security issue; intentionally public material is generally P5/Informational. Unintended access to internal but non-sensitive documents may be P4/Low, while exposure of confidential business information or limited personal data may be P3/Medium or P2/High. Broad disclosure of highly sensitive records, regulated information, or documents that enable material account or system compromise may reach P1/Critical. Severity depends on access controls, sensitivity, volume, and real-world impact. Do not download or retain private documents to validate a finding.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
