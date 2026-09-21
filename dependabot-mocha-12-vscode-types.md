# Consolidate the Mocha 12 and VS Code Type Dependency Updates

Date: 2026-09-21  Tracking: Issue #253, superseded pull requests #251 and #252

[日本語](dependabot-mocha-12-vscode-types_ja)

## Summary

Consolidate Dependabot pull requests #251 and #252 into one reviewed replacement pull request. The update adopts Mocha 12.0.2, the latest stable release that has been public for more than 24 hours, together with `@types/vscode` 1.138.0 and matching dependency overrides. Application behavior does not change; the only public compatibility change is raising the minimum supported VS Code version from 1.136 to 1.138.

## Tracking

| Type | Issue or pull request |
|---|---|
| Tracking issue | [Issue #253](https://github.com/kkamegawa/ContextRelay/issues/253) |
| Superseded Dependabot pull request | [Pull request #251](https://github.com/kkamegawa/ContextRelay/pull/251) |
| Superseded Dependabot pull request | [Pull request #252](https://github.com/kkamegawa/ContextRelay/pull/252) |

No sub-issues are created for this dependency-only change.

## Background

Dependabot proposed `@types/vscode` 1.137.0 and Mocha 12.0.0 independently. The repository requires dependency updates to use the latest stable version that has been public for at least 24 hours and keeps exact dependency declarations, lockfile values, and security floors under regression tests. Mocha 12 is also a major update with changes to Node.js support, module loading, command-line parsing, reporters, and removed legacy entry points, so both the ordinary CLI path and the extension's programmatic Mocha runner need explicit verification.

The existing Node.js requirement, `>=22.12.0`, already satisfies Mocha 12.0.2. The repository does not use the removed `_mocha` executable or the affected legacy CLI and reporter behaviors.

## Selected versions

| Package or contract | Before | Selected |
|---|---|---|
| `mocha` | 11.8.0 | 12.0.2 |
| `@types/vscode` | 1.136.0 | 1.138.0 |
| `engines.vscode` | `^1.136.0` | `^1.138.0` |
| `serialize-javascript` override | 7.0.5 | 7.1.1 |
| `glob` override | 12.0.0 | 13.0.6 |
| `diff` override | 8.0.4 | 9.0.0 |
| `js-yaml` override | 4.3.2 | 5.4.2 |
| `engines.node` | `>=22.12.0` | unchanged |

The override versions remain within Mocha 12.0.2's declared dependency ranges.

## Design decisions

- **Use Mocha 12.0.2 instead of the Dependabot proposal.** It is the 24-hour-eligible stable release and includes fixes published after 12.0.0.
- **Keep the Mocha overrides explicit.** The selected versions meet Mocha's declared ranges while retaining the repository's audited dependency floors and deterministic lockfile expectations.
- **Raise the VS Code engine with the type definitions.** The extension must not compile against APIs newer than its declared runtime floor, so `@types/vscode` 1.138.0 and `engines.vscode` `^1.138.0` move together.
- **Add programmatic-runner regression coverage.** The compiled CommonJS default import must still construct and run Mocha 12, in addition to the normal Mocha CLI test route.
- **Do not change application code or CI workflows.** This change is limited to dependency metadata, tests, and the documentation needed to describe the new supported runtime floor and dependency decision.

## Implementation phases

1. Create a `fix-dependabot-pullrequest` branch from `main`, update dependency declarations, and regenerate `package-lock.json` through npm.
2. Update dependency-version regression tests for declarations, installed versions, safe-version floors, and CommonJS default-import construction and execution.
3. Align the README, design, test, and E2E documentation with VS Code 1.138; record the decision in the ADR and record completion in the task log.
4. Validate the clean dependency graph, complete all build, lint, test, security, programmatic-runner, and packaging checks, and document exact results in the replacement pull request.
5. Create an active, non-draft replacement pull request that fixes Issue #253; after read-back and review/check verification, comment on and close pull requests #251 and #252.

## Verification

The dependency graph must resolve Mocha through `glob@13.0.6`, `diff@9.0.0`, `js-yaml@5.4.2`, and `serialize-javascript@7.1.1`, with no deprecated-package or dependency-conflict warnings. A clean dependency install and the following commands must succeed:

```bash
npm run compile
npm run lint
npm test
npm run security:check
npm run package
```

`npm run security:check` must report zero moderate, high, or critical vulnerabilities. The programmatic route corresponding to `src/test/suite/index.ts` must also run the complete suite successfully. The replacement pull request must have no unresolved review comments or failed required checks before the superseded Dependabot pull requests are closed.
