# Lumina Desktop Widgets — Changelog

Lumina Desktop Widgets 2.1.0 brings full 7-language UI localization (English, Vietnamese, Thai, Portuguese Brazil, Spanish, French, Korean), modern Windows 11 native dialogs, redesigned Liquid Glass prompts and Color Picker, a dedicated Labs (Beta) section defaulting to safe stability settings, a non-blocking Liquid Glass System Tray menu, real-time Network RX/TX throughput in System Monitor, upgraded Battery Power Mode pills, Pomodoro Focus presets/streaks/chime, 1-click Calendar & Clock glass presets, and DDC/CI timeout hardening.

## What's new in 2.1.0

- **7-Language UI Localization (`en`, `vi`, `th`, `pt-BR`, `es`, `fr`, `ko` + Auto)**: Automatically matches Windows UI language with a 2×4 pill picker in Onboarding and 8 options in Settings → System.
- **Modern Windows 11 File & Folder Pickers**: Replaced legacy `SHBrowseForFolderW`, `GetOpenFileNameW`, and `GetSaveFileNameW` dialogs with native Windows 11 COM `IFileOpenDialog` / `IFileSaveDialog`.
- **Liquid Glass Text Prompt, Rename Popup & Color Picker**: Removed jagged `SetWindowRgn` clipping in favor of smooth DWM rounded corners, added adaptive Light/Dark palettes, accent focus rings, and a 10-swatch Liquid Glass Color Picker.
- **Dedicated Labs (`BETA`) Settings Tab**: Experimental features (`iPadOS Top-Edge Pull-Down`, now OFF by default; `MacOS 02 · Studio Tiling`; and `Taskbar Auto-Hide`) are isolated under **Labs** with a one-click **Restore Safe Defaults & Taskbar** button.
- **Liquid Glass System Tray Menu**: Non-blocking glass popup with live Pro/Sale status, Mac-Style Desktop toggle, Settings, Tour, Restore Taskbar & Log actions.
- **System Monitor Network & Battery Upgrades (Free)**: Live non-loopback Download/Upload network throughput (`↓ / ↑`) sampled on the background worker thread (`0%` CPU when hidden), plus native Battery Saver detection and Liquid Glass power-mode pills.
- **Pomodoro Focus Studio (Free)**: Default completed sessions set to `0`, persistent daily count & streak tracking across days, `15 / 25 / 45 / 60 min` presets, and an optional gentle completion chime.
- **1-Click Glass Presets & Paywall Polish**: `Transparent Minimal`, `Glass Frost`, and `Soft Smoked` presets for Calendar & Clock; upgraded Paywall card with strikethrough base pricing, live Flash Sale countdown badge, `BEST VALUE` Yearly badge, and `7-day free trial` tags.
- **Stability Hardening**: Offloaded Standalone App Dock icon extraction and broken-pin checks to background STA worker threads, plus a 60s per-device DDC/CI timeout cooldown circuit-breaker in Controls.

## What's new in 2.0.1

- **New Annual Lumina Pro Add-on (`lumina_pro_annual`)**: Switched the Yearly subscription offer token to the new annual Partner Center add-on (`9P4M9G2LKSJZ`) with regional PPP pricing while retaining read-only backward compatibility for legacy `lumina_pro_yearly` licenses.
- **Hang & Memory Failure Hardening**: Offloaded MSIX `StartupTask` queries/toggles, Recent Stacks directory scans (capped to 128 entries), and Dock Folder Stack enumeration off the UI thread; skipped `DwmFlush` while inactive; switched animated GIF decoding to in-place streaming decimation (`< 20 MB` peak) with 32 MB file-size and explicit `image::Limits` guards across image loaders.
- **Telemetry Symbols (`.appxsym`)**: Store builds emit separate line-table PDB symbols packaged automatically into `.appxsym` inside `.msixupload` so Partner Center Health reports show exact stack traces instead of `Unknown`.
- **Native Store Review Prompt & 7-Day Trial Tuning**: Added non-blocking `RequestRateAndReviewAppAsync()` prompting only after `>= 3` stable sessions without stalls (90-day cooldown); tightened the automatic Free Full Pro Trial for new installs to 7 days (existing v2.0.0 users keep their full 14-day trial), added an in-app trial-expiring banner (`<= 2` days left), and clarified the "Start with Windows" onboarding step.

## What's new in 2.0.0

- **Free MacOS 01 Classic Desktop Mode & 14-Day Free Full Pro Trial**: Top Menu Bar (with clean WorkArea reservation), sleek compact Dynamic Island contained inside the Menu Bar (click or 300ms hold), rebuilt 120Hz Intelli-hide click-through Glass Dock, plus an automatic 14-day Free Full Pro Trial on launch (no card/login required).
- **First-run Onboarding & Spotlight Tour Guide**: 3-step setup wizard (Language, Desktop Mode, Startup & optional toggles) followed by an interactive 6-step Spotlight Tour (automatically skipped for existing v1.x upgraders so personal settings remain intact).
- **Apple Weather × Liquid Glass**: 12-hour forecast strip, 5-day thermal gradient range bars, dynamic day/night sky backdrop, and search/storage for up to 5 global cities.
- **12 Native Liquid Glass Widgets & Redesigned Inspector**: Unified macOS-style Inspector across Clocks, World Clock & Countdown, Calendar, Sticky Notes (with RichText), Polaroid Photo Glass (with offloaded async GIF/static decoding), Pomodoro, SMTC Music, Controls, Battery, System Monitor, and Launcher.
- **Command Bar (`Alt+Space`) & Glass Clipboard (`Alt+V`)**: Instant app/window switcher and RAM-only 100-item clipboard history respecting Windows Password Privacy Shield formats (`ExcludeClipboardContentFromMonitorProcessing` / `CanIncludeInClipboardHistory`).
- **MacOS 02 Studio Tiling & Lumina Pro (15-min Free Live Preview)**: Floating Pill Toolbar, BSP/Main-Stack/Columns Auto-Tiling, 4 Workspaces, OLED Notch 3-tab Dynamic Island (Media Studio, File Shelf, Focus Timer), Glass Notification Center, custom Dock Icon Pack, and multi-monitor layout auto-switching.
- **Performance, Exception & Security Hardening**: 100% `ffi_guard` panic boundaries across Win32/COM callbacks, zero-handle-leak idle & settings churn, automatic `.lkg` config recovery, strict shell/file-drop URI sanitization, and redacted local logs.

## Distribution

- **Microsoft Store (`2.1.0.0` x64)**: Distributed as a signed MSIX package via [Microsoft Store](https://apps.microsoft.com/detail/9n1538015f2p?cid=github).
- **Target**: Windows 10 (17763+) / Windows 11 x64.
