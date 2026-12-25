<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Vytrix: see what your Mac is doing. A read-only system activity monitor.">

[![Release](https://img.shields.io/github/v/release/zyvorai/vytrix?label=release&color=0071e3)](https://github.com/zyvorai/vytrix/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Download](https://github.com/zyvorai/vytrix/releases/latest) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/vytrix/) &nbsp;·&nbsp; [Documentation](docs/README.md)

</div>

**A clear, honest view of your Mac that never touches what it watches.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/native-dark-overview.png">
  <img alt="The Overview of the native app, showing simulated demo data." src="docs/ux/native-light-overview.png">
</picture>

*The screenshot is the native app on simulated telemetry (demo data).*

<a id="download-trial"></a>

## Quickstart

1. You need macOS 26 or later on Apple silicon (no Intel build), and Python 3.10 or newer for the collector (for example `brew install python`), or a collector running elsewhere.
2. Download the DMG from the [latest release](https://github.com/zyvorai/vytrix/releases/latest). It is Developer ID signed and notarized, and its SHA-256 is in the release notes.
3. Open it and drag Vytrix to Applications.

The app runs without a key. For a 30-day trial key, email **sales@zyvor.dev**.

### Uninstall

Quit Vytrix (closing the window keeps it in the menu bar) and move `Vytrix.app` to the Trash. To remove its data as well:

```sh
rm -rf ~/Library/Application\ Support/Vytrix     # sample history and, if present, a saved licence key file
defaults delete dev.zyvor.vytrix                  # settings
```

If you saved a licence key, also delete the `dev.zyvor.vytrix.licence` item in Keychain Access.

## What you get

<table>
<tr>
<td width="33%" valign="top">

**Overview**

CPU, memory, disk, network and the busiest applications. A counter that is not available is shown as absent, never as zero.

</td>
<td width="33%" valign="top">

**Applications**

Processes grouped by executable or `.app` bundle, with a process inspector and CSV export.

</td>
<td width="33%" valign="top">

**Containers and projects**

Container state, CPU, memory and ports from read-only calls; listening ports tied to the project folder.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Capacity outlook**

Local trend and anomaly detection with a time-to-limit estimate for CPU, memory and disk.

</td>
<td width="33%" valign="top">

**Alerts**

Thresholds on CPU, memory, disk and containers. Notifications are informational.

</td>
<td width="33%" valign="top">

**Menu bar**

CPU, host totals, alert count and the busiest apps.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Read-only and local-first**

It never kills, signals or changes anything, and history stays on your Mac.

</td>
</tr>
</table>

## Limits

- App memory is RSS. GPU, fans, audio and Bluetooth are not collected in this release, and per-app bandwidth is not collected.
- Container CPU and memory on macOS are relative to the Linux VM that runs Docker or Podman, not to the Mac.

## Documentation

| Topic | Pages |
|---|---|
| Start | [Website](https://zyvorai.github.io/vytrix/) · [All pages](docs/README.md) |
| Licence | [Commercial licence](docs/COMMERCIAL-LICENSE.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) |

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends. Earlier paid purchases keep their perpetual grant for versions released to date. Commercial licence terms: [docs/COMMERCIAL-LICENSE.md](docs/COMMERCIAL-LICENSE.md).
