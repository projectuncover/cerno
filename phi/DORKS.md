# PHI Dorks

These queries identify indexed references to healthcare privacy, PHI handling, and clinical-data governance. They are not designed to retrieve patient records or individual health information.

## 1. Protected health information references

Find pages that explicitly discuss protected health information.

```text
site:{{domain}} "protected health information"
```

**Validation:** Not independently verified.

## 2. PHI policy and classification

Find policy, handling, or classification references that use the PHI acronym.

```text
site:{{domain}} "PHI" ("policy" OR "handling" OR "classification")
```

**Validation:** Not independently verified.

## 3. Health-information privacy

Find pages discussing privacy or security controls for health information.

```text
site:{{domain}} "health information" ("privacy" OR "security")
```

**Validation:** Not independently verified.

## 4. Patient-information protection

Find privacy notices and data-protection documentation referring to patient information.

```text
site:{{domain}} "patient information" ("privacy notice" OR "data protection")
```

**Validation:** Not independently verified.

## 5. Clinical-data governance

Find public documentation about clinical-data governance or security.

```text
site:{{domain}} "clinical data" ("governance" OR "security")
```

**Validation:** Not independently verified.

## 6. Medical-records policy

Find policy and access-control documentation that references medical records.

```text
site:{{domain}} "medical records" ("policy" OR "access control")
```

**Validation:** Not independently verified.

## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- These queries surface documentation and terminology, not proof that PHI is exposed.
- Do not search for, open, download, copy, or retain patient records or individual health information.
- If a result appears to expose health information, stop at the minimum non-sensitive evidence and follow the asset owner's reporting process.
- Treat operator combinations and results as search-engine-dependent and unverified unless independently tested.
