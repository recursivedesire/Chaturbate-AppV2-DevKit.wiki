# DevKit Components

> Canonical location: GitHub Wiki
> <https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/wiki/DevKit-Components>

This page is a quick map of what each part does and when to use it.

## Runtime-Mirrored App Layer

- `src/*.ts`: event tab mirrors
- `src/api/*.ts`: typed mirrors of official runtime globals/payloads

Use this layer for core app behavior.

## Helper Libraries (`src/libs/*`)

- `@lib/command_system`: command parser/builder/runtime/introspection
- `@lib/storage_kv`: KV wrappers and collection helpers
- `@lib/template_engine`: text templating helper
- `@lib/data_processing`: base64/hash utilities
- `@lib/macro`: compile-time wrappers (`VALUE`, `EMIT`)

Use these when they simplify repeated code.

## Build Components

- `devportal-compat-plugin.js`: import/export normalization + inlining for runtime compatibility
- `macro-plugin.js`: optional compile-time expansion for ergonomic authoring and smaller output in some cases

Use through scripts (`pnpm build`, `pnpm test:examples`), not manual Babel runs.

## Related Pages

- [Build Transforms](./Build-Transforms.md)
- [Official API vs DevKit](./Official-API-vs-DevKit.md)
- [Command System](./libs/Command-System.md)
