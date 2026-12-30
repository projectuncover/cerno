# Credentials

Search for credential-related strings and references in indexed content. Use only on assets you own or are explicitly authorized to assess; never copy, use, or disclose discovered credentials.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, a search result that merely mentions credential-related terms is not a vulnerability (P5/Informational). A confirmed exposure of a credential that is inactive, invalid, or already revoked may be P4/Low depending on the surrounding disclosure. Exposure of a valid, limited-scope account may range from P3/Medium to P2/High, while privileged, shared, production, or broadly reusable credentials can reach P1/Critical. Severity depends on validity, privileges, scope, and demonstrable impact. Do not attempt to use discovered credentials; report the evidence through the approved channel.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
