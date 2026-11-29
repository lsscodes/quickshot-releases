# Changelog

All notable changes to QuickShot are listed here. Versions follow [Semantic Versioning](https://semver.org).

## [0.2.2] — 2026-11-29
### Added
- A proper **About** window from the tray menu: version, who the copy is licensed to and the updates date, plus a "Check for updates" button.
- **Enter licence…** opens the same window with a box to paste your key and an **Activate** button; no terminal needed. **Remove licence…** is there too.
### Fixed
- Linux: the tray menu items "Enter licence…", "About" and "Update to vX…" did nothing when clicked.

## [0.2.1] — 2026-11-27
### Security
- "Update to vX" only ever opens `https://github.com/lsscodes/quickshot-releases/releases/…`; links of any other kind are refused on every platform.
- Releases include `SHA256SUMS` so downloads can be verified (see README).
- Release builds are produced by pinned, audited build tooling.
- Startup entry and keyboard-shortcut commands are now correctly quoted, whatever the install path.
- Temporary screenshot files are always deleted; the clipboard helper limits and times out paste requests.
- `quickshot activate` can read the key from the keyboard, so it doesn't appear in the process list; the licence file is readable only by you.
### Changed
- Smaller, optimised binaries (about half the size).

## [0.2.0] — 2026-11-27 (first public release)
### Added
- Licence keys: activate with `quickshot activate <KEY>` or from the tray menu.
- Unlicensed copies show a small on-screen label and watermark exported screenshots; no features are locked.
- Third-party licence notices ship with every package.
### Changed
- "Check for updates" now uses this public repository and needs no sign-in.

## Before 0.2.0 (private builds)
- 0.1.4 — Tray menu "Check for updates".
- 0.1.3 — Google Lens opens the browser in front, no waiting.
- 0.1.2 — Fixed Google Lens freezing the editor.
- 0.1.1 — Tray starts automatically on first capture; shortcut setup enables start at login.
- 0.1.0 — First build: region capture, annotation editor, copy/save/print, instant full-screen
  modes, top-bar/tray icon, Linux `.deb`, Windows and macOS builds.
