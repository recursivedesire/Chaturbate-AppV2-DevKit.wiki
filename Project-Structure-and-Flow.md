# Project Structure and Flow

> Canonical location: GitHub Wiki
> <https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/wiki/Project-Structure-and-Flow>

## Repo Map

- `src/events/*.ts`: event tab files that mirror DevPortal event handler tabs
- `src/broadcast_overlay/*`: named broadcast overlay entries (`.ts` + `.html` pairs) + overlay shared code
- `src/shortcut/*`: named shortcut entries
- `src/api/*.ts`: typed declarations for runtime globals/payloads
- `src/libs/*`: reusable DevKit helpers
- `macro-plugin.js`, `devportal-compat-plugin.js`: compile transforms (`compat` is runtime-constraint; `macro` is optional)
- `examples/*`: focused usage examples
- `test/*`: AVA suites + fixture harness
- `script/*`: build/test command wrappers
- `dist/`: deployment-ready output (grouped by type)

## End-to-End Workflow

1. Write app logic in `src/events/*.ts`, `src/broadcast_overlay/*.ts`, or `src/shortcut/*.ts`.
2. Import `@api/*` only for type-safe authoring.
3. Optionally use `@lib/*` helpers.
4. Run `pnpm build`.
5. Copy output from `dist/events/`, `dist/broadcast_overlay/`, and `dist/shortcut/` into matching DevPortal tabs.

## Why Build Exists

DevPortal runtime constraints differ from normal Node/module runtimes.
Build transforms normalize local TypeScript/module code into runtime-safe tab scripts:

- remove runtime-invalid imports/exports
- inline local module dependencies where needed
- preserve behavior while matching target constraints
- optionally pre-expand compile-time wrappers for readability/size tradeoffs

## Where Outputs Go

- App event tab outputs: `dist/events/*.js`
- Broadcast overlay entries: `dist/broadcast_overlay/<name>.js` + `<name>.html`
- Shortcut entries: `dist/shortcut/<name>.js`
- Helper libs: `dist/libs/*.js`

## Why Some Output Files Are Missing

Build intentionally removes empty files:

```bash
find dist/ -type f -empty -delete
```

So missing files usually mean "no runtime code for this tab," not a failed compile.

## Starter Templates

- `src/broadcast_overlay/template.ts` / `template.html` — copy and rename to create new overlays.
- `src/shortcut/template.ts` — copy and rename to create new shortcuts.

Template files are not deployed. The build script skips them.

## Overlay Entry Requirements

Every real overlay entry needs both a `.ts` and `.html` file with the same basename:

```
src/broadcast_overlay/countdown.ts  →  dist/broadcast_overlay/countdown.js
src/broadcast_overlay/countdown.html →  dist/broadcast_overlay/countdown.html
```

The build fails with a clear error if a `.ts` exists without the matching `.html`, or vice versa.

## Useful Commands

```bash
pnpm build
pnpm build:min
pnpm libs
pnpm libs:min
pnpm test
pnpm test:examples
pnpm test:plugins
```
