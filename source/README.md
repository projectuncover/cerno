# Source

Search for public JavaScript assets, source-code documentation, developer resources, and release notes associated with a domain.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, publicly served JavaScript, developer documentation, and release notes are usually P5/Informational because they are often intended for users or browsers. Source maps or development artifacts that reveal internal paths, non-public implementation details, or limited internal logic may be P4/Low or P3/Medium. Confirmed disclosure of active secrets, sensitive business logic, or information that enables unauthorized access may range from P2/High to P1/Critical. Severity depends on the sensitivity and exploitability of what is exposed; do not retrieve or use secrets discovered in indexed material.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
