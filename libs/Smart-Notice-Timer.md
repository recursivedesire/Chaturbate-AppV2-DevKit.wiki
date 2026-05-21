# Smart Notice Timer

Deterministic timed notice scheduling with duplicate suppression.

## Import

```ts
import {SmartNoticeTimer} from '@lib/smart_notice_timer';
```

## Core API

### Constructor

```ts
const timer = new SmartNoticeTimer({
  namespace?: string;          // default 'snt'
  slotCount?: number;          // 1-30, default 10
  defaultVisibleRows?: number; // default 10
  defaultCharsPerRow?: number; // default 45
  maxLedgerSize?: number;      // default 200
  globalCooldownSec?: number;  // default 0 (disabled)
  maxDeliveredCampaigns?: number; // default 100
  callbackLabel?: string;      // default '{namespace}:smart_notice_tick'
  callbackDelaySec?: number;   // >=1, default 1
  channelPolicies?: Record<string, ChannelPolicy>;
});
```

### Channel Configuration

Configure per-channel queue and conflict behavior:

```ts
timer.configureChannel(channel, policy);
timer.configureChannels({ channel1: policy, channel2: policy });
```

`ChannelPolicy`:

| Field | Type | Description |
|---|---|---|
| `maxPending` | number | Max queued notices per channel |
| `activeConflict` | `'wait'` \| `'cancel_active_if_higher_priority'` | Behavior when an active campaign exists |
| `pendingOverflow` | `'ignore_new'` \| `'drop_oldest'` \| `'replace_all'` \| `'replace_lower_priority'` | Behavior when queue exceeds maxPending |
| `categoryCooldownSec` | number (optional) | Per-channel cooldown between deliveries |

Default policies: `menu`, `rules`, `commands`, `socials`, `goal`, `system`, `custom`.

### Managed Notices (Queue + Campaign Delivery)

```ts
timer.enqueue(message, options?, meta?): boolean
```

Returns `false` only when `pendingOverflow: 'ignore_new'` drops the item.

`NoticeMeta`:

| Field | Type | Description |
|---|---|---|
| `channel` | string (optional) | Channel for routing, default `'custom'` |
| `priority` | number (optional) | Higher = more urgent |
| `noticeId` | string (optional) | Custom ID, auto-generated if omitted |
| `ttlSec` | number (optional) | Campaign expiry from activation |
| `params` | object \| any[] (optional) | Template rendering params |

### Immediate Unmanaged Notice

```ts
timer.sendNotice(message, options?, meta?): void
```

Sends immediately, counts in ledger and seq/rowCursor. Does not enqueue or update `deliveredCampaigns`.

`SendNoticeMeta` extends `NoticeMeta` with:

| Field | Type | Description |
|---|---|---|
| `affectCooldown` | boolean (optional) | If true, updates `lastGlobalNoticeAt` |

### Queue / Campaign Management

```ts
timer.dequeue(channel?): number     // remove pending notices (count removed)
timer.clearQueue(channel?): number  // alias for dequeue
timer.cancelActive(channel?): number // cancel active campaigns (count removed)
```

Omitting `channel` applies to all.

### State Inspection

```ts
timer.getState(): SmartNoticeState
timer.getUserState(username): SmartNoticeUserState | undefined
```

### Event Hooks (Zero-Argument)

Designed for DevKit `shared_code` pattern — read `$user` / `$message` / `$callback` internally:

```ts
timer.onAppStart();     // cancel duplicate, create repeating callback
timer.onCallback();     // runs one tick on matching callback label
timer.onUserEnter();    // touch user state + processForUser($user)
timer.onUserLeave();    // remove user state
timer.onChatMessage();  // record user message + advance ledger
```

### State Reset

```ts
timer.clear();  // removes all KV state and resets in-memory state
```

## Behavior

- **Per-channel routing:** Each enqueued notice goes to a channel queue. One active campaign per channel.
- **Slot processing:** Each tick processes one slot. Users assigned to that slot receive matching active campaign notices.
- **Duplicate suppression:** Same-category same-hash campaigns already visible to a user are not re-sent.
- **Global cooldown:** When set, gates the entire `tick()` / `processForUser()`; bypassed by `sendNotice()` (unless `affectCooldown: true`).
- **deliveredCampaigns:** Tracks per-user delivery by `campaignId`; bounded by `maxDeliveredCampaigns`.
- **Template rendering:** If `meta.params` is provided, `TemplateEngine.render(message, params)` renders before sending.

## Examples

- [`examples/smart_notice_timer`](../../examples/smart_notice_timer) — basic usage and DevKit integration

## Tests

- [`test/libs/smart_notice_timer.test.ts`](../../test/libs/smart_notice_timer.test.ts)
