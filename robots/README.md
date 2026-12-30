# Robots

Search for robots.txt, sitemap, crawler directives, and security.txt references. Remember that robots directives are not access controls.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, the presence of robots.txt, sitemap.xml, or security.txt is normally P5/Informational; these files are public discovery mechanisms, not access controls. A listed path or disallowed URL is not itself a vulnerability. If the referenced resource is independently confirmed to expose confidential information or an access-control flaw, assess that underlying issue separately, typically from P4/Low through P1/Critical depending on sensitivity and impact. Do not treat crawler directives as permission to access restricted resources.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
