# Windows IIS / ASP.NET Dorks

These queries support technology identification and surface mapping for Windows-hosted IIS and ASP.NET applications. They do not establish vulnerability or version status.

## 1. Microsoft IIS references

Find indexed pages that mention the Microsoft-IIS server identifier.

```text
site:{{domain}} "Microsoft-IIS"
```

**Validation:** Not independently verified.

## 2. ASP.NET references

Find pages that mention ASP.NET.

```text
site:{{domain}} "ASP.NET"
```

**Validation:** Not independently verified.

## 3. ASP.NET Core references

Find pages that mention ASP.NET Core.

```text
site:{{domain}} "ASP.NET Core"
```

**Validation:** Not independently verified.

## 4. ASP.NET route indicators

Find indexed URLs containing the ASP.NET page extension.

```text
site:{{domain}} inurl:aspx
```

**Validation:** Not independently verified.

## 5. IIS deployment documentation

Find public documentation that refers to IIS or Internet Information Services deployment.

```text
site:{{domain}} ("IIS" OR "Internet Information Services") ("deployment" OR "documentation")
```

**Validation:** Not independently verified.

## 6. web.config references

Find indexed references to the ASP.NET web.config configuration file. Do not open or download configuration content.

```text
site:{{domain}} "web.config"
```

**Validation:** Not independently verified.

## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- A technology reference does not prove that the technology is currently deployed or vulnerable.
- Do not retrieve configuration files, stack traces, connection strings, credentials, or sensitive application data.
- Treat operator combinations and results as search-engine-dependent and unverified unless independently tested.
- Report suspected exposure through the asset owner's approved process.
