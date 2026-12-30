# Login

Search for public login, sign-in, account, and single sign-on pages or documentation.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` and any other documented placeholder.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, finding a login, sign-in, or SSO page is generally P5/Informational because authentication pages are commonly intended to be public. Unintended disclosure of internal authentication flows or sensitive implementation details may be P4/Low. Confirmed authentication or authorization weaknesses, such as account takeover, authentication bypass, or access to another user's account, may range from P2/High to P1/Critical depending on privilege and impact. Severity must be based on a validated weakness, not on the mere existence of a login page. Never attempt to sign in using credentials found in indexed content.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
