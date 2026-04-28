# StorageKV

Typed wrappers around official `$kv` primitives.

Official API reference (KV object behavior): <https://devportal.cb.dev/wiki/introduction>

## Import

```ts
import {StorageKV} from '@lib/storage_kv';
```

## Main Types

- `StorageKV`: namespaced key-value wrapper
- `StorageKVIterator`: iterator adapter
- `StorageKVList`: list abstraction over KV indices
- `StorageKVMap`: map abstraction keyed by object attribute

## Common Usage

```ts
import {StorageKV} from '@lib/storage_kv';

const kv = new StorageKV('goals');
kv.set('target', 250);
const target = kv.get('target', 0);
```

List and map helpers:

```ts
const reminders = kv.list('reminders', true);
reminders.add({text: 'hydrate'});

const sessions = kv.map('sessions', 'id');
sessions.set({id: 'abc', startedAt: 1});
```

## Coverage

- Examples: [`examples/storage_kv`](../../examples/storage_kv)
- Tests: [`test/libs/storage_kv.test.ts`](../../test/libs/storage_kv.test.ts)
