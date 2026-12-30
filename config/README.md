# Configuration

Search for public configuration guides, installation settings, configuration references, and deployment documentation.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, public configuration guides, sample files, and deployment documentation are generally informational (P5) and useful for understanding an application's setup. Exposure of a live configuration file or environment-specific settings may be P4/Low or P3/Medium when it reveals meaningful internal details. Confirmed disclosure of credentials, signing keys, connection strings, or security-critical settings may reach P2/High or P1/Critical. Severity depends on whether the information is active, sensitive, and capable of enabling further access; a documentation example alone is not proof of exposure.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
