# Camera Dorks

These queries focus on camera-platform documentation, device-management references, and potential administrative-page indicators. They intentionally do not target live video feeds or direct stream URLs.

## 1. IP-camera documentation

Find public support or documentation pages that mention IP cameras.

```text
site:{{domain}} "IP camera" ("documentation" OR "support")
```

**Validation:** Not independently verified.

## 2. Network-camera configuration

Find documentation references for network-camera configuration.

```text
site:{{domain}} "network camera" ("configuration" OR "manual")
```

**Validation:** Not independently verified.

## 3. Camera-management platforms

Find pages referring to camera-management or video-management systems.

```text
site:{{domain}} ("camera management" OR "video management system")
```

**Validation:** Not independently verified.

## 4. NVR and DVR references

Find manuals or integration documentation mentioning network or digital video recorders.

```text
site:{{domain}} ("NVR" OR "DVR") ("manual" OR "integration")
```

**Validation:** Not independently verified.

## 5. ONVIF and RTSP integration

Find public documentation mentioning camera interoperability or streaming protocols.

```text
site:{{domain}} ("ONVIF" OR "RTSP") ("documentation" OR "integration")
```

**Validation:** Not independently verified.

## 6. Camera-administration page indicators

Identify indexed pages on the authorized domain whose URL or page text refers to camera administration or login. Do not attempt to authenticate or access a device.

```text
site:{{domain}} inurl:camera ("login" OR "admin")
```

**Validation:** Not independently verified.

## Usage notes

- Replace `{{domain}}` with a domain you own or are explicitly authorized to assess.
- These queries do not establish that a camera or management interface is exposed.
- Do not use search results to access, view, record, or redistribute live camera feeds.
- Do not test credentials, bypass access controls, or interact with third-party devices.
- Treat operator combinations and results as search-engine-dependent and unverified unless independently tested.
