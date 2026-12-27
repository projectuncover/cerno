# Misconfigurations

Search for indexed directory listings and configuration-related references that may indicate an unintended public exposure. Review results only within an authorized scope.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority
In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, misconfigurations are one of the easiest and safest ways to ensure that a reported security issue is valid and accepted: incorrect, exposed, or configurations that should not be public. This is where advanced researchers really shine. Typically, the severity ranges from P4/Low to P1/Critical.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
