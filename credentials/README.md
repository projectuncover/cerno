# Credentials

Search for credential-related strings and references in indexed content. Use only on assets you own or are explicitly authorized to assess; never copy, use, or disclose discovered credentials.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority
In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, another key and important step taken by advanced researchers is to index credentials that have been forgotten or accidentally posted online. Reporting a finding here, if it’s truly serious, can range from a minimum of P3/Medium to a P1/Critical. P4/Low and P5/Informational findings are not excluded. It all depends on the nature and purpose of the data found.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
