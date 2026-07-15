# Excel → JSON 変換・確認ツール（v2.0.1）技術文書

対象ファイル: `tool/excel-to-json-trace-tool.html`
形式: 単一HTMLファイル（ビルド不要、ブラウザで直接開いて動作するクライアントサイドSPA）

---

## 1. 概要

Excel／CSVの表データを読み込み、変換範囲の選択、結合セル展開、空白セル補完、
UNKNOWN／JSON null識別などを行いながらJSONへ変換し、表形式での確認・編集、
JSON様式（プロファイル）の適用、照合タグ付与までをブラウザ内のみで完結させるツール。

サーバーサイド処理は一切なく、すべてブラウザ内（JavaScript）で完結する。
外部依存は CDN 経由の SheetJS (xlsx) のみ。

## 2. 依存ライブラリ

| ライブラリ | バージョン | 用途 | 読み込み元 |
|---|---|---|---|
| SheetJS (xlsx) | 0.18.5 | Excel/CSV の読み込み・パース | jsdelivr CDN |

オフライン環境では動作しない（ローカルバンドル化されていない）。

## 3. UI構成（5タブ）

### 3.1 Excel読込・変換（`importTab`）
- ファイル選択／ドラッグ＆ドロップで Excel(.xlsx/.xls/.xlsm/.xlsb)・CSV を読込。
- シート選択、ヘッダー行／データ開始行の指定、全シート一括変換。
- プレビュー表をドラッグして変換範囲（例: `A1:F20`）を選択可能。
- 変換オプション: 空行除外、列名/文字列のトリム、数値・真偽値の型保持、
  日付のISO変換、JSON整形。
- 空セルの扱いを「空文字／null／キー省略」から選択可能。
- **Excel方眼紙・空白セル処理**: 結合セルの左上値を結合範囲へ展開、
  上下左右方向（`up`/`down`/`left`/`right`/`up_left`/`left_up`/
  `nearest_vertical`/`nearest_horizontal`/`four`）への空白自動補完、
  指定文字列（`NULL`, `N/A`, `該当なし` 等）をJSON nullとして判定。
  補完・展開したセルは表内で色分け表示可能。
- JSON／JSON Lines ダウンロード、クリップボードコピー。

### 3.2 JSONコード（`codeTab`）
変換後JSONのプレビュー表示、コピー／保存。

### 3.3 表形式・編集（`tableTab`）
- 変換後データを1件1行のテーブルとして表示。編集モードでセル編集・
  行追加・ヘッダー名変更が可能。
- 全文検索（AND検索）、列指定フィルタ（含む／完全一致／前方一致／
  後方一致／空文字／値あり／UNKNOWN／JSON null／キー未定義）、
  列ソート、ページネーション。
- 範囲選択モードでセルをドラッグし、一括で値設定・上下左右補完・
  UNKNOWN設定・JSON null設定・空文字設定・キー削除が可能。
- 「変換直後に戻す」で元の変換結果に復元。編集済みJSONを別途保存可能。

### 3.4 列名・型設定（`mappingTab`）
変換後の列名（JSONキー名）のリネームと型変換（文字列／数値／真偽値／JSON等）を
一括設定・適用。型変換に失敗した値は元の値を保持。

### 3.5 JSON様式・照合タグ（`profileTab`）
- JSON様式プロファイル（列マッピング、出力構造、必須項目、タグ辞書、
  照合ルール）をブラウザ内（localStorage、`excel-json-tool-profiles-v1`）に
  保存・複製・読込・出力。プロファイルJSONを直接貼り付けての登録も可能。
- 様式の適用、照合タグの自動付与（キーワード／列指定ルールに基づく）、
  照合用JSON生成、出力JSONのバリデーション（JSON Schema等）。
- 許可タグ管理、タグ別名（表記揺れ→正式タグ名のマッピング）、
  タグ付与ルール（キーワード・対象列・条件）の編集。
- 検証結果は種別・パス・内容の一覧で表示。

## 4. 主要データ構造（実行時グローバル状態）

| 変数 | 内容 |
|---|---|
| `workbook` | SheetJSで読み込んだワークブック |
| `currentData` / `originalConvertedData` | 変換直後のJSONデータとそのバックアップ |
| `outputData` | 表形式・編集タブでの編集後データ |
| `currentHeaders` | 現在の列名（JSONキー）リスト |
| `sourceSelection` | Excelプレビュー表上での変換範囲選択（行・列） |
| `tableSelection` | 表形式タブでの範囲選択モードにおけるセル範囲 |
| `currentCellMeta` / `outputCellMeta` / `originalConvertedMeta` | 各セルの状態（UNKNOWN／null／未定義／補完由来かどうか）を保持するメタ情報 |
| `activeProfile` / `profiles` | 選択中・登録済みのJSON様式プロファイル |

## 5. 主要関数（抜粋）

| 関数 | 役割 |
|---|---|
| `convertSheet(sheetName)` | 選択シート・選択範囲・オプションに従いJSON配列を生成 |
| `applyBlankFillToMatrix(matrix, strategy)` | 空白セル自動補完（8方向＋近傍） |
| `buildMergeLookup` / `getSheetCellInfo` | 結合セル情報の解決 |
| `convertCellValue(cell)` / `excelSerialToDate(serial)` | セル値の型変換・日付変換 |
| `renderSourcePreview()` / `applySourceSelectionHighlight()` | Excelプレビュー表の描画と範囲選択ハイライト |
| `refreshTable()` / `applyTableViewControls()` | 表形式タブの再描画・検索/フィルタ/ソート/ページング適用 |
| `fillSelectedCells(direction)` | 表形式タブの範囲選択セルへの一括補完 |
| `applyMapping()` / `castValue(value, type)` | 列名・型設定タブの適用処理 |
| `validateProfileDefinition(profile)` / `validateSchema(value, schema, path)` | JSON様式プロファイル・出力JSONのバリデーション |
| `augmentReviewColumn` 系（`tagRuleBody` 関連） | 照合タグ自動付与ルールの適用 |

## 6. 既知の制約・注意点

- **CDN依存**: オフライン環境では起動不可（SheetJSをjsdelivrから読込）。
- **プロファイル保存はブラウザ単位**: `localStorage` に保存されるため、
  別ブラウザ／別端末とは共有されない（明示的な様式出力／読込が必要）。
- **空白補完とnull判定は変換時に一括適用**され、変換後に表形式タブで
  個別セルを補完し直す場合は範囲選択モードでの操作が必要。
- **全シート一括変換時の範囲選択は無効**（範囲選択はアクティブシート単位）。
