# Git

Search for indexed references to Git metadata, repository configuration, Git logs, and ignore files. Review findings only within an authorized scope.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` and any other documented placeholder.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, finding a public GitHub/GitLab repository or ordinary Git reference is generally P5/Informational when publication is intentional. Unintended exposure of repository metadata, internal commit history, or source code may be P4/Low or P3/Medium depending on what it reveals. Exposure of proprietary code, sensitive configuration, or security-relevant design details may increase the impact; confirmed disclosure of active secrets or material that enables compromise may reach P2/High or P1/Critical. Do not clone or inspect private data or attempt to use any discovered secret; rely on minimal, non-sensitive evidence.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
