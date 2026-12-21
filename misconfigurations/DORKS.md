# Misconfigurations Dorks

Search for indexed directory listings and configuration-related references that may indicate an unintended public exposure. Review results only within an authorized scope.

## 1. Directory listing with path marker

Find pages containing an index-of directory listing and a slash path marker.

```text
site:{{domain}} "index of" "/"
```

**Validation:** Not independently verified.

## 2. Directory listing references

Find indexed pages containing the phrase index of.

```text
site:{{domain}} "index of"
```

**Validation:** Not independently verified.

## 3. Environment-file DB_PASSWORD reference

Find indexed environment-file results that mention DB_PASSWORD.

```text
site:{{domain}} filetype:env "DB_PASSWORD"
```

**Validation:** Not independently verified.

## 4. Environment and configuration file references

Search for indexed environment or configuration file types while excluding PDF results.

```text
site:{{domain}} filetype:env OR filetype:config -pdf
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Do not retrieve, store, use, or disclose credentials, tokens, secrets, personal data, or confidential material found in results.
- Record evidence safely and follow the asset owner's reporting process.
- Operators such as `inurl:`, `intext:`, and wildcard forms should be treated as unverified unless independently confirmed for the search engine being used.
