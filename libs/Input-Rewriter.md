# Input Rewriter

Small synchronous helper for raw input shortcuts and rewrites.

## Import

```ts
import {InputRewriter} from '@lib/input_rewriter';
```

## Core API

- `new InputRewriter().exact(from, to)` — exact string match
- `new InputRewriter().prefix(from, to)` — prefix match, preserves suffix
- `new InputRewriter().regex(from, to)` — regex match with capture group support
- `.rewrite(input)` — apply rules in order, first match wins

## Behavior

- first matching rule wins
- non-recursive (rewritten output is not re-scanned)
- no match returns original input unchanged

## Example

```ts
import {InputRewriter} from '@lib/input_rewriter';

const r = new InputRewriter()
    .exact('/menu', '/notice Tip menu')
    .prefix('/vip ', '/limitcam add ')
    .regex(/^\/say\s+(.+)$/, '/notice $1');

r.rewrite('/menu');       // '/notice Tip menu'
r.rewrite('/vip alice');  // '/limitcam add alice'
r.rewrite('/say hi');     // '/notice hi'
```

## Coverage

- Examples: [`examples/input_rewriter`](../../examples/input_rewriter)
- Tests: [`test/libs/input_rewriter.test.ts`](../../test/libs/input_rewriter.test.ts)
