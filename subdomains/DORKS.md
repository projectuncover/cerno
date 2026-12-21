# Subdomains Dorks

Search for indexed hostnames and subdomain patterns associated with an authorized root domain. Wildcard query behavior can vary and search results are not a complete asset inventory.

## 1. Single-level wildcard hostname

Search indexed results for a wildcard subdomain pattern.

```text
site:*.{{domain}}
```

**Validation:** Not independently verified.

## 2. Two-level wildcard hostname

Search indexed results for a two-level wildcard subdomain pattern.

```text
site:*.*.{{domain}}
```

**Validation:** Not independently verified.

## 3. Three-level wildcard hostname

Search indexed results for a three-level wildcard subdomain pattern.

```text
site:*.*.*.{{domain}}
```

**Validation:** Not independently verified.

## 4. Exclude www

Search within the domain while excluding results containing www.

```text
site:{{domain}} -www
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Do not retrieve, store, use, or disclose credentials, tokens, secrets, personal data, or confidential material found in results.
- Record evidence safely and follow the asset owner's reporting process.
- Operators such as `inurl:`, `intext:`, and wildcard forms should be treated as unverified unless independently confirmed for the search engine being used.
