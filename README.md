# LaunchPup 2.5.0 for Linux

LaunchPup is a native GTK4 + libadwaita + WebKitGTK 6.0 website builder that runs locally on your computer. You don't need an account. Designing, editing, previewing, and exporting to HTML or a ZIP archive are free. JSON backups work with LaunchPup 2.5 on macOS, iOS, and Windows, so you can keep editing the same site on any of them.

## Download

Get the latest release from the GitHub release page:

**[LaunchPup v2.5.0 release](https://github.com/sniffpup/launchpup-releases/releases/tag/v2.5.0)**

- `launchpup_2.5.0_all.deb`: Debian/Ubuntu package

## Install (.deb)

For Ubuntu 24.04+ and Debian 13. The package doesn't depend on CPU architecture, so it works on both amd64 and arm64.

```sh
sudo apt install ./launchpup_2.5.0_all.deb
```

Then open **LaunchPup** from your app grid, or run:

```sh
launchpup
```

## Verify your download

Put the files you downloaded in the same folder as `SHA256SUMS.txt`, then run:

```sh
sha256sum -c SHA256SUMS.txt
```

## Flatpak / Flathub

A Flathub listing for LaunchPup (app ID `com.getlaunchpup.LaunchPup`) is being prepared for submission. LaunchPup is not on Flathub yet. This page will be updated when the listing is live.

## Links

- Website: <https://getlaunchpup.com>
- Privacy: <https://getlaunchpup.com/privacy>

## About this repository

This repository hosts official LaunchPup release packages and screenshots only. It does not contain source code.

---

© 2026 Ember and Saru LLC. All rights reserved.
