# Contributing to Cerno

Thank you for helping improve Cerno.

Cerno is a community-oriented knowledge base of Google search queries and search operators for authorized security research, defensive reconnaissance, and exposure management. Contributions should be accurate, reproducible, clearly documented, and safe to publish.

## Scope

Useful contributions include:

- New search queries for an existing category.
- Improvements to descriptions, impact notes, and remediation guidance.
- Corrections to query syntax or YAML metadata.
- References to authoritative documentation.
- Updates reflecting changes in search-engine behavior.
- Documentation improvements and typo fixes.

Do not submit material intended to collect passwords, access tokens, session cookies, private keys, personal information, confidential documents, database contents, or other sensitive data. Do not include real secrets, private vulnerability reports, or information obtained outside an authorized scope.

## Repository structure

Use the existing category directories. Do not create a duplicate category or rename an established directory without discussing it first.

Each category contains:

- `README.md` — introduction, purpose, contents, impact, remediation, and usage notes.
- `default.yaml` — starter query definitions and their metadata.

## YAML format

Keep entries consistent with the existing structure:

```yaml
id: example-default

info:
  name: 'Example Google Dorks'
  author: ProjectUncover
  effectiveness: unknown
  severity: info
  description: 'Describe what the query is intended to find.'
  impact: 'Explain the potential security impact without claiming an unverified finding.'
  remediation: 'Provide practical defensive guidance.'
  reference:
    - 'https://developers.google.com/search/docs/monitor-debug/search-operators'
  tags: [example, documentation]

http:
  dork:
    - 'site:{{domain}} "example phrase"'
    - 'site:{{domain}} filetype:pdf'
```

### Field guidance

| Field | Guidance |
|---|---|
| `id` | Unique, stable identifier. Use lowercase kebab-case. |
| `name` | Short, descriptive title. |
| `author` | Contributor or project name. |
| `effectiveness` | Evidence-based assessment of how consistently the query produces useful results. Use `unknown` until it has been tested and documented. |
| `severity` | Potential severity associated with the type of exposure being investigated. Allowed values: `info`, `low`, `medium`, `high`, `critical`. |
| `description` | Explain the query's purpose and scope. |
| `impact` | Describe what an unintended exposure could mean. Do not infer a vulnerability from search syntax alone. |
| `remediation` | Give defensive steps to reduce or address the exposure. |
| `reference` | Link authoritative or otherwise relevant supporting material. |
| `tags` | Add concise, relevant classification tags. |
| `http.dork` | List the search queries as YAML strings. |

### Severity values

Severity and effectiveness are different fields.

- `info` — informational lead; no security impact has been established.
- `low` — limited potential impact or exposure under specific conditions.
- `medium` — meaningful impact that depends on context or additional conditions.
- `high` — significant potential impact on confidentiality, integrity, or availability.
- `critical` — severe potential impact, such as broad compromise or exposure of highly sensitive assets.

These values are not a rating of how well Google returns results. Set severity based on the potential impact of the exposure being described. Search results alone do not prove that the exposure exists or is exploitable.

### Effectiveness

Use `unknown` when a query has not been tested or when there is not enough evidence to assess it. Do not invent test dates, success rates, or verification results. When reporting effectiveness, document the search engine, test date, scope, and observed limitations where practical.

### Query style

- Use `{{domain}}` for domain placeholders where appropriate.
- Use single-quoted YAML strings around dorks that contain double quotes. Do not escape those double quotes with backslashes.
- Prefer documented search operators where possible.
- Clearly label undocumented, experimental, or unverified syntax.
- Keep queries focused and explain their limitations.
- Do not use a query to collect or expose secrets, credentials, personal data, or confidential material.

## Validation checklist

Before submitting a pull request:

1. Confirm the query belongs in the selected category.
2. Check that the YAML is valid and follows the existing schema.
3. Check that the `id` is unique.
4. Confirm that placeholders are clearly identified.
5. Verify references and describe operator support accurately.
6. Keep `effectiveness: unknown` unless testing evidence supports another value.
7. Choose severity based on potential impact, not query popularity.
8. Remove secrets, personal data, and third-party material that cannot be redistributed.
9. Update the category README when the new content changes its scope or usage guidance.

## Pull requests

Use a clear title and explain:

- What changed.
- Why the change is useful.
- Which category is affected.
- Whether the query was tested and, if so, how.
- Any known limitations or operator compatibility concerns.

Small, focused pull requests are easier to review. Maintainers may request changes or decline contributions that lack evidence, duplicate existing material, or create privacy, security, or licensing concerns.

## Licensing contributions

By submitting a contribution, you confirm that you have the right to submit it and agree that, if accepted, your original contribution will be made available under the repository's **CC BY 4.0** license. Do not submit third-party material unless its license permits the intended reuse and the source and license are clearly identified. If a contribution must carry different terms, disclose this before submitting it; maintainers may decline material that cannot be distributed consistently with the repository license.

## Responsible disclosure

Do not publish details of an actual vulnerability, private report, exposed secret, or personal-data incident in a pull request. Follow the repository's private reporting instructions or contact the maintainers through an appropriate private channel.

Thank you for helping keep Cerno useful, accurate, and responsible.
