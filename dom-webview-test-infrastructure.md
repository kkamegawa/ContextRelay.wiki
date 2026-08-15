# Add DOM/Webview Unit Testing Infrastructure

Date: 2026-08-15  Tracking: Issue #210, sub-issues #211, #212, #213, #214, and #215

## Summary

While fixing a `dragleave` bug found by automated review on PR #209, no regression test could be added, because this repository has **no infrastructure for testing DOM-manipulating code**. Investigation found:

- `tsconfig.test.json` explicitly excludes `src/webview/**/*` and has no `DOM` lib.
- The only webview-adjacent test (`assistantMessageFormatting.test.ts`) covers a pure string-processing module with zero DOM usage.
- `slashMenu.test.ts` exists but tests `src/slashCommandIds.ts` (an extension-host constant array), not the `SlashMenu` DOM class — that class has no coverage at all.
- `hashMenu.test.ts` doesn't exist.

This plan adds unit tests for the three DOM-manipulating webview classes that are cleanly testable via dependency injection: `src/webview/chatRenderer.ts`, `src/webview/hashMenu.ts`, and `src/webview/slashMenu.ts`.

`src/webview/main.ts` is explicitly **out of scope**. It runs `acquireVsCodeApi()`, eight `document.getElementById` calls, and nine `addEventListener` registrations all as module-load-time side effects, which makes it a poor unit-test target without a production refactor (extracting an `initWebview(deps)` factory) that is a separate design decision.

The dormant `@vscode/test-electron` Extension Host harness (`src/test/runTests.ts` / `src/test/suite/index.ts`, roughly 95% built but never wired into `npm test`) is a candidate for `main.ts` end-to-end coverage via `postMessage` round-trips, but is also out of scope here — it's slower, flakier on Windows (the existing retry logic in `runTests.ts` is evidence of that), and the webview runs in a sandboxed iframe realm, so only integration-level assertions are possible there. This is recorded as a possible future follow-up, not part of this plan.

## Design decisions

- **`happy-dom`, not `jsdom`.** Adding `jsdom` pulls in `whatwg-encoding` as a dependency, which collides with an existing blocklist assertion in `src/test/suite/dependencyVersions.test.ts` (`blockedPackages = ['node_modules/whatwg-encoding', 'node_modules/prebuild-install']`). `happy-dom` (latest `20.11.2`) does not depend on `whatwg-encoding` and has a much smaller dependency tree (9 packages vs. jsdom's ~38). Verified via scratch installs: both `jsdom` and `happy-dom` report 0 `npm audit` vulnerabilities and require no `allowScripts` entries, but only `happy-dom` avoids the blocklist collision.
- **Single `tsconfig.test.json`, not a second config.** Add `"DOM"` to `lib` (currently `["ES2020"]`) and remove `"src/webview/**/*"` from `exclude`. A separate tsconfig for DOM tests was considered but rejected — it would complicate the `compile-tests` / `pretest` scripts for no real benefit, since adding the `DOM` lib is additive and doesn't affect the existing extension-host tests (they don't reference DOM types today).
- **Fixture HTML is extracted from production, not hand-written.** Reuse the pattern already present in `chatViewProvider.test.ts` (around L225-253): call `ChatViewProvider.getHtmlForWebview()` with a stub `vscode.Webview` to get the real panel markup, then load that into happy-dom. This guarantees the test fixture can never drift from what's actually shipped.
- **Stub missing DOM APIs as needed.** If `happy-dom` doesn't implement `Element.prototype.scrollIntoView` (called by `hashMenu.ts` L157 and `slashMenu.ts` L223), inject a no-op stub from the shared test utility. Confirmed during implementation rather than assumed up front.

## Implementation

- **Phase 1 — Dependencies and build config** (#211): Add `happy-dom` to `package.json` devDependencies; update `tsconfig.test.json`'s `lib` and `exclude`; confirm `npm run security:check` reports no new findings.
- **Phase 2 — Shared DOM test utilities** (#212): New `src/test/suite/domTestUtils.ts` — a happy-dom `Window` setup/teardown helper, plus a helper that renders the real panel HTML (via `getHtmlForWebview()`) into it.
- **Phase 3 — `chatRenderer.ts` tests** (#213): New `src/test/suite/chatRenderer.test.ts`. `ChatRenderer`'s constructor takes an injected `chatArea: HTMLElement` and a `vscode` postMessage stub with no top-level side effects — the cleanest target in the webview layer. Covers message rendering (with/without `kind`, with/without `contextLabels`, rich-text detection), pinned-state sync, the streaming lifecycle (`beginAssistantStream` → `updateAssistantStream`, asserting full-text replacement rather than delta-append, since the Chat API sends cumulative text → `finalizeAssistantMessage`, including the fallback path for an unmatched stream `id`), result-card button `postMessage` calls, and `clear()` rebuilding `#welcome`.
- **Phase 4 — `hashMenu.ts` tests** (#214): New `src/test/suite/hashMenu.test.ts`. `HashMenu`'s constructor is pure property assignment — the safest target. Covers file filtering (case-insensitive, 50-item cap), `getSelectionContext` regex edge cases (quoted paths, paths with spaces, cursor position branching), keyboard navigation (ArrowUp/ArrowDown/Enter/Tab/Escape), and `applySelection` replacing only the correct token range.
- **Phase 5 — `SlashMenu` DOM tests** (#215): Extend the existing `src/test/suite/slashMenu.test.ts` with a new `suite('SlashMenu (DOM)', ...)` block, rather than creating a second confusingly-named file. Covers the constructor's immediate `SLASH_ITEMS` render, `update()` filtering and `COMBINABLE_COMMANDS` handling, and keyboard/click selection.

## Validation

```bash
npm install
npx tsc -p ./tsconfig.test.json --noEmit
npm test
npm run lint
npm run security:check
```

- All new tests pass.
- Existing `dependencyVersions.test.ts` — especially the `whatwg-encoding` blocklist assertion — is unaffected.
- No new vulnerabilities introduced by adding `happy-dom`.

## Constraints

- `src/webview/main.ts` is not refactored or unit-tested as part of this work.
- The `@vscode/test-electron` Extension Host harness is not wired up as part of this work.
