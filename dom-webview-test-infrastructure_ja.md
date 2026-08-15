# webview（DOM操作コード）のユニットテスト基盤を追加する

日付: 2026-08-15 追跡: Issue #210、sub-issue #211、#212、#213、#214、#215

## 概要

`/ask` 改造PR（#209）のレビューで `src/webview/main.ts` の `dragleave` ハンドラのバグを自動レビューアーが指摘した際、修正はできたものの回帰テストを追加できなかった。理由は、このリポジトリに **DOM操作コードをテストする基盤が一切存在しない** ため。調査の結果、判明した現状:

- `tsconfig.test.json` は `src/webview/**/*` を明示的に除外し、`lib` にも `DOM` を含めていない（`ES2020` のみ）。
- 唯一の webview 関連テスト `assistantMessageFormatting.test.ts` が対象とするモジュールは純粋な文字列処理で、DOM API を一切使わない。
- `slashMenu.test.ts` という名前のテストは存在するが、実際には `webview/slashMenu.ts`（DOM操作クラス）ではなく `src/slashCommandIds.ts`（拡張ホスト側の定数配列）をテストしており、`SlashMenu` クラス自体は無テスト。
- `hashMenu.test.ts` は存在しない。

この計画では、依存性注入によって清潔にテストできる3つのDOM操作クラス — `src/webview/chatRenderer.ts` / `src/webview/hashMenu.ts` / `src/webview/slashMenu.ts` — に対するユニットテストを追加する。

`src/webview/main.ts` は明示的にスコープ外とする。このモジュールはロード時点で `acquireVsCodeApi()` 呼び出し・8個の `document.getElementById` 取得・9個の `addEventListener` 登録をすべてトップレベルの副作用として即実行しており、テスト可能な形（`initWebview(deps)` のようなファクトリ関数への切り出し）にするには本番コードのリファクタが必要になる。これは今回のテスト基盤追加とは別の設計判断である。

また、`@vscode/test-electron`（Extension Host起動によるE2Eテスト）の土台（`src/test/runTests.ts` / `src/test/suite/index.ts`）は9割方できているが `npm test` に一切配線されていない状態で見つかった。これを配線して `main.ts` を実際のwebview realm経由でE2E的に検証する案もあるが、起動が遅い・Windowsで不安定（`runTests.ts` 内に既にリトライ処理があることがその証拠）・webviewはサンドボックスされたiframe realmなのでpostMessage経由の統合テストにしかならない、という理由で今回は見送り、将来の別タスク候補として記録するに留める。

## 設計判断

- **`jsdom` ではなく `happy-dom` を採用。** `jsdom` を追加すると、その依存関係に含まれる `whatwg-encoding` が `src/test/suite/dependencyVersions.test.ts` の既存ブロックリスト（`blockedPackages = ['node_modules/whatwg-encoding', 'node_modules/prebuild-install']`）に抵触し、既存テストを壊す。`happy-dom`（最新 `20.11.2`）はこの `whatwg-encoding` を依存関係に含まず、依存ツリーも大幅に小さい（9パッケージ vs jsdomの約38パッケージ）。scratch install で検証済み: `jsdom` 単体・`happy-dom` 単体ともに `npm audit` 上は0件の脆弱性、インストールスクリプトも無し（`allowScripts` への追加エントリ不要）だが、ブロックリストとの衝突を避けられる `happy-dom` を採用する。
- **別tsconfigは新設せず、単一の `tsconfig.test.json` に追記。** `exclude` から `"src/webview/**/*"` を削除し、`lib` に `"DOM"` を追加（`["ES2020", "DOM"]`）。別tsconfig新設案も検討したが、`compile-tests` / `pretest` スクリプトが複雑化するため見送った。既存の拡張ホスト側テストはDOM型を使っていないため、型が追加で利用可能になるだけで既存コードへの影響はない。
- **フィクスチャHTMLは手書きせず本番コードから抽出する。** 既存の `chatViewProvider.test.ts`（L225-253付近）が使っている手法をそのまま流用し、`ChatViewProvider.getHtmlForWebview()` の実際の出力を happy-dom に読み込ませる。これにより本番マークアップとフィクスチャが乖離しない。
- **欠落しているDOM APIは必要に応じてスタブする。** happy-dom が `Element.prototype.scrollIntoView`（`hashMenu.ts` L157 / `slashMenu.ts` L223 が呼ぶ）を実装していない場合、共通テストユーティリティ側でno-opスタブを注入する。実装時に最初のテスト実行で有無を確認し、事前の仮定ではなく実測で判断する。

## 実装

- **Phase 1 — 依存関係とビルド設定**（#211）: `package.json` devDependencies に `happy-dom` を追加。`tsconfig.test.json` の `lib` と `exclude` を修正。`npm run security:check` で新規脆弱性が無いことを確認。
- **Phase 2 — 共通DOMテストユーティリティ**（#212）: 新規 `src/test/suite/domTestUtils.ts` — happy-dom の `Window` を生成・破棄するセットアップ/ティアダウンヘルパー、および `getHtmlForWebview()` 経由で実際のパネルHTMLを流し込むヘルパー。
- **Phase 3 — `chatRenderer.ts` のテスト**（#213）: 新規 `src/test/suite/chatRenderer.test.ts`。`ChatRenderer` はコンストラクタが `chatArea: HTMLElement` と `vscode` スタブを注入されるだけでトップレベル副作用が無く、webview層で最もテストしやすい対象。メッセージ描画（`kind` 有無、`contextLabels` 有無、リッチテキスト判定）、ピン状態同期、ストリーミング描画のライフサイクル（`beginAssistantStream` → `updateAssistantStream` で差分ではなく全文置換であることを検証 — Chat APIは累積テキストを送るため → `finalizeAssistantMessage`、対応する `id` が無い場合のフォールバックパスを含む）、結果カードのボタンクリックによる `postMessage` 呼び出し、`clear()` による `#welcome` 再構築をカバーする。
- **Phase 4 — `hashMenu.ts` のテスト**（#214）: 新規 `src/test/suite/hashMenu.test.ts`。`HashMenu` はコンストラクタが完全に副作用フリー（プロパティ代入のみ）で最も安全な対象。ファイルフィルタリング（大文字小文字無視、50件キャップ）、`getSelectionContext` の正規表現エッジケース（クォート付きパス、スペースを含むパス、カーソル位置による分岐）、キーボード操作（ArrowUp/ArrowDown/Enter/Tab/Escape）、`applySelection` が入力欄の正しいトークン範囲だけを置換することをカバーする。
- **Phase 5 — `SlashMenu` のDOMテスト**（#215）: 既存の `src/test/suite/slashMenu.test.ts` に新しい `suite('SlashMenu (DOM)', ...)` ブロックを追記する形にし、紛らわしい同名の別ファイルを作らない。コンストラクタが `SLASH_ITEMS` を即座にレンダリングすること、`update()` によるコマンド名フィルタリングと `COMBINABLE_COMMANDS` の組み合わせ判定、キーボード操作とクリックでの選択反映をカバーする。

## 検証

```bash
npm install
npx tsc -p ./tsconfig.test.json --noEmit
npm test
npm run lint
npm run security:check
```

- 新規テストがすべて成功すること。
- 既存の `dependencyVersions.test.ts`（特に `whatwg-encoding` ブロックリストのテスト）が影響を受けず成功し続けること。
- `happy-dom` 追加によって新規の脆弱性が出ないこと。

## 制約

- `src/webview/main.ts` のリファクタとテスト化は今回のスコープに含まない。
- `@vscode/test-electron` ハーネスの配線は今回のスコープに含まない。
