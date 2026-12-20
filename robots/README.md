# Robots and Crawler Policy Discovery

## Introduction

Discovery of public crawler directives and sitemap-related documentation.

## Purpose

Find robots.txt references, crawler policy text, and sitemap documentation published for a domain.

## What you will find

- Starter Google search queries in [`default.yaml`](default.yaml).
- Domain-scoped examples using the `{{domain}}` placeholder.
- Context about potential impact and defensive remediation.
- A reference to Google's Search operator documentation.

## How to use

1. Review the query and its metadata.
2. Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
3. Run the query manually in Google Search.
4. Review results individually and validate them through approved assessment methods.
5. Update the effectiveness rating only after documenting testing.

## Potential impact

Crawler directives can reveal URL patterns intended to guide indexing; they are not access controls and should never be used to protect sensitive resources.

## Defensive guidance

Do not rely on robots.txt for confidentiality. Require authentication for private resources and keep sensitive URLs out of public links and sitemaps.

## Notes

- These entries are starter drafts and have not been independently tested.
- `effectiveness: unknown` is intentional; do not treat these queries as validated findings.
- Google documents operators such as `site:` and `filetype:`. Other syntax should be treated as unverified unless authoritative documentation is available.
- Search results are incomplete and may be stale. A result is not proof of a vulnerability or current exposure.
- Use this material only within an explicitly authorized scope. Do not collect credentials, tokens, private keys, personal data, or confidential content.

## Reference

- [Google Search operators — Google Search Central](https://developers.google.com/search/docs/monitor-debug/search-operators)

## Contribution

Preserve the YAML structure, provide evidence for changes, and document verification status honestly.
