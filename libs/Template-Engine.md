# Template Engine

Simple string templating helper for room-facing text generation.

## Import

```ts
import {TemplateEngine} from '@lib/template_engine';
```

## Core API

- `TemplateEngine.render(template, params, depth?)`

Supported patterns:

- positional placeholders: `{0}`
- named placeholders: `{user}`
- nested lookup: `{user.name}`
- conditional fallback patterns handled by current parser

## Example

```ts
import {TemplateEngine} from '@lib/template_engine';

const text = TemplateEngine.render('Welcome {user.name}!', {
  user: {name: 'Ada'},
});
```

## Coverage

- Examples: [`examples/template_engine`](../../examples/template_engine)
- Tests: [`test/libs/template_engine.test.ts`](../../test/libs/template_engine.test.ts)
