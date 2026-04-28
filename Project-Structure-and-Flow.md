# Project Structure and Flow

> Canonical location: GitHub Wiki
> <https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/wiki/Project-Structure-and-Flow>

## Repo Map

- `src/*.ts`: event files that mirror DevPortal tabs
- `src/api/*.ts`: typed declarations for runtime globals/payloads
- `src/libs/*`: reusable DevKit helpers
- `macro-plugin.js`, `devportal-compat-plugin.js`: compile transforms (`compat` is runtime-constraint; `macro` is optional)
- `examples/*`: focused usage examples
- `test/*`: AVA suites + fixture harness
- `script/*`: build/test command wrappers
- `dist/*`: deployment-ready output

## End-to-End Workflow

1. Write app logic in `src/*.ts`.
2. Import `@api/*` only for type-safe authoring.
3. Optionally use `@lib/*` helpers.
4. Run `pnpm build`.
5. Copy output from `dist/` into matching DevPortal tabs.

## Why Build Exists

DevPortal runtime constraints differ from normal Node/module runtimes.
Build transforms normalize local TypeScript/module code into runtime-safe tab scripts:

- remove runtime-invalid imports/exports
- inline local module dependencies where needed
- preserve behavior while matching target constraints
- optionally pre-expand compile-time wrappers for readability/size tradeoffs

## Where Outputs Go

- App tab outputs: `dist/*.js`
- Overlay template: `dist/broadcast_overlay.html`
- Helper libs: `dist/libs/*.js`

## Why Some Output Files Are Missing

Build intentionally removes empty files:

```bash
find dist/ -type f -empty -delete
```

So missing files usually mean “no runtime code for this tab,” not a failed compile.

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
