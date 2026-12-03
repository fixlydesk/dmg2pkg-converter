<p align="center">
  <img src="https://raw.githubusercontent.com/fixlydesk/dmg2pkg-converter/main/icon.png" width="128" alt="DMG2PKG Converter icon">
</p>

<h1 align="center">DMG2PKG Converter</h1>

<p align="center">
  Turn a <code>.dmg</code> disk image into an installable <code>.pkg</code> package, ready for Microsoft Intune or a double-click install.<br>
  <strong>macOS 15 or later</strong> · Apple silicon and Intel · by <strong>FixlyDesk</strong>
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
- **Private by design.** Conversion happens entirely on your Mac. The disk images you convert and
  the packages you create are never uploaded anywhere.
- **Settings.** Choose where packages are saved, whether to show them in Finder when they're done,
  and which certificate to sign with.
- **Built-in updates.** Check for Updates finds new versions on fixlydesk.com, and checks each
  download's SHA-256 fingerprint before installing it.

## Pricing

- **One free conversion on each Mac.** No account needed. Only a successful conversion uses it up.
- **Then a subscription:** **$5.49 per Mac per month, or $52.99 per Mac per year (card processing included).**.
  [Subscribe on fixlydesk.com](https://fixlydesk.com/tools/dmg2pkg-converter).
- **Sign in with your FixlyDesk account** from **DMG2PKG Converter → Account…**. Sign-in happens in
  your browser; the app never asks for your password.
- **Manage your Macs** in the Account window: see your plan, remove a Mac to free its seat, or
  move a seat to a new Mac (up to 2 moves in any 30 days).
- A signed-in Mac can keep converting **offline for up to 7 days**. The free conversion and signing
  in need an internet connection.

## Install

1. Download **`DMG2PKG-Converter-<version>.dmg`** from the [FixlyDesk download page](https://fixlydesk.com/tools/dmg2pkg-converter)
   (also available under [Releases](https://github.com/fixlydesk/dmg2pkg-converter/releases/latest)).
2. Open it and **double-click DMG2PKG Converter**. It installs itself into Applications, then offers
   **Launch App**.
3. The first time it opens, read and agree to the **Terms of Use**.

**For IT admins:** deploy **`DMG2PKG-Converter-<version>.pkg`** with Intune as a
**macOS app (PKG)**, with the minimum OS set to **macOS 15**. The bundle ID is `com.fixlydesk.dmg2pkg`.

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

- macOS 15 Sequoia or later
- Apple silicon or Intel Mac
- An internet connection to sign in, use the free conversion, and check for updates

## Uninstall

Choose **DMG2PKG Converter → Uninstall…**. The app, its log and its settings are moved to the Trash,
and the app signs out of FixlyDesk and removes your saved sign-in. Packages you've converted are not
affected.

Uninstalling doesn't free the Mac's seat. To do that first, choose **Account… → Remove This Mac**,
or remove the Mac later from your [FixlyDesk account page](https://fixlydesk.com/tools/account).

## Release notes

See [Releases](https://github.com/fixlydesk/dmg2pkg-converter/releases), or open
**DMG2PKG Converter → What's New…** in the app.

## Terms and privacy

Use of DMG2PKG Converter is subject to the [Terms of Use](https://fixlydesk.com/tools/dmg2pkg-converter/terms),
which you can also read in the app under **Help → Terms of Use…**. How FixlyDesk handles account
and billing data is covered by the [FixlyDesk Privacy Policy](https://fixlydesk.com/privacy).

## Support

Questions or problems: **Support@FixlyDesk.com**

---

<p align="center">© 2026 FixlyDesk, LLC. All rights reserved.</p>
````

**What changed:**
- **Requirements:** macOS 27 → **macOS 15 Sequoia or later**, and Apple silicon only → **Apple silicon or Intel**. I also added that an internet connection is needed for some things.
- **New "Pricing" section:** the free conversion, prices, sign-in, seats and moves, and the 7-day offline period. It matches the Terms of Use exactly.
- **Features:** a new "Private by design" point, since the terms promise DMGs are never uploaded. Updates now say they come from fixlydesk.com and are checked before installing.
- **Install:** a new step about agreeing to the Terms of Use. The IT admin note now includes the macOS 15 minimum for Intune.
- **Uninstall:** it now mentions signing out. It also explains that uninstalling doesn't free the Mac's seat, which is how the app works and would otherwise surprise people.
- **New "Terms and privacy" section.**

**Check one link before pasting:** the Terms of Use link goes to `https://fixlydesk.com/tools/dmg2pkg-converter/terms`. That's the address I suggested for the website side, but I don't know if they've created that page yet. If they used a different address, change the link. The Privacy Policy link (`fixlydesk.com/privacy`) comes from your approved terms, so that one is right.

**Timing:** this describes version 1.3. If you paste it in now, while GitHub and the download page still have 1.2, the pricing and sign-in parts won't match the app people actually download. Paste it in when you publish 1.3.
