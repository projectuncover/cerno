# Credentials Dorks

Search for credential-related strings and references in indexed content. Use only on assets you own or are explicitly authorized to assess; never copy, use, or disclose discovered credentials.

## 1. DB_PASSWORD reference

Find indexed pages containing the DB_PASSWORD variable name.

```text
site:{{domain}} "DB_PASSWORD"
```

**Validation:** Not independently verified.

## 2. DB_PASSWORD in environment files

Find indexed environment-file results that mention DB_PASSWORD.

```text
site:{{domain}} "DB_PASSWORD" filetype:env
```

**Validation:** Not independently verified.

## 3. Password references in environment files

Find indexed environment-file results containing the word password.

```text
site:{{domain}} "password" filetype:env
```

**Validation:** Not independently verified.

## 4. Admin login text

Find indexed login-related pages containing the literal admin:password text.

```text
site:{{domain}} "admin:password" "login"
```

**Validation:** Not independently verified.

## 5. Password references in logs

Find indexed log files containing the word password.

```text
site:{{domain}} "password" filetype:log
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Do not retrieve, store, use, or disclose credentials, secrets, personal data, or confidential material found in results.
- Record evidence safely and follow the asset owner's reporting process.
