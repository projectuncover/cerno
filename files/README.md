# Files

Search for indexed files by extension and for pages that mention file or document types. Replace {{ext}} with an extension such as pdf, pptx, docx, or xlsx.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` and any other documented placeholder.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, discovering files in different formats can help identify unintended publication, but a file's presence or extension alone is not a vulnerability (P5/Informational). An exposed file containing non-sensitive internal material may be P4/Low; confidential documents or limited personal information may be P3/Medium or P2/High. Broad exposure of regulated data, sensitive records, credentials, or material that enables system compromise may reach P1/Critical. Severity depends on the file's contents, access restrictions, volume, and impact. Do not download or retain sensitive files to validate a finding.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
