# Changelog

This file records notable changes to Multi-Agent Repo Repair (formerly Bootwitch Doctor) and Field Notes, the app it repairs.

The deliberately broken starting point is kept at the git tag `field-notes-broken-baseline`.

## Unreleased

No unreleased changes.

## 2026-09-18

The second repair wave.

### Added

- Added note export through the running app. It writes the whole file or nothing, and refuses to overwrite a file by accident.
- Added a repeatable check in a real Chrome browser that covers creating, searching, deleting, failures and screen sizes.

### Changed

- One local server now provides both the web page and the API, so there is only one process to start.
- Updated the case study and guides to cover the second wave.

### Fixed

- The server now rejects changes requested by other websites and requires JSON for new notes and imports.
- Slow or late responses no longer replace newer results or erase text still being typed.
- Invalid note IDs now get a clear error, and duplicate tags on a note are removed.
- The import command now closes error responses properly.

## 2026-09-12 to 2026-09-13

The starting point and the first repair wave, carried out by five coordinated agents.

### Added

- Added the deliberately broken Field Notes prototype as the baseline.
- Added SQLite storage, so notes survive a restart.
- Added tests that use the real server, import command and restarts, not only separate parts.
- Added agent roles, shared notes, architecture maps and the [repair journey](docs/REPAIR_JOURNEY.md).

### Fixed

- The import command now sends notes to the running app. Before, it saved them where the server could not see them.
- Imports are now all or nothing, so a bad record or storage failure leaves no partial import.
