# Metadata

Search for public metadata standards, data classification guidance, document-management references, and information governance content.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, public metadata, classification labels, and ordinary document properties are usually P5/Informational and can support reconnaissance. Metadata that unintentionally reveals internal usernames, private hostnames, confidential project details, or limited personal information may be P4/Low or P3/Medium depending on sensitivity and context. Disclosure of highly sensitive personal or business information, or metadata that enables account or system compromise, may reach P2/High or P1/Critical. Severity depends on what the metadata actually reveals; routine public metadata is not a vulnerability by itself.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
