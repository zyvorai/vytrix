<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/vytrix-banner-dark.png">
  <img src="docs/social/vytrix-banner-light.png" width="840" alt="Vytrix: see what your Mac is doing. A read-only system activity monitor.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/vytrix?label=release&color=0071e3)](https://github.com/zyvorai/vytrix/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Download](https://github.com/zyvorai/vytrix/releases/latest) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/vytrix/) &nbsp;·&nbsp; [Documentation](docs/README.md)

</div>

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

| Feature | What it does |
|---|---|
| **Overview** | CPU, memory, disk, network and the busiest applications. A counter that is not available is shown as absent, never as zero. |
| **Applications** | Processes grouped by executable or `.app` bundle, with a process inspector and CSV export. |
| **Containers and projects** | Container state, CPU, memory and ports from read-only calls; listening ports tied to the project folder. |
| **Capacity outlook** | Local trend and anomaly detection with a time-to-limit estimate for CPU, memory and disk. |
| **Alerts** | Thresholds on CPU, memory, disk and containers. Notifications are informational. |
| **Menu bar** | CPU, host totals, alert count and the busiest apps. |
| **Read-only and local-first** | It never kills, signals or changes anything, and history stays on your Mac. |

## Limits

- App memory is RSS. GPU, fans, audio and Bluetooth are not collected in this release, and per-app bandwidth is not collected.
- Container CPU and memory on macOS are relative to the Linux VM that runs Docker or Podman, not to the Mac.

## Documentation

| Topic | Pages |
|---|---|
| Start | [Website](https://zyvorai.github.io/vytrix/) · [All pages](docs/README.md) |
| Licence | [Commercial licence](docs/COMMERCIAL-LICENSE.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) |

## Trial and licence

- The app runs without a key. For a 30-day trial key, email sales@zyvor.dev. No data is lost when it ends; after the trial, up to 3 devices are free for your own internal operations, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md); any other continued use needs a commercial license beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md).
- **Licence:** INR 1,999 per Mac per year incl. 18% GST in India (about US$20 excl. tax outside India); teams of 5+ Macs INR 1,699 per Mac (about US$17), minimum INR 8,495 (about US$86). [Buy](https://zyvor.dev/buy#vytrix); 30-day trial above. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees); or request a US-dollar invoice by bank transfer. Custom pricing: contact sales@zyvor.dev. Earlier paid purchases keep their perpetual grant for versions released to date.
- Terms: [docs/COMMERCIAL-LICENSE.md](docs/COMMERCIAL-LICENSE.md). Licensed under the [Zyvor Production Licence v2.0](LICENSE). See also [NOTICE](NOTICE).

## License

**Free, with no order** ([Vytrix Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.
