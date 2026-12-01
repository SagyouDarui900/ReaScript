# ReaScript

REAPER用のReaScript (Lua) を配布するリポジトリ。

## スクリプト一覧

| スクリプト | 内容 | README |
|---|---|---|
| BMStoRPP | BMS / BME / BMLファイルを読み込み、ステムトラックとテンポマップを作る | [BMStoRPP/Readme_BMStoRPP.md](BMStoRPP/Readme_BMStoRPP.md) |
| TJAtoRPP | TJAファイルを読み込み、ドン・カッ・連打を空のMIDIアイテムとして配置する | [README_TJAtoRPP.md](README_TJAtoRPP.md) |
| SplitByCue | 選択した1つのメディアアイテムをCUEファイルで分割し、新しいトラックに配置する | [README_SplitByCue.md](README_SplitByCue.md) |
| Export All Plugins to CSV | REAPERに登録されたプラグインの一覧をCSVで書き出す | [README_ExportAllPluginsToCSV.md](README_ExportAllPluginsToCSV.md) |

## 動作要件

- REAPER v6.0以降を推奨
- 依存ライブラリなし。SWS Extensionは不要だが、BMStoRPPでは導入済みの場合にプロジェクトのタイムベースを `Time` に設定する

## インストール

共通の手順は次の通り。各スクリプトの詳細は、それぞれのREADMEを参照すること。

1. REAPERを起動する。
2. メニューから **Actions > Show action list...** を開く（ショートカット: `?`）。
3. ウィンドウ右下の **New action... > New script...** をクリックする。
4. ファイル名（例: `BMStoRPP.lua`）を入力して保存する。
5. 開いたスクリプトエディタに、対応する `.lua` ファイルの内容を貼り付け、保存（`Ctrl+S` / `Cmd+S`）してエディタを閉じる。

## 使い方

1. REAPERでプロジェクトを開く。
2. Action Listを開き、使うスクリプトを選択して **Run** を実行する。
3. ファイル選択ダイアログが表示されるスクリプトでは、対象のファイルを選ぶ。

各スクリプトの入力ファイル、出力結果、制限事項は、それぞれのREADMEに記載してある。

## ライセンス

[MIT License](LICENSE)
