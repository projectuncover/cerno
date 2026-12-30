# Windows IIS / ASP.NET Dorks

These queries support technology identification and surface mapping for Windows-hosted IIS and ASP.NET applications.

## 1. connectionstrings.config files with passwords

Find exposed connection string configuration files.

```text
site:{{domain}} "connectionstrings.config" "password"
```

**Validation:** Not independently verified.

## 2. web.config files with connection strings

Identify ASP.NET configuration files exposing connection strings.

```text
site:{{domain}} "web.config" "connectionString" "password"
```

**Validation:** Not independently verified.

## 3. IIS server pages with web.config references

Find IIS-related pages mentioning web.config.

```text
site:{{domain}} intitle:"IIS Windows Server" "web.config"
```

**Validation:** Not independently verified.

## 4. Configuration files with <connectionStrings> and password

Find config files exposing database credentials.

```text
site:{{domain}} "<connectionStrings>" "password=" filetype:config
```

**Validation:** Not independently verified.

## 5. Config files with machineKey values

Identify configurations with machineKey (dangerous if exposed).

```text
site:{{domain}} "machineKey" "validationKey" "decryptionKey" filetype:config
```

**Validation:** Not independently verified.

## 6. web.config with connectionString on education domains

Find web.config files exposing connection strings in academic environments.

```text
site:{{domain}} "web.config" "connectionString"
```

**Validation:** Not independently verified.

## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- A technology reference does not prove that the technology is currently deployed or vulnerable.
- Do not retrieve configuration files, stack traces, connection strings, credentials, or sensitive application data.
- Treat operator combinations and results as search-engine-dependent and unverified unless independently tested.
- Report suspected exposure through the asset owner's approved process.
