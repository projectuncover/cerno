# Public Repository Reference Discovery

## Introduction

Discovery of public code-hosting references that mention an authorized domain.

## Purpose

Find public repository pages, project documentation, README references, and code-hosting references associated with an organization.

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

Public repositories may contain unintended internal information. This starter searches repository references and documentation, not credentials, tokens, or secret values.

## Defensive guidance

Review public repository scope, scan for secrets before publication, and remove sensitive data while rotating any exposed credentials.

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
