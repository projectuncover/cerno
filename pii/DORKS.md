# PII Dorks

These queries identify indexed references to PII governance, privacy documentation, and data-handling practices. They are not designed to retrieve personal records or individual identifiers.

## 1. Personally identifiable information references

Find pages that explicitly discuss personally identifiable information.

```text
site:{{domain}} "personally identifiable information"
```

**Validation:** Not independently verified.

## 2. PII policy and classification

Find policy, handling, or classification references that use the PII acronym.

```text
site:{{domain}} "PII" ("policy" OR "handling" OR "classification")
```

**Validation:** Not independently verified.

## 3. Personal data protection

Find pages discussing personal-data protection and privacy.

```text
site:{{domain}} "personal data" ("privacy" OR "protection")
```

**Validation:** Not independently verified.

## 4. Data-subject rights

Find privacy notices and pages describing data-subject rights.

```text
site:{{domain}} "data subject" ("privacy notice" OR "rights")
```

**Validation:** Not independently verified.

## 5. Customer-data governance

Find public documentation about customer-data governance or retention.

```text
site:{{domain}} "customer data" ("governance" OR "retention")
```

**Validation:** Not independently verified.

## 6. Employee-data privacy

Find public references to employee-data privacy and retention practices.

```text
site:{{domain}} "employee data" ("privacy" OR "retention")
```

**Validation:** Not independently verified.

## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- These queries surface documentation and terminology, not proof that PII is exposed.
- Do not search for, open, download, copy, or retain personal records or individual identifiers.
- If a result appears to expose personal information, stop at the minimum non-sensitive evidence and follow the asset owner's reporting process.
- Treat operator combinations and results as search-engine-dependent and unverified unless independently tested.
