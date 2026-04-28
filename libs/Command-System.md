# Command System

The command system provides a typed command tree, runtime execution pipeline, and optional UX/introspection helpers.

## Imports

- Full API: `@lib/command_system`
- Builder-only: `@lib/command_system/builder`
- Runtime-only: `@lib/command_system/runtime`
- Introspection-only: `@lib/command_system/introspection`
- Types: `@lib/command_system/types`

## Core Surface

Builders:

- `command(name)`
- `group(name)`
- arg/option value factories (`stringArg`, `numberArg`, `booleanArg`, `selectArg`, `arrayArg`, and option variants)

Runtime engine:

- `parse(input)`
- `validate(parsed)`
- `authorize(validated, auth?)`
- `execute(authorized)`
- `run(input, auth?)`

Optional introspection layer:

- `help`, `usage`, `list`, `complete`
- `analyze`, `executeAnalysis`

## Notes

- Legacy class API (`CommandSystem`, `Command`, `Parameter`) is removed.
- Builder output is deterministic plain data and macro-friendly.
- Authorization supports permission inheritance modes: `inherit`, `replace`, `extend`.

## Examples and Tests

- Examples: [`examples/command_system`](../../examples/command_system)
- Main tests: [`test/libs/command_system.test.ts`](../../test/libs/command_system.test.ts)
