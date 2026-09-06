# Dependabot更新を24時間経過済みリリースへ統合する（2026-09）

日付: 2026-09-07  追跡: Issue #230, プルリクエスト #231

[English](consolidated-dependabot-updates-2026-09)

## 概要

Dependabotのnpm更新プルリクエストが8本（#222〜#229）同時にopenの状態だった。これらを1本ずつマージするのではなく、1本の統合プルリクエストとして取り込み、各パッケージは「公開から24時間以上経過した最新の安定版」を採用する。リポジトリのDependabot cooldownが5〜20日に設定されているため、8パッケージ中5パッケージでDependabotの提案より新しいバージョンが採用対象となる。

## 統合する理由

`src/test/suite/dependencyVersions.test.ts` は `package.json` のバージョン範囲と `package-lock.json` のインストール済みバージョンの双方を完全一致（`assert.equal`）で固定している。そのためDependabotのプルリクエストをマージすると、ベースラインを更新するまで `main` のテストが失敗する。この失敗は#221での修復として実際に発生済みである。プルリクエストのCIはpush protectionとCodeQLのみで `npm test` を実行しないため、マージ前に検出されない。検証はローカルで実施する必要がある。

統合すれば、依存関係の更新とベースラインの更新が同一コミットに入るため、`main` が壊れた状態にならない。

## 採用バージョン

| パッケージ | 変更前 | Dependabot PR | 採用 | 採用時点の経過時間 |
|---|---|---|---|---|
| @types/vscode | ^1.125.0 | #222 → ^1.134.0 | ^1.136.0 | 約97時間 |
| marked | ^18.0.10 | #223 → ^18.0.11 | ^18.0.11 | 約315時間 |
| eslint | ^10.9.0 | #224 → ^10.9.1 | ^10.10.0 | 約53時間 |
| webpack-cli | ^7.2.2 | #225 → ^7.2.3 | ^7.2.3 | 約225時間 |
| fast-uri（推移的依存） | 3.1.5 | #226 → 3.1.7 | 3.1.7 | 約105時間 |
| @typescript-eslint/parser | 8.67.0 | #227 → 8.68.0 | 8.69.0 | 約147時間 |
| @types/node | ^26.2.0 | #228 → ^26.3.0 | ^26.4.1 | 約120時間 |
| @typescript-eslint/eslint-plugin | ^8.67.0 | #229 → ^8.68.0 | ^8.69.0 | 約147時間 |
| browserslist（推移的依存） | 4.28.6 | なし | 4.28.9 | 約54時間 |

経過時間は採用時点のnpmレジストリのpublish時刻を基準に算出した。

## 設計判断

- **Dependabotの提案ではなく24時間経過済みの最新版を採用する。** Dependabotのcooldown（patch 5日・minor 10日・major 20日）により、24時間ルールを既に満たしているリリースがプルリクエストに反映されない。そのため採用バージョンはプルリクエストのブランチではなくレジストリから決定する。
- **fast-uriは3.x系に留める。** レジストリの `latest` タグは4.1.4だが、fast-uriは親パッケージの範囲に従う推移的な開発依存であるため、3.1.7（dist-tag `three`）が上限となる。
- **engines.vscodeを@types/vscodeに合わせて引き上げる。** `dependencyVersions.test.ts` は型定義が `engines.vscode` 以下であることを要求するため、`@types/vscode` 1.136.0の採用に伴い `engines.vscode` を `^1.136.0` に引き上げる。結果として拡張機能が要求するVS Codeの最小バージョンが上がる。この点は `docs/adr.md` に記録した。
- **プルリクエストのないbrowserslistも同時に更新する。** 更新後の `npm audit` が4.28.6に対してGHSA-c83g-rgw3-j3cx（high）を報告し、`npm run security:check` は `precompile` と `prepackage` のゲートであるため、ブランチをビルドするには更新が必須である。

## 実装

1. `engines.vscode` を更新したうえで、採用バージョンを個別にインストールし、`package.json` と `package-lock.json` を同時に再生成する（`@typescript-eslint/parser` は厳密ピンを維持）。
2. 推移的依存である `fast-uri` と `browserslist` をロックファイル上で更新する。
3. `src/test/suite/dependencyVersions.test.ts` の `package.json` / `package-lock.json` ベースラインを更新し、`fast-uri` のフロアを3.1.7（GHSA-5jgf-p345-68v8）に引き上げ、`browserslist` のフロア4.28.7を追加する。
4. `engines.vscode` の変更を `docs/adr.md` に記録する。
5. 統合プルリクエストをマージし、#222〜#229を統合先を明示してクローズする。

## 検証

```bash
npm ci
npm run security:check
npm run lint
npm run compile
npm test
```

`npm ci` が `allowScripts` の不整合（#221で発生した失敗モード）なく完走すること、`npm run security:check` が脆弱性0件を報告すること、mochaの全スイートが成功することを合格基準とする。
