# Tokens

Search for indexed pages that mention token-related paths or text. Use only on assets you own or are explicitly authorized to assess; never copy or use discovered tokens or session material.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, a page that merely mentions tokens or sessions is not a vulnerability (P5/Informational). An exposed token that is expired, invalid, or non-sensitive may be P4/Low depending on context. A valid token with limited scope may range from P3/Medium to P2/High, while a privileged session token or credential that enables account takeover, access to sensitive data, or administrative actions may reach P1/Critical. Severity depends on validity, scope, privileges, lifetime, and demonstrated impact. Do not use, replay, or test discovered tokens; report the minimum non-sensitive evidence through the approved channel.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
