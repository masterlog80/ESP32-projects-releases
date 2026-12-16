# ESP32 Projects — Public OTA Firmware Releases

This repository distributes the compiled firmware and version manifests for the
private source repository [masterlog80/ESP32-projects](https://github.com/masterlog80/ESP32-projects).

## Firmware channels

| Manifest | Device firmware | GitHub Release asset |
|---|---|---|
| [Weather Clock](manifests/weather.json) | ESP32 Clock & Weather | `weather.bin` |
| [Calendar Clock](manifests/calendar.json) | ESP32 Clock & Calendar | `calendar.bin` |

Each manifest contains the project identifier, semantic version, firmware download
URL, and SHA-256 checksum. Devices download only the firmware for their project and
verify the image digest before activating it.

## Release process

Releases are built and published automatically by GitHub Actions in the private
source repository when a semantic version tag such as `v1.0.0` is pushed. The
publishing workflow uploads both firmware binaries as assets on the matching GitHub
Release and updates the two manifest files in this repository.

This repository contains distribution artifacts only. Do not commit Wi-Fi
credentials, Google Calendar iCal URLs, API keys, or other private configuration.

For hardware setup, initial USB flashing, OTA behavior, and development instructions,
see the [source repository README](https://github.com/masterlog80/ESP32-projects#ota-firmware-updates).
