# Official API vs DevKit

> Canonical location: GitHub Wiki
> <https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/wiki/Official-API-vs-DevKit>

This page clarifies what comes from the official platform and what is added by this DevKit.

Official API docs: <https://devportal.cb.dev/wiki/introduction>

## Boundary Table

| Layer | What it is | When to use | Where it runs | Import/path form | Official link |
|---|---|---|---|---|---|
| Official runtime/API | Platform globals and event payloads (`$room`, `$user`, `$message`, `$tip`, `$kv`, etc.) | Any app behavior that executes in event handlers | DevPortal runtime VM | Web editor globals; DevKit mirrors via `@api/*` typings | <https://devportal.cb.dev/wiki/introduction> |
| DevKit typed mirror (`src/api`) | TypeScript declarations for official globals/payloads | IDE autocomplete, compile-time validation, safer refactors | Local type-check/build time | `@api/*` -> `src/api/*.ts` | <https://devportal.cb.dev/wiki/introduction> |
| DevKit event mirror (`src/events/*.ts`) | File layout that mirrors editor event tabs | Organizing app logic locally in tab-like units | Local authoring; compiled for runtime | `src/events/app_start.ts`, `src/events/callback.ts`, etc. | <https://devportal.cb.dev/wiki/introduction> |
| DevKit overlay mirror (`src/broadcast_overlay/*`) | Named broadcast overlay entries (`.ts` + `.html` pairs) | Authoring named overlay pairs locally | Local authoring; compiled for runtime | `src/broadcast_overlay/<name>.ts` | <https://devportal.cb.dev/wiki/introduction> |
| DevKit shortcut mirror (`src/shortcut/*`) | Named shortcut entries | Authoring named shortcuts locally | Local authoring; compiled for runtime | `src/shortcut/<name>.ts` | <https://devportal.cb.dev/wiki/introduction> |
| DevKit helpers (`src/libs`) | Extra reusable utilities not part of official API contract | Reduce repeated app code | Local authoring + compiled output | `@lib/command_system`, `@lib/storage_kv`, etc. | N/A |
| DevKit macro wrappers | Compile-time wrappers for static value/code generation | Build-time precomputation/emission | Build-time only | `@lib/macro` (`VALUE`, `EMIT`) | N/A |
| DevKit build transforms | Babel plugins for runtime-compat rewriting + optional macro expansion | Compile/build flow (`compat` required; `macro` optional) | Build-time only | `devportal-compat-plugin.js`, `macro-plugin.js` | N/A |
| DevKit test harness | Fixture-based local transform/runtime checks | Validating plugin/lib behavior before deployment | Local tests | `test/plugins/harness.ts`, `test/fixtures/*` | N/A |

## Practical Rule of Thumb

- If it changes behavior in live room runtime: treat it as official API behavior first.
- If it improves local typing/build/testing: treat it as DevKit tooling.
