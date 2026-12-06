# KeyLayoutEmulator (日本語)

> **Languages**: [English](../README.md) | [日本語](README.ja.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Svenska](README.sv.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [한국어](README.ko.md) | [ไทย](README.th.md) | [العربية](README.ar.md) | [繁體中文](README.zh-TW.md)

**KeyLayoutEmulator** は、Windows の標準キーボード配列を起動時に自動検出し、必要なときだけ **日本（JIS）・アメリカ（US）・世界各国のキーボード配列** にエミュレートできる、インストール不要のポータブル常駐アプリです。

## 主な特長

- **インストール不要・完全ポータブル**: 単一の `KeyLayoutEmulator.exe`（約 103 KB）のみで動作し、設定は同じフォルダの `KeyLayoutEmulator.ini` に自動保存されます。
- **Windows 標準配列の自動検出**: 起動時に OS が US (101/102) か JIS (106/109) かを自動判定し、標準と反対の配列を既定ターゲットに設定します。
- **世界 17 種類の配列に対応**: 日本語 (JIS) / 英語 (US / UK / Dvorak / Colemak) / ドイツ語 (QWERTZ) / フランス語 (AZERTY) / スペイン語 / イタリア語 / スウェーデン・フィンランド語 / ポルトガル語 (BR) / ロシア語 / 韓国語 (2벌식) / タイ語 (Kedmanee) / アラビア語 / 中国語 (注音・倉頡)。
- **13 言語の UI 切替**: 右クリックメニューの `Language` から表示言語と配列名を 13 言語へ即座に切り替えられます（初回起動時は英語）。
- **前回設定の引き継ぎ**: 選択した配列、ON/OFF 状態、言語、ショートカットキーを終了時・変更時に保存し、次回起動時に復元します。
- **OS テーマ準拠のモダン UI**: タスクトレイメニュー・設定画面・マッピング一覧すべてが Windows 10/11 のダーク／ライトモードに自動追従します。

## 使い方

1. `dist/KeyLayoutEmulator.exe` を任意のフォルダに置いて実行します。
2. 通知領域に現在の配列バッジが表示されます（グレー＝OFF / ブルー＝ON）。
3. トレイアイコンを **左クリック** または **`Ctrl + Alt + J`**（変更可）で ON / OFF を切り替えられます。
4. **右クリック** メニューから配列選択、`Language` 切替、**キー配列マッピング一覧 / 動作テスト**、**Windows起動時に自動起動** を設定できます。

## ビルド方法

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
