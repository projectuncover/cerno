# Database Documentation and Security References

## Introduction

Discovery of public database architecture, governance, and security documentation—not database contents or dumps.

## Purpose

Find database documentation, data governance references, database security guidance, and approved schema documentation.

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

Unintended disclosure of database details can expose architecture or data relationships. No queries are provided for dumps, exports, or records.

## Defensive guidance

Keep database services private, restrict network access, and publish only sanitized documentation and approved schema references.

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
