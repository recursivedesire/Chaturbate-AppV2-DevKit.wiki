# DevKit Components

> Canonical location: GitHub Wiki
> <https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/wiki/DevKit-Components>

| Area | Path | Purpose |
|---|---|---|
| Event tab mirrors | `src/events/*.ts` | TypeScript mirrors of DevPortal event handler tabs |
| Broadcast overlay entries | `src/broadcast_overlay/*` | Named overlay `.ts` + `.html` pairs |
| Shortcut entries | `src/shortcut/*` | Named shortcut `.ts` files |
| API type declarations | `src/api/*.ts` | TypeScript declarations of official runtime globals and payloads |
| Helper libraries | `src/libs/*` | Reusable DevKit utilities (command system, storage, template engine, etc.) |
| Build plugins | `macro-plugin.js`, `devportal-compat-plugin.js` | Babel transforms for macro expansion and runtime compatibility |
| Test suites | `test/*` | AVA test runner suites for libraries, plugins, and integration |
| Examples | `examples/*` | Runnable TypeScript examples demonstrating library usage |
