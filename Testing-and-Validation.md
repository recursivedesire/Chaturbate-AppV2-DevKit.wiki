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

## Docs and Build Safety Checks

- verify README/wiki links
- verify command snippets still match `package.json`
- if minified path changed, verify `DEVKIT_LIB_HASHES.md` is updated
