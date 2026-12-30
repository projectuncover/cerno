# PHI Dorks

These queries identify indexed references to healthcare privacy, PHI handling, and clinical-data governance.

## 1. PDF documents with medical record numbers

Find PDFs containing patient medical record identifiers.

```text
site:{{domain}} filetype:pdf "patient" "medical record number"
```

**Validation:** Not independently verified.

## 2. Excel files with patient DOB and medical record

Identify .xlsx files with patient clinical data.

```text
site:{{domain}} filetype:xlsx "patient" "date of birth" "medical record"
```

**Validation:** Not independently verified.

## 3. CSV files with patient MRN and diagnosis

Find .csv files containing patient diagnosis and identifiers.

```text
site:{{domain}} filetype:csv "patient" "mrn" "diagnosis"
```

**Validation:** Not independently verified.

## 4. Excel files with patient name, DOB, and medical record

Identify .xlsx files with full patient identifiers.

```text
site:{{domain}} filetype:xlsx "patient name" "date of birth" "medical record"
```

**Validation:** Not independently verified.

## 5. HIPAA-related PDFs with PHI references

Find PDFs discussing HIPAA and mentioning patient PHI.

```text
site:{{domain}} inurl:hipaa filetype:pdf "protected health information" "patient"
```

**Validation:** Not independently verified.

## 6. Clinical PDFs with patient DOB and MRN

Identify clinical documentation containing patient identifiers.

```text
site:{{domain}} filetype:pdf "clinical" "patient" "dob" "mrn"
```

**Validation:** Not independently verified.

## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- These queries surface documentation and terminology, not proof that PHI is exposed.
- Do not search for, open, download, copy, or retain patient records or individual health information.
- If a result appears to expose health information, stop at the minimum non-sensitive evidence and follow the asset owner's reporting process.
- Treat operator combinations and results as search-engine-dependent and unverified unless independently tested.
