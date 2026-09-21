# Mocha 12とVS Code型定義の依存関係更新を統合する

日付: 2026-09-21  追跡: Issue #253、置換対象プルリクエスト #251・#252

[English](dependabot-mocha-12-vscode-types)

## 概要

Dependabotプルリクエスト #251・#252を、レビュー済みの置換プルリクエスト1件へ統合する。Mochaは公開から24時間以上経過した最新の安定版である12.0.2を採用し、`@types/vscode` 1.138.0および対応するdependency overrideも更新する。アプリケーション動作は変更せず、公開互換性の変更はサポート対象のVS Code最低バージョンを1.136から1.138へ引き上げる点のみとする。

## 追跡

| 種別 | Issueまたはプルリクエスト |
|---|---|
| 追跡Issue | [Issue #253](https://github.com/kkamegawa/ContextRelay/issues/253) |
| 置換対象Dependabotプルリクエスト | [プルリクエスト #251](https://github.com/kkamegawa/ContextRelay/pull/251) |
| 置換対象Dependabotプルリクエスト | [プルリクエスト #252](https://github.com/kkamegawa/ContextRelay/pull/252) |

依存関係のみの変更であるため、サブIssueは作成しない。

## 背景

Dependabotは`@types/vscode` 1.137.0とMocha 12.0.0を個別に提案した。このリポジトリでは、依存関係を「公開から24時間以上経過した最新の安定版」へ更新し、依存関係の宣言値、lockfile値、セキュリティ上の最低バージョンを回帰テストで厳密に確認する。Mocha 12はNode.jsサポート、モジュール読み込み、コマンドライン解析、reporter、従来のentry point削除に変更があるメジャー更新でもあるため、通常のCLI経路と拡張機能のプログラム実行Mocha runnerの両方を明示的に検証する必要がある。

既存のNode.js要件`>=22.12.0`はMocha 12.0.2の要件をすでに満たしている。このリポジトリは削除された`_mocha`実行ファイルや、影響を受ける従来のCLI・reporter挙動を使用していない。

## 採用バージョン

| パッケージまたは契約 | 変更前 | 採用 |
|---|---|---|
| `mocha` | 11.8.0 | 12.0.2 |
| `@types/vscode` | 1.136.0 | 1.138.0 |
| `engines.vscode` | `^1.136.0` | `^1.138.0` |
| `serialize-javascript` override | 7.0.5 | 7.1.1 |
| `glob` override | 12.0.0 | 13.0.6 |
| `diff` override | 8.0.4 | 9.0.0 |
| `js-yaml` override | 4.3.2 | 5.4.2 |
| `engines.node` | `>=22.12.0` | 変更なし |

overrideの各バージョンはMocha 12.0.2の宣言した依存範囲内に留める。

## 設計判断

- **Dependabotの提案ではなくMocha 12.0.2を使う。** 24時間経過条件を満たす安定版であり、12.0.0以降に公開された不具合修正を含む。
- **Mochaのoverrideを明示的に維持する。** 採用バージョンはMochaの宣言範囲を満たしつつ、このリポジトリで監査済みの依存関係floorと決定的なlockfile期待値を維持する。
- **VS Code engineを型定義と同時に引き上げる。** 拡張機能は宣言したruntime floorより新しいAPIを使ってコンパイルしてはならないため、`@types/vscode` 1.138.0と`engines.vscode` `^1.138.0`を同時に更新する。
- **プログラム実行runnerの回帰テストを追加する。** 通常のMocha CLIテスト経路に加え、CommonJSへコンパイルされたdefault importからMocha 12を生成・実行できることを保証する。
- **アプリケーションコードとCI workflowは変更しない。** 変更範囲は依存関係metadata、テスト、および新しいruntime floorと依存関係の判断を説明する文書に限定する。

## 実装フェーズ

1. `main`から`fix-dependabot-pullrequest`ブランチを作成し、依存関係の宣言を更新してnpmにより`package-lock.json`を再生成する。
2. 宣言値、インストール済みバージョン、安全版floor、およびCommonJS default importによる生成・実行を対象に、依存バージョン回帰テストを更新する。
3. README、設計、テスト、E2E文書をVS Code 1.138へ合わせ、ADRに判断を、task logに完了内容を記録する。
4. クリーンな依存関係graphを確認し、build・lint・test・security・programmatic runner・packageの全検証を完了して、正確な結果を置換プルリクエストに記載する。
5. Issue #253をfixするActive・非Draftの置換プルリクエストを作成し、read-backとレビュー・check確認後にプルリクエスト #251・#252へコメントしてcloseする。

## 検証

Mocha配下の依存関係は`glob@13.0.6`、`diff@9.0.0`、`js-yaml@5.4.2`、`serialize-javascript@7.1.1`へ解決され、deprecated packageや依存競合の警告がないことを確認する。依存関係をクリーンにインストールしたうえで、次のコマンドをすべて成功させる。

```bash
npm run compile
npm run lint
npm test
npm run security:check
npm run package
```

`npm run security:check`はmoderate・high・criticalの脆弱性0件を報告する必要がある。`src/test/suite/index.ts`相当のプログラム実行経路でも全テストを成功させる。置換対象のDependabotプルリクエストをcloseする前に、置換プルリクエストの未解決レビューコメントとrequired checkの失敗がないことを確認する。
