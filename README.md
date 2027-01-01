# AccuWidget

A lightweight, open-source Windows 10/11 taskbar battery monitor built with **C# / .NET 9 (WPF)**.  
AccuWidget keeps the battery levels of your wireless peripherals and phones right on your taskbar—with a dedicated **Usage** graphs tab, standalone per-device battery graphs, smart Do Not Disturb pausing, per-device customization & colors, built-in notification sounds, local JSON/HTTP export, opt-in crash/bug reporting, and a `.zip`-aware auto-updater.

---

## Table of Contents

- [Highlights](#highlights)
- [Installation & First Run](#installation--first-run)
- [How Everything Works](#how-everything-works)
  - [Taskbar Integration & Do Not Disturb](#taskbar-integration--do-not-disturb)
  - [Supported Devices & Detection Methods](#supported-devices--detection-methods)
  - [Settings Layout](#settings-layout)
  - [Interactive Battery Graphs & Usage Tab](#interactive-battery-graphs--usage-tab)
  - [Per-Device Customization](#per-device-customization)
  - [Notification Sounds & Tray Quick Actions](#notification-sounds--tray-quick-actions)
  - [Appearance, Themes & Languages](#appearance-themes--languages)
  - [Settings Backup & Local Integrations](#settings-backup--local-integrations)
  - [Auto-Updater](#auto-updater)
  - [Opt-In Crash & Bug Reporting](#opt-in-crash--bug-reporting)
  - [Device Probe Reporter (Requesting New Device Support)](#device-probe-reporter-requesting-new-device-support)
- [Local Data & Privacy](#local-data--privacy)
- [Command-Line Options](#command-line-options)
- [Building from Source](#building-from-source)
- [Troubleshooting & Notes](#troubleshooting--notes)

---

## Highlights

- **Always-in-sync taskbar widget** — automatically hides with auto-hide taskbars, fullscreen games, and videos, and reappears when the taskbar returns. Double-clicking the widget opens **Settings**.
- **Usage tab & standalone battery graphs** — view all connected and saved offline devices together in the dedicated **Usage** tab, or double-click any device inside Settings (**Devices**, **Usage**, or **History**) to pop out its phone-style graph with charging segments in green, discharging in your active UI accent color (or custom per-device graph color), time filters, and interactive hover tooltips.
- **Native Windows Do Not Disturb awareness** — pauses low-battery alerts, pulsing, notification sounds, and startup update prompts while gaming or in DND, without discarding pending alerts.
- **Broad hardware support** — 16 dedicated brand modules (Logitech, Razer mice/keyboards/headsets, Corsair, SteelSeries, ASUS ROG/TUF/TX, HyperX, EPOS/Sennheiser, JBL Quantum, ROCCAT/Turtle Beach, Fractal Design, Rapoo, Glorious/Hitscan/G-Wolves/WLMouse, Nintendo Switch Pro 1 & 2, and user-defined discovered devices), 11 chip-family protocols (`ProtocolFamilies`), Bluetooth peripherals, Xbox/XInput/WGI & PlayStation controllers, Android/Samsung phones over USB (MTP), and generic HID battery-capable devices.
- **Per-device settings (`⚙`) & custom colors** — custom icon overrides (including **Earbuds**), individual low-battery thresholds (`5% – 40%`), per-device mute, custom display names, and 8 per-device color overrides with live preview.
- **Built-in audio & themes** — **5 synthesized notification sounds**, Windows default sound, or custom `.wav` files with live preview (`▶`), plus 4 widget presets and an HSV/Alpha color picker.
- **Local integrations** — full JSON settings backup export/import, live atomic `status.json` file export, and an optional loopback-only HTTP endpoint (`127.0.0.1:48765/status.json` with CORS).
- **Privacy-first diagnostics** — nothing is sent automatically; the **Crash Reporter**, **Bug & Feedback Reporter**, **Device Info Reporter**, and **Device Probe Reporter** sanitize local identifiers and relay through Cloudflare Workers (with server-side KV anti-spam) so no Discord webhook URLs exist in the app or source code.
- **Installer & `.zip`-aware auto-updater** — installs per-user via Inno Setup 6 (no admin / UAC prompt) or runs portable from a `.zip`, and updates directly in-place with rollback and zip-safety checks.

---

## Installation & First Run

1. Go to the [**Releases**](https://github.com/BraboStan/AccuWidget/releases) page and download **`AccuWidget-vX.Y.Z-Setup.exe`** *(recommended)* from the latest release assets.
   - Installs cleanly per-user to `%LocalAppData%\Programs\AccuWidget` — **no admin / UAC prompt required**.
   - Available in **English and Dutch** (auto-detected), with Start Menu entry, optional Desktop shortcut, optional **Start with Windows**, and clean uninstall support.
2. **Prefer portable?** Download **`AccuWidget-vX.Y.Z-win-x64.zip`**, extract **all 6 files** (`AccuWidget.exe` + 5 native runtime DLLs) into a permanent folder (avoid `Downloads` or `Temp`), and run **`AccuWidget.exe`**.
3. The widget appears on your taskbar and adds an icon to the system tray. Double-click the widget or click/right-click the tray icon to open **Settings**.

> **Upgrading from v1.1.3 or older:** Because `v1.1.3` and older only look for a standalone `.exe`, upgrade **once manually** to `v1.1.4+`. Your settings and battery graphs in `%LocalAppData%\AccuWidget` remain intact. From `v1.1.4` onward, the built-in updater installs `.zip` releases automatically.

> **Note on Windows SmartScreen / Defender:**  
> Because AccuWidget is an independent, unsigned executable, Windows SmartScreen may show an *Unknown publisher* warning on first launch (**More info** → **Run anyway**). Starting with `v1.1.4`, releases avoid self-extracting single-file bundles (`IncludeNativeLibrariesForSelfExtract=false`) to help reduce heuristic Defender false positives (`Trojan:Win32/Cloxer`). Always verify you downloaded from this repository's official Releases page.

---

## How Everything Works

### Taskbar Integration & Do Not Disturb

- **Taskbar-linked visibility:** AccuWidget attaches directly to the Windows taskbar (`Shell_TrayWnd`) and monitors foreground window changes and taskbar bounds. Whenever the taskbar hides—either via Windows *auto-hide taskbar* or during fullscreen apps/games/videos—the widget hides automatically and reappears as soon as the taskbar is visible again.
- **Quick Settings access:** Double-clicking the taskbar widget opens the **Settings** window directly (battery graphs are kept inside Settings so clicking the taskbar stays fast and predictable).
- **Do Not Disturb & fullscreen pausing:** AccuWidget checks both fullscreen state (`SHQueryUserNotificationState` / monitor bounds) and native Windows 10/11 Do Not Disturb status (`NtQueryWnfStateData` WNF state). While active, low-battery pop-ups, pulsing animations, notification sounds, and startup update alerts are paused. Pending low-battery alerts are kept queued and delivered once DND or fullscreen ends.
- **Single-instance design:** Launching AccuWidget while it is already running activates the existing instance's Settings window instead of opening a duplicate process.

### Supported Devices & Detection Methods

| Category | Detection Method | Notes |
| :--- | :--- | :--- |
| **Logitech wireless** | HID++ 2.0 (`LogitechProtocol`) | Supports Lightspeed, Logi Bolt, Unifying, Nano 2.4 GHz, Bluetooth, and USB receivers/devices. |
| **Razer peripherals & headsets** | Feature `0x07` / MediaTek / Avnera / PA / Barracuda / COM (`RazerProtocol`, `RazerHeadsetProtocol`, `RazerHeadsetExtraProtocol`) | Mice, keyboards, docks, BlackShark V2/V3/Pro, Barracuda X/Pro, Kraken V4/Kitty, Nari, and Kraken V3 Pro via COM port (skipped while Razer Synapse is running). |
| **Corsair** | Bragi & Void HID (`CorsairProtocol`) | Slipstream wireless & USB headsets/peripherals and Void 2.4 GHz headsets. |
| **SteelSeries** | HID (`SteelSeriesProtocol`) | Aerox, Prime, Rival mice; Arctis & Nova headsets; GameBuds. |
| **ASUS ROG / TUF / TX** | HID (`RogProtocol`) | 50+ wireless mice/keyboards, ROG Omni Receiver, and SpeedNova headsets. |
| **HyperX** | Alpha / Cloud III / Classic DSP / Avnera (`HyperXProtocol`) | Wireless HyperX headsets and peripherals. |
| **EPOS / Sennheiser** | Framed CRC-8 & legacy HID (`EposProtocol`) | Supports H3PRO Hybrid and legacy wireless dongles. |
| **JBL Quantum** | HIDV1 & HIDV3 (`JblProtocol`) | Quantum 350/360/520/600/610/650/800/810/850/910/950 wireless series. |
| **ROCCAT & Turtle Beach** | HID (`RoccatProtocol`) | Kone Pro Air, Kone XP Air (ROCCAT & Turtle Beach), and Syn Max Air. |
| **Fractal Design** | Custom HID (`FractalProtocol`) | Fractal Design Scape wireless/USB headset. |
| **Rapoo** | Passive stream & active poll (`RapooProtocol`) | VT-series wireless mice (Nordic 54L & legacy VT3 Pro). |
| **Glorious / Hitscan / G-Wolves / WLMouse** | Shared Feature `0x83` (`GloriousProtocol`) | Model O/D/O-/D- 2 wireless, Hyperlight, WLMouse YING, and 30+ G-Wolves PIDs. |
| **Nintendo Switch Pro** | HID (`SwitchProProtocol`) | Switch 1 Pro (`0x2009`) and Switch 2 Pro (`0x2069`, heuristic). |
| **Chip-family protocols** | `ProtocolFamilies` (11 families) | `compx`, `drivercore`, `launcher`, `telink`, `nordic`, `sinowealth`, `raigor`, `blk`, `xiberia`, `race` (Airoha), `evision` (covers brands like ATK, Pulsar, LAMZU, Darmoshark, Keychron, MCHOSE, AULA, Redragon, Attack Shark). |
| **Custom discovered rules** | `DiscoveredDevicesProtocol` | Loads user-captured HID rules from `%LocalAppData%\AccuWidget\discovered_devices.json`. |
| **Bluetooth / BLE devices** | Windows SetupAPI (`DEVPKEY_Bluetooth_Battery`) | Reads reported Bluetooth battery levels automatically and strips redundant suffixes such as *Hands-Free AG Audio*, *Avrcp Transport*, and *Stereo*. |
| **Xbox / WGI controllers** | XInput + Windows.Gaming.Input (WGI) | Combines WGI and XInput readings for Xbox Wireless, GameSir, and 8BitDo controllers. |
| **PlayStation controllers** | HID via HidSharp | Supports Sony DualSense, DualSense Edge, and DualShock 4 (v1 / v2). |
| **Android / Samsung phones** | Windows Portable Devices (`WpdPhoneReader`) | Reads USB/MTP battery percentage (`WPD_DEVICE_POWER_LEVEL`). Unlock your phone once and select **File Transfer (MTP)** on USB. |
| **Other wireless peripherals** | Generic HID battery scanner | Parses standard HID report descriptors (`0x0085` / `0x0006`) for Feature/Input battery levels. |

> **USB-C note:** Plugging in devices such as an iPhone over USB-C is handled safely via raw COM pointer buffering in `WpdPhoneReader` (preventing crashes during WPD/MTP enumeration). Apple iOS does not expose battery levels over standard Windows MTP/WPD.

### Settings Layout

The Settings window is organized from daily monitoring to customization and maintenance:

| Order | Tab (`EN` / `NL`) | Purpose |
| :--- | :--- | :--- |
| **1** | **Devices** / *Apparaten* | Live battery percentages, reordering, renaming, eye hide/show, and per-device `⚙` options. |
| **2** | **Usage** / *Verbruik* | Scrollable overview of battery graphs for all online and saved offline devices. |
| **3** | **History** / *Geschiedenis* | Previously connected/offline devices with cleanup and customization actions. |
| **4** | **Appearance & Colors** / *Uiterlijk & kleuren* | Widget presets, scale, corner radius, live opacity slider, show names on bar, widget/battery colors, and Settings UI theme colors. |
| **5** | **Position & Alerts** / *Positie & meldingen* | Taskbar position, lock position, auto-start, low/full notifications, pulsing, DND pausing, and sound settings. |
| **6** | **Find Device** / *Apparaat zoeken* | Optional anonymized hardware probe reporter and full diagnostic dump tool. |
| **7** | **About** / *Over* | Auto-updater, language export, feedback & bug reports, JSON settings backup, and live `status.json` / local HTTP export. |

### Interactive Battery Graphs & Usage Tab

Battery graphs live inside **Settings** in two ways—and both update live every 5 seconds while visible:

- **All-in-one `Usage` tab:** Shows stacked graph cards for every online and saved offline device, with shared time filters (**6h**, **24h**, **7d**, **All**), status badges (*On battery* / *Charging* / *Offline*), previous vs. current `%`, range summary, hover tooltips, per-device color overrides, and a **`↗`** button to pop out any device.
- **Standalone device graph:** Double-click any row in **Devices** or **History**, or double-click a graph card (or click **`↗`**) in **Usage** to open a dedicated window (closes with `Esc`).
  - **Color-coded timeline:**
    - **On battery:** plotted in your active UI accent color (or custom per-device `GraphAccentColor`).
    - **Charging:** switches to **green (`#22C55E`)** only during actual charging segments (or when a device gains `%` without reporting a charging flag). Green dots and `+%` labels highlight when charging starts or percentage increases.
    - **Idle gaps (`> 2 hours`):** visually separated so sleep or powered-off periods remain distinct.
  - **Summary cards:** Shows **Previous %**, **Current %**, and **Range in graph** (min–max `%`, sample count, and total `%` gained in the selected period).
  - **Hover crosshair:** Move your mouse over any graph to inspect exact timestamp, percentage, change from the previous point, and charging state.
  - **Quick actions:** Open **Device Info** (`DeviceInfoDialog`), customize **Colors** (`DeviceColorDialog`), or **Reset** history for that device.
- **Persistent storage:** Samples are recorded immediately on every `%` or charging state change, plus periodic heartbeats (**every 5 min** while charging, **every 15 min** on battery). History is stored locally in `%LocalAppData%\AccuWidget\drain_history.json` (up to **7 days / 600 samples per device**) and flushed on clean exit and Windows shutdown so graphs persist across app and PC restarts.

> *Note:* Remaining-time discharge estimation is currently disabled and hidden from the UI (`EnableRemainingEstimate = false`) because coarse `1%` reporting steps from wireless peripherals often produce unstable estimates.

### Per-Device Customization

Open **Settings → Devices** or **History** and click the **`⚙`** button next to any device to customize it individually:

- **Custom Icon Override:** Pick *Mouse*, *Headset*, *Earbuds*, *Keyboard*, *Controller*, *Phone*, or *Other*—or leave it on automatic detection.
- **Custom Low-Battery Threshold (`5% – 40%`):** Override the global warning level per device (e.g., warn earlier for a headset than a mouse).
- **Per-Device Mute:** Silence low-battery alerts and pulsing for specific devices.
- **Custom Display Name:** Rename devices for a cleaner taskbar tooltip and list view.
- **Per-Device Color Overrides:** Customize 8 individual colors (`Text`, `Icon`, `BatteryIcon`, `BatteryGood`, `BatteryMedium`, `BatteryLow`, `BatteryCharging`, and `GraphAccent`) with a live taskbar-pill and mini-graph preview.

### Notification Sounds & Tray Quick Actions

- **5 built-in sounds (zero bundled audio files):** *Soft chime*, *Crisp ping*, *Subtle pop*, *Double pulse*, and *Soft chord*—synthesized directly in memory and played via Windows audio APIs.
- **Windows default & custom `.wav`:** Choose the standard Windows notification sound or browse for any local `.wav` file, with a live **Preview (`▶`)** button.
- **System tray right-click menu:** Quickly open **Settings**, toggle **Show taskbar widget**, toggle **Notification sound**, **Refresh now**, **Reset position**, or **Exit**.

### Appearance, Themes & Languages

- **Live Opacity Slider (`25% – 100%`):** Adjust widget transparency directly under **Appearance & Colors** without editing ARGB hex values.
- **Colors & Scaling:** Pick from **4 widget presets** (*Windows Dark*, *OLED Black*, *Windows Light*, *Transparent*) or customize widget, battery, and Settings UI theme colors individually via the HSV/Alpha color picker (`ColorPickerWindow`), alongside scale (`0.8× – 1.6×`), corner radius (`0 – 16 px`), and free repositioning.
- **Built-in languages & auto-sizing UI:** Ships with **English (`EN`)** and **Dutch (`NL`)**, plus a button under **About** to export language files for custom external `.json` translations in `%LocalAppData%\AccuWidget\Languages\`. The Settings window automatically adjusts its width to match the active language so tabs do not overlap the language selector.

### Settings Backup & Local Integrations

Under **Settings → About**:

- **JSON Settings Backup (Export / Import):** Back up all appearance settings, presets, scale, opacity, positions, device icons, custom names, thresholds, color overrides, sound preferences, and export options to one JSON file—and restore them live without restarting. *(Any private webhook URL fields are automatically stripped on export.)*
- **Live `status.json` File Export:** Optionally write real-time battery data to a local `.json` file using atomic `.tmp`-file replacement for dashboards, Stream Deck scripts, or OBS overlays.
- **Optional Local HTTP Endpoint:** Disabled by default. When enabled, AccuWidget starts a lightweight loopback-only listener at:
  ```text
  http://127.0.0.1:48765/status.json
  ```
  It listens strictly on `127.0.0.1` (configurable port `1024–65535`), includes CORS headers for browser-based overlays, and requires no Administrator rights.

### Auto-Updater

- **Startup check toggle:** Enabled by default under **About** (*Automatically check for updates on startup*). Runs 4 seconds after launch and respects Do Not Disturb / fullscreen mode.
- **Renamed executable support:** Works even if the executable was renamed. Self-update is only disabled when running via `dotnet.exe` or from `\bin\Debug\`, `\bin\Release\`, or `\obj\`.
- **Resilient checks:** Uses the GitHub Releases API with an automatic `github.com` redirect fallback if the API returns rate-limit/server errors (`403`, `429`, `5xx`), network failures, or timeouts.
- **Safe `.zip`-aware in-place swap (no `cmd.exe` script):** Prefers `AccuWidget-vX.Y.Z-win-x64.zip` (with a legacy `.exe` fallback that ignores `setup`/`installer`/`uninstall` filenames). Validates downloads with magic-byte checks (`PK` / `MZ`), minimum file size (`≥ 1 MB`), Zip-Slip path protection, entry/size limits (max 500 entries / 500 MB), and preserves user files (`settings.json`, `drain_history.json`, `updater_test.json`, `crash.log`, `last_crash_id.txt`). Stages files via `.new` → `.old` moves with automatic rollback on failure, flushes battery history, restarts with `--restart`, and cleans up `.old`/`.new` files on the next launch.

### Opt-In Crash & Bug Reporting

AccuWidget **never sends crash data or feedback without your explicit consent**.

- **Crash Reporter (`CrashReporter`):**
  - Unhandled UI/Dispatcher errors immediately open a dark-themed consent dialog. Fatal `AppDomain` errors are saved locally and prompted on the next startup. Unobserved background task errors are logged locally only (`crash.log`).
  - Uses a lightweight `running.flag` marker (removed on clean exit or Windows shutdown) to check Windows Event Log (`Application`, `.NET Runtime` / `Application Error`, Event IDs `1000`, `1023`, `1026`) for matching `AccuWidget` crashes.
  - Strips user folder paths (`C:\Users\<USER>\`), username (`<USER>`), PC name (`<PC>`), and Discord webhook URLs (`<WEBHOOK>`), and relays to `https://crashwebhook.accuwidget.workers.dev`.
- **Bug & Feedback Reporter (`BugReportDialog`):**
  - Send bug reports, feature ideas, or device requests from **Settings → About** (with optional contact info and anonymous system metadata).
  - Sanitizes local identifiers and relays with header `X-AccuWidget: 1` to `https://bugreport.accuwidget.workers.dev`.
- **Device Info Reporter (`DeviceInfoDialog` / `DeviceInfoSendDialog`):**
  - Inspect Windows SetupAPI/PnP details for any device from its graph window and optionally submit sanitized device metadata to `https://deviceinfo.accuwidget.workers.dev`.

### Device Probe Reporter (Requesting New Device Support)

If a wireless device is not yet showing up, you can send an optional anonymized hardware report from **Settings → Find Device** to help add protocol support:

- **What is collected:** Connected HID Vendor ID / Product ID pairs, sanitized product names, relevant HID usage pages (`0x0085`, `0x0006`, `0xFF00`, `0xFFA0`, `0x0001`), report lengths (Input/Output/Feature), any detected battery percentage from feature reports, and controller diagnostics.
- **Privacy sanitization:** File paths are replaced with `[path]`, your username with `[user]`, and your PC name with `[pc]`.
- **Anti-spam (in-memory + server-side Cloudflare KV):** No local anti-spam file is written to disk. Rate limits are enforced both in memory and server-side via **Cloudflare Workers KV** using salted SHA-256 hashes (no plain IP addresses stored): **30-minute cooldown**, **maximum 3 reports per 24 hours**, and **24-hour duplicate payload blocking** (`HTTP 429`).
- **Relay architecture:** Sent with header `X-AccuWidget: 1` to `https://accuwidget-relay.accuwidget.workers.dev`. No Discord webhook URLs are embedded in AccuWidget.

---

## Local Data & Privacy

All local state is stored under **`%LocalAppData%\AccuWidget\`**:

| File / Folder | Purpose |
| :--- | :--- |
| `settings.json` | Widget appearance, theme colors, scale, opacity, position, language, sound, auto-start/update flags, and per-device overrides. |
| `drain_history.json` | Local battery graph history (up to 7 days / 600 samples per device) and previous `%` state, flushed on exit and shutdown. |
| `discovered_devices.json` | Optional user-supplied HID device rules for `DiscoveredDevicesProtocol`. |
| `Languages\` | Optional exported or custom `.json` translation files. |
| `crash.log` | Local log of sanitized crash reports. |
| `pending_crash.json` / `last_crash_id.txt` / `running.flag` | State files used to detect unexpected crashes and avoid repeating the same prompt. |
| `Updates\` | Temporary staging folder used while downloading an update. |

---

## Command-Line Options

| Argument | Description |
| :--- | :--- |
| `--startup` / `--autostart` / `/startup` | Starts minimized to the taskbar/tray without automatically opening the Settings window (used by *Start with Windows*). |
| `--dump` / `-dump` / `/dump` | Runs a CLI device diagnostic dump and exits (`DeviceDump.RunCliDumpAsync`). |
| `--restart` | Waits up to 8 seconds for the previous instance's single-instance mutex to release (used by the in-place auto-updater). |

---

## Building from Source

**Requirements:** Windows 10/11 (x64), the **.NET 9 SDK**, and optionally **Inno Setup 6** (to build `Setup.exe`).

```powershell
# Using the release script (archives previous Release folder, runs privacy checks,
# builds Dist\AccuWidget-vX.Y.Z-win-x64.zip and Dist\AccuWidget-vX.Y.Z-Setup.exe)
# %LocalAppData%\AccuWidget is always preserved.
powershell -ExecutionPolicy Bypass -File .\build-release.ps1 -Version "1.1.4"

# Optional flags: -SkipSetup (skip Inno Setup installer), -NoStart (don't launch after build)

# Or build directly with dotnet publish
# (IncludeNativeLibrariesForSelfExtract=false reduces Defender Cloxer false positives)
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=false `
  -p:DebugType=None `
  -p:DebugSymbols=false `
  -o ".\Release"
```

---

## Troubleshooting & Notes

- **Samsung / Android phone missing over USB:** Unlock your phone once after plugging in the cable and switch USB mode to **File Transfer (MTP)**.
- **Razer Kraken V3 Pro not showing battery:** Serial COM ports allow only one owner. Close **Razer Synapse** if it is running so AccuWidget can read the device status safely.
- **Battery graph shows only 1 dot or looks empty on `24h`:** A fresh device starts with one sample and grows automatically as `%` changes, charging starts/stops, or every 5–15 minutes. If the device was idle for over 24 hours, switch the filter to **7d** or **All**.
- **Windows Defender false positives:** If Defender flags an unsigned release (such as `Trojan:Win32/Cloxer`), open **Windows Security → Protection history** to verify the file path matches your AccuWidget download. You can also submit the binary directly to **Microsoft Security Intelligence** as a false positive.
- **Resetting everything:** Close AccuWidget and delete `%LocalAppData%\AccuWidget\`.
