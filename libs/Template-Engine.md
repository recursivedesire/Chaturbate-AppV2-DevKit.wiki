# Template Engine Library

A small, robust and flexible implementation of a string templating engine that simplifies the inclusion of dynamic expressions within strings. This library integrates smoothly with the Chaturbate API, providing developers with powerful tools to render strings based on runtime data.

## Features
- **Placeholder Replacement**: Supports both numeric `{0}` and named `{name}` placeholders for dynamic content injection.
- **Nested Placeholders**: Access deeply nested properties via dot-notation `{user.details.name}`.
- **Conditional Placeholders**: Utilize ternary-like syntax for logic-based rendering `{user.age ? old : young}`.
- **Default Values**: Specify fallbacks for undefined placeholders `{missingVar ?: 'Default Value'}`.
- **Recursive Templating**: Handles complex templating scenarios preventing infinite loops with a configurable depth.

## Usage

### Basic Placeholder Replacement

To replace placeholders in a string template:

```javascript
import templateEngine from 'path-to-template-engine';

const template = "Hello, {user}!";
const params = { user: "Alice" };
const result = templateEngine.render(template, params);
console.log(result); // Expected output: "Hello, Alice!"
```

### Nested Placeholders

For accessing complex nested properties:

```javascript
const template = "User: {user.name}, Age: {user.age}";
const params = { user: { name: "Bob", age: 30 } };
const result = templateEngine.render(template, params);
console.log(result); // Expected output: "User: Bob, Age: 30"
```

### Conditional Placeholders

Render content based on conditional logic:

```javascript
const template = "Status: {age>=18 ? Adult : Minor}";
const params = { age: 20 };
const result = templateEngine.render(template, params);
console.log(result); // Expected output: "Status: Adult"
```
