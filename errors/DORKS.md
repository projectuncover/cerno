# Errors Dorks

Search for indexed error messages and stack-trace references that may disclose filesystem paths or application diagnostics. Use only within an authorized assessment.

## 1. Fatal errors with web-root paths

Find indexed fatal-error messages that mention /var/www paths.

```text
site:{{domain}} "/var/www" "fatal error"
```

**Validation:** Not independently verified.

## 2. Uncaught exceptions with web-root paths

Find indexed uncaught exceptions that mention /var/www paths.

```text
site:{{domain}} "/var/www" "uncaught exception"
```

**Validation:** Not independently verified.

## 3. Stack traces with web-root paths

Find indexed stack-trace pages that mention /var/www paths.

```text
site:{{domain}} "/var/www" "stack trace"
```

**Validation:** Not independently verified.

## 4. Unhandled exceptions with web-root paths

Find indexed unhandled-exception messages that mention /var/www paths.

```text
site:{{domain}} "/var/www" "unhandled exception"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Do not retrieve, store, use, or disclose credentials, secrets, personal data, or confidential material found in results.
- Record evidence safely and follow the asset owner's reporting process.
