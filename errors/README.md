# Errors

Search for indexed error messages and stack-trace references that may disclose filesystem paths or application diagnostics. Use only within an authorized assessment.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, generic error messages and stack traces are usually P5/Informational or P4/Low when they reveal only routine diagnostics. Detailed traces that disclose internal paths, framework versions, source locations, or implementation details may be P4/Low or P3/Medium if they materially assist further testing. Exposure of secrets, sensitive request data, or information that enables a separate exploitable issue can raise severity to P2/High or P1/Critical. Severity should be based on the disclosed information and demonstrated impact, not on the presence of an error message alone.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
