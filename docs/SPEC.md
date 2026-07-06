# 仕様書JSON校正ツール 詳細仕様書（SPEC.md）

対象: `pdf_json_editor.html`（単一HTMLファイル、Vanilla JS、ビルド工程なし）

## 1. 目的

PDFから抽出した章・節構造のJSON（LLM抽出または本ツールのルールベース抽出）を、
元のPDFに近い様式で表示し、人が校正（朱入れ）して正しいJSONとして出力する。
さらに元PDFとの機械照合、複数様式への対応、Embeddingによる意味比較（2文書比較・
グラフ可視化）までを1ファイルで提供する。

## 2. 機能一覧

| # | 機能 | UI | 概要 |
|---|------|----|------|
| 1 | JSON読み込み | 「JSONを開く」/ドロップ | 様式検証＋登録済み様式からの自動判別 |
| 2 | PDF風表示 | 本文エリア(#paper) | 明朝体・章見出し中央・節見出し・リスト・罫線表 |
| 3 | 朱入れ編集 | 「朱入れ（編集）」 | 全項目のインライン編集、ブロック/セクションの追加・削除・並べ替え、表の行列操作 |
| 4 | JSON出力 | 「JSONを出力」 | 検証通過後 `<base>_corrected.json` をダウンロード |
| 5 | PDF照合 | 「PDFと照合」 | PDF.jsでテキスト抽出→正規化n-gram一致率で全項目を判定（✓/△/✕/？）、サマリーとバッジ表示 |
| 6 | 照合レポート | 「照合レポート」 | 自己完結HTML（印刷/PDF保存ボタン・CSV埋め込み）を出力 |
| 7 | PDF→JSON生成 | 「PDFからJSON生成」 | ルールベース抽出（章/節正規表現・リスト記号・列ギャップによる表推定・ヘッダー/ページ番号除去）。生成後に自動で自己照合 |
| 8 | 様式プロファイル | 「様式登録」/セレクタ | 様式定義JSON（表示定義＋抽出ルール＋任意スキーマ）を登録。雛形DLあり |
| 9 | 意味解析 | 「意味解析」パネル | Transformers.jsでノード単位Embedding生成、別ファイル入出力、類似ノード検索、類似度行列、重複検出 |
| 10 | 2文書比較 | パネル内「文書B」行 | 文書B読込（JSON/PDF生成）、対応付け一覧、クロス行列、関係グラフ（対応図/力学配置） |
| 11 | 2ペイン画面 | 常設レイアウト | A（校正・左）/B（比較・右）が常時並ぶ2ペイン構成。各ペイン専用ツールバー＋ドロップゾーン、独立スクロール＋比率同期、Bの折り畳み、Bノードへのクリックジャンプ（折畳時は自動展開） |

## 3. データ形式

### 3.1 文書JSON（既定様式）

```json
{
  "file_name": "string",
  "chapter_number": "string（例: 第1章 / 不明時 \"Unknown\"）",
  "chapter_title": "string",
  "sections": [{
    "section_number": "string（例: 1.1）",
    "section_title": "string",
    "content": [
      "string（段落）",
      {"type": "list", "items": ["string"]},
      {"type": "table", "headers": ["string"], "rows": [["string"]]}
    ]
  }]
}
```

content の3形式（文字列/list/table）は**全様式で共通の不変構造**。

### 3.2 様式プロファイル（様式定義ファイル）

```json
{
  "profile_name": "様式名（一意・既定様式と同名は不可）",
  "display": {
    "meta_field": "用紙右上に出すフィールド名（省略可）",
    "doc_fields": [{"field":"...", "label":"...", "style":"doc_number|doc_title"}],
    "sections_field": "...", "section_number_field": "...",
    "section_title_field": "...", "content_field": "..."
  },
  "extraction": {
    "doc_heading":    {"pattern":"JS正規表現", "fields":["キャプチャ順に割当"]},
    "section_heading":{"pattern":"...", "fields":["..."], "max_title_length":40},
    "list_marker_pattern": "行頭記号の正規表現",
    "unknown_value": "Unknown"
  },
  "schema": null
}
```

- `schema` はJSON Schemaサブセットで追加検証（対応: type/properties/required/
  items/enum/oneOf/anyOf。**$ref・allOf は無視**）。
- 登録はセッション内のみ（永続化しない設計）。雛形は `#tmpl-link` からDL。

### 3.3 Embeddingファイル（文書JSONと分離保存）

```json
{
  "model": "Xenova/multilingual-e5-small",
  "dimension": 384,
  "generated_at": "ISO8601",
  "file_name": "元文書名",
  "nodes": [{"id":"s0|doc", "label":"1.1 適用範囲", "vector":[0.1, ...]}]
}
```

- 最小形式 `[{"id":..., "vector":[...]}]`（配列）も読込可。
- ノード文 = 文書見出し(親) + セクション番号・タイトル + 本文全結合（1500字上限、
  文書全体ノードは3000字上限）。E5系の接頭辞 `passage:` / `query:` を使用。
- ベクトルは normalize:true で生成 → 内積＝コサイン類似度。
- モデル不一致のEmbedding同士の比較・検索はUIで無効化する。

## 4. 主要な状態変数

| 変数 | 内容 |
|------|------|
| data / original / editing | 文書A本体 / 読込時スナップショット / 朱入れモード |
| profiles / activeProfile | 様式プロファイル配列（[0]=既定・保護）/ 適用中様式 |
| matchResults / pdfTextCache / pdfInfo | PDF照合結果Map / 正規化PDF全文 / {name,pages} |
| embPipeline / embStore / embStale | Transformers.jsパイプライン / 文書AのEmbedding / 編集による陳腐化フラグ |
| dataB / profileB / dataBName / embStoreB | 文書B（読み取り専用）関連 |
| collapsedB | 文書Bペインの折り畳み状態 |

## 5. 関数マップ（モジュール順）

- **基盤**: deepCopy, toast, escapeHtml, renderValue（Unknownを朱色表示）
- **様式**: DEFAULT_PROFILE, D(), getSecs(), secContent(), validateProfile,
  validateSchema（サブセット）, validate → validateAgainst,
  setActiveProfile, refreshProfileSelect
- **読込/描画**: loadJsonText（様式自動判別）, handleFile, render, renderSection,
  renderBlock, renderTableEdit, mkInput, mkTool, moveItem, updateChrome, exportJson
- **PDF照合**: loadPdfJs（CDN遅延）, extractPdf, normalizeText（NFKC＋空白除去）,
  collectChecks（key+位置ラベル）, scoreAgainstPdf（8字n-gram, step4,
  ok≥0.95/warn≥0.6/miss/short<6字/skip）, computeMatches, coverageOfPdfInJson,
  badgeFor, applyCellStatus, tableStats, buildSummary
- **PDF→JSON生成**: extractPdfLayout（行グルーピング＋列ギャップ=fh*1.6でセグメント化）,
  stripRepeats（ページ番号・60%以上のページで繰返す端部行を除去）,
  buildJsonFromLines（プロファイルの extraction 駆動）
- **レポート**: REPORT_STATUS_NAME, buildReportHtml（純粋関数・テスト対象）, exportReport
- **意味解析**: EMB_MODEL, EMB_LIB_URL, loadEmbedder, embNodeTextsFor/embNodeTexts,
  dot, embGenerateCore/embGenerate/embGenerateB, embDownload/embExport/embExportB,
  embImportFile(file, "A"|"B"), loadDocB, embShowResults, embJumpTo(id, "A"|"B"),
  embSearch（A+B横断）, embMatrix, buildMatrixTable, embDuplicates,
  crossReady, embCorrespondence, embCrossMatrix,
  buildGraphData（doc除外・エッジ上位300）, forceLayout（FR風200反復・画面内クランプ）,
  bipartiteLayout, svgEl, renderGraph（クリックで関連エッジ強調）, embGraph
- **2ペイン画面**: showPaneA/showPaneB（ドロップゾーン⇔用紙の切替）,
  renderDocReadonly（表示専用・編集UI禁止）, applySplit（B描画＋折り畳み反映）,
  wireScrollSync（比率ベース・reentrancyガード・起動時に常時配線）

## 6. 主要UI要素ID

- ヘッダー（全体機能のみ）: profile-select, btn-profile, profile-input,
  btn-emb, btn-sample, file-input, pdf-input, gen-input
- Aペイン: paneA > .pane-bar（btn-open, btn-gen, btn-pdf, btn-edit,
  btn-report, btn-revert, btn-export, mode-pill）+ dropzone（tmpl-link含む）+ paper
- Bペイン: paneB > .pane-bar（paneB-info, sync-scroll, embB-json,
  embB-pdf, btn-collapseB）+ dropzoneB + paperB +
  embB-json-input / embB-pdf-input。折り畳み時は btn-expandB（画面右固定）
- 意味解析パネル: emb-panel, emb-status, emb-generate/export/import/input,
  embB-status, embB-generate, embB-import/embB-emb-input, embB-export,
  emb-query, emb-search, emb-matrix, emb-th, emb-dup,
  emb-map, emb-xmatrix, emb-graph, emb-note, emb-results
- ドロップ振り分け: paneB上へのドロップ→文書B、それ以外→文書A

## 7. 外部依存（すべてCDN遅延読み込み）

| 用途 | URL | 備考 |
|------|-----|------|
| PDF処理 | cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf(.worker).min.js | 照合・生成時のみ |
| Embedding | cdn.jsdelivr.net/npm/@huggingface/transformers@3（dynamic import） | モデルはHF Hubから初回DL |
| モデル | Xenova/multilingual-e5-small（384次元・多言語） | 定数 EMB_MODEL で差替可 |

## 8. 制約・未検証事項

1. PDFはテキスト層必須。抽出文字数 < ページ数×20 でスキャンPDFと判定し拒否
2. ルールベース生成の弱点: 表セル内の折返し、2段組みの読み順、縦書き（非対応）、
   罫線のみで区切られた表
3. 照合は簡易n-gram判定。表の行列構造・読み順の正しさは検証不能
4. file:// 環境でのEmbeddingモデルキャッシュ動作は未検証（HTTPサーバ推奨）
5. 様式・Embedding・文書Bはセッション内のみ保持（リロードで消える・意図的設計）
6. ブラウザ実機表示（照合レポートの印刷改ページ、グラフのラベル重なり、
   並列表示のスクロール体感、100ノード超のグラフ性能）は未検証
7. localStorage / sessionStorage は使用しない（環境により不安定なため）

## 9. テスト手法

- 構文チェックコマンドは CLAUDE.md 参照
- 単体テスト: 本体 `<script>` から
  `new RegExp('function '+name+'\\([\\s\\S]*?\\n^}','m')` で関数を抽出し
  node上で実行（グローバルは `(0,eval)('globalThis.x='+src)` で束縛）。
  DEFAULT_PROFILE は `const DEFAULT_PROFILE = \{[\s\S]*?\n\};` で抽出
- DOMテスト: jsdom（renderDocReadonly・applySplit で実績あり）
- 実施済みテスト観点: 抽出（章/節/リスト/表/ノイズ除去）、様式判別の双方向、
  スキーマサブセット、照合スコア（全半角・部分改変・短文・Unknown）、
  レポート（XSSエスケープ・ソート）、グラフ（しきい値・レイアウト収束・近接性）、
  対応付け（一致/対応なし/Bのみ）、並列表示（ガード・同期式）

## 10. 拡張候補（未実装）

- 対応セクション追従スクロール（Embedding対応付け結果を使った正確な位置同期）
- ノード対応付けの双方向最適化（現状はA→B最良一致のみ）
- 様式プロファイルのHTML内蔵（よく使う様式の永続化）
- 意味解析結果のレポート出力（照合レポートと同形式）
- クラスタリング・知識グラフ生成・GraphRAG連携（元設計書の将来拡張）
