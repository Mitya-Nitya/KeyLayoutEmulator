# KeyLayoutEmulator

> **Languages**: [English](README.md) | [日本語](docs/README.ja.md) | [Deutsch](docs/README.de.md) | [Français](docs/README.fr.md) | [Español](docs/README.es.md) | [Italiano](docs/README.it.md) | [Svenska](docs/README.sv.md) | [Português](docs/README.pt.md) | [Русский](docs/README.ru.md) | [한국어](docs/README.ko.md) | [ไทย](docs/README.th.md) | [العربية](docs/README.ar.md) | [繁體中文](docs/README.zh-TW.md)

**KeyLayoutEmulator** is a zero-install, portable Windows tray utility that automatically detects your Windows keyboard layout at startup and lets you emulate **JIS, US, and 15+ world keyboard layouts** whenever you need them.

## Key Features

- **100% Portable & Zero-Install**: Runs from a single `KeyLayoutEmulator.exe` (~103 KB) with no external DLLs or installers. All settings are saved to `KeyLayoutEmulator.ini` in the same folder.
- **Auto-Detection at Startup**: Automatically detects whether Windows is configured for US (101/102) or JIS (106/109) and selects the opposite layout by default.
- **17 World Keyboard Layouts**:
  - `AUTO`: US ⇔ JIS Auto Switch (preserves native Japanese IME conversion)
  - `JP`: Japanese (JIS 106/109)
  - `US`: English - US (QWERTY)
  - `UK`: English - UK (QWERTY)
  - `DE`: German (QWERTZ)
  - `FR`: French (AZERTY)
  - `ES`: Spanish (QWERTY)
  - `IT`: Italian (QWERTY)
  - `SE`: Swedish / Finnish
  - `BR`: Portuguese - Brazil (ABNT2)
  - `RU`: Russian (ЙЦУКЕН)
  - `KR`: Korean (2-Set Hangul)
  - `TH`: Thai (Kedmanee)
  - `AR`: Arabic (101)
  - `TW`: Chinese - Zhuyin (Bopomofo)
  - `CJ`: Chinese - Cangjie
  - `DV` / `CM`: Dvorak / Colemak
- **13-Language UI (`Language` menu)**: Switch all menus, dialogs, and layout names across 13 languages while keeping `Language` easy to find in English.
- **State & Settings Persistence**: Remembers your selected layout, ON/OFF state, UI language, and hotkey across restarts.
- **Native Windows 10/11 Theme**: Uses Win32 native tray menus and DWM dark/light title bars that automatically follow your system theme.
- **Windows Startup Integration**: Toggle auto-start with one click from the tray menu (no admin rights required).

## Quick Start

1. Download or copy `dist/KeyLayoutEmulator.exe` to any folder.
2. Launch `KeyLayoutEmulator.exe` — a tray badge (`US` or `JP`) appears in the notification area.
3. **Left-click** the tray icon or press **`Ctrl + Alt + J`** (customizable) to toggle emulation ON / OFF.
4. **Right-click** the tray icon to select target layouts, switch UI `Language`, open **Key Mapping Reference & Test**, or enable **Run at Windows Startup**.

## Build from Source

Built with Windows' built-in .NET Framework 4.x compiler (`csc.exe`) — no Visual Studio required:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
