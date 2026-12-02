<p align="center">
  <img src="https://raw.githubusercontent.com/fixlydesk/dmg2pkg-converter/main/icon.png" width="128" alt="DMG2PKG Converter icon">
</p>

<h1 align="center">DMG2PKG Converter</h1>

<p align="center">
  Turn a <code>.dmg</code> disk image into an installable <code>.pkg</code> package, ready for Microsoft Intune or a double-click install.<br>
  <strong>macOS 27 or later</strong> · by <strong>FixlyDesk</strong>
</p>

<p align="center">
  <a href="https://fixlydesk.com/tools/dmg2pkg-converter"><strong>⬇ Download the latest version</strong></a>
</p>

---

## Why

Many Mac apps ship as a disk image you drag into Applications. MDM tools like **Microsoft Intune**
work best with **installer packages**. DMG2PKG Converter does that conversion for you in a native app:
drop in a DMG and get a clean, deployable `.pkg`.

## Features

- **Drag-and-drop conversion.** Drop one or more `.dmg` files on the window, or press ⌘O. Each
  conversion shows its own progress.
- **Packages that deploy reliably:**
  - installs into `/Applications`, using the app's own name, bundle ID and version
  - non-relocatable, so Installer never "upgrades" a stray copy elsewhere on disk
  - installers already inside a DMG are copied out as-is
- **BeyondTrust (Bomgar) Jump Client support.** Jump Client installers are detected automatically.
  The package includes the original DMG and an install script that runs `sdcust --silent`, following
  BeyondTrust's mass-deployment steps.
- **Optional install scripts.** Add a pre-install and/or post-install script to any package.
  Scripts are checked for a `#!` line, and Windows line endings are fixed automatically.
- **Signing.** Sign packages with your Developer ID Installer certificate, for Intune
  line-of-business apps.
- **Settings.** Choose where packages are saved, whether to show them in Finder when they're done,
  and which certificate to sign with.
- **Built-in updates.** Check for Updates finds new releases and installs them for you.

## Install

1. Download **`DMG2PKG-Converter-<version>.dmg`** from the [FixlyDesk download page](https://fixlydesk.com/tools/dmg2pkg-converter)
   (also available under [Releases](https://github.com/fixlydesk/dmg2pkg-converter/releases/latest)).
2. Open it and **double-click DMG2PKG Converter**. It installs itself into Applications, then offers
   **Launch App**.

**For IT admins:** deploy **`DMG2PKG-Converter-<version>.pkg`** with Intune as a
**macOS app (PKG)**. The bundle ID is `com.fixlydesk.dmg2pkg`.

## Using converted packages with Intune

1. Convert the app's DMG and save the `.pkg`.
2. In Intune, go to **Apps → macOS → Create → macOS app (PKG)** and upload the package.
3. Keep the detected bundle ID and version. Assign the app as **Available** (Company Portal) or
   **Required**.

**For BeyondTrust Jump Clients**, also deploy your PPPC profile (`com.bomgar.bomgar-scc`) and a Managed
Login Items payload. Each Mac logs the install to `/Library/Logs/DMG2PKG Converter BeyondTrust.log`.

> ⚠️ **Always test converted packages on a test Mac before deploying them to users.**
> DMG2PKG Converter repackages apps as they are and can't guarantee that every app installs or works
> correctly from a package.

## Requirements

- macOS 27 or later
- Apple silicon Mac

## Uninstall

Choose **DMG2PKG Converter → Uninstall…**. The app, its log and its settings are moved to the Trash.
Packages you've converted are not affected.

## Release notes

See [Releases](https://github.com/fixlydesk/dmg2pkg-converter/releases), or open
**DMG2PKG Converter → What's New…** in the app.

## Support

Questions or problems: **Support@FixlyDesk.com**

---

<p align="center">© 2026 FixlyDesk, LLC. All rights reserved.</p>
