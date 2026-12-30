# Cerno

<p align="left">
  A useful and modern collection of advanced search operators for experts and independent professionals engaged in penetration testing, reconnaissance, and the protection of sensitive data and its integrity.
</p>

---

## Overview

**Cerno** is an organized and maintainable collection of advanced search operators to support security researchers, penetration testers, and defensive security teams.

It brings together practical search techniques for discovering publicly indexed information, identifying potential exposures, and understanding an organization's external attack surface.

Cerno aims to make search-based reconnaissance more accessible, structured, transparent, and reproducible.

## Contents

- [Categories](#categories)
- [Getting Started](#getting-started)
- [Search Operators](#search-operators)
- [Methodology](#methodology)
- [Effectiveness and Verification](#effectiveness-and-verification)
- [Responsible Use](#responsible-use)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Categories

Cerno organizes its knowledge base into 27 categories. Each category has an introductory `README.md` and a `DORKS.md` file containing copyable queries with short descriptions.

| Category | Dork collection |
|---|---|
| [API](api/DORKS.md) | API documentation, Swagger UI, and developer references. |
| [Backups](backups/DORKS.md) | Backup-related indexed references and directory listings. |
| [Camera](camera/DORKS.md) | Camera-management references, device documentation, and administrative-page indicators. |
| [Cloud](cloud/DORKS.md) | Cloud storage and content-delivery references. |
| [Config](config/DORKS.md) | Configuration guides and deployment references. |
| [Credentials](credentials/DORKS.md) | Credential-related indexed strings and references. |
| [Databases](databases/DORKS.md) | SQL files, database references, and dump-related pages. |
| [Documents](documents/DORKS.md) | Document, spreadsheet, and Google Docs references. |
| [Endpoints](endpoints/DORKS.md) | API endpoint and REST documentation. |
| [Errors](errors/DORKS.md) | Error messages, filesystem paths, and stack-trace references. |
| [Files](files/DORKS.md) | File-type and extension-based discovery. |
| [Git](git/DORKS.md) | Git metadata, configuration, logs, and ignore-file references. |
| [Headers](headers/DORKS.md) | HTTP security-header references. |
| [Infrastructure](infrastructure/DORKS.md) | Infrastructure, hosting, network, and deployment references. |
| [Login](login/DORKS.md) | Login, sign-in, account, and SSO pages. |
| [Metadata](metadata/DORKS.md) | Metadata, data classification, and governance references. |
| [Misconfigurations](misconfigurations/DORKS.md) | Directory listings and configuration-related references. |
| [Ports](ports/DORKS.md) | Indexed references to non-standard service ports. |
| [PHI](phi/DORKS.md) | Protected health information terminology, healthcare privacy, and clinical-data governance references. |
| [PII](pii/DORKS.md) | Personal-data terminology, privacy documentation, and PII governance references. |
| [Repositories](repositories/DORKS.md) | Public code repository references. |
| [Robots](robots/DORKS.md) | robots.txt, sitemap, crawler policy, and security.txt references. |
| [Source](source/DORKS.md) | Source-code documentation and JavaScript asset references. |
| [Subdomains](subdomains/DORKS.md) | Indexed hostname and subdomain patterns. |
| [Technology](technology/DORKS.md) | Technology-stack and platform references, including X-Powered-By. |
| [Tokens](tokens/DORKS.md) | Token- and session-related indexed references. |
| [Windows IIS / ASP.NET](windows-iis-aspnet/DORKS.md) | IIS and ASP.NET technology fingerprints, routes, and deployment references. |

---

## Getting Started

1. Choose a category relevant to your authorized research.
2. Open its `DORKS.md` file.
3. Read the short description and purpose of the query.
4. Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
5. Copy the query into the selected search engine.
6. Review results manually and validate any potential exposure through approved methods.

Some queries use additional placeholders, such as `{{ext}}`, which should be replaced as described in the relevant category.

Search results are leads for investigation, not proof of a vulnerability or current exposure.

## Search Operators

Search operators are the building blocks of search-based reconnaissance.

Cerno distinguishes between different levels of operator support and reliability:

| Classification | Meaning |
|---|---|
| Officially documented | Supported by authoritative search-engine documentation. |
| Undocumented | Known or observed syntax without an authoritative support guarantee. |
| Experimental | Experimental or inconsistently supported behavior. |
| Deprecated | Previously supported or documented syntax that may no longer work reliably. |
| Retired | Known to have been discontinued. |
| Unverified | Not sufficiently tested or confirmed. |

Operator availability and behavior may change over time. Do not assume that every operator or wildcard syntax works consistently across search engines.

## Methodology

Cerno prioritizes useful, understandable, reproducible, and evidence-based search queries.

Each dork entry should include:

- A short, descriptive title.
- A plain-language description of what it searches for.
- Its intended purpose and research value.
- A copyable search query.
- Required placeholders and syntax notes.
- A validation status and supporting evidence when available.

The goal is not simply to collect queries, but to maintain a high-quality reference that explains what each query does and what can reasonably be inferred from its results.

## Effectiveness and Verification

Search-engine indexing, ranking, syntax support, and content availability can change.

Cerno does not treat a query as verified merely because it looks syntactically plausible. Contributions should include concrete, reproducible evidence whenever possible.

- **Verified:** Relevant results have been observed and documented.
- **Partially effective:** Results are inconsistent or limited.
- **Unknown:** Effectiveness has not been established.
- **Unverified:** The query has not been independently validated.

Search results may be stale, incomplete, or false positives. Verification must never be fabricated.

## Responsible Use

Cerno is intended for legitimate and authorized security research.

Use the queries only for assets you own, systems you are explicitly authorized to assess, approved penetration tests, or bug bounty programs within their published scope.

Do not use Cerno to retrieve, store, use, or disclose passwords, access tokens, session cookies, private keys, personal information, or confidential data. If a query appears to reveal sensitive material, do not access or copy the material; preserve only the minimum non-sensitive evidence needed and follow the asset owner's reporting process.

The existence of indexed information does not imply permission to access, collect, download, or use it.

## Contributing

Contributions are welcome. You do not need to edit files or know Git to suggest a dork. Open a GitHub Issue and identify the category, title, description, purpose, exact query, duplicate check, and concrete test evidence where available.

Read [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution and quality-review process.

## Disclaimer

Use Cerno only for authorized security research and defensive purposes. Read [DISCLAIMER.md](DISCLAIMER.md) for the full responsible-use, warranty, and third-party service disclaimer.

## License

Unless otherwise noted, the original Cerno knowledge base content in this repository, including its documentation and the selection and arrangement of its query collection, is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

You are free to share and adapt this material, including for commercial purposes, provided you give appropriate credit, link to the license, and indicate if changes were made.

- [Read the full license](LICENSE)
- [CC BY 4.0 deed](https://creativecommons.org/licenses/by/4.0/)
- SPDX identifier: `CC-BY-4.0`

Third-party materials, trademarks, logos, and content identified as belonging to others are not relicensed by this notice and remain subject to their respective rights and terms. Only material for which ProjectUncover has the necessary rights is offered under this license.

---

<p align="center">
  <strong>Cerno</strong><br>
  <strong>ProjectUncover</strong>
  <strong>2026</strong>
</p>
