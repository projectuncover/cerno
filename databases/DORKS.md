# Databases Dorks

Search for indexed SQL files, database references, and pages that mention database dumps or common database technologies.

## 1. SQL file references

Find indexed SQL files associated with the domain.

```text
site:{{domain}} filetype:sql
```

**Validation:** Not independently verified.

## 2. Database directory listings

Find indexed directory listings that mention databases.

```text
site:{{domain}} "index of" "/" "database"
```

**Validation:** Not independently verified.

## 3. SQLite and PostgreSQL references

Find pages mentioning both SQLite and PostgreSQL.

```text
site:{{domain}} "sqlite" "postgresql"
```

**Validation:** Not independently verified.

## 4. Database dump references

Find pages that mention database dumps.

```text
site:{{domain}} "database" "dump"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Do not retrieve, store, use, or disclose credentials, secrets, personal data, or confidential material found in results.
- Record evidence safely and follow the asset owner's reporting process.
