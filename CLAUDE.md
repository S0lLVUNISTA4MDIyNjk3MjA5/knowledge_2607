# knowledge_2607 リポジトリ

単一HTMLファイルの業務支援ツールを `tool/` 配下に集約するリポジトリ。各ツールは
ビルド工程なしのVanilla JSで完結し、対応する仕様書を `docs/` に置く。

## 収録ツール

| ツール本体 | 仕様書 | 概要 |
|---|---|---|
| `tool/plm-knowledge-converter.html` | `docs/technical-spec.md` | PLM×システム設計データ ナレッジ変換ツール |
| `tool/pdf_json_editor.html` | `docs/pdf-json-editor-spec.md` | 仕様書JSON校正ツール |

新しいツールを追加する場合も同じ配置（`tool/<name>.html` + `docs/<name>-spec.md`）に
揃えること。

---

# 仕様書JSON校正ツール（tool/pdf_json_editor.html）

PDFから抽出した章・節構造のJSONを、元PDF風の様式で表示・校正（朱入れ）・出力する
単一HTMLツール。PDF照合、様式プロファイル、Embedding意味解析、2文書比較機能を持つ。
詳細仕様は `docs/pdf-json-editor-spec.md` を参照すること（機能・データ形式・関数一覧・
既知の制約を記載）。

## 実行方法

- ブラウザで `tool/pdf_json_editor.html` を開くだけで動作する（基本機能はオフライン）
- PDF照合・PDF生成・Embedding機能はCDNを遅延読み込みするため初回はネット接続が必要
- Embeddingのモデルキャッシュは file:// で不安定な可能性があるため、
  検証時は `python3 -m http.server` 経由での起動を推奨

## アーキテクチャ原則（変更時に必ず守ること）

1. **単一ファイル・Vanilla JS を維持する。** ビルドツール・フレームワーク・
   バンドラを導入しない。外部ライブラリはCDNからの遅延読み込みのみ
   （現状: PDF.js 3.11.174 / @huggingface/transformers@3）。
2. **様式プロファイル駆動。** 文書JSONのフィールド名を直書きしない。
   必ずアクセサ `D()` / `getSecs()` / `secContent(sec)` またはプロファイルの
   `display` 定義経由で参照する（`data.sections` 等の直接参照は禁止）。
3. **XSS対策。** ユーザーデータをDOMに出すときは必ず `escapeHtml()` または
   `renderValue()` を通す。innerHTML への生値代入は禁止。
4. **文書Bは読み取り専用。** 描画は `renderDocReadonly()` のみを使い、
   編集UI（block-tools / add-bar 等）を混入させない。
5. **オフライン方針。** 新機能でCDN依存を増やす場合は遅延読み込みとし、
   未接続時は機能単位のエラーにとどめ、他機能を巻き込まない。
6. **スキーマ準拠。** `exportJson()` の出力は常に `validate()` を通過すること。
   照合結果・Embedding等の派生情報を文書JSON本体に混ぜない（別ファイル出力）。

## テスト・検証（変更後は必ず実行）

```bash
# HTML/JS構文チェック
python3 -c "import html.parser; p=html.parser.HTMLParser(); p.feed(open('tool/pdf_json_editor.html',encoding='utf-8').read()); print('HTML OK')"
node -e "const s=require('fs').readFileSync('tool/pdf_json_editor.html','utf8').match(/<script>([\s\S]*)<\/script>/)[1]; new Function(s); console.log('JS OK')"
```

- ロジックの単体テストは「本体の `<script>` から正規表現で関数を抽出して
  node上で実行」する方式（テストコードと実装の乖離を防ぐため）。
  抽出パターン: `new RegExp('function '+name+'\\([\\s\\S]*?\\n^}','m')`
- DOMを伴うテストは `jsdom` を使用（`npm install jsdom`）
- 回帰テストの必須対象: 既定様式でのPDF→JSON生成（章/節/リスト/表/ノイズ除去）、
  `validateAgainst` の様式判別、`buildReportHtml` のエスケープ
- ブラウザ実機でしか確認できない項目（CDN読込・モデル推論・レイアウト）は
  変更報告に「未検証」と明記する

## 既知の制約（`docs/pdf-json-editor-spec.md`「制約」節に詳細）

- PDF抽出はテキスト層必須（スキャンPDF非対応・自動判定して拒否）
- 表のセル内折返し・2段組み・縦書きは誤抽出しやすい
- JSON Schema検証はサブセット（$ref / allOf 未対応）
- 様式プロファイル・Embeddingはセッション内のみ保持（永続化なし・意図的）
