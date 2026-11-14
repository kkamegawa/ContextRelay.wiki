# Refresh Dependency Regression Baselines After Dependabot Updates

Date: 2026-11-14  Tracking: [Issue #308](https://github.com/kkamegawa/ContextRelay/issues/308)

[日本語](https://github.com/kkamegawa/ContextRelay/wiki/dependency-regression-baselines_ja)

## Summary

Restore the dependency regression tests after Dependabot PRs #303–#307 updated packages already present on `main`. Preserve the VS Code 1.140 runtime floor while testing the newer `@types/vscode` development baseline independently. No package declaration or lockfile change is needed.

## Tracking

| Type | Issue |
|---|---|
| Tracking issue | [Issue #308](https://github.com/kkamegawa/ContextRelay/issues/308) |

This is a single, test-and-documentation fix, so no sub-issues are needed.

## Background

At `origin/main` commit `ec0b86f2cdc817624cbd951f8185978e75a4dcd6`, `npm audit` and `npm run security:check` report zero vulnerabilities. `npm test` fails because `src/test/suite/dependencyVersions.test.ts` still expects earlier dependency declaration and lockfile versions after Dependabot PRs #303–#307 merged.

The repository declares VS Code 1.140 as its runtime floor (`engines.vscode` `^1.140.0`), while `@types/vscode` has already advanced to `^1.144.0`. Development typings may be newer than the runtime floor, provided extension code continues using APIs supported by VS Code 1.140.

## Design decisions

- Update regression expectations to match the versions already committed in `package.json` and `package-lock.json`: `marked` 18.1.3, `concurrently` 10.0.7, `eslint` 10.14.0, and `webpack-cli` 7.3.1.
- Update the `@types/vscode` development baseline to 1.144.0 independently, while retaining and explicitly checking the VS Code runtime floor at 1.140. Remove the assertion that development typings must not exceed the runtime floor.
- Update the plan note to state that `@types/vscode` may be newer than the runtime floor and that extension APIs must remain available at that floor. Append the approved change-history entry.
- Leave `package.json`, `package-lock.json`, `engines.vscode`, and application behavior unchanged.

## Implementation phases

1. Update the package declaration and lockfile expectation values in `src/test/suite/dependencyVersions.test.ts` for the merged Dependabot updates.
2. Separate the `@types/vscode` development baseline assertion from the `engines.vscode` 1.140 runtime-floor assertion.
3. Correct the runtime-floor note and append the 2026-11-14 history entry in `docs/plan.md`.
4. Install from the lockfile and run the audit, security, compile, lint, and full test checks listed below.

## Verification

Run these commands from a clean checkout of the change:

```bash
npm ci
npm audit --audit-level=moderate
npm run security:check
npm run compile
npm run lint
npm test
```

The audit and security check must report zero vulnerabilities, and compilation, lint, and the full test suite must pass. Confirm that no dependency manifest or lockfile changed and that `engines.vscode` remains `^1.140.0`.
