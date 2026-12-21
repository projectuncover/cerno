# Robots Dorks

Search for robots.txt, sitemap, crawler directives, and security.txt references. Remember that robots directives are not access controls.

## 1. Robots Disallow directives

Find indexed text files that contain a Disallow directive.

```text
site:{{domain}} filetype:txt "Disallow:"
```

**Validation:** Not independently verified.

## 2. robots.txt references

Find indexed pages that mention robots.txt.

```text
site:{{domain}} "robots.txt"
```

**Validation:** Not independently verified.

## 3. Sitemap references

Find indexed pages that mention sitemap.xml.

```text
site:{{domain}} "sitemap.xml"
```

**Validation:** Not independently verified.

## 4. Crawler policy references

Find pages that mention crawler policies.

```text
site:{{domain}} "crawler policy"
```

**Validation:** Not independently verified.

## 5. security.txt references

Find pages that mention security.txt.

```text
site:{{domain}} "security.txt"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Do not retrieve, store, use, or disclose credentials, tokens, secrets, personal data, or confidential material found in results.
- Record evidence safely and follow the asset owner's reporting process.
- Operators such as `inurl:`, `intext:`, and wildcard forms should be treated as unverified unless independently confirmed for the search engine being used.
