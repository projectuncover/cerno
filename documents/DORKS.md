# Documents Dorks

Search for indexed document references, including document and spreadsheet content and Google Docs links.

## 1. Spreadsheet content

Find indexed pages containing the word spreadsheet.

```text
site:{{domain}} intext:spreadsheet
```

**Validation:** Not independently verified.

## 2. Document content

Find indexed pages containing the word document.

```text
site:{{domain}} intext:document
```

**Validation:** Not independently verified.

## 3. Google Docs documents

Find pages referencing Google Docs document URLs.

```text
site:{{domain}} "docs.google.com/document"
```

**Validation:** Not independently verified.

## 4. Google Docs spreadsheets

Find pages referencing Google Sheets spreadsheet URLs.

```text
site:{{domain}} "docs.google.com/spreadsheet"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Do not retrieve, store, use, or disclose credentials, secrets, personal data, or confidential material found in results.
- Record evidence safely and follow the asset owner's reporting process.
