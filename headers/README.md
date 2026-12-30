# Headers

Search for references to important HTTP security response headers in indexed pages and documentation.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` and any other documented placeholder.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, identifying HTTP security headers is primarily a diagnostic activity (P5/Informational). A missing or weak header is commonly P5/Informational or P4/Low on its own, depending on the application and the protection it provides. A demonstrable exploit such as clickjacking, script injection made possible by an ineffective Content Security Policy, or a chain that bypasses a meaningful browser security control may be P3/Medium or P2/High. Higher severity requires a clear, reproducible impact; header presence or absence alone should not be treated as proof of exploitability.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
