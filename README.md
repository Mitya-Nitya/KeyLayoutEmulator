## KeyLayoutEmulator v1.0.0 (Portable for Windows)

A zero-install, single-file Windows tray utility that automatically detects your Windows keyboard layout and input language at startup, and lets you emulate **17 world keyboard layouts** on demand—without installing extra language packs.

### Key Features
- **100% Portable & Zero-Install**: Runs from a single `KeyLayoutEmulator.exe` (~104 KB) with no external DLLs. Settings are saved locally to `KeyLayoutEmulator.ini`.
- **Smart Auto-Detection at Startup**:
  - Automatically detects Windows standard keyboard layouts beyond just US/JIS (US, JIS, UK, DE, FR, ES, IT, SE, BR, RU, KR, TH, AR, TW, Dvorak), including accurately distinguishing **US 101/102 vs JIS 106/109 hardware drivers on Japanese Windows**.
  - Automatically selects the matching **UI language** on first launch based on your Windows input language (`GetKeyboardLayout`).
- **17 World Keyboard Layouts**:
  - `AUTO` (US ⇔ JIS Auto Switch with native Japanese IME compatibility), Japanese (JIS), US, UK, German (QWERTZ), French (AZERTY), Spanish, Italian, Swedish/Finnish, Portuguese (BR), Russian (ЙЦУКЕН), Korean (2-Set), Thai (Kedmanee), Arabic (101), Chinese (Zhuyin / Cangjie), Dvorak, and Colemak.
  - Safely falls back to Unicode injection when emulating from non-US/JIS base OS layouts.
- **13-Language UI (`Language` menu)**: Switch all menus, dialogs, and layout names across 13 languages while keeping `Language` easy to find in English.
- **Silent & Native Windows 10/11 UX**:
  - No intrusive toggle popups, large high-legibility tray badge, Win32 native tray menu, and DWM dark/light title bars that automatically follow your OS theme.
  - Includes a built-in **Key Mapping Reference & Live Test** window, state persistence across restarts, and one-click Windows Startup registration.

### Downloads
- **`KeyLayoutEmulator-portable.zip`** *(Recommended)*: Contains `KeyLayoutEmulator.exe`, `README.html` (13-language offline guide), and `README.txt`.
- **`KeyLayoutEmulator.exe`**: Standalone executable only.

> **Note (Windows SmartScreen)**: Because the binary is unsigned, Windows may show *"Windows protected your PC"* on first launch. Click **More info** → **Run anyway**.

---

### 日本語概要
インストール不要・単一 EXE で動作する Windows 常駐型の世界各国キーボード配列エミュレータです。
起動時に Windows の標準キーボード配列（US / JIS に加え欧州・アジア各国配列）と入力言語を自動判定し、トレイアイコンのクリックまたは `Ctrl + Alt + J` で 17 種類のキーボード配列を切り替えられます。

- **おすすめ**: `KeyLayoutEmulator-portable.zip` をダウンロード・解凍し、`KeyLayoutEmulator.exe` を実行してください（ブラウザで開ける 13 言語版 `README.html` とメモ帳用 `README.txt` を同梱）。
- **初回起動時の注意**: 未署名アプリのため Windows SmartScreen の警告が出た場合は、「詳細情報」→「実行」をクリックしてください。
