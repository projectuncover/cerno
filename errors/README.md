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
In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, finding error messages or old messages that are indexed by Google can help you understand the directory structure, internal files, and technologies used. Usually, it’s best to try combining your findings with other information to test for LFI or RCE. Otherwise, if too much information is exposed, you could still report it as a P4/Low, potentially escalating it to a P1/Critical. Unfortunately, these are often classified as P5/Informational. Take a close look at what’s actually exposed.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
