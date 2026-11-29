# QuickShot

A small, fast screenshot and annotation tool for Ubuntu (GNOME, Wayland), Windows and macOS.
Press a hotkey, the screen freezes, drag a region, mark it up, and copy, save or print it.

This repository hosts the downloadable releases. Grab the latest build from the
[Releases page](https://github.com/lsscodes/quickshot-releases/releases/latest).

## Features

- Freeze the screen and select any region, with resize handles
- Annotate: pen, highlighter, arrows, rectangles and ellipses, text, blur / pixelate, numbered markers
- Undo and redo, colour and line width pickers
- Copy to the clipboard, save as PNG or JPEG, print, or send to Google Lens
- Full-screen shortcuts that skip the editor (`quickshot full --save`, `quickshot full --copy`)
- Tray / menu-bar icon with global hotkeys on Windows and macOS, GNOME shortcuts on Linux
- Native and small: written in Rust, no background services beyond the optional tray

## Install

### Ubuntu / Debian (.deb)

```sh
sudo apt install ./quickshot_*_amd64.deb
quickshot install-shortcuts        # optional: bind Print, Shift+Print, Ctrl+Print
```

Needs Ubuntu 24.04 or similar with GNOME on Wayland. A plain `quickshot-linux-x86_64.tar.gz` is also provided.

### Windows (zip)

Unzip `quickshot-windows-x86_64.zip` anywhere and run `quickshot.exe tray`. Enable "Start at login" in the tray
menu to keep it resident. The app is not code-signed yet, so SmartScreen may warn: choose "More info", then
"Run anyway".

### macOS (.app)

Unzip `QuickShot-macos-universal.zip` (Apple Silicon and Intel) and drag `QuickShot.app` to Applications.

The app is not notarized, so Gatekeeper blocks the first launch. Either right-click the app, choose Open, then
Open again, or clear the quarantine flag:

```sh
xattr -dr com.apple.quarantine /Applications/QuickShot.app
```

On the first capture macOS asks for Screen Recording permission: enable QuickShot under System Settings >
Privacy & Security > Screen & System Audio Recording, then quit and reopen it.

## Free to use; licence removes the watermark

QuickShot is free to use. Every feature works without a licence. An unlicensed copy shows a small
"Unlicensed copy" label on screen and adds a small "QuickShot · unlicensed" watermark to the bottom-right
corner of exported images.

**Buy a licence at <PORTAL_URL> to remove it.** A licence is a key tied to your name and email. It includes a
period of updates; if that period ends, your copy keeps working and builds from before the end date stay fully
licensed forever. Newer builds then show a friendly "updates expired" label (no watermark) until you renew.

### Activate

Choose **Enter licence…** in the tray menu, paste your key and click **Activate**. The key is checked on your
machine; nothing is sent anywhere. **About** in the tray menu shows who it is licensed to and the updates
date, and can remove the licence again.

From a terminal (handy over SSH or in scripts), run the command and paste your key when prompted:

```sh
quickshot activate                 # prompts: Paste licence key:
quickshot license                  # shows who it is licensed to and the updates date
quickshot deactivate               # removes the key
```

- Windows: `quickshot.exe activate` from the folder you unzipped to
- macOS: `/Applications/QuickShot.app/Contents/MacOS/quickshot activate`

## Verify your download

Every release has a `SHA256SUMS` file listing the SHA-256 checksum of each download. Put it in the same folder
as the files you downloaded and check them:

```sh
sha256sum -c SHA256SUMS --ignore-missing     # Linux
shasum -a 256 -c SHA256SUMS --ignore-missing # macOS
```

PowerShell on Windows: `(Get-FileHash .\quickshot-windows-x86_64.zip).Hash` and compare it with the matching
line in `SHA256SUMS`. Each file must report `OK` (or match). The checksums protect against a damaged or
swapped download from a mirror; they are published next to the files, so they do not protect against someone
who controls this repository. Only download from this repository's Releases page.

## Updates

Choose "Check for updates" in the tray menu, or run `quickshot check-update`. It compares your version with the
latest release in this repository and, if there is a newer one, opens its download page. Nothing is installed
automatically.

## Privacy

- No telemetry, no analytics, no accounts, no uploads.
- The only network access is **Check for updates**, and only when you click it: one anonymous request to the GitHub
  releases API for this repository. Licence keys are verified offline and never leave your machine.
- Printing on Linux and macOS talks to your local print server only.
- Google Lens, if you choose it, is opened in your browser with the image on your clipboard; nothing is uploaded by QuickShot.

## Third-party notices

QuickShot is built on open-source components. Their licences are listed in `THIRD_PARTY_LICENSES.html`, attached
to every release and shipped with the app: in the Windows zip, inside `QuickShot.app/Contents/Resources`, and at
`/usr/share/doc/quickshot/THIRD_PARTY_LICENSES.html` for the .deb.
