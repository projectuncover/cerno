# Technology

Search for indexed technology-stack descriptions, platform references, and the X-Powered-By header name.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, identifying a technology, framework, server header, or platform is generally P5/Informational and useful for asset inventory. More detailed or unnecessary disclosure of technology information may be P4/Low in context, particularly where it confirms a deprecated or unsupported component. A confirmed vulnerable component or exploitable implementation flaw may range from P3/Medium to P1/Critical depending on exploitability and impact. A technology fingerprint does not reliably establish the installed version, patch level, or vulnerability status.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
