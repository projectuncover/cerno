# Cerno

<p align="left">
  A modern, continuously evolving knowledge base of Google Dorks and search operators for authorized security research, reconnaissance, and exposure discovery.
</p>

---

## Overview

**Cerno** is an organized and maintainable knowledge base of Google Dorks, search patterns, and search operators designed to support security researchers, penetration testers, and defensive security teams.

It brings together practical search techniques for discovering publicly indexed information, identifying potential exposures, and understanding an organization's external attack surface.

Cerno aims to make search-based reconnaissance more accessible, structured, transparent, and reproducible.

The project is part of **ProjectUncover**.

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

Cerno organizes its knowledge base into 23 categories.

| Category | Description |
|---|---|
| [API](api/) | API documentation, specifications, and related resources. |
| [Backups](backups/) | Defensive backup exposure awareness and remediation. |
| [Cloud](cloud/) | Cloud services, resources, and configuration references. |
| [Config](config/) | Configuration files and publicly indexed configuration references. |
| [Credentials](credentials/) | Credential exposure awareness and defensive guidance. |
| [Databases](databases/) | Database exposure indicators and security references. |
| [Documents](documents/) | Publicly indexed documents and document discovery. |
| [Endpoints](endpoints/) | Application routes and endpoint discovery. |
| [Errors](errors/) | Error messages, diagnostic information, and information disclosure. |
| [Files](files/) | General file discovery and file-type references. |
| [Git](git/) | Git metadata and repository exposure indicators. |
| [Headers](headers/) | HTTP headers and server response information. |
| [Infrastructure](infrastructure/) | Infrastructure, hosting, and deployment references. |
| [Login](login/) | Authentication interfaces and login-related resources. |
| [Metadata](metadata/) | Publicly indexed metadata and information disclosure. |
| [Misconfigurations](misconfigurations/) | Potential security misconfigurations and exposure indicators. |
| [Ports](ports/) | Indexed references to network services and ports. |
| [Repositories](repositories/) | Public code repositories and repository discovery. |
| [Robots](robots/) | robots.txt, sitemap, and crawler-related information. |
| [Source](source/) | Source code discovery and related resources. |
| [Subdomains](subdomains/) | Subdomain and hostname discovery. |
| [Technology](technology/) | Technology stack identification and fingerprinting references. |
| [Tokens](tokens/) | Token exposure awareness and defensive security guidance. |

Sensitive categories focus on defensive awareness, exposure indicators, and remediation. They are not intended to facilitate the collection or exploitation of credentials, tokens, private data, or confidential files.

---

## Getting Started

Cerno is designed to be straightforward to navigate.

1. Choose a category relevant to your research.
2. Review the available search patterns.
3. Replace documented placeholders with the domain or values of an authorized assessment.
4. Run the query using the relevant search engine.
5. Manually verify findings within the scope of your authorization.

### Example

A basic domain-scoped search:

```text
site:example.com filetype:pdf
```

Another example:

```text
site:example.com "privacy policy"
```

Replace `example.com` only with a domain you own or are explicitly authorized to assess.

Search results are leads for investigation, not proof of a vulnerability.

---

## Search Operators

Search operators are the building blocks of search-based reconnaissance.

Cerno distinguishes between different levels of operator support and reliability.

| Classification | Meaning |
|---|---|
| Officially documented | Supported by authoritative search engine documentation. |
| Undocumented | Known or observed syntax without an authoritative support guarantee. |
| Experimental | Experimental or inconsistently supported behavior. |
| Deprecated | Previously supported or documented syntax that may no longer work reliably. |
| Retired | Known to have been discontinued. |
| Unverified | Not sufficiently tested or confirmed. |

Operator availability and behavior may change over time.

---

## Methodology

Cerno prioritizes structured, reusable, and transparent research material.

Where applicable, entries should include:

- A unique identifier.
- A descriptive title.
- The associated category.
- The search query.
- Required variables and placeholders.
- Relevant search operators.
- Intended research purpose.
- Effectiveness classification.
- Verification status.
- Review and update information.
- References or supporting documentation.

The goal is not simply to collect search queries, but to maintain useful research material with clear context and limitations.

---

## Effectiveness and Verification

Not every search query produces consistent results.

Search engine indexing, ranking, syntax support, and content availability can change.

For this reason, Cerno distinguishes between:

- **Verified:** Tested with documented observations.
- **Partially effective:** Produces inconsistent or limited results.
- **Unknown:** Effectiveness has not been established.
- **Unverified:** Requires further validation.

Unverified entries must not be presented as confirmed techniques.

Verification dates and references should be provided whenever available. Testing results should never be fabricated.

---

## Responsible Use

Cerno is intended exclusively for legitimate and authorized security research.

Use this knowledge base only for:

- Assets you own.
- Systems you are explicitly authorized to assess.
- Approved penetration tests.
- Bug bounty programs within their published scope.
- Defensive security research and exposure management.

**Do not use Cerno to:**

- Collect passwords, access tokens, session cookies, or private keys.
- Access confidential or personal information without authorization.
- Exploit exposed systems or services.
- Circumvent access controls.
- Conduct reconnaissance outside an authorized scope.

The existence of indexed information does not imply permission to access, collect, download, or use it.

---

## Contributing

Contributions are welcome.

Cerno aims to grow through carefully reviewed, structured, and reproducible security research contributions.

Before submitting a contribution:

1. Check whether the technique already exists.
2. Use the existing category structure.
3. Provide a clear description and intended purpose.
4. Include references or supporting evidence where available.
5. Identify placeholders and required variables.
6. State verification and effectiveness accurately.
7. Ensure the contribution does not expose sensitive information or facilitate unauthorized access.

Keep contributions focused, technically accurate, and easy to maintain.

---

## Disclaimer

Cerno is provided for educational purposes, defensive security research, and authorized security assessments.

The maintainers are not responsible for misuse of the information contained in this repository.

Users are solely responsible for complying with applicable laws, regulations, search engine terms, and assessment authorization requirements.

---

## License

No license has currently been designated for this repository.

Unless a license is explicitly provided, no permission to reuse or redistribute original Cerno content is granted. Third-party materials remain subject to their respective licenses and terms.

---

<p align="center">
  <strong>Cerno</strong><br>
  <br><br>
  Part of <strong>ProjectUncover 2026</strong>
</p>
