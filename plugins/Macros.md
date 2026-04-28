# Macro Plugin

`macro-plugin` provides compile-time wrapper transforms for DevKit TypeScript code.
It is optional and not required for runtime compatibility.

## Canonical Import

```ts
import {VALUE, EMIT} from '@lib/macro';
```

## Wrapper Behavior

- `VALUE(() => expr)`
  - evaluates thunk at compile time
  - replaces call with emitted runtime value expression
  - valid in expression contexts

- `EMIT(() => snippets)`
  - evaluates thunk at compile time
  - injects statement snippets in place
  - valid only as standalone expression statement in program/block/switch-case bodies

## Scope Rules

Compile-time thunk imports are restricted to project-local sources:

- relative (`./`, `../`)
- `@api/*`
- `@lib/*`
- `src/*`
- `test/*`

Disallowed:

- Node builtins
- external packages

## Why You Might Use It

- Keep source readable while shrinking emitted code in targeted places
- Precompute canonical-key hashing patterns at build time (for example KV key names)
- Simplify command-system authoring with compile-time DSL/code emission
- Reduce copy/paste and scroll overhead in DevPortal tabs

## Legacy Notes

- `MACRO_*` remains temporary compatibility bridge until `2026-12-31`.
- On/after `2027-01-01`, `MACRO_*` is rejected.
- `VALUE_*` and `EMIT_*` are removed and fail with migration guidance.

## Coverage

- Examples: [`examples/macro`](../../examples/macro)
- Tests: [`test/plugins/macro-plugin.test.ts`](../../test/plugins/macro-plugin.test.ts)
