# Repositories

Search for public repository references and code-hosting pages associated with an organization or domain.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, identifying a public code-hosting platform or repository is usually P5/Informational when publication is intended. An accidentally public internal repository or source tree may be P4/Low or P3/Medium depending on the confidentiality of the code and information disclosed. Confirmed exposure of active credentials, signing material, proprietary data, or code that enables compromise may reach P2/High or P1/Critical. Severity depends on whether the repository was intended to be public and on the sensitivity and practical impact of its contents. Do not use any discovered secrets or access resources outside the authorized scope.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
