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

## Group Default Actions

Groups can define a default action via `.run(handler)`. The handler runs only when the input resolves exactly to that group — no child command is specified.

**Precedence:** Child commands always take priority. If the input contains a valid child command token, that child's handler runs, not the group default.

**Unknown children:** An unrecognized child token produces a parse error — the group default does not act as a fallback.

```ts
const cli = buildCli(
  group('room')
    .group(
      group('menu')
        .description('Menu actions')
        .run(() => ({
          success: true,
          message: '/notice Main menu: spin, vote, special',
        }))
        .command(
          command('special')
            .run(() => ({
              success: true,
              message: '/notice Special menu action',
            })),
        ),
    ),
);

cli.run('/room menu');          // runs the group default
cli.run('/room menu special');  // runs the child command
cli.run('/room menu missing');  // unknown command, does not run default
```

The handler signature matches `CommandHandler<{}, {}>` — no args, no options. Authorization mode is inherited from the parent group.

## Notes

- Legacy class API (`CommandSystem`, `Command`, `Parameter`) is removed.
- Builder output is deterministic plain data and macro-friendly.
- Authorization supports permission inheritance modes: `inherit`, `replace`, `extend`.

## Syntax Configuration

`buildCli` accepts an optional `syntax` config for custom command syntax.

### Prefixes

Control which characters start a command:

```ts
const cli = buildCli(root, {
  syntax: {prefixes: ['/', '!', '?', '>']},
});
```

The root group name should omit the prefix (e.g. `group('cli')` not `group('/cli')`).

### Path Separators

Control which characters separate command path levels:

```ts
const cli = buildCli(root, {
  syntax: {
    prefixes: ['/'],
    pathSeparators: [' ', '.', '/'],
  },
});

// All equivalent:
cli.parse('/foo bar');
cli.parse('/foo.bar');
cli.parse('/foo/bar');
```

Only non-whitespace separators expand condensed paths. Args/option values containing
separator characters (e.g. `config.json`) are not affected because path resolution
stops once the command is found.

### Input Rewriter

Optionally wire an `InputRewriter` to transform raw input before parsing:

```ts
import {InputRewriter} from '@lib/input_rewriter';

const cli = buildCli(root, {
  syntax: {prefixes: ['/']},
  inputRewriter: new InputRewriter()
    .exact('/bar', '/foo bar')
    .exact('/hi', 'hello world'),
});
```

The rewriter lets you define aliases/shortcuts without adding native command aliases.
Rewritten input then follows the normal parse pipeline.

## Examples and Tests

- Examples: [`examples/command_system`](../../examples/command_system)
- Main tests: [`test/libs/command_system.test.ts`](../../test/libs/command_system.test.ts)
