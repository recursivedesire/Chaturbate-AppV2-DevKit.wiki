# Quickstart

> Canonical location: GitHub Wiki
> <https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/wiki/Quickstart>

## Prerequisites

- Node.js
- pnpm
- Git

## Install

```bash
git clone https://github.com/recursivedesire/Chaturbate-AppV2-DevKit.git
cd Chaturbate-AppV2-DevKit
pnpm install
```

## Validate Baseline

```bash
pnpm test
pnpm test:examples
```

## Build

```bash
pnpm build
pnpm libs
```

What these do:

- `pnpm build`: compiles tab-entry files from `src/*.ts` into `dist/`
- `pnpm libs`: compiles helper libs into `dist/libs/`

## Deploy to DevPortal (Typical Flow)

1. Run `pnpm build`.
2. Open `dist/`.
3. For each event tab in DevPortal, paste the matching file from `dist/`.
4. Paste `dist/shared_code.js` into Shared Code.

If a file is missing in `dist/`, it was empty after transform and was deleted intentionally.

## First Files to Open

- `src/app_start.ts`
- `src/callback.ts`
- `src/shared_code.ts`
- `src/api/$room.ts`
- `src/api/$user.ts`
- `src/api/$message.ts`

## Keep the Right Mental Model

Read [Web Editor Parity](./Web-Editor-Parity.md):

- runtime globals are platform-provided
- local imports are for TypeScript authoring, validation, and build tooling

Official API docs: <https://devportal.cb.dev/wiki/introduction>
