# Contributing to Cerno

Cerno is a community-maintained collection of advanced search operators for authorized security research, defensive reconnaissance, and exposure management. The priority is quality over quantity: every accepted dork should be understandable, relevant, non-duplicated, and supported by evidence whenever possible.

Thank you for helping improve Cerno.

## The simplest way to contribute

You do not need to edit Markdown files or know Git.

To suggest a new dork, open a GitHub Issue in this repository and identify the category where it belongs. The maintainers will review the suggestion and, if accepted, add it to that category's `DORKS.md`.

Before submitting, check that the query is not already present in the selected category or elsewhere in the repository.

## What every suggestion must include

Please provide:

1. **Category**: the existing Cerno category where the dork belongs.
2. **Title**: a short, descriptive heading.
3. **Description**: what the query searches for, in plain language.
4. **Purpose**: what the query is useful for and why it belongs in Cerno.
5. **Exact dork**: the search query, including placeholders such as `{{domain}}` where appropriate.
6. **Evidence**: concrete, reproducible information showing whether the query returns relevant results.
7. **Limitations**: search engine used, known operator limitations, false positives, or other relevant caveats.

## Evidence and verification

Cerno aims to distinguish plausible-looking syntax from queries that have actually been shown to work.

When testing a search operator, include as much of the following as can safely be shared:

- Search engine and date tested.
- Confirmation that the domain or asset was owned by you or explicitly authorized for the test.
- A short summary of the relevant result observed.
- A sanitized screenshot or other reproducible evidence, where appropriate.
- Any limitations, inconsistent behavior, or false positives.

Never attach credentials, access tokens, session cookies, private keys, personal information, confidential documents, database contents, or other sensitive material as evidence. Redact result details that should not be made public.

If concrete evidence is not available, say so. A suggestion may be discussed as unverified, but it must not be presented or labelled as a verified, effective query without supporting evidence. Maintainers may defer or decline suggestions that cannot be reproduced.

## Duplicate and quality checks

Before an advanced search operator is accepted, maintainers and contributors should check:

- Whether the same query already exists in the category.
- Whether an equivalent query already exists in another category.
- Whether the title and description accurately explain the query.
- Whether the query serves a clear research or defensive purpose.
- Whether the operators and syntax are valid for the stated search engine, or clearly marked as experimental or unverified.
- Whether the evidence supports the claims made.
- Whether the material can be shared without exposing sensitive data or violating third-party rights.

Minor wording differences do not necessarily make a query unique. Avoid adding duplicates just to increase the number of entries.

## Markdown format

Each category has two files:

- `README.md`: category introduction, purpose, and usage guidance.
- `DORKS.md`: the category's titles, descriptions, queries, and validation notes.

Add each dork to the relevant `DORKS.md` using this simple format:

```markdown
## Descriptive dork title

**Description:** Explain what the query searches for.

**Purpose:** Explain what the query helps a researcher identify.

```text
site:{{domain}} "example phrase"
```
```
**Validation:** Tested / Not independently verified.
**Evidence:** Briefly describe the test evidence or link to a sanitized attachment.
```
```

Keep queries easy to copy. Do not add backslashes to escape ordinary double quotes inside the fenced query block.

## Existing categories

Use the current directory structure. Do not create duplicate categories or rename existing directories without discussing the change first.

## Pull requests

Pull requests are welcome for direct documentation improvements, query corrections, and other focused changes. A pull request adding a dork should include the same information required for an Issue suggestion: category, title, description, purpose, exact query, duplicate check, and evidence or an explicit statement that the query remains unverified.

Maintainers may request clarification, corrections, evidence, or changes before merging.

## Responsible use

Suggest and test queries only against domains and assets you own or are explicitly authorized to assess. Do not use Cerno to retrieve, store, use, or disclose credentials, tokens, private keys, personal data, or confidential material.

Do not publish private vulnerability reports, exposed secrets, or personal-data incidents in public Issues or pull requests. Use an appropriate private reporting channel instead.

## Licensing contributions

By submitting a contribution, you confirm that you have the right to submit it and agree that, if accepted, your original contribution will be made available under the repository's **CC BY 4.0** license. Identify third-party material and its license; do not submit material that cannot legally be redistributed under the repository's terms.

Thank you for helping keep Cerno accurate, useful, and trustworthy.
```
