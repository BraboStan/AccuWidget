# AccuWidget

A lightweight, open-source Windows 10/11 taskbar battery monitor built with **C# / .NET 9 (WPF)**.  
AccuWidget keeps the battery levels of your wireless peripherals and phones right on your taskbar—with a dedicated **Usage** graphs tab, standalone per-device battery graphs, smart Do Not Disturb pausing, per-device customization, built-in notification sounds, local JSON/HTTP export, opt-in crash reporting, and a built-in auto-updater.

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
  - [Opt-In Crash Reporting](#opt-in-crash-reporting)
  - [Device Probe Reporter (Requesting New Device Support)](#device-probe-reporter-requesting-new-device-support)
- [Local Data & Privacy](#local-data--privacy)
- [Command-Line Options](#command-line-options)
- [Building from Source](#building-from-source)
- [Troubleshooting & Notes](#troubleshooting--notes)

---

## Highlights

- **Always-in-sync taskbar widget** — automatically hides with auto-hide taskbars, fullscreen games, and videos, and reappears when the taskbar returns. Double-clicking the widget opens **Settings**.
- **Usage tab & standalone battery graphs** — view all connected and saved offline devices together in the dedicated **Usage** tab, or double-click any device inside Settings (**Devices**, **Usage**, or **History**) to pop out its phone-style graph with charging segments in green, discharging in your active UI accent color, time filters, and interactive hover tooltips.
- **Native Windows Do Not Disturb awareness** — pauses low-battery alerts, pulsing, notification sounds, and startup update prompts while gaming or in DND, without discarding pending alerts.
- **Broad hardware support** — Bluetooth peripherals, Xbox & PlayStation controllers, Logitech & Fractal wireless gear, Razer headsets (with Kraken V3 Pro COM fallback), Android/Samsung phones over USB (MTP), and HID battery-capable devices.
- **Per-device settings (`⚙`)** — custom icon overrides (including **Earbuds**), individual low-battery thresholds (`5% – 40%`), per-device mute, and custom names.
- **Built-in audio & themes** — **5 synthesized notification sounds**, Windows default sound, or custom `.wav` files with live preview (`▶`), plus **6 accent theme presets** accessible directly from the tray menu.
- **Local integrations** — full JSON settings backup export/import, live atomic `status.json` file export, and an optional loopback-only HTTP endpoint (`127.0.0.1:48765/status.json` with CORS).
- **Privacy-first diagnostics** — nothing is sent automatically; both the **Crash Reporter** and the **Device Probe Reporter** sanitize local identifiers and relay through Cloudflare Workers (with server-side KV anti-spam) so no Discord webhook URLs exist in the app or source code.
- **Clean in-place auto-updater** — updates directly inside the app (even if the `.exe` has been renamed) without hidden `cmd.exe` batch scripts.

---

## Installation & First Run

1. Go to the [**Releases**](https://github.com/BraboStan/AccuWidget/releases) page and download **`AccuWidget.exe`** from the latest release assets.
2. Move **`AccuWidget.exe`** to a permanent folder (for example `C:\Apps\AccuWidget\`). Avoid running it permanently from `Downloads` or `Temp`.
3. Launch **`AccuWidget.exe`**. The widget appears on your taskbar and adds an icon to the system tray.
4. Double-click the widget or right-click the tray icon to open **Settings** (where you can also enable **Start with Windows**).

> **Note on Windows SmartScreen / Defender:**  
> Because AccuWidget is an independent, unsigned open-source executable, Windows SmartScreen may show an *Unknown publisher* warning on first launch (**More info** → **Run anyway**). In rare cases, heuristic scanners such as Windows Defender may also trigger a false positive on unsigned self-contained `.NET` single-file builds. Always verify you downloaded the executable directly from this repository's official Releases page.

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
| **Bluetooth devices** | Windows SetupAPI (`DEVPKEY_Bluetooth_Battery`) | Reads reported Bluetooth battery levels automatically and strips redundant suffixes such as *Hands-Free AG Audio*, *Avrcp Transport*, and *Stereo*. |
| **Xbox controllers** | XInput + Windows.Gaming.Input (WGI) | Combines WGI and XInput readings for wireless Xbox gamepads. |
| **PlayStation controllers** | HID via HidSharp | Supports Sony DualSense, DualSense Edge, and DualShock 4 (v1 / v2). |
| **Logitech wireless devices** | HID++ protocol (`LogitechProtocol`) | Queries connected receivers and supported wireless mice, headsets, and keyboards. |
| **Fractal wireless headsets** | Custom HID protocol (`FractalProtocol`) | Queries wireless status directly via HidSharp. |
| **Razer headsets** | HID + serial/COM fallback (`RazerHeadsetExtraProtocol`) | Includes Kraken V3 Pro COM-port polling when Razer Synapse is not running (leaves the port untouched while Synapse owns it). |
| **Android / Samsung phones** | Windows Portable Devices (`WpdPhoneReader`) | Reads USB/MTP battery percentage (`WPD_DEVICE_POWER_LEVEL`). Unlock your phone once and select **File Transfer (MTP)** on USB. |
| **Other wireless peripherals** | Generic HID (`ProtocolFamilies`) | Checks standard HID battery usage pages (`0x0085` / `0x0006`) and supported feature reports. |

> **USB-C note:** Plugging in devices such as an iPhone over USB-C is handled safely via raw COM pointer buffering in `WpdPhoneReader` (preventing crashes during WPD/MTP enumeration). Apple iOS does not expose battery levels over standard Windows MTP/WPD.

### Settings Layout

The Settings window is organized from daily monitoring to customization and maintenance:

| Order | Tab (`EN` / `NL`) | Purpose |
| :--- | :--- | :--- |
| **1** | **Devices** / *Apparaten* | Live battery percentages, reordering, renaming, and per-device `⚙` options. |
| **2** | **Usage** / *Verbruik* | Scrollable overview of battery graphs for all online and saved offline devices. |
| **3** | **History** / *Geschiedenis* | Previously connected/offline devices with cleanup and customization actions. |
| **4** | **Appearance & Colors** / *Uiterlijk & kleuren* | Widget scale, corner radius, live opacity slider, 6 theme presets, and custom colors. |
| **5** | **Position & Alerts** / *Positie & meldingen* | Taskbar position, auto-start, low/full notifications, DND pausing, sounds, and local exports. |
| **6** | **Find Device** / *Apparaat zoeken* | Optional anonymized hardware probe reporter and diagnostic dump tool. |
| **7** | **About** / *Over* | Auto-updater, language export, and app information. |

### Interactive Battery Graphs & Usage Tab

Battery graphs live inside **Settings** in two ways—and both update live every 5 seconds while visible:

- **All-in-one `Usage` tab:** Shows stacked graph cards for every online and saved offline device, with shared time filters (**6h**, **24h**, **7d**, **All**), status badges (*On battery* / *Charging* / *Offline*), previous vs. current `%`, range summary, hover tooltips, and a **`↗`** button to pop out any device.
- **Standalone device graph:** Double-click any row in **Devices** or **History**, or double-click a graph card (or click **`↗`**) in **Usage** to open a dedicated window (closes with `Esc`).
  - **Color-coded timeline:**
    - **On battery:** plotted in your active UI accent color (syncs live when you switch themes).
    - **Charging:** switches to **green (`#22C55E`)** only during actual charging segments (or when a device gains `%` without reporting a charging flag). Green dots and `+%` labels highlight when charging starts or percentage increases, and unplugging switches subsequent segments back to your UI accent color.
    - **Idle gaps (`> 2 hours`):** rendered as dashed lines so sleep or powered-off periods remain visually distinct.
  - **Summary cards:** Shows **Previous %** (with relative timestamp), **Current %** (with exact `+`/`-` delta), and **Range in graph** (min–max `%`, sample count, and total `%` gained in the selected period).
  - **Hover crosshair:** Move your mouse over any graph to inspect exact timestamp, percentage, change from the previous point, and charging state.
- **Persistent storage:** Samples are recorded immediately on every `%` or charging state change, plus periodic heartbeats (**every 5 min** while charging, **every 15 min** on battery). History is stored locally in `%LocalAppData%\AccuWidget\drain_history.json` (up to **7 days / 600 samples per device**) and flushed on clean exit and Windows shutdown so graphs persist across app and PC restarts.

> *Note:* Remaining-time discharge estimation (`Measuring active drain...`) is currently disabled and hidden from the UI because coarse `1%` reporting steps from wireless peripherals often produce unstable estimates. The underlying tracker remains ready if a long-term estimator is added in a future release.

### Per-Device Customization

Open **Settings → Devices** or **History** and click the **`⚙`** button next to any device to customize it individually:

- **Custom Icon Override:** Pick *Mouse*, *Headset*, *Earbuds*, *Keyboard*, *Controller*, *Phone*, or *Other*—or leave it on automatic detection.
- **Custom Low-Battery Threshold (`5% – 40%`):** Override the global warning level per device (e.g., warn earlier for a headset than a mouse).
- **Per-Device Mute:** Silence low-battery alerts and pulsing for specific devices.
- **Custom Display Name:** Rename devices for a cleaner taskbar tooltip and list view.

### Notification Sounds & Tray Quick Actions

- **5 built-in sounds (zero bundled audio files):** *Soft chime*, *Crisp ping*, *Subtle pop*, *Double pulse*, and *Soft chord*—synthesized directly in memory and played via Windows audio APIs.
- **Windows default & custom `.wav`:** Choose the standard Windows notification sound or browse for any local `.wav` file, with a live **Preview (`▶`)** button.
- **System tray right-click menu:** Quickly toggle **Notification sound** on/off or switch live between all **6 accent theme presets** without opening Settings.

### Appearance, Themes & Languages

- **Live Opacity Slider (`25% – 100%`):** Adjust widget transparency directly under **Appearance & Colors** without editing ARGB hex values.
- **Colors & Scaling:** Pick from **6 built-in accent theme presets** or customize background, card, border, text, and accent colors individually, alongside widget scaling and free repositioning.
- **Built-in languages & auto-sizing UI:** Ships with **English (`EN`)** and **Dutch (`NL`)**, plus a button under **About** to export language files for custom translations. The Settings window automatically adjusts its width to match the active language so tabs do not overlap the language selector.

### Settings Backup & Local Integrations

- **JSON Settings Backup (Export / Import):** Back up all appearance settings, presets, scale, opacity, positions, device icons, custom names, thresholds, sound preferences, and export options to one JSON file—and restore them live without restarting. *(Any private webhook URL fields are automatically stripped on export.)*
- **Live `status.json` File Export:** Optionally write real-time battery data to a local `.json` file using atomic `.tmp`-file replacement for dashboards, Stream Deck scripts, or OBS overlays.
- **Optional Local HTTP Endpoint:** Disabled by default. When enabled, AccuWidget starts a lightweight loopback-only listener at:
  ```text
  [http://127.0.0.1:48765/status.json](http://127.0.0.1:48765/status.json)
  ```
  It listens strictly on `127.0.0.1` (configurable port), includes CORS headers for browser-based overlays, and requires no Administrator rights.

### Auto-Updater

- **Startup check toggle:** Enabled by default under **About** (*Automatically check for updates on startup*). Runs 4 seconds after launch and respects Do Not Disturb / fullscreen mode.
- **Renamed executable support:** Works with standalone executables even if renamed (e.g., `AccuWidget (1).exe`). Self-update is only disabled when running via `dotnet.exe` or from `\bin\Debug\`, `\bin\Release\`, or `\obj\`.
- **Resilient checks:** Uses the GitHub Releases API with an automatic `github.com` redirect fallback if the API returns rate-limit/server errors (`403`, `429`, `5xx`), network failures, or timeouts.
- **Clean in-place swap (no `cmd.exe` script):** Downloads the new `.exe` to `%LocalAppData%\AccuWidget\Updates\`, validates the Windows `MZ` header and minimum file size (>1 MB), copies it beside the running executable (`.new`), renames the running file to `.old`, atomically moves `.new` into place (with automatic rollback on failure), restarts with `--restart` (8-second mutex handoff), and removes leftover `.old`/`.new` files 1.5 seconds after launch.

### Opt-In Crash Reporting

AccuWidget **never sends crash data without your explicit consent**.

- **Managed exceptions:** Unhandled UI/Dispatcher errors immediately open a dark-themed consent dialog matching your active AccuWidget theme. Fatal `AppDomain` errors are saved locally and prompted on the next startup. Unobserved background task errors are logged locally only (`crash.log`) without interrupting you.
- **Hard native / runtime crashes:** On startup, AccuWidget writes a lightweight `running.flag` marker and removes it on clean exit or Windows shutdown. If the marker is still present at the next launch, AccuWidget checks Windows Event Log (`Application` log, `.NET Runtime` / `Application Error`, Event IDs `1000`, `1023`, `1026`) for matching `AccuWidget` crashes—no extra watchdog process required. Closing AccuWidget via Task Manager does not create a false prompt.
- **Full transparency & sanitization:** You can expand **View technical details** to inspect the exact report, optionally add a brief note on what happened, and click **Don't send** or **Send crash report**. Before sending, AccuWidget strips:
  - Windows user folder paths (`C:\Users\<name>\` → `C:\Users\<USER>\`)
  - Username (`<USER>`) and PC name (`<PC>`)
  - Any Discord webhook URLs (`<WEBHOOK>`)
- **Relay architecture:** Reports are sent to `https://crashwebhook.accuwidget.workers.dev`, a Cloudflare Worker relay that keeps the actual Discord webhook URL secret server-side.

### Device Probe Reporter (Requesting New Device Support)

If a wireless device is not yet showing up, you can send an optional anonymized hardware report from **Settings → Find Device** to help add protocol support:

- **What is collected:** Connected HID Vendor ID / Product ID pairs, sanitized product names, relevant HID usage pages (`0x0085`, `0x0006`, `0xFF00`, `0xFFA0`, `0x0001`), report lengths (Input/Output/Feature), any detected battery percentage from feature reports, and controller diagnostics.
- **Privacy sanitization:** File paths are replaced with `[path]`, your username with `[user]`, and your PC name with `[pc]`.
- **Anti-spam (in-memory + server-side Cloudflare KV):** No local anti-spam file is written to disk. Rate limits are enforced both in memory inside the app and server-side via **Cloudflare Workers KV** using salted SHA-256 hashes (no plain IP addresses stored): **30-minute cooldown**, **maximum 3 reports per 24 hours**, and **24-hour duplicate payload blocking** (`HTTP 429`).
- **Relay architecture:** Sent with header `X-AccuWidget: 1` to `https://accuwidget-relay.accuwidget.workers.dev`. No Discord webhook URLs are embedded in AccuWidget.

---

## Local Data & Privacy

All local state is stored under **`%LocalAppData%\AccuWidget\`**:

| File / Folder | Purpose |
| :--- | :--- |
| `settings.json` | Widget appearance, theme colors, scale, opacity, position, language, sound, auto-start/update flags, and per-device overrides. |
| `drain_history.json` | Local battery graph history (up to 7 days / 600 samples per device) and previous `%` state, flushed on exit and shutdown. |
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

**Requirements:** Windows 10/11 (x64) and the **.NET 9 SDK**.

```powershell
# Using the repository release script (archives previous exe & runs privacy checks)
powershell -ExecutionPolicy Bypass -File .\build-release.ps1 -Version "1.1.2" -KeepAppData

# Or build directly with dotnet publish
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:DebugType=None `
  -p:DebugSymbols=false `
  -o ".\Release"
```

---

## Troubleshooting & Notes

- **Samsung / Android phone missing over USB:** Unlock your phone once after plugging in the cable and switch USB mode to **File Transfer (MTP)**.
- **Razer Kraken V3 Pro not showing battery:** Serial COM ports allow only one owner. Close **Razer Synapse** if it is running so AccuWidget can read the device status safely.
- **Battery graph shows only 1 dot or looks empty on `24h`:** A fresh device starts with one sample and grows automatically as `%` changes, charging starts/stops, or every 5–15 minutes. If the device was idle for over 24 hours, switch the filter to **7d** or **All**.
- **Windows Defender false positives:** If Defender flags an unsigned release (such as `Trojan:Win32/Cloxer`), open **Windows Security → Protection history** to verify the file path matches your `AccuWidget.exe` download. You can also submit the binary directly to **Microsoft Security Intelligence** as a false positive.
- **Resetting everything:** Close AccuWidget and delete `%LocalAppData%\AccuWidget\`.
