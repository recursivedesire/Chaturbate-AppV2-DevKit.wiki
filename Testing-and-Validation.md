# Testing and Validation

> Canonical location: GitHub Wiki
> <https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/wiki/Testing-and-Validation>

## Main Commands

```bash
pnpm test
pnpm test:plugins
pnpm test:examples
```

- `pnpm test`: full AVA suite
- `pnpm test:plugins`: plugin-focused tests
- `pnpm test:examples`: example compile/runtime checks

## Test Layout

- `test/libs/*.test.ts`: helper library tests
- `test/plugins/*.test.ts`: macro/compat/integration/build-smoke tests
- `test/fixtures/*`: fixture inputs for plugin behavior
- `test/plugins/harness.ts`: shared transform/runtime test facade

## Recommended Validation Flow

1. `pnpm test`
2. `pnpm test:examples`
3. if plugin behavior changed: `pnpm test:plugins`
4. if types or imports changed:

```bash
npx tsc -p tsconfig.json --noEmit
npx tsc -p examples/tsconfig.json --noEmit
```

## Build and Layout Changes

When source layout changes:

1. Verify `pnpm build` compiles files from the correct source directories.
2. Verify output lands in the expected `dist/` subdirectories.
3. If overlay entries were added, verify the `.ts`/`.html` matching validation.
4. If new event files were added, add them to the explicit list in `script/build`.

## Manual Build Validation

The following build-layout validations are covered by manual testing (no automated tests):

- **Overlay .ts without matching .html** — build fails with: `Error: Missing broadcast overlay HTML for ...`
- **Overlay .html without matching .ts** — build fails with: `Error: Missing broadcast overlay TS for ...`
- **Template files are skipped** — `template.ts` and `template.html` are not deployed
- **Overlay shared_code is compiled** — `src/broadcast_overlay/shared_code.ts` → `dist/broadcast_overlay/shared_code.js`

To reproduce: create temporary `.ts`/`.html` files in `src/broadcast_overlay/`, run `pnpm build`, and inspect `dist/broadcast_overlay/`.

## Docs and Build Safety Checks

- verify README/wiki links
- verify command snippets still match `package.json`
- if minified path changed, verify `DEVKIT_LIB_HASHES.md` is updated
