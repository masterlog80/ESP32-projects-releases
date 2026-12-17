# ESP32 Projects — Public OTA Firmware Releases

This repository distributes compiled firmware binaries and OTA version manifests
for the projects maintained in
[masterlog80/ESP32-projects](https://github.com/masterlog80/ESP32-projects).

## Current firmware release

The latest published coordinated release is
[v1.0.14](https://github.com/masterlog80/ESP32-projects-releases/releases/tag/v1.0.14).
It contains all four firmware variants:

| Device | Manifest | Release asset |
|---|---|---|
| ESP32 Clock & Weather | [weather.json](manifests/weather.json) | [weather.bin](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.14/weather.bin) |
| ESP32 Clock & Calendar | [calendar.json](manifests/calendar.json) | [calendar.bin](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.14/calendar.bin) |
| Power Monitor — Round | [powermonitor-round.json](manifests/powermonitor-round.json) | [powermonitor-round.bin](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.14/powermonitor-round.bin) |
| Power Monitor — Square | [powermonitor-square.json](manifests/powermonitor-square.json) | [powermonitor-square.bin](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.14/powermonitor-square.bin) |

Each manifest identifies the project and firmware version, provides the matching
release-asset URL, and includes the binary's SHA-256 checksum. A device fetches
only its own manifest and verifies the downloaded image before activating it.

## Configuration and privacy

This is a **public distribution repository**. It contains firmware binaries and
manifests, not per-device configuration.

- Clock & Weather and Clock & Calendar public release builds use placeholder
  Wi-Fi settings. On supported devices, the first USB-installed firmware stores
  the locally configured Wi-Fi credentials in ESP32 NVS; OTA updates retain
  those stored values.
- Calendar iCal feed URLs are private device configuration. The Calendar
  release is built from the example configuration, and each device retains its
  configured feeds in NVS (up to eight). The private feed URLs are not published
  in this repository or included in the public release binaries.
- Power Monitor Round uses stored Wi-Fi credentials when running the public
  OTA build. However, its API server URL and optional API key are compile-time
  settings from the source repository's `include/config.h`; a custom value can
  be replaced by a public OTA image.
- **Power Monitor Square currently has a Wi-Fi OTA persistence limitation.**
  Its firmware explicitly attempts to connect using the compiled SSID/password,
  while public release images contain placeholders. An OTA update can therefore
  prevent it from reconnecting. Its other `config.h` settings are also
  compiled into the image. See the source repository README before updating
  this device.

Never commit Wi-Fi credentials, Google Calendar secret iCal URLs, API keys or
other private configuration to either repository. A Google Calendar secret iCal
URL acts as a credential: anyone who obtains it may be able to read the feed.

## Release process

GitHub Actions in the source repository builds all four projects together when
firmware project files change on `main`, then publishes one coordinated release
and updates all four manifests here. Documentation-only changes do not trigger
a firmware release. The workflow also supports intentionally publishing an
exact version by pushing a valid `vMAJOR.MINOR.PATCH` tag.

The source repository's Actions workflow requires the `OTA_RELEASE_TOKEN`
secret. That token is stored in the source repository's Actions secrets and is
limited to this repository with **Contents: Read and write** permission. It is
not stored in this public distribution repository.

## Installation and support

Firmware builds created before OTA support must first be replaced by an
OTA-enabled build over USB, using the correct project configuration and
partition layout. After that one-time installation, supported devices check
for updates at startup and every 24 hours.

OTA uses HTTPS and SHA-256 image verification. It does not currently provide
automatic runtime rollback if a new firmware image installs successfully but
then fails during startup. For hardware setup, exact configuration steps,
project-specific persistence behavior and diagnostics, see the
[source repository README](https://github.com/masterlog80/ESP32-projects#device-configuration-and-persistence).
