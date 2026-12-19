# VS Code の実行時下限とリリース用型定義を揃える

日付: 2026-12-19  追跡: [Issue #341](https://github.com/kkamegawa/ContextRelay/issues/341)

[English](https://github.com/kkamegawa/ContextRelay/wiki/vscode-146-compatibility)

## 概要

VS Code の実行時下限と開発用型定義を 1.146 に揃え、リリース時の依存関係インストールを修復し、互換性の変更を文書化する。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #341](https://github.com/kkamegawa/ContextRelay/issues/341) |
| 設計 | [#342](https://github.com/kkamegawa/ContextRelay/issues/342) |
| 実装 | [#339](https://github.com/kkamegawa/ContextRelay/issues/339) |
| 利用者向け文書 | [#343](https://github.com/kkamegawa/ContextRelay/issues/343) |

### PR の依存順

| 順序 | 層 | 作業ブランチ | 基準ブランチ | 関連 Issue | 依存先 |
|---:|---|---|---|---|---|
| 1 | 設計、ADR、テスト手順 | `codex/vscode-146-design` | `main` | [#342](https://github.com/kkamegawa/ContextRelay/issues/342) | — |
| 2 | 依存関係と回帰テスト | `codex/339-fix-release-npm-ci` | `codex/vscode-146-design` | [#339](https://github.com/kkamegawa/ContextRelay/issues/339) | #344 |
| 3 | 利用者向け文書 | `codex/vscode-146-docs` | `codex/339-fix-release-npm-ci` | [#343](https://github.com/kkamegawa/ContextRelay/issues/343) | #340 |

## 背景

ロックファイル内の TypeScript ネイティブコンパイラーのエイリアスとプラットフォーム別パッケージが一致せず、リリース時のインストールが失敗した。VSCE は宣言済みの VS Code 実行時下限より新しい開発用型定義も拒否した。承認された変更で下限を 1.140 から 1.146 に引き上げる。1.140〜1.145 のクライアントは更新が必要になる。

## 設計

npm 10 でロックファイルを再生成し、`engines.vscode` を `^1.146.0`、`@types/vscode` を `~1.146.0` に揃える。回帰テストで依存関係と実行時の基準を確認する。決定と代替案を ADR 0002 に記録し、設計とテスト手順、英日 README を更新する。

## 実装フェーズ

1. #342 で互換性の決定を記録し、設計とテスト手順を更新する。
2. #339 で依存関係、ロックファイル、回帰テストを更新し、パッケージ作成を検証する。
3. #343 で英日 README の動作要件を更新する。

## 検証

Node.js 22 と npm 10 でクリーンな `npm ci`、監査とセキュリティチェックの脆弱性 0 件、コンパイル、lint、テスト、VSIX 作成の成功を確認する。文書リンクと英日要件の一致を確認する。ADR をレビューし、依存順に PR をマージする。リリースワークフローの実行には、マージ済みコミットに新しいタグが必要になる。
