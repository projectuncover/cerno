# Subdomains

Search for indexed hostnames and subdomain patterns associated with an authorized root domain. Wildcard query behavior can vary and search results are not a complete asset inventory.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, identifying subdomains is normally reconnaissance (P5/Informational), not a vulnerability by itself. A subdomain that reveals internal naming or non-sensitive environment details may be P4/Low in specific contexts. A confirmed dangling DNS record or abandoned subdomain that can be claimed by an unauthorized party may range from P2/High to P1/Critical depending on the domain's trust, affected users, and potential for phishing, cookie exposure, or content injection. Severity requires verification of the actual takeover condition; enumeration alone does not demonstrate it.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
