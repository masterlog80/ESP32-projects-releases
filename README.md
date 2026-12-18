# ESP32 Projects — Public OTA Firmware Releases

Public firmware binaries and OTA manifests for [masterlog80/ESP32-projects](https://github.com/masterlog80/ESP32-projects).

## Current release

Latest coordinated release: [v1.0.25](https://github.com/masterlog80/ESP32-projects-releases/releases/tag/v1.0.25).

| Device | Manifest | Firmware |
|---|---|---|
| ESP32 Clock & Weather | [weather.json](manifests/weather.json) | [weather.bin](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.25/weather.bin) |
| ESP32 Clock & Calendar | [calendar.json](manifests/calendar.json) | [calendar.bin](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.25/calendar.bin) |
| ESP32 Clock + Weather + Calendar | [weather-calendar.json](manifests/weather-calendar.json) | [weather-calendar.bin](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.25/weather-calendar.bin) |
| Power Monitor — Round | [powermonitor-round.json](manifests/powermonitor-round.json) | [powermonitor-round.bin](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.25/powermonitor-round.bin) |

Power Monitor Square has been discontinued and removed from the supported build/release pipeline. Its OTA manifest is removed. Historical GitHub Releases may still contain square firmware assets; these must be deleted separately from each release record.

Each active manifest identifies the project/version, firmware URL and SHA-256 checksum. Devices fetch only their own manifest and verify the image before activation.

## Configuration and privacy

This is a public distribution repository, not a place for per-device configuration.

- Clock & Weather and Clock & Calendar use placeholder Wi-Fi settings in public builds; locally provisioned Wi-Fi credentials are retained in ESP32 NVS across OTA updates.
- Calendar feed URLs are stored per device in NVS (up to eight) and are not published here. Treat secret iCal URLs as credentials.
- Power Monitor Round reuses saved Wi-Fi credentials. Its API server URL and optional API key are compile-time settings and may be replaced by a public OTA image.

Never commit Wi-Fi passwords, calendar feed URLs or API keys.

## Release process

GitHub Actions in the source repository builds the four supported projects when firmware files change on `main`, then publishes a coordinated release and updates all four manifests. Documentation-only changes do not trigger a release. An exact `vMAJOR.MINOR.PATCH` tag is also supported.

The source workflow uses `OTA_RELEASE_TOKEN`, stored only in the source repository's Actions secrets and limited to this repository with **Contents: Read and write** permission.

## Installation

Older firmware must first be replaced over USB with an OTA-enabled build and the correct partition layout. Supported devices then check for updates at startup and every 24 hours. OTA uses HTTPS and SHA-256 verification; automatic runtime rollback after startup failure is not currently enabled.

See the [source repository README](https://github.com/masterlog80/ESP32-projects) for setup, configuration and diagnostics.
