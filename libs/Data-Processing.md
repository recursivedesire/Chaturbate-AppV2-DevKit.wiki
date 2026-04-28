# Data Processing

Small utility module with deterministic helpers.

## Import

```ts
import {Base64, djb2Hash} from '@lib/data_processing';
```

## Exported Helpers

- `Base64.encode(input: string): string`
- `Base64.decode(input: string): string`
- `djb2Hash(input: string): string`

## Example

```ts
import {Base64, djb2Hash} from '@lib/data_processing';

const encoded = Base64.encode('hello');
const decoded = Base64.decode(encoded);
const digest = djb2Hash(decoded);
```

## Coverage

- Examples: [`examples/data_processing`](../../examples/data_processing)
- Tests: [`test/libs/data_processing.test.ts`](../../test/libs/data_processing.test.ts)
