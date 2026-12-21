# Files Dorks

Search for indexed files by extension and for pages that mention file or document types. Replace {{ext}} with an extension such as pdf, pptx, docx, or xlsx.

## 1. Files by extension

Find files of a selected extension indexed under the domain. Replace {{ext}} with an extension such as pdf or pptx.

```text
site:{{domain}} filetype:{{ext}}
```

**Validation:** Not independently verified.

## 2. Extension and document references

Find pages that mention a selected extension alongside the word document.

```text
site:{{domain}} "{{ext}}" "document"
```

**Validation:** Not independently verified.

## 3. Extension and file references

Find pages that mention a selected extension alongside the word file.

```text
site:{{domain}} "{{ext}}" "file"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- If present, replace `{{ext}}` with a file extension without the leading dot (for example, `pdf` or `pptx`).
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Review results manually and do not retrieve, retain, or disclose sensitive information.
