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
In Vulnerability Disclosure (VDP) or Bug Bounty programs, it’s useful to determine whether a service also uses GitLab or GitHub to understand what information it publishes; you can then carefully search the repositories for exposed keys or other secrets. The classification often varies depending on what is found: it can range from P5/Informational if only GitHub or GitLab is present, to P4/Low for minimal configurations, but can rise to P3/P2 (Medium or High) or even P1/Critical based on what is exposed and what the service considers important. This can help identify unintended exposures and secrets.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
