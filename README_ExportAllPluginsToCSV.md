# Export All Plugins to CSV

REAPERに登録されたプラグインの一覧を、CSVファイルとして書き出すReaScript (Lua) です。

## 機能

- 次の設定ファイルからプラグイン情報を読む
  - `reaper-vstplugins64.ini` / `reaper-vstplugins.ini`（VST / VST3）
  - `reaper-clapplugins64.ini` / `reaper-clapplugins.ini`（CLAP）
  - `reaper-auplugins64.ini` / `reaper-auplugins.ini`（AU）
  - `reaper-jsfx.ini`（JSFX）
- VSTi / CLAPiをInstrument、それ以外をEffectとして分類する
- 同じ種類・名前・ファイルパスの重複を除く
- 結果をREAPERのリソースフォルダ直下の `Plugin_List.csv` に書き出す（BOM付きUTF-8）
- 書き出しが終わると、コンソールに完了メッセージと出力先を表示する

## 出力形式

CSVの列は次の通りです。

```
Type,Category,Name,Developer,File
```

- Type: `VST` / `VST3` / `CLAP` / `AU` / `JSFX`
- Category: `Instrument` / `Effect`、JSFXはフォルダ名（例: `Utility`）
- Name: プラグイン名
- Developer: 開発者名
- File: ファイルパス（JSFXはEffectsフォルダからの相対パス）

## 動作要件

- REAPER v6.0以降を推奨
- 依存ライブラリなし

## インストール

1. REAPERを起動する。
2. メニューから **Actions > Show action list...** を開く（ショートカット: `?`）。
3. ウィンドウ右下の **New action... > New script...** をクリックする。
4. ファイル名（例: `Export All Plugins to CSV.lua`）を入力して保存する。
5. 開いたスクリプトエディタに `Export All Plugins to CSV.lua` の内容を貼り付け、保存（`Ctrl+S` / `Cmd+S`）してエディタを閉じる。

## 使い方

1. REAPERでAction Listを開き、`Export All Plugins to CSV.lua` を選択して **Run** を実行する。
2. コンソール（View > Show Console）に `CSV export completed: .../Plugin_List.csv` と表示される。
3. REAPERのリソースフォルダ（Options > Show REAPER resource path in explorer/finder）にある `Plugin_List.csv` を開く。

## 重要な制限

- 実行するたびに `Plugin_List.csv` を上書きします。確認は出ません。必要であれば、実行前にファイルを別名で保存してください。
- 結果は並べ替えられていません。種類ごとの読み込み順（VST 64bit、VST 32bit、CLAP、AU、JSFX）のまま出力されます。表計算ソフトなどで並べ替えて使ってください。
- JSFXのDeveloper列は、すべて `JSFX Developer` になります。実際の開発者名ではありません。
- AU / CLAPの設定ファイルの形式は、VSTと同じ形式を前提として読み取っています。macOSでのAU / CLAPの読み取り結果は未確認です。
- 設定ファイルに残っている、すでに削除されたプラグインの項目は、ファイルパスが絶対パスの場合だけ除外します。相対パスで記録されている項目は、ファイルがなくても一覧に残ることがあります。

## トラブルシューティング

- **コンソールに何も表示されない**
  - View > Show Consoleでコンソールを開いてください。完了メッセージはコンソールにだけ表示されます。
- **`Plugin_List.csv` が見つからない**
  - Options > Show REAPER resource path in explorer/finderで開くフォルダを確認してください。出力先はリソースフォルダの直下です。
- **一覧にプラグインが少ない**
  - REAPERを起動した状態でプラグインのスキャンが終わっているか確認してください。スキャン前の設定ファイルには、未登録のプラグインは含まれません。

## ライセンス

[MIT License](LICENSE)
