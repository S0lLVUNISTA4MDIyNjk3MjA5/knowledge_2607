# 仕様書JSON 変換・確認ツール（v1.15 取扱説明書準拠UI版）技術文書

対象ファイル: `tool/spec-json-converter.html`
形式: 単一HTMLファイル（ビルド不要、ブラウザで直接開いて動作するクライアントサイドSPA）

---

## 1. 概要

客先仕様書PDF（またはJSON）を読み込み、人によるレビュー・タグ付けを経て、
後段の照合処理（PLM部品との対応付け等）に使えるJSONへ仕上げるためのツール。
ヘッダーの標語は「PDF／JSONを人が確認・タグ付けし、後段照合に使えるJSONへ
仕上げるツール」。

作業モードは「単一文書」と「比較・版管理」の2種類。工程は
**1.読込 → 2.確認・編集 → 3.検証 → 4.出力** の4ステップとしてUI上に表示される。

サーバーサイド処理は一切なく、すべてブラウザ内（JavaScript）で完結する。
PDFテキスト抽出に PDF.js、テキスト抽出が不十分な場合の補助としてOCR
（Tesseract.js）をCDN経由で動的ロードする。

## 2. 依存ライブラリ（動的ロード）

| ライブラリ | 用途 | 読み込み元 |
|---|---|---|
| PDF.js | PDFファイルからのテキスト抽出（`loadPdfJs`） | CDN（複数バリアント試行） |
| Tesseract.js | テキスト抽出が不十分なページのOCR補完（`loadTesseractJs`） | CDN |

いずれも初回利用時に動的スクリプトロードされる。オフライン環境では
PDF読込・OCR機能は利用不可（JSON入出力や既存データの確認・タグ付けは
外部ライブラリなしで可能な範囲で動作）。

## 3. 主な機能

### 3.1 文書の読み込み
- JSONファイルの直接読込（`file-input`）、または貼り付け登録。
- PDFファイルの読込（`pdf-input`）→ PDF.js でテキスト抽出 →
  見出しルール（`heading_rules`）に基づき章・節・本文・箇条書き・表を
  自動認識してJSON化（`buildJsonFromLines`）。
  抽出文字数が不十分な場合はOCR（Tesseract.js）にフォールバック。
- 表形式ブロックの自動判定（キー・バリュー表、レコード表、要求仕様表など）
  と見出し行の除去（`isKeyValueTableGrid` / `isRecordTableGrid` /
  `isRequirementsTableGrid` / `maybeDropHeader`）。

### 3.2 JSON様式プロファイル
- `profile_name` と `display`（メタ情報／見出し／セクション／本文フィールド名の
  マッピング）、任意で `extraction`（PDF抽出ルール）・`schema` を持つ
  プロファイルをJSONとして管理。
- 新規作成・編集・出力・貼り付け登録が可能。
- ツール内に**様式プロファイル仕様書がドキュメントとして組み込まれており**
  （後述 6章）、「仕様・サンプル」ボタンから参照できる。

### 3.3 確認・編集
- セクション単位で文書内容を表示・編集（`renderSection` / `renderBlock`）。
- 表（テーブル）ブロックのインライン編集（`renderTableEdit`）。
- タグ付け・検索（キーワード検索、タグ付与、タグ検索、意味検索）。
- 各行に確認状態（未確認／確認済み／要修正／除外／未登録タグあり）を付与し
  レビュー状況を管理（`updateRowReview` / `workspaceReviewFilter`）。
- 許可タグ辞書とタグ別名（表記揺れ→正式名）の管理（`renderTagAliases` /
  `saveTagAliases`）。

### 3.4 比較・版管理（v12機能）
- 「版間比較」「類似文書比較」の2種類。文書A／Bを比較し、
  対応する記述ペアと変更内容（数値差分含む）を抽出・スコアリング
  （`computeMatches` / `scoreAgainstPdf` / `coverageOfPdfInJson`）。
- 差分レポートをHTMLとして出力（`v12ReportHtml`）。印刷対応。

### 3.5 検証・出力
- プロファイル・必須項目・JSON Schemaに基づく検証（`validateSchema` /
  `validateAgainst` / `workspaceValidationIssues`）。
- 通常のJSON出力に加え、**照合用JSON（トレース用JSON）**の生成に対応。
  `buildTraceRecords` / `buildTraceExport` により、各記述に安定ID
  （`makeTraceRecordId`、FNV-1aハッシュ利用）・セクションパス・タグを
  付与したレコード配列を生成し、`exportTraceJson` / `exportTraceJsonB` で
  文書A／B双方向にダウンロード可能。
- PDF確認レポート（`buildReportHtml`）のHTML出力（照合結果とPDF原文の
  カバレッジ確認用）。

### 3.6 ワークスペース（自動保存・履歴）
- IndexedDB（`openWorkspaceDb`）を用いた作業内容の自動保存。
- Undo/Redo（`workspaceUndo` / `workspaceRedo`）、作業パッケージの
  保存・復元（`buildWorkPackage` / `restoreWorkspaceObject`）。

## 4. 主要データ構造（実行時グローバル状態、抜粋）

| 変数/関数群 | 内容 |
|---|---|
| `v12ComparisonSession` | 比較・版管理モードのセッション状態（文書A/B、比較ペア、レビュー状況） |
| `activeProfile` | 選択中のJSON様式プロファイル |
| `BUILTIN_REFERENCE_ASSETS` | ツールに同梱された参考資料・サンプルプロファイル・サンプルPDF・スキーマ一式（6章参照） |
| 行の確認状態 | `unreviewed` / `reviewed` / `needs_fix` / `excluded` + 未登録タグ検出 |

## 5. 主要関数（抜粋）

| 関数 | 役割 |
|---|---|
| `loadPdfJs()` / `loadTesseractJs()` | 外部ライブラリの動的ロード |
| `buildJsonFromLines(pages, fileName, profileOverride)` | 抽出テキスト行から章節構造JSONを構築 |
| `compileHeadingRules(ex)` / `matchHeadingLine(...)` | プロファイルの見出しルールに基づく行種別判定 |
| `tableToSemantic(tableRows)` | 抽出した表グリッドを意味付きJSON構造へ変換 |
| `validateSchema(val, sch, path)` / `validateProfile(p)` | JSON Schema・プロファイルの検証 |
| `buildTraceRecords` / `buildTraceExport` | 照合用JSONレコードの生成 |
| `computeMatches()` / `scoreAgainstPdf(text)` | 比較・版管理モードでの記述マッチング・スコアリング |
| `buildReportHtml(payload)` / `v12ReportHtml()` | PDF確認レポート／差分レポートのHTML生成 |
| `openWorkspaceDb()` / `buildWorkPackage()` / `restoreWorkspaceObject(obj)` | IndexedDBによる作業状態の永続化・復元 |

## 6. 組み込み参考資料（`BUILTIN_REFERENCE_ASSETS`）

ツール内に以下の資料がBase64／テキストとして同梱されており、「仕様・サンプル」
から参照・ダウンロード可能。外部ファイル配布なしで様式プロファイルの仕様と
使い方を確認できる。

| id | 内容 | 種別 |
|---|---|---|
| `profile_spec_md` | 様式プロファイル仕様書（Markdown） | document |
| `readme` | サンプル一式README | document |
| `profile_standard` | 標準様式プロファイル | profile |
| `profile_heading_variant` | 見出し揺れ対応プロファイル | profile |
| `expected_standard` | 標準PDFの想定JSON | json |
| `expected_heading_variant` | 見出し揺れPDFの想定JSON | json |
| `profile_schema` | 参考JSON Schema | schema |
| `pdf_standard` / `pdf_heading_variant` | サンプルPDF（標準／見出し揺れ） | pdf |
| `profile_spec_pdf` | 様式プロファイル仕様書PDF | pdf |
| `trace_profile_chapter_section` | 章節JSON照合プロファイル（A/B対応、knowledge_tool_v12用） | trace_profile |

## 7. 既知の制約・注意点

- **CDN依存（動的）**: PDF読込・OCR機能はPDF.js/Tesseract.jsの動的ロードに
  依存するため、オフライン環境では利用不可。
- **ファイルサイズが大きい**: 組み込み参考資料（サンプルPDF等）をBase64で
  同梱しているため、ファイル自体のサイズが大きい（約1.7MB）。
- **見出し認識の精度はプロファイル依存**: `heading_rules` を適切に設定
  しない場合、PDFのレイアウトによっては章節構造が正しく抽出されない
  可能性がある（「見出し揺れ対応プロファイル」はこの対策の一例）。
- **ワークスペースの永続化はブラウザ単位**（IndexedDB）であり、
  別ブラウザ／別端末とは共有されない。明示的なJSON出力が必要。
