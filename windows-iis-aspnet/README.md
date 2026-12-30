# Windows IIS / ASP.NET

Search for indexed references to Microsoft Internet Information Services (IIS), ASP.NET applications, Windows-hosted web platforms, and related deployment indicators within an authorized domain.

## What you will find

- IIS and ASP.NET technology fingerprints.
- Publicly indexed ASP.NET application routes.
- Windows web-platform and deployment documentation.
- References to web.config and related application-configuration concepts.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
3. Run the query in the selected search engine.
4. Review results for technology-identification and inventory purposes.
5. Do not retrieve or inspect configuration files, stack traces, connection strings, credentials, or other sensitive values. Report suspected exposure through the asset owner's approved process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, identifying IIS or ASP.NET technologies, framework details, and deployment references can help assess an application's external attack surface. Technology disclosure alone is usually P5/Informational or P4/Low, particularly when it reveals only common platform details. More significant findings, such as a confirmed security misconfiguration or unintended exposure of application configuration, may range from P3/Medium to P2/High. A verified exposure that enables compromise, such as disclosure of valid credentials or cryptographic secrets, may reach P1/Critical. Final severity depends on exploitability, demonstrated impact, and the program's rules; a technology fingerprint or search result alone is not proof of a vulnerability.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Search-engine results and operator support may vary. See [CONTRIBUTING.md](../CONTRIBUTING.md) to suggest additions or corrections.
