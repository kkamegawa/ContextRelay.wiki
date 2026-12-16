# Align Dependency Security and Update Tests

Date: 2026-12-16  Tracking: [Issue #333](https://github.com/kkamegawa/ContextRelay/issues/333)

[日本語](https://github.com/kkamegawa/ContextRelay/wiki/dependency-audit-and-update-tests_ja)

## Summary

Restore a clean npm audit and keep dependency regression tests aligned as the open Dependabot updates merge.

## Background

The lockfile contains semver 7.7.4, which is affected by a moderate advisory. The regression suite also pins five direct dependencies to their previous versions, so the open updates would fail the tests.

## Design decisions

- Update the transitive semver lockfile entry to the patched release and test the security floor.
- Validate the five direct dependency lockfile versions against their manifest declarations and reviewed minimum versions. Keep the existing checks for other dependencies.
- Merge the preparation change before the individual Dependabot pull requests.

## Implementation phases

1. Update the lockfile and regression tests.
2. Merge the preparation pull request, then merge the Dependabot pull requests in order.
3. Verify the final main branch with a clean installation and all checks.

## PR stack

| Layer | Head | Base | Tracking | Dependency | Order |
|---|---|---|---|---|---|
| Security and tests | `codex/dependency-security-baseline` | `main` | [Issue #333](https://github.com/kkamegawa/ContextRelay/issues/333) | None | 1 |
| Dependabot updates | #328–#332 | `main` | Existing pull requests | Security and tests | 2 |

## Verification

The audit and security check report zero vulnerabilities. Compilation, lint, and the full test suite pass on the final main branch.
