# Non-Standard Port Documentation and Exposure Awareness

## Introduction

Discovery of public pages that mention services commonly associated with alternate web ports. Google indexing cannot confirm that a service is currently listening on a port.

## Purpose

Find public documentation and indexed references mentioning common alternate service ports, such as 8080, 8443, 9000, and 3000.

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

Unexpected public services may lack the hardening applied to primary web services. Search results are incomplete indicators and do not verify reachability.

## Defensive guidance

Restrict non-public services through firewall rules, authentication, and network segmentation. Avoid exposing administrative panels or internal services to public networks.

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
