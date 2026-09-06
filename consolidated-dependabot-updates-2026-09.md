# Consolidate Dependabot Updates on 24h-Eligible Releases (2026-09)

Date: 2026-09-07  Tracking: Issue #230, pull request #231

[日本語](consolidated-dependabot-updates-2026-09_ja)

## Summary

Eight Dependabot npm update pull requests (#222-#229) were open at once. They are landed as a single consolidated pull request instead of being merged one by one, and every package is moved to the newest stable release that has been public for more than 24 hours — which is newer than the Dependabot proposal for five of the eight packages, because the repository's Dependabot cooldown is 5-20 days.

## Why consolidate

`src/test/suite/dependencyVersions.test.ts` pins both `package.json` ranges and `package-lock.json` installed versions with exact-match assertions (`assert.equal`). Merging a Dependabot pull request therefore breaks the test suite on `main` until the baselines are realigned; this failure mode already required the repair in #221. Pull-request CI runs only push protection and CodeQL, so nothing catches it before the merge — verification has to be run locally.

Consolidating keeps the dependency bump and its baseline update in the same commit, so `main` is never left red.

## Version selection

| Package | Before | Dependabot PR | Selected | Age at selection |
|---|---|---|---|---|
| @types/vscode | ^1.125.0 | #222 -> ^1.134.0 | ^1.136.0 | ~97h |
| marked | ^18.0.10 | #223 -> ^18.0.11 | ^18.0.11 | ~315h |
| eslint | ^10.9.0 | #224 -> ^10.9.1 | ^10.10.0 | ~53h |
| webpack-cli | ^7.2.2 | #225 -> ^7.2.3 | ^7.2.3 | ~225h |
| fast-uri (transitive) | 3.1.5 | #226 -> 3.1.7 | 3.1.7 | ~105h |
| @typescript-eslint/parser | 8.67.0 | #227 -> 8.68.0 | 8.69.0 | ~147h |
| @types/node | ^26.2.0 | #228 -> ^26.3.0 | ^26.4.1 | ~120h |
| @typescript-eslint/eslint-plugin | ^8.67.0 | #229 -> ^8.68.0 | ^8.69.0 | ~147h |
| browserslist (transitive) | 4.28.6 | - | 4.28.9 | ~54h |

Ages are measured against npm registry publish timestamps at selection time.

## Design decisions

- **Newest 24h-eligible release, not the Dependabot proposal.** Dependabot's `cooldown` (5 days for patches, 10 for minors, 20 for majors) holds its pull requests behind releases that already satisfy the 24-hour policy, so the selected version is taken from the registry rather than from the pull request branch.
- **`fast-uri` stays on the 3.x line.** The registry `latest` tag is 4.1.4, but `fast-uri` is a transitive development dependency whose range is fixed by its parent, so 3.1.7 (dist-tag `three`) is the ceiling.
- **`engines.vscode` moves with `@types/vscode`.** `dependencyVersions.test.ts` requires the type definitions to stay at or below the declared engine, so adopting `@types/vscode` 1.136.0 raises `engines.vscode` to `^1.136.0` and with it the minimum supported VS Code version. Recorded in `docs/adr.md`.
- **`browserslist` joins the change although no pull request covers it.** After the refresh, `npm audit` reported GHSA-c83g-rgw3-j3cx (high) against 4.28.6, and `npm run security:check` gates `precompile` and `prepackage`, so the update is required for the branch to build.

## Implementation

1. Bump `engines.vscode`, then install each selected version so `package.json` and `package-lock.json` are regenerated together (`@typescript-eslint/parser` keeps its exact pin).
2. Advance the transitive `fast-uri` and `browserslist` entries in the lockfile.
3. Realign the `package.json` and `package-lock.json` baselines in `src/test/suite/dependencyVersions.test.ts`, raise the `fast-uri` floor to 3.1.7 (GHSA-5jgf-p345-68v8) and add a `browserslist` floor of 4.28.7.
4. Record the `engines.vscode` change in `docs/adr.md`.
5. Merge the consolidated pull request, then close #222-#229 pointing at it.

## Validation

```bash
npm ci
npm run security:check
npm run lint
npm run compile
npm test
```

`npm ci` must complete with no `allowScripts` drift (the failure mode seen in #221), `npm run security:check` must report zero vulnerabilities, and the full mocha suite must pass.
