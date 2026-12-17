# ESP32 Projects — Public OTA Firmware Releases

This repository distributes compiled firmware binaries and OTA version manifests for
the projects maintained in [masterlog80/ESP32-projects](https://github.com/masterlog80/ESP32-projects).

## Firmware projects

The current release provides OTA firmware for all four supported projects:

| Manifest | Device firmware | GitHub Release asset |
|---|---|---|
| [Weather Clock](manifests/weather.json) | ESP32 Clock & Weather | [`weather.bin`](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.6/weather.bin) |
| [Calendar Clock](manifests/calendar.json) | ESP32 Clock & Calendar | [`calendar.bin`](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.6/calendar.bin) |
| [Power Monitor — Round](manifests/powermonitor-round.json) | ESP32-C3 round-display Power Monitor | [`powermonitor-round.bin`](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.6/powermonitor-round.bin) |
| [Power Monitor — Square](manifests/powermonitor-square.json) | ESP32 square-display Power Monitor | [`powermonitor-square.bin`](https://github.com/masterlog80/ESP32-projects-releases/releases/download/v1.0.6/powermonitor-square.bin) |

All four firmware variants are included in the current [v1.0.6 release](https://github.com/masterlog80/ESP32-projects-releases/releases/tag/v1.0.6).
Each manifest contains the project identifier, semantic version, firmware download
URL, and SHA-256 checksum. Devices download only the firmware matching their project
and verify the image digest before activating it.

## Release process

Releases are built and published automatically by GitHub Actions in the source
repository. A release publishes the four firmware binaries as assets on the matching
GitHub Release and updates all four manifest files in this repository. The manifest
version and binary URL must correspond to the same release tag.

This repository contains distribution artifacts only. Do not commit Wi-Fi
credentials, Google Calendar iCal URLs, API keys, or other private configuration.

For hardware setup, initial USB flashing, OTA behavior, and development instructions,
see the [source repository README](https://github.com/masterlog80/ESP32-projects#ota-firmware-updates).
