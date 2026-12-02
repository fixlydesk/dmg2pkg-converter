# DMG2PKG Converter

**by [FixlyDesk](https://fixlydesk.com)**

DMG2PKG Converter is a free macOS app that turns a `.dmg` disk image into a `.pkg` installer package,
ready to deploy with Microsoft Intune, Jamf, Kandji, Mosyle or any other MDM.

Many Mac apps are only distributed as a `.dmg`, but most device-management tools need a `.pkg`.
DMG2PKG Converter does the repackaging for you, with no Terminal commands.

## Download

👉 **[Download the latest version from FixlyDesk](https://fixlydesk.com/tools/dmg2pkg-converter)**

The download page lists the latest version, file sizes and SHA-256 checksums.
Every version is also attached to this page under **[Releases](../../releases)**.

- **`.dmg`**: open it and drag the app to your Applications folder.
- **`.pkg`**: for installing DMG2PKG Converter itself through Intune/MDM.

## Requirements

- macOS 27 or later

## Before you deploy

⚠️ **Always test packages on a test Mac before deploying them to users.**

## Verify your download

Compare the file's checksum with the one shown on the download page:

    shasum -a 256 ~/Downloads/DMG2PKG-Converter-*.dmg

## Updates

The app checks for new versions automatically.

## Support

Questions or problems: **Support@FixlyDesk.com**

---

© FixlyDesk, LLC. Free to download and use.
