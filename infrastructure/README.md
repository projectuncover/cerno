# Infrastructure

Search for public infrastructure overviews, network architecture, hosting, and deployment references.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, identifying hosting providers, network architecture, infrastructure names, and deployment patterns is usually reconnaissance (P5/Informational). Disclosure of non-sensitive internal architecture details may be P4/Low when it meaningfully increases risk. A confirmed exposed management plane, insecure service configuration, or unauthorized access to infrastructure resources may range from P3/Medium to P1/Critical, depending on privileges, reachability, and business impact. Infrastructure references alone do not prove that a service is reachable or vulnerable.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
