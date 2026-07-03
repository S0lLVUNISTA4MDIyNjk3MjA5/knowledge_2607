# 仕様書JSON 校正ツール 仕様書

対象ファイル: `tool/pdf-json-editor.html`
形式: 単一HTMLファイル（ビルド不要、ブラウザで直接開いて動作するクライアントサイドSPA）

---

## 1. 概要

PDFから抽出した章立て文書（仕様書等）のJSONデータを、元のPDFに近い縦組み風の
紙面レイアウトで表示し、内容の確認・修正（「朱入れ」＝編集）を行うためのツール。
主な機能は次の4つ。

1. **JSON編集**: 章番号・章タイトル・セクション（節）・本文（テキスト／箇条書き／表）の
   閲覧・編集・並べ替え・追加削除、および編集後JSONの出力
2. **PDF照合**: 元PDFをブラウザ内で解析し、JSON内の各テキストがPDF本文に
   実在するかを簡易判定してバッジ表示（誤入力・抽出漏れの発見支援）
3. **PDFからJSON生成**: PDFのレイアウト情報（座標）からルールベースで章・節・
   本文・箇条書き・表を自動抽出し、JSONの下書きを生成（要人手確認）
4. **様式プロファイル**: 章・節の項目名や見出し検出用の正規表現をJSON定義として
   差し替え可能にし、異なる文書フォーマットにも対応

サーバーサイド処理は一切なく、すべてブラウザ内（JavaScript, ES2017相当）で完結する。
外部依存は「PDF照合」「PDFからJSON生成」を使用した場合にのみ発生する
CDN経由のPDF.js（遅延読み込み）のみで、これらの機能を使わない限り完全オフラインで
動作する。

## 2. 依存ライブラリ

| ライブラリ | バージョン | 用途 | 読み込み元 | 読み込みタイミング |
|---|---|---|---|---|
| PDF.js | 3.11.174 | PDFのテキスト・座標抽出 | cdnjs (`cdnjs.cloudflare.com`) | 「PDFと照合」または「PDFからJSON生成」を初回実行した時点で `<script>` を動的挿入 |

PDF.js未読み込みの状態でJSONの閲覧・編集・出力のみを行う分にはネットワーク接続は不要。

## 3. 全体アーキテクチャ

```
[入力: JSON]  ──読込(loadJsonText)──┐
                                     │
[入力: 様式定義JSON(任意)] ─登録───► activeProfile（display/extraction/schema）
                                     │
                                     ▼
                              validate() による構造検証
                                     │
                                     ▼
                         render() が data を紙面(#paper)に描画
                          （editing フラグで閲覧/編集を切替）
                                     │
        ┌────────────────────────────┼────────────────────────────┐
        ▼                            ▼                            ▼
 [入力: 照合用PDF]              [入力: 生成元PDF]              JSONを出力
 extractPdf → normalizeText   extractPdfLayout → stripRepeats  (exportJson)
   → computeMatches             → buildJsonFromLines
   （バッジ/サマリー表示）        （data を新規生成）
        │
        ▼
 exportReport（照合結果を単独HTML+CSVとして出力）
```

処理はすべてイベント駆動。グローバル変数 `data`（現在の編集対象）を唯一の
真実源とし、あらゆる操作後に `render()` を呼んでDOM全体（`#paper` 配下）を
再構築する仮想DOMなしの直接再描画方式。

## 4. データモデル

### 4.1 文書JSON（既定様式 `DEFAULT_PROFILE` の場合）

```json
{
  "file_name": "string",
  "chapter_number": "string（例: 第1章）",
  "chapter_title": "string",
  "sections": [
    {
      "section_number": "string（例: 1.1）",
      "section_title": "string",
      "content": [
        "本文テキスト（string）",
        { "type": "list",  "items": ["string", "..."] },
        { "type": "table", "headers": ["string", "..."], "rows": [["string", "..."], "..."] }
      ]
    }
  ]
}
```

- `content` 配列の各要素は「文字列（段落）」「`type:"list"`（箇条書き）」
  「`type:"table"`（表）」のいずれか。この3形式はどの様式プロファイルでも共通。
- 抽出できなかった値は文字列 `"Unknown"` として表現され、閲覧モードで
  朱色のハイライト（`.unknown`）付きで表示される。

### 4.2 様式プロファイル（Display/Extraction Profile）

`profiles` 配列（グローバル変数）で保持し、UIのプルダウン（`#profile-select`）で
切替可能。既定で `DEFAULT_PROFILE`（標準：章・節様式）が1件登録されている。

```json
{
  "profile_name": "string（一意）",
  "display": {
    "meta_field": "file_name",
    "doc_fields": [
      { "field": "chapter_number", "label": "章番号", "style": "doc_number" },
      { "field": "chapter_title",  "label": "章タイトル", "style": "doc_title" }
    ],
    "sections_field": "sections",
    "section_number_field": "section_number",
    "section_title_field": "section_title",
    "content_field": "content"
  },
  "extraction": {
    "doc_heading":     { "pattern": "正規表現文字列", "fields": ["chapter_number","chapter_title"] },
    "section_heading": { "pattern": "正規表現文字列", "fields": ["section_number","section_title"], "max_title_length": 40 },
    "list_marker_pattern": "正規表現文字列",
    "unknown_value": "Unknown"
  },
  "schema": null
}
```

- `display`: 閲覧・編集画面のフィールド名とレイアウト（`doc_fields` は文書見出しに
  並べる項目の配列で、`style:"doc_number"` は小さめ、それ以外は大きめのタイトル書体）
- `extraction`: 「PDFからJSON生成」時の見出し検出用パターン。`pattern` は
  JavaScript正規表現文字列で、キャプチャグループが `fields` の配列順に割り当てられる
- `schema`: 任意のJSON Schemaサブセット（後述5.3節）による追加検証。不要なら `null`

様式定義ファイル自体は `validateProfile()` で構造検証されたのち登録される。
既定様式（`profiles[0]`）と同名の `profile_name` では登録できない（上書き防止）。
登録は本ツールを開いているセッション中のみ有効で、永続化はされない
（様式ファイルは利用者側で保管する必要がある）。

雛形は画面上の「様式定義ファイルの雛形をダウンロード」リンク（`#tmpl-link`）から
`DEFAULT_PROFILE` に `_readme` コメント配列を付加したJSONとして取得できる。

## 5. 検証ロジック

### 5.1 データ検証（`validate` / `validateAgainst`）

`activeProfile.display` の定義に従い、ルートオブジェクトの型・`sections` 配列の
各要素の型・`content` 配列各要素の形式（文字列／list／table）を検証する。
エラーがあれば読み込みを中断し、エラー内容をトースト通知する。

### 5.2 様式の自動判別

読み込んだJSONが現在の `activeProfile` の検証に失敗した場合、登録済みの
他の様式プロファイルの中から検証をパスするものを自動的に探して切り替える
（`loadJsonText` 内）。一致する様式が無い場合のみエラー表示となる。

### 5.3 JSON Schemaサブセット検証（`validateSchema`）

様式定義の `schema` に対応。対応キーワードは
`type` / `properties` / `required` / `items` / `enum` / `oneOf` / `anyOf` のみ。
`$ref` や `allOf` 等の未対応キーワードは無視される（エラーにはならない）。
`type:"integer"` は「数値かつ `Number.isInteger`」で判定する。

### 5.4 様式定義ファイル自体の検証（`validateProfile`）

`profile_name` の必須チェック、`display` 内必須フィールドの型チェック、
`doc_fields` が `{field, label, style}` オブジェクトの配列であることのチェック、
`extraction.*.pattern` および `list_marker_pattern` が有効な正規表現であることの
チェック（`new RegExp()` の例外捕捉）を行う。

## 6. PDF照合ロジック

### 6.1 テキスト正規化（`normalizeText`）

`String.prototype.normalize("NFKC")` により全角/半角を統一したうえで
空白文字（`\s+`）を全て除去する。以後の一致判定はこの正規化後の文字列で行う。

### 6.2 照合対象の収集（`collectChecks`）

`activeProfile.display` の定義に従い、以下の単位でチェック対象文字列と
位置ラベルを収集する。

- 文書見出し（`doc_fields` を連結） → key: `chapter`
- 各セクション見出し（番号＋タイトル） → key: `s{si}`
- 本文段落 → key: `b{si}:{ci}`
- 箇条書き各項目 → key: `b{si}:{ci}:i{ii}`
- 表ヘッダー各セル → key: `b{si}:{ci}:h{hi}`
- 表データ各セル → key: `b{si}:{ci}:r{ri}:{k}`

### 6.3 スコアリング（`scoreAgainstPdf`）

1文字列に対して以下の順で判定する（`n` = 正規化後の対象文字列）。

1. 空文字列または `"Unknown"` → `status:"skip"`（判定対象外）
2. PDF全文（正規化済み）に `n` がそのまま含まれる → `status:"ok"`, `score:1`
3. `n.length < 6`（短文） → `status:"short"`, `score:0`
   （厳密一致のみで判定するため、実際には一致していても未検出扱いになり得る）
4. それ以外は8文字窓・4文字ステップでスライドさせた部分文字列群のうち
   PDF全文に含まれる割合を `score` とし、
   `score >= 0.95` → `ok` / `score >= 0.6` → `warn` / それ未満 → `miss`

### 6.4 カバレッジ推定（`coverageOfPdfInJson`）

PDF全文側を8文字窓・16文字ステップでサンプリングし、その部分文字列が
JSON側の全チェック対象文字列の連結に含まれる割合を「PDF本文のうちJSONに
含まれる割合（推定）」として算出する。ヘッダー・ページ番号等のノイズを
含むため参考値。

### 6.5 表示への反映

- `badgeFor(key)`: 見出し・段落・箇条書き項目の末尾にバッジ（✓/△/？/✕）を表示
- `applyCellStatus(cell, key)`: 表セルに背景色クラス（`cell-warn`/`cell-miss`）を付与
- `tableStats(si, ci, c)`: 表単位で不一致セル数を集計し、表の直前にバッジ表示
- `buildSummary()`: 紙面冒頭に判定件数の集計と推定カバレッジを表示

編集モード（`editing === true`）中はインデックスのずれを防ぐため、
これらのバッジ・ハイライトは一切表示されない。また編集モードに入る操作
（`btn-edit` クリック、PDF生成直後の自動遷移相当）は `matchResults` を破棄する。

## 7. PDFからJSON生成ロジック

### 7.1 レイアウト抽出（`extractPdfLayout`）

PDF.jsの `getTextContent()` が返す文字アイテム（座標 `x, y` と幅 `w`・高さ `h` を
持つ）を、Y座標が近い（許容差 `max(h*0.6, 3)`）もの同士で行にグルーピングし、
Y降順（上から下）に並べる。行内はX昇順に結合し、水平方向のギャップが
`max(fh*1.6, 12)` を超える箇所を列区切り（タブ区切り、`segs` 配列）として保持する。

### 7.2 反復要素の除去（`stripRepeats`）

3ページ以上ある場合、各ページの先頭2行・末尾2行を対象に、数字を `#` に
置換した上での出現頻度を集計し、全体の60%以上のページに出現する行を
ヘッダー・フッター（ノンブル等）とみなして除去する。また
`^[-－ー―\s　]*[0-9０-９]+[-－ー―\s　]*$` に一致する行はページ番号として
無条件に除去する。

### 7.3 行からのJSON構築（`buildJsonFromLines`）

行を順に走査し、状態機械的に以下を判定する（`activeProfile.extraction` の
正規表現・設定を使用）。

1. **文書見出し**（最初の1回のみ）: `doc_heading.pattern` に一致した行から
   `doc_heading.fields` へキャプチャグループを割り当てる
2. **セクション見出し**: `section_heading.pattern` に一致し、かつ
   `segs.length <= 2`（列区切りが少ない＝表ではない）、タイトル部分が
   `max_title_length` 以下、句読点（`。`, `、`）を含まない行のみを見出しと判定
3. **表候補**: `segs.length >= 2` の行が連続する間、行バッファに蓄積し、
   2行以上たまった時点で1行目をヘッダー、以降をデータ行として確定
   （列数は最大列数に揃え、不足分は空文字で埋める。1行のみで終わった場合は
   表とみなさず段落に戻す）
4. **箇条書き**: `list_marker_pattern` に一致する行を、マーカー除去のうえ
   箇条書き項目として蓄積
5. **段落**: 上記いずれにも該当しない行を段落バッファに連結し、行末が
   句点相当（`。`, `．`, `.`）で終わったら1段落として確定

セクションが1件も生成されなかった場合は、ダミーの1セクション
（`Unknown` / 「本文を抽出できませんでした」）を挿入する。

生成直後、生成元PDFの全文を照合キャッシュとして使い自動的に
`computeMatches()`（6章の照合）を実行し、自己検証結果を初期表示する。

### 7.4 既知の限界

- レイアウト解析・見出し判定・表判定は全てヒューリスティックであり、
  複雑な段組み・図表混在レイアウト、スキャン画像PDF（テキスト層なし）には
  対応しない（後者は抽出文字数がページ数×20文字未満の場合にエラー通知して中断）。
- 生成結果は必ず人手確認（朱入れモード）が必要という前提の「下書き生成」機能である。

## 8. 照合レポート出力（`exportReport`）

`btn-report`（照合実施後のみ活性化）押下で、以下2ファイルを生成する。

- **HTMLレポート**（`buildReportHtml`, ダウンロード名 `{file_name}_照合レポート.html`）:
  概要（対象JSON/PDF/作成日時/件数）、判定集計表、明細（未検出・部分一致を
  先頭にソート、本文は先頭150文字まで表示）、判定方法と限界の注記を含む
  単独で開けるHTML。印刷ボタン（`window.print()`）でPDF保存も可能。
- **CSV明細**（HTMLレポート内からリンク、BOM付きUTF-8でExcel対応）:
  位置・判定・一致率(%)・テキスト全文の4列。

レポート生成はJSON編集後のライブデータではなく、直近の `matchResults`
（＝直近の「PDFと照合」実行時点のインデックス構造）を参照するため、
編集後に照合結果が古いままレポートを出すと内容がずれる可能性がある
（`computeMatches` はテキストのみを比較し行の追加削除には追随しないため、
編集後は再照合を推奨する設計になっている）。

## 9. UI操作と状態遷移

| ボタン/要素 | 動作 | 活性化条件 |
|---|---|---|
| `JSONを開く` | ファイル選択ダイアログ→`loadJsonText` | 常時 |
| ドラッグ＆ドロップ / クリック（`#dropzone`） | 同上 | 未読込時のみ表示 |
| `サンプル表示` | 既定様式のサンプルJSONを読込 | 常時 |
| `様式登録` | 様式定義JSONを選択→検証→`profiles`に追加/更新 | 常時 |
| 様式プルダウン | `activeProfile` 切替、現在データの再検証 | 常時 |
| `PDFからJSON生成` | PDF選択→レイアウト解析→JSON自動生成（既存データは確認の上破棄） | 常時 |
| `PDFと照合` / `PDFと再照合` | PDF選択→照合実行、以後は同ボタンで再照合 | JSON読込後 |
| `朱入れ（編集）` | `editing` トグル、照合結果を破棄 | JSON読込後 |
| `照合レポート` | HTML+CSVレポート出力 | 照合実施後のみ |
| `読込時に戻す` | `original`（読込時スナップショット）へ復元（確認ダイアログあり） | JSON読込後 |
| `JSONを出力` | 検証→`.json`としてダウンロード（`{file_name}_corrected.json`） | JSON読込後 |

編集モード中は各セクション・各ブロック（段落／箇条書き／表）に
上下移動・削除ツールボタンが表示され、セクション末尾・紙面末尾に
追加用ボタンが表示される。表編集は行・列の追加削除に対応
（列削除は最低1列を残す、行削除は最低1行を残す）。

## 10. 既知の制約・注意点

- **PDF.jsのCDN依存**: 照合・PDF生成機能はネットワーク接続がない環境では
  動作しない（オフラインではJSON編集機能のみ利用可能）。
- **照合ロジックの限界**: 8文字窓の部分一致による簡易判定であり、
  表の行・列構造の正しさやセクションの読み順の正しさは検証できない
  （ツール内の注記・レポートにも明記されている）。
- **短文の誤判定**: 6文字未満の文字列は厳密一致のみで判定するため、
  実際にはPDFに存在していても「未検出（短文）」と表示される場合がある。
- **様式プロファイルは非永続**: ページを再読込するとブラウザ内に登録した
  様式定義は失われる。運用上は様式定義ファイル（JSON）自体をリポジトリ等で
  管理する必要がある。
- **照合結果とJSON編集の不整合**: 編集モードに入ると `matchResults` は
  即座に破棄されるが、閲覧モードに戻しても再照合するまでバッジは再表示されない
  （意図的な仕様：インデックスずれによる誤表示を防ぐため）。
- **PDF生成の精度**: ルールベースのヒューリスティックであり、複雑なレイアウト
  （多段組、図表混在、非定型の見出し書式）では章・節・表の誤認識が起こり得る。
  生成後は必ず朱入れモードでの確認が必要。
- **スキャン画像PDF非対応**: OCR機能を持たないため、テキスト層のないPDFからは
  照合・生成のいずれも実行できない。
- **XSS対策**: ユーザー入力・JSON由来の値は表示前に `escapeHtml()` を通しており、
  DOM生成もほぼ `createElement`/`textContent` ベース。ただし見出し部・段落等の
  一部表示（`renderValue` の呼び出し箇所）は `innerHTML` に対して
  `escapeHtml()` 済みの文字列を差し込む方式のため、`escapeHtml()` の実装変更時は
  エスケープ対象文字（`&<>"'`）の網羅性に注意が必要。

## 11. 拡張時の主要フック（関数一覧）

| 関数 | 役割 |
|---|---|
| `loadJsonText(text, name)` | JSON文字列の解析・検証・様式自動判別・状態初期化 |
| `render()` / `renderSection()` / `renderBlock()` | 紙面全体・セクション・ブロック単位の再描画 |
| `validate(obj)` / `validateAgainst(obj, prof)` | プロファイル駆動のデータ構造検証 |
| `validateSchema(val, sch, path)` | JSON Schemaサブセットの再帰検証 |
| `validateProfile(p)` | 様式定義ファイル自体の検証 |
| `extractPdf(file)` | PDF→全文テキスト抽出（照合用） |
| `extractPdfLayout(file)` | PDF→座標付き行データ抽出（生成用） |
| `stripRepeats(pages)` | ヘッダー/フッター/ページ番号の除去 |
| `buildJsonFromLines(pages, fileName)` | 行データ→JSON構築（状態機械） |
| `scoreAgainstPdf(text)` | 1文字列とPDF全文の一致度判定 |
| `computeMatches()` | 全チェック対象の一括照合 |
| `collectChecks()` | 照合対象文字列と位置ラベルの収集 |
| `coverageOfPdfInJson()` | PDF→JSON方向のカバレッジ推定 |
| `buildReportHtml(payload)` | 照合レポートHTML生成（純粋関数） |
| `exportReport()` | レポートHTML/CSVの組み立てとダウンロード |
| `exportJson()` | 編集後JSONの検証・ダウンロード |

## 12. ブラッシュアップ候補（次ステップ用メモ）

- 様式プロファイルのブラウザ内永続化（`localStorage`等）
- PDF.jsのローカルバンドル化（オフライン完全対応）
- 照合結果と編集内容の同期（編集後も可能な範囲でバッジを保持する差分検出）
- スキャン画像PDF向けOCR連携（外部API等、任意機能として）
- 表の行・列構造や読み順そのものの照合（現状はセル内容の一致判定のみ）
