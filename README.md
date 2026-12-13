# KitaBiyahe

[![Flutter CI](https://github.com/BrentFordVRemerata/KitaBiyahe/actions/workflows/ci.yml/badge.svg)](https://github.com/BrentFordVRemerata/KitaBiyahe/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)

**"Simple earnings, honest costs, walang hulaan."** — An offline-first shift earnings and operating-cost estimator for Filipino motorcycle delivery and ride-hailing riders (`v0.4.3+4` · Windows x64 & Android).

**[📦 Download Windows ZIP & Android APK (v0.4.3+4)](https://github.com/BrentFordVRemerata/KitaBiyahe/releases/tag/v0.4.3%2B4)** · **[📖 User Guide](docs/USER_GUIDE.md)** · **[🏗️ Architecture & Case Study](docs/PORTFOLIO.md)**

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/example-summary.png" alt="Shift summary breakdown" width="230"><br>Shift summary breakdown</td>
    <td align="center"><img src="docs/screenshots/earnings.png" alt="Quick or itemized earnings" width="230"><br>Quick or itemized earnings</td>
    <td align="center"><img src="docs/screenshots/history.png" alt="Saved multi-shift history" width="230"><br>Saved shift history</td>
  </tr>
</table>

## Why I built this

Delivery and MC-taxi riders in Metro Manila often bounce between Grab, MOVE IT, Angkas, JoyRide, and direct bookings in a single shift. Most calculators and note apps either lump gross payouts together or quietly treat a blank fuel field as `₱0`—making a bad shift look profitable on paper.

I built **KitaBiyahe** so a rider can track what actually happened in a shift offline, in plain English or Taglish, without accounts, ads, or fake certainty.

## What it does

- **Quick Total or Itemized Entry:** Log one post-fee total OR itemize individual bookings, tips, bonuses, and negative corrections (blocking duplicate reference IDs within the same app source).
- **Honest Fuel Estimation:** Leave fuel marked `Unknown`, enter liters/cost directly, or calculate from distance, efficiency, and pump price—including a two-full-tank efficiency wizard (`km/L`, `US/UK MPG`, `L/100 km`).
- **Cash vs. Maintenance Reserve:** Separates **cash operating remainder** (after fuel and out-of-pocket costs) from **after-reserve remainder** (after a user-chosen per-km maintenance allowance).
- **Local-First JSON + Recovery Backups:** Saves shifts locally on-device (`100` shifts max, `40` itemized entries per shift, `1 MiB` backup cap) with Merge or confirmed Replace restore.

## Key Engineering Trade-Offs

- **Exact integer-centavo math:** Storing amounts in integer centavos avoids IEEE-754 floating-point rounding drift across multi-item shift sums.
- **`null != ₱0` throughout the UI and model:** Missing or unmeasured fuel (`FuelMethod.unknown`) stays explicitly `Unknown` instead of silently zeroing out and emitting a misleading "complete take-home" total.
- **Temp-file flush + `.recovery` copy:** Writes stage to a temporary file and retain the prior state in `.recovery` so an unexpected mobile OS kill or power loss mid-save does not wipe prior shifts.

## Scope & Honest Limits

KitaBiyahe is an academic prototype built to test local-first financial UX and persistence—not a bank ledger, platform-synced tracker, GPS logger, or financial advice tool. It does not encrypt local JSON backups on disk (keep exported backup files safe), and wide real-world rider field validation remains open.

Verified via `flutter analyze` and **63 automated unit/widget tests**, plus hands-on runs across Windows 11 x64, Android API 24 & API 37 emulators, and an Android 16 physical device ([VERIFICATION.md](docs/VERIFICATION.md)).

## Run a Packaged Build

Download the **Windows x64 ZIP** or **Android APK** directly from **[Release v0.4.3+4](https://github.com/BrentFordVRemerata/KitaBiyahe/releases/tag/v0.4.3%2B4)** (`SHA256SUMS.txt` included):

- **Windows:** Extract the full ZIP and double-click `Start KitaBiyahe.bat` next to the `Windows` folder (no Flutter or Visual Studio required).
- **Android:** Install the signed APK directly (export a JSON backup before upgrading over an older build).

## Build & Test Locally

Requires **Flutter `3.38.3+`** / **Dart `>=3.10.0 <4.0.0`** (see [BUILDING.md](docs/BUILDING.md) for Windows/Android toolchain details):

```powershell
flutter pub get
flutter analyze
flutter test
```

## Docs & Authorship

- [Building & setup](docs/BUILDING.md) · [User guide](docs/USER_GUIDE.md) · [Architecture](docs/ARCHITECTURE.md) · [Case study](docs/PORTFOLIO.md)
- [Verification record](docs/VERIFICATION.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Licensing](LICENSING.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)

Built by **Brent Ford V. Remerata** (Quezon City University) under the [MIT License](LICENSE). Third-party package notices are listed in [LICENSING.md](LICENSING.md).
