# Changelog

## v0.9.2 - 2026-12-06

- Connect: a token pasted with a trailing newline or space is trimmed instead of being rejected by the collector (HTTP 401).
- Switching source (demo, This Mac, a remote collector, an imported file) no longer lets a reply still in flight from the old source land in the new one.
- About Vytrix now names the Zyvor Production License v2.0, matching the licence in force.
- Applications > Export CSV now says so when the file cannot be saved, instead of failing silently.

## v0.9.1 - 2026-12-06

- The Projects view is no longer empty on a Mac: the bundled collector now reports each process's project folder.
- A remote collector that cannot be reached now names the host and port and what to check; an HTTP 404 says the address is probably not a Vytrix collector. Connecting to a remote collector no longer waits for a local one to start, shows "Connecting…", and offers Try Again.
- The status shown without a licence key now says that use requires a paid order (evaluation falls under a paid order), matching the Zyvor Production Licence v2.0.
- Vytrix now quits on kill, logout or Ctrl-C while a sheet such as Connect is open.
- Release builds staple the notarization ticket to the app as well, so the first launch works offline.

## v0.9.0 - 2026-11-19

The Mac app, notarized, with a 30-day trial. Requires macOS 26 or later.

### Added
- **Capacity outlook.** Local trend and anomaly detection with a time-to-limit estimate for CPU, memory and disk.
- **Process inspector.** Open a process from an application to see its details.
- **CSV export of Applications.**
- **Menu bar disk and battery rows.**

The app runs without a key. For a free 30-day trial key, email sales@zyvor.dev. Licence at https://zyvor.dev/buy. Earlier paid purchases keep their perpetual grant for versions released to date.

## Earlier releases

Versions 0.1.0 to 0.8.0 (the monitor, its collector and dashboard, and the first native Mac app builds) were published before this repository existed and are not repeated here.
