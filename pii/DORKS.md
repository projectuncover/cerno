# PII Dorks

These queries identify indexed references to PII governance, privacy documentation, and data-handling practices.

## 1. Excel files with dates of birth and SSN

Find .xlsx files containing typical PII fields.

```text
site:{{domain}} filetype:xlsx "date of birth" "ssn"
```

**Validation:** Not independently verified.

## 2. CSV files with student lists, DOB, and email

Identify .csv files with student contact data.

```text
site:{{domain}} filetype:csv "student" "dob" "email"
```

**Validation:** Not independently verified.

## 3. Excel files with employee data

Find .xlsx files with employee personal details.

```text
site:{{domain}} filetype:xlsx "employee" "date of birth" "address"
```

**Validation:** Not independently verified.

## 4. Legacy Excel files with name, SSN, DOB

Find older .xls files containing PII.

```text
site:{{domain}} filetype:xls "name" "ssn" "dob"
```

**Validation:** Not independently verified.

## 5. PDF student lists with dates of birth

Identify PDF documents listing students with DOB.

```text
site:{{domain}} filetype:pdf "student list" "date of birth"
```

**Validation:** Not independently verified.

## 6. CSV personnel files with social security numbers

Find CSV files with personnel and SSN data.

```text
site:{{domain}} filetype:csv "personnel" "social security"
```

**Validation:** Not independently verified.

## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- These queries surface documentation and terminology, not proof that PII is exposed.
- Do not search for, open, download, copy, or retain personal records or individual identifiers.
- If a result appears to expose personal information, stop at the minimum non-sensitive evidence and follow the asset owner's reporting process.
- Treat operator combinations and results as search-engine-dependent and unverified unless independently tested.
