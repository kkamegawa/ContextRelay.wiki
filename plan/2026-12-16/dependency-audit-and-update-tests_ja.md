# 依存関係の監査と更新テストを整合させる

日付: 2026-12-16  追跡: [Issue #333](https://github.com/kkamegawa/ContextRelay/issues/333)

[English](https://github.com/kkamegawa/ContextRelay/wiki/dependency-audit-and-update-tests)

## 概要

npm auditを解消し、Dependabot更新のマージに合わせて依存関係の回帰テストを整合させる。

## 背景

ロックファイルのsemver 7.7.4には中程度の脆弱性がある。回帰テストは5つの直接依存を以前の版に固定しており、現在の更新をマージすると失敗する。

## 設計判断

- 間接依存のsemverを修正版に更新し、安全な最低版をテストする。
- 5つの直接依存についてロックファイルとマニフェストの版を確認し、確認済みの最低版を維持する。他の依存の検証は維持する。
- 準備変更を先にマージし、その後にDependabotの各PRをマージする。

## 実装段階

1. ロックファイルと回帰テストを更新する。
2. 準備PRをマージし、DependabotのPRを順にマージする。
3. 最終的なmainでクリーンインストールと全チェックを実行する。

## PRの依存関係

| 層 | Head | Base | 追跡 | 依存 | 順序 |
|---|---|---|---|---|---|
| 監査とテスト | `codex/dependency-security-baseline` | `main` | [Issue #333](https://github.com/kkamegawa/ContextRelay/issues/333) | なし | 1 |
| Dependabot更新 | #328–#332 | `main` | 既存PR | 監査とテスト | 2 |

## 検証

監査とセキュリティチェックが脆弱性0件となり、最終的なmainでコンパイル、lint、全テストが成功する。
