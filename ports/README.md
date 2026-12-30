# Ports

Search for indexed references to non-standard web ports often associated with development servers, alternate web interfaces, or service panels. Search results do not prove a port is reachable.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, identifying a service port or indexed reference to an alternate web interface is generally reconnaissance (P5/Informational); search indexing does not prove that the port is reachable. A confirmed exposed service with unnecessary information disclosure or weak configuration may be P4/Low or P3/Medium. An unauthenticated administrative service, access to sensitive resources, or a service that enables system compromise may range from P2/High to P1/Critical. Severity depends on the service, exposure, access controls, and demonstrated impact.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
