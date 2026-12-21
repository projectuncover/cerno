# Repositories Dorks

Search for public repository references and code-hosting pages associated with an organization or domain.

## 1. GitHub domain references

Find GitHub pages that mention the domain.

```text
site:github.com "{{domain}}"
```

**Validation:** Not independently verified.

## 2. GitHub README references

Find GitHub README pages that mention the domain.

```text
site:github.com "{{domain}}" "README"
```

**Validation:** Not independently verified.

## 3. GitLab domain references

Find GitLab pages that mention the domain.

```text
site:gitlab.com "{{domain}}"
```

**Validation:** Not independently verified.

## 4. Public repository references

Find pages on the domain that mention public repositories.

```text
site:{{domain}} "public repository"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Confirm any potential exposure through approved, non-invasive assessment methods.
- Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.
- Operator behavior and indexing coverage may vary between search engines and over time.
