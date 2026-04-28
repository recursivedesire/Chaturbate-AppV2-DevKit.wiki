# DevPortal Compat Plugin

`devportal-compat-plugin` rewrites local module-style code into runtime-compatible App v2 output.

Official API docs: <https://devportal.cb.dev/wiki/introduction>

## What It Does

- strips platform-provided imports (`@api/*`, sharedCode-like)
- inlines local module dependencies
- strips export syntax not used by target runtime
- resolves relative + alias paths (`@api/*`, `@lib/*`)

## Inlining Modes

- side-effect import (`import './x'`): full file inlined
- named import (`import {x} from './m'`): imported symbol + required dependencies

## Resolver Support

- `./`, `../`
- extensionless, `.ts`, `.js`
- dotted basenames
- `@api/*`, `@lib/*`

Unresolved inline targets are non-fatal and logged to stderr.

## Minified Cache Mode

When `DEVKIT_USE_MIN_LIBS=1` (used by `pnpm build:min`), compat can inject minified cached lib blobs.

Injected metadata comment includes:

- lib name
- DevKit version
- MD5 hash
- canonical source path (`src/libs/...`)

Possible compliance risk: minified output can be interpreted as obfuscation by platform terms.
Use this mode only if you accept that risk.

Verification file:
<https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/blob/main/DEVKIT_LIB_HASHES.md>

## Coverage

- Tests: [`test/plugins/compat-plugin.test.ts`](../../test/plugins/compat-plugin.test.ts)
- Harness: [`test/plugins/harness.ts`](../../test/plugins/harness.ts)
