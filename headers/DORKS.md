# Headers Dorks

Search for references to important HTTP security response headers in indexed pages and documentation.

## 1. Strict Transport Security

Find indexed references to the Strict-Transport-Security header.

```text
site:{{domain}} "strict-transport-security"
```

**Validation:** Not independently verified.

## 2. X-Frame-Options

Find indexed references to the X-Frame-Options header.

```text
site:{{domain}} "x-frame-options"
```

**Validation:** Not independently verified.

## 3. Content Security Policy

Find indexed references to Content-Security-Policy.

```text
site:{{domain}} "content-security-policy"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- If present, replace `{{ext}}` with a file extension without the leading dot (for example, `pdf` or `pptx`).
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Review results manually and do not retrieve, retain, or disclose sensitive information.
