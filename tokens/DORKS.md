# Tokens Dorks

Search for indexed pages that mention token-related paths or text. Use only on assets you own or are explicitly authorized to assess; never copy or use discovered tokens or session material.

## 1. Token in URL

Find indexed pages whose URL contains the word token.

```text
site:{{domain}} inurl:"token"
```

**Validation:** Not independently verified.

## 2. Token in page text

Find indexed pages whose text contains the word token.

```text
site:{{domain}} intext:"token"
```

**Validation:** Not independently verified.

## 3. Token and session references

Find indexed pages that mention both token and session.

```text
site:{{domain}} "token" "session"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Do not retrieve, store, use, or disclose credentials, tokens, secrets, personal data, or confidential material found in results.
- Record evidence safely and follow the asset owner's reporting process.
- Operators such as `inurl:`, `intext:`, and wildcard forms should be treated as unverified unless independently confirmed for the search engine being used.
