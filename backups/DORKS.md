# Backups Dorks

Search for indexed directory listings and pages that mention backup files on a domain in an authorized assessment.

## 1. Backup directory listings

Find indexed pages that resemble directory listings and mention backups.

```text
site:{{domain}} "index of" "/" "backup"
```

**Validation:** Not independently verified.

## 2. Backup file references

Find pages that explicitly mention backup files.

```text
site:{{domain}} "backup file"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Do not retrieve, store, use, or disclose credentials, secrets, personal data, or confidential material found in results.
- Record evidence safely and follow the asset owner's reporting process.
