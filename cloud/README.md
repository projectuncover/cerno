# Cloud

Search for references to common cloud storage and content-delivery services, including AWS S3, CloudFront, and Azure Blob Storage.

## What you will find

The category's search queries are maintained in [`DORKS.md`](DORKS.md). Each entry has a short title, a description of its purpose, a copyable query, and a validation note.

## How to use

1. Open [`DORKS.md`](DORKS.md) and choose a query.
2. Replace `{{domain}}` with an authorized domain.
3. Run the query manually in the selected search engine.
4. Review results within the approved assessment scope. A search result is not proof of an exposure or vulnerability.
5. Do not retrieve, retain, or disclose sensitive information. Follow the asset owner's reporting process.

## Priority

In Vulnerability Disclosure Programs (VDPs) or Bug Bounty programs, identifying a cloud provider, storage hostname, CDN, or public asset is usually reconnaissance (P5/Informational). A confirmed cloud configuration weakness that exposes non-sensitive resources may be P4/Low or P3/Medium. Unauthorized access to confidential objects, writable storage, sensitive backups, or cloud management capabilities may range from P2/High to P1/Critical, depending on data sensitivity, access level, and potential impact. A provider reference or indexed URL alone does not prove that a resource is public, writable, or misconfigured.

## Quality and verification

Queries without documented test evidence are marked **Not independently verified**. Cerno does not claim that a query works merely because it is syntactically plausible. See the repository's [Contributing guidelines](../CONTRIBUTING.md) to suggest additions or corrections.
