# API

Search for publicly indexed API documentation, Swagger interfaces, developer guides, and API overview pages.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, discovering API documentation, Swagger interfaces, or endpoint references is generally reconnaissance rather than a vulnerability by itself (P5/Informational). An unintended public API specification or disclosure of non-sensitive implementation details may be P4/Low. A confirmed authorization flaw, exposure of sensitive API data, or unauthorized access to business-critical operations may range from P3/Medium to P1/Critical, depending on the data, privileges, and impact. Documentation being public does not by itself establish that the API is vulnerable.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
