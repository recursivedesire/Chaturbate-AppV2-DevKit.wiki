# Build Transforms

> Canonical location: GitHub Wiki
> <https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/wiki/Build-Transforms>

The default build flow can run two Babel plugins:

1. `macro-plugin`
2. `devportal-compat-plugin`

Configured in [`.babelrc`](../.babelrc).

## Why This Exists

The App v2 runtime behaves like strict tab scripts, not a regular module runtime.
`devportal-compat-plugin` handles those runtime constraints.
`macro-plugin` is optional and mainly helps with source ergonomics and output size in some patterns.

## What Each Plugin Does

### `macro-plugin`

- resolves `VALUE(() => ...)` at compile time
- expands `EMIT(() => ...)` at compile time
- removes consumed macro wrappers/imports from output
- optional: not required for runtime compatibility
- useful when you want readable source plus shorter emitted code (for example canonical key-name hashing and command DSL/code emission)

### `devportal-compat-plugin`

- strips runtime-provided imports (`@api/*`, sharedCode-like imports)
- inlines local dependencies needed for deployment constraints
- strips exports that have no meaning in target runtime
- this is the runtime-compatibility transform

## Runtime Constraint Notes

- Output must fit web-editor tab script expectations.
- Shared code often needs inlining/normalization so tab code can run standalone.
- Compat keeps local modular authoring, then rewrites for runtime compatibility.

## Build Output Layout

```
dist/
  events/           Compiled event handler tabs
  broadcast_overlay/  Compiled overlay entries (.js + .html)
  shortcut/         Compiled shortcut entries
  libs/             Compiled DevKit helper libs (via pnpm libs)
```

## Minified Lib Cache Mode (Optional)

`pnpm build:min` enables minified library cache injection (`DEVKIT_USE_MIN_LIBS=1`).

Important:

- this mode is optional
- default build path is non-minified (`pnpm build`)
- platform terms may interpret minified blobs as obfuscation

Use only if you accept that compliance risk.

See hash/source verification file:
<https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/blob/main/DEVKIT_LIB_HASHES.md>

Official API docs: <https://devportal.cb.dev/wiki/introduction>
