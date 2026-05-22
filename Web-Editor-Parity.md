# Web Editor Parity

> Canonical location: GitHub Wiki
> <https://github.com/recursivedesire/Chaturbate-AppV2-DevKit/wiki/Web-Editor-Parity>

The goal of DevKit is parity with the official web editor model, not replacing it.

Official API docs: <https://devportal.cb.dev/wiki/introduction>

## Side-by-Side Example

Web editor style (runtime globals, no imports):

```js
if ($user.isOwner) {
  $room.sendNotice(`callback label: ${$callback.label}`);
}
```

DevKit TypeScript style (typed imports, same runtime intent):

```ts
import {$callback} from '@api/$callback';
import {$room} from '@api/$room';
import {$user} from '@api/$user';

if ($user.isOwner) {
  $room.sendNotice(`callback label: ${$callback.label}`);
}
```

## Tab Mapping (Editor -> DevKit)

| Web editor tab | DevKit file |
|---|---|
| App Start | `src/events/app_start.ts` |
| Callback | `src/events/callback.ts` |
| Chat Message | `src/events/chat_message.ts` |
| Tip Received | `src/events/tip_received.ts` |
| User Enter | `src/events/user_enter.ts` |
| Broadcast Overlay | `src/broadcast_overlay/<name>.ts` + `<name>.html` |
| Broadcast Overlay Shared Code | `src/broadcast_overlay/shared_code.ts` |
| Shortcut | `src/shortcut/<name>.ts` |
| Shared Code | `src/events/shared_code.ts` |

## Payload/Global Mapping (`@api/*`)

| Runtime family | DevKit declaration |
|---|---|
| App info/permissions | `src/api/$app.ts` |
| Callback payload/control | `src/api/$callback.ts` |
| KV store | `src/api/$kv.ts` |
| Room controls/state | `src/api/$room.ts` |
| User payload | `src/api/$user.ts` |
| Message payload/transform | `src/api/$message.ts` |
| Tip payload | `src/api/$tip.ts` |
| Limitcam controls | `src/api/$limitcam.ts` |
| Overlay bridge | `src/api/$overlay.ts` |
| Shortcut metadata | `src/api/$shortcut.ts` |

## Import/Output Note

Compat transform strips/normalizes imports/exports and inlines modules where required.
That keeps local authoring ergonomic while keeping runtime output compatible.
