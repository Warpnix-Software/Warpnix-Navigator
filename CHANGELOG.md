# Changelog

All notable changes to Warpnix Navigator are documented here.

## 2026.12.0 - 2026-12-11

### Added
- Find-in-page bar with match navigation and `Ctrl+F` shortcut.
- Zoom controls (`Ctrl` + `+`/`-`/`0`) for the current page.
- Downloads manager with progress, file/folder actions, and `Ctrl+J`.
- Fire Button / Clear Browsing Data dialog (history, cookies/site data, saved session, optional bookmarks).
- Optional session restore for normal tabs.
- Private windows using an ephemeral WebKit context (no saved browsing history).
- Star/bookmark button for the current page and `Ctrl+D` toggle.
- Tab context menu actions (reload, duplicate, close others, close).
- HTTPS-only mode (upgrades `http://` pages except localhost).
- User scripts/styles manager (install local `.js`/`.css` or from URL, enable/disable/remove). This is lightweight injection support, not full Firefox/Safari/Ladybird WebExtension APIs.
- Settings sections for Privacy & Data, Tools, and Performance (smooth scrolling, Media Source, hardware acceleration policy).
- Stop/Reload toggle while a page is loading, plus `Esc` to stop.
- Fullscreen mode (`F11`).
- Print / Save as PDF (`Ctrl+P`).
- View page source window with copy support (`Ctrl+U`).
- Custom homepage setting with "Use Current Page" and reset to the built-in page.
- Keyboard shortcuts reference dialog.
- Mute/unmute current tab (`Ctrl+Shift+M`) and Reset Zoom in the tab context menu.
- Animated startup intro with the Warpnix logo, orbital rings, particles, and progress bar. Press Enter, Space, or Esc to skip.
- Restored Warpnix Navigator logo asset and use it as the app/window/about icon and homepage branding.

### Changed
- Updated the main app, installer metadata, and release docs to version 2026.12.0.
- The shell now saves session tabs on exit when session restore is enabled.

## 2026.11.0

### Added

- Built-in ad and tracker blocker powered by WebKit content filters.
- Cosmetic filtering for leftover ad placeholders.
- Pop-up blocking.
- Editable custom blocklist in Settings.
- Migration Wizard for Firefox, LibreWolf, Waterfox, Chrome, Chromium, Brave, Edge, Vivaldi, and Opera.
- Netscape-format bookmarks HTML import.
- Bookmarks library with HTML export.
- Expanded search-engine catalogue with a standalone chooser window.
- Scrollable Settings window.
- GUI uninstaller with confirmation; settings and history are preserved.
- Haiku-style page-load error screen with a retry link.
- Oceanic Blue and Forest Night themes.
- About dialog using Zenity when available, with a GTK fallback.
- BSD support for FreeBSD, OpenBSD, NetBSD, and DragonFly BSD.
- Downloadable Linux and BSD release archives under `releases/`.

### Changed

- Address-bar searches now use proper URL encoding.
- User agent and About dialog now report the host platform.
- Missing logos no longer break desktop-entry creation.
- Installer version label updated to 2026.11.0.
