# Align VS Code runtime floor with release typings

Date: 2026-12-19  Tracking: [Issue #341](https://github.com/kkamegawa/ContextRelay/issues/341)

[日本語](https://github.com/kkamegawa/ContextRelay/wiki/vscode-146-compatibility_ja)

## Summary

Align the VS Code runtime floor and development typings at 1.146, repair the release dependency installation, and document the compatibility change.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #341](https://github.com/kkamegawa/ContextRelay/issues/341) |
| Design | [#342](https://github.com/kkamegawa/ContextRelay/issues/342) |
| Implementation | [#339](https://github.com/kkamegawa/ContextRelay/issues/339) |
| User documentation | [#343](https://github.com/kkamegawa/ContextRelay/issues/343) |

### PR stack

| Order | Layer | Head branch | Base branch | Related issue | Depends on |
|---:|---|---|---|---|---|
| 1 | Design, ADR and test guidance | `codex/vscode-146-design` | `main` | [#342](https://github.com/kkamegawa/ContextRelay/issues/342) | — |
| 2 | Dependencies and regression tests | `codex/339-fix-release-npm-ci` | `codex/vscode-146-design` | [#339](https://github.com/kkamegawa/ContextRelay/issues/339) | #344 |
| 3 | User documentation | `codex/vscode-146-docs` | `codex/339-fix-release-npm-ci` | [#343](https://github.com/kkamegawa/ContextRelay/issues/343) | #340 |

## Background

Release installation failed because the TypeScript native compiler alias and platform packages differed in the lockfile. VSCE also rejected development typings newer than the declared VS Code runtime floor. The approved change raises the floor from 1.140 to 1.146. Clients on 1.140 through 1.145 must upgrade.

## Design

Regenerate the lockfile with npm 10 and keep `engines.vscode` at `^1.146.0` and `@types/vscode` at `~1.146.0`. Regression tests check the dependency and runtime baselines. Record the decision and alternatives in ADR 0002, update the design and test guidance, and align both READMEs.

## Implementation phases

1. Record the compatibility decision and update design and test guidance in #342.
2. Update dependencies, lockfile and regression tests and validate packaging in #339.
3. Update the English and Japanese requirements in #343.

## Verification

On Node.js 22 and npm 10, verify a clean `npm ci`, zero vulnerabilities from the audit and security check, successful compile, lint and tests, and a packaged VSIX. Check documentation links and matching English and Japanese requirements. Review the ADR and merge the PRs in stack order. A new tag on the merged commit is required to run the release workflow.
