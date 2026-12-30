# Camera Dorks

These queries focus on camera-platform documentation, device-management references, and potential administrative-page indicators.

## 1. Axis camera live view page

Find the standard Axis live view page.

```text
site:{{domain}} inurl:/view.shtml
```

**Validation:** Not independently verified.

## 2. Axis camera index view

Find the Axis camera index page.

```text
site:{{domain}} inurl:"/view/index.shtml"
```

**Validation:** Not independently verified.

## 3. Axis camera live view title

Identify pages with the classic Axis live view title.

```text
site:{{domain}} intitle:"Live View / - AXIS"
```

**Validation:** Not independently verified.

## 4. Axis camera view/view.shtml

Find Axis camera view directory pages.

```text
site:{{domain}} inurl:view/view.shtml
```

**Validation:** Not independently verified.

## 5. Axis camera MJPEG stream

Find exposed Axis MJPEG streams.

```text
site:{{domain}} inurl:"axis-cgi/mjpg"
```

**Validation:** Not independently verified.

## 6. Axis camera JPEG stream

Find exposed Axis JPEG snapshot streams.

```text
site:{{domain}} inurl:axis-cgi/jpg
```

**Validation:** Not independently verified.

## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- These queries do not establish that a camera or management interface is exposed.
- Do not use search results to access, view, record, or redistribute live camera feeds.
- Do not test credentials, bypass access controls, or interact with third-party devices.
- Treat operator combinations and results as search-engine-dependent and unverified unless independently tested.
