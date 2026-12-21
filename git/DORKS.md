# Git Dorks

Search for indexed references to Git metadata, repository configuration, Git logs, and ignore files. Review findings only within an authorized scope.

## 1. Git metadata references

Find indexed pages that mention a .git path.

```text
site:{{domain}} ".git"
```

**Validation:** Not independently verified.

## 2. Git configuration references

Find pages that mention both config and Git.

```text
site:{{domain}} "config" "git"
```

**Validation:** Not independently verified.

## 3. Git log references

Find indexed pages that mention .git and logs.

```text
site:{{domain}} ".git" "logs"
```

**Validation:** Not independently verified.

## 4. Git ignore references

Find pages that mention .gitignore.

```text
site:{{domain}} ".gitignore"
```

**Validation:** Not independently verified.
## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- If present, replace `{{ext}}` with a file extension without the leading dot (for example, `pdf` or `pptx`).
- Treat search results as leads, not proof of a vulnerability or current exposure.
- Review results manually and do not retrieve, retain, or disclose sensitive information.
