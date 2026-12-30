# Endpoints

Search for public API endpoint references, REST API documentation, and pages describing available endpoints.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, discovering API routes or endpoint documentation is typically reconnaissance (P5/Informational), since endpoints are often intended to be discoverable. An unintended endpoint disclosure with meaningful internal details may be P4/Low. A confirmed authorization weakness, access to data outside the user's permissions, or an endpoint that allows unauthorized state changes may range from P3/Medium to P1/Critical, depending on the operation, privilege level, and impact. The existence of an endpoint does not by itself establish a vulnerability.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
