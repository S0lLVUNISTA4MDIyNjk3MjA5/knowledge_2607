# PLM × システム設計データ ナレッジデータ変換ツール 技術文書

対象ファイル: `tool/plm-knowledge-converter.html`
形式: 単一HTMLファイル（ビルド不要、ブラウザで直接開いて動作するクライアントサイドSPA）

---

## 1. 概要

PLM（部品構成/BOM）データとシステム設計仕様データ（ともにJSON）を読み込み、
テキストベースのキーワード照合によって「設計仕様（Requirement）」と
「PLM部品（Part）」を自動的に対応付け、以下の形式で出力するツール。

- SysML v2 テキスト構文（`.sysml`）
- ナレッジグラフJSON（nodes/edges）
- Cytoscape.js によるグラフ可視化・SVGエクスポート
- Excel（詳細テーブル／システム設計データ）
- 編集済みJSON

サーバーサイド処理は一切なく、すべてブラウザ内（JavaScript）で完結する。
外部依存は CDN 経由の2ライブラリのみ。

## 2. 依存ライブラリ

| ライブラリ | バージョン | 用途 | 読み込み元 |
|---|---|---|---|
| Cytoscape.js | 3.26.0 | ナレッジグラフの描画・レイアウト・インタラクション | unpkg CDN |
| SheetJS (xlsx) | 最新 (dist/xlsx.full.min.js) | Excel(.xlsx) 出力 | jsdelivr CDN |

いずれもオフライン環境では動作しない（ローカルバンドル化されていない）。

## 3. 全体アーキテクチャ

```
[入力: PLM JSON] ─┐
                   ├─> 読み込み・パース (readJsonFile)
[入力: 設計仕様JSON]┘
                        │
                        ▼
              matchPlmParts() による照合
              （設計仕様 1件 × PLM全件 でキーワード照合）
                        │
          ┌─────────────┼─────────────┬───────────────┐
          ▼             ▼             ▼               ▼
   SysML v2テキスト   ナレッジグラフ   詳細テーブル     表形式編集
   (toSysmlText)     (Cytoscape)     (detailRows)    (editData)
```

処理はすべてイベント駆動。「読み込み・照合」ボタン押下時に一括で
各タブ用のデータを生成し、以後はメモリ上の状態（`mergedResult` 等の
グローバル変数）を各UIコンポーネントが参照・再描画する。

## 4. 入力データフォーマット

### 4.1 PLMデータ（JSON）

配列、または `{ items: [...] }` 形式。各要素（PLM部品オブジェクト）の主なキー：

| キー | 用途 |
|---|---|
| `構成機器名称` | 部品名（照合の主対象） |
| `品目コード` | 品番。`code` 一致判定に使用 |
| `3次元上の部品構成モデル名` | 3Dモデル名。`model` 一致判定に使用 |
| `レベル` | BOM階層 |
| `重量` | 部品重量 |
| `素材（MATERIAL_NO）` / `MATERIAL_NO` | 材質コード |
| `素材（MATERIAL）` / `MATERIAL` | 材質名 |

### 4.2 システム設計データ（JSON）

配列、または `{ items: [...] }` 形式。各要素（設計仕様1行）の主なキー：

| キー | 用途 |
|---|---|
| `No` | 通番。未指定時は配列インデックス+1で補完 |
| `設計仕様項目` | 仕様名（グラフのRequirementノード表示名） |
| `ベース機の設計仕様(ベース機：MAU904)` | ベース機仕様値 |
| `変更可否` | 変更可否区分（フィルタ対象） |
| `保証区分` | 保証区分 |
| `影響する仕様` | 関連仕様の説明 |
| `影響する部品` | **照合キーワード源**。改行・読点・カンマ・スラッシュ・中点で分割してキーワードリスト化 |

## 5. 照合ロジック（matchLogic）

### 5.1 データ構造

`matchLogic` オブジェクト（グローバル変数、`照合ロジック設定`タブでGUI編集可能）:

```js
{
  version: '1.0',
  minConfidence: 0.7,          // この値未満の照合は除外
  confidenceRules: [
    { method:'exact',   score:1.00, editable:false },  // 常に1.0固定
    { method:'code',    score:0.95, editable:true  },
    { method:'synonym', score:0.85, editable:true  },
    { method:'model',   score:0.80, editable:true  },
    { method:'partial', score:0.70, editable:true  }
  ],
  synonymMap: { '主枠':['フレーム','ベース'], ... }
}
```

### 5.2 マッチング処理（`matchPlmParts` / `calcConfidence`）

1. 設計仕様の「影響する部品」フィールドを正規表現
   `/\n|、|,|\/|・/g` で分割し、キーワード配列を作る。
2. PLM部品ごとに `plmText = 名称 + コード + モデル名` を作り、各キーワードとの
   信頼度スコアを `calcConfidence()` で計算し最大値を採用する。
3. 信頼度の決定順序（早い者勝ちではなく都度比較し最大値を保持）:
   - `plmText.includes(keyword)` → **1.00**（exact、固定値）
   - `keyword === 品目コード` → `code` スコア（既定 0.95）
   - `synonymMap` の base/synonym 双方がキーワード・plmText・部品名のいずれかに
     部分一致 → `synonym` スコア（既定 0.85）
   - `3次元モデル名.includes(keyword)` → `model` スコア（既定 0.80）
   - `部品名.includes(keyword) || keyword.includes(部品名)` → `partial` スコア（既定 0.70）
   - 上記いずれにも該当しなければ 0
4. 最大スコアが `minConfidence` 以上のPLM部品のみを一致結果として採用。
5. 結果は `JSON.stringify` による重複排除を経て返却される。

### 5.3 GUI編集項目

「照合ロジック設定」タブで以下を編集可能：
- 最小信頼度閾値（`logicMinConf`）
- 各 method のスコア（`exact` を除く）
- `synonymMap` の行追加・編集・削除

編集後は即座に `matchLogic` に反映されるが、既存の出力（SysML/グラフ/テーブル）
には自動反映されない。**「🔄 再照合してグラフ・テーブル更新」ボタン**を押すことで
`mergedResult.sysList` / `plmList` を元に全出力を再生成する。

ロジックは JSON でエクスポート/インポート可能（`exportLogicBtn` /
`importLogicBtn`）。インポート時は `synonymMap` と `confidenceRules`（配列）の
存在のみバリデーションし、`exact` ルールは常に `editable:false` に強制する。

## 6. 主要データ構造（実行時グローバル状態）

| 変数 | 内容 |
|---|---|
| `plmData` / `sysData` | 読み込んだ生JSON |
| `mergedResult` | 統合結果一式（`graph_name`, `graph_id`, `created_at`, `metadata`, `nodes`, `edges`, `sysml_text`, `sysList`, `plmList`）。保存済みグラフ(JSON)の読込・書出の単位でもある |
| `editData` | 「表形式表示」タブの編集用データ（`sysList` のディープコピー） |
| `detailRows` | 「詳細テーブル」タブ用のフラット化済み行データ（`buildDetailRows()` の結果） |
| `detailFiltered` | 詳細テーブルのフィルタ後に可視な行インデックスの `Set` |
| `cy` | Cytoscape インスタンス |
| `matchLogic` | 照合ロジック設定（5章参照） |

## 7. UI構成（5タブ）

### 7.1 SysML出力（`tabCode`）
`toSysmlText()` が生成したSysML v2テキストを `<textarea readonly>` に表示。
`.sysml` としてダウンロード可能。

### 7.2 表形式表示（`tabTable`）
`sysList` をそのままテーブル表示。行クリックで選択（非編集時）、
編集モードON時はセルクリックでインライン編集（Enter確定/Esc取消）。
Excel／編集済みJSONとしてダウンロード可能。「元に戻す」で `mergedResult.sysList`
から再構築。

### 7.3 ナレッジグラフ（`tabGraph`）
Cytoscape.js（`cose`レイアウト）でRequirement/Partノードと `affects` エッジを描画。
エッジの太さ・色は信頼度で変化（緑≥0.9／黄0.75〜0.9／赤<0.75）。
ノードクリックで詳細JSON（元データ）を下部に表示。SVGとして静的書き出しも可能
（`saveSvgFromGraph()` が座標を手動計算し独自にSVGを組み立てる。Cytoscapeの
実描画とは別ロジックであるため、レイアウトの見た目は一致しない）。

### 7.4 詳細テーブル（`tabDetail`）
`buildDetailRows()` で生成した集計済み1仕様1行のテーブル
（照合PLM件数・最大信頼度・照合PLM名称一覧など）。
- テキスト全列検索、変更可否セレクト、最小PLM件数、最小信頼度によるフィルタ
- 「フィルタ適用 → グラフ反映」でナレッジグラフの表示/非表示をフィルタと同期
  （`applyGraphFilter()` が `cy` のノード/エッジの `display` スタイルを切替）
- セル編集モード、Excel出力（フィルタ済みデータのみ）

### 7.5 照合ロジック設定（`tabLogic`）
5章の `matchLogic` をGUIで編集。

## 8. SysML v2 出力仕様（`toSysmlText`）

生成される `.sysml` は以下のセクション構成：

1. ファイルヘッダコメント（生成日時、件数）
2. `standard library package` — 共通属性定義（`ConfidenceScore`, `MatchMethod`）
3. `package '<グラフ名>'`
   1. **Requirement Definitions** — 設計仕様1件ごとに `requirement def`
      （`reqId`, `specValue`, `changeability`, `warrantyType`, 任意で
      `affectedSpec`, `affectedPart` 属性）
   2. **Part Definitions** — 照合されたPLM部品を品目コード基準で重複排除し
      `part def`（`itemCode`, `itemName`, 任意で `modelName`, `bom_level`,
      `weight`, `materialNo`, `material`, 固定で `dataSource="PLM"`）
   3. **System Block & Usage** — `block def PLM_DesignSystem` 内に
      全 `requirement`/`part` の usage 宣言
   4. **Traceability** — 仕様ごとに一致したPLM部品との
      `satisfy requirement ... by ...` と `dependency ... from ... to ...`
      （`confidence`, `matchMethod` 属性付き）。一致なしの仕様は
      コメントのみ出力。

識別子は `toId()` により英数字・仮名漢字以外を `_` に置換して安全化。
文字列リテラルは `toStr()` でエスケープ（`\`, `"`, 改行）。

## 9. グラフJSON（保存/読込）フォーマット

`saveGraphBtn` で保存される `mergedResult` のJSON構造:

```json
{
  "graph_name": "string",
  "graph_id": "KG-<timestamp>",
  "created_at": "ISO8601",
  "metadata": { "plmCount": 0, "sysCount": 0 },
  "nodes": [ { "id": "REQ-001", "type": "requirement", "label": "...", "data": {...} }, ... ],
  "edges": [ { "id": "REQ-001-PART-1-1", "source": "REQ-001", "target": "PART-1-1", "type": "affects", "confidence": 0.95, "matchMethod": "code" }, ... ],
  "sysml_text": "...",
  "sysList": [...],
  "plmList": [...]
}
```

「保存済みグラフ読込」でこのJSONを再読込可能。`sysList`/`plmList` を含まない
（旧形式や外部生成の）グラフJSONを読み込んだ場合、詳細テーブル・表形式編集・
再照合は機能しない（元データの再読込が必要という案内が表示される）。

## 10. 既知の制約・注意点

- **照合はO(仕様数 × PLM件数 × キーワード数)** で都度再計算される。
  グラフ描画・SysML生成・詳細テーブル生成のたびに `matchPlmParts()` を
  再実行しており、キャッシュされていない。データ件数が多い場合は
  パフォーマンス低下が想定される。
- **完全一致(exact)判定の脆さ**: `plmText.includes(keyword)` は部分文字列一致
  であるため、短いキーワード（1〜2文字等）で意図しない一致が発生しうる。
- **CDN依存**: オフライン環境では起動不可。
- **ID生成の衝突可能性**: `toId()` は非英数字を `_` に丸めるため、
  類似名の設計仕様/部品が同一識別子に衝突するケースがある
  （例: `"ABC-1"` と `"ABC 1"` は同じIDになる）。
- **XSS対策**: セル出力は `escapeHtml()` を通しているが、`detailArea.textContent`
  はテキストとして設定しているため安全。ただし `matchLogic` GUIの
  `onclick="deleteSynRow(${i})"` 等はインラインイベントハンドラで実装されており、
  グローバル関数へのエクスポート（`window.xxx`）に依存する設計になっている。
- **状態同期**: `editData`（表形式編集）と `detailRows`（詳細テーブル編集）は
  それぞれ独立したコピーであり、一方の編集は他方や `mergedResult.sysList` に
  反映されない（ダウンロード用途のみ）。
- **SVGエクスポートの座標**は独自の2カラムレイアウト固定であり、
  Cytoscape上の実際のノード位置（`cose`レイアウト結果）とは無関係。

## 11. 拡張時の主要フック（関数一覧）

| 関数 | 役割 |
|---|---|
| `readJsonFile(file)` | File→JSONのPromiseラッパー |
| `calcConfidence(keyword, plmText, plm)` | 1キーワード×1PLM部品の信頼度算出 |
| `matchPlmParts(sysItem, plmList)` | 1設計仕様×全PLM部品の照合、閾値フィルタ |
| `toSysmlText(sysList, plmList)` | SysML v2テキスト全体生成 |
| `getGraphData(sysList, plmList)` | ナレッジグラフ用 nodes/edges 生成（保存用） |
| `buildGraphElements(sysList, plmList)` | Cytoscape用要素生成（描画用、`getGraphData`とは別実装） |
| `buildDetailRows(sysList, plmList)` | 詳細テーブル用フラット行生成 |
| `renderGraph(sysList, plmList)` | Cytoscapeインスタンス初期化・描画 |
| `saveSvgFromGraph()` | 現在のグラフを独自SVGとして書き出し |
| `applyDetailFilter()` / `applyGraphFilter()` | 詳細テーブルフィルタとグラフ表示の同期 |

`getGraphData()` と `buildGraphElements()` はノードID採番ロジックが重複実装
されている点に注意（ブラッシュアップ時の統合候補）。

## 12. ブラッシュアップ候補（次ステップ用メモ）

- 照合結果のメモ化（同一 `sysList`/`plmList`/`matchLogic` に対する再計算回避）
- `getGraphData` と `buildGraphElements` の統合
- CDNライブラリのローカルバンドル化（オフライン対応）
- 大規模データ時の仮想スクロール（テーブル）
- 照合ロジックの単体テスト整備（`calcConfidence` のケース網羅）
