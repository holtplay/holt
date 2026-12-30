# Collaboration & Space Packages

> Meeting room policy and state, a shared whiteboard, 2D spatial indexing and area-of-interest throttling, collision geometry, and page tracing for the browser.

- Canonical URL: https://holt.js.org/realtime/collaboration/
- GitHub Source: https://github.com/botiverse-play/holt/blob/main/src/content/docs/realtime/collaboration.md

---

Five packages (`@holtjs/meeting` 0.1.0, `@holtjs/whiteboard` 0.1.0, `@holtjs/spatial` 0.1.0, `@holtjs/navigation` 0.1.0, `@holtjs/browser` 0.2.0) cover the parts of a shared, real-time space that are not media transport: who may speak in a meeting, what is on a whiteboard, which entities are near each other on a 2D map, where a body can walk, and how a page traces its own requests. They were extracted from Raft Deck and are published separately so each can be used on its own. None of them has runtime dependencies; `@holtjs/whiteboard` has one optional peer dependency (`yjs`).

All five are pre-release (0.x). Their APIs may change between versions without a deprecation period.

## @holtjs/meeting

Meeting room primitives that do not depend on a media vendor. A `FloorPolicy` decides who may publish audio, camera or screen, the server holds the meeting as a live document, and the client reconciles the page's media with that document.

```bash
pnpm add @holtjs/meeting
```

| Import Path | Purpose |
|---|---|
| `@holtjs/meeting` | The core: the `FloorPolicy` interface, `OpenMeetingPolicy` / `OPEN_MEETING_POLICY`, `StageFloorPolicy` / `STAGE_FLOOR_POLICY`, `defaultStage`, the stage defaults (`STAGE_SPEAKERS_MAX`, `STAGE_MEMBERS_MAX`, …) and shared value types (`MemberKind`, `MediaKind`, `Limits`, `MeetingStage`, `MeetingAgenda`, `TurnLogin`, `AgoraEncryption`) |
| `@holtjs/meeting/server` | The meeting as a live-document kind: `meetingKind`, `MeetingBackend`, `MeetingPub`, `MeetingOwn`, `usedOf`, `refusal`, `isTranscriber`, `agoraTranscriberUid`. Covers a listen-only audience, stage mode, agenda sync, media lease accounting and vendor failover hooks |
| `@holtjs/meeting/client` | The browser side: the adapter (`createMeetingAdapter`, `setOfficeDocs`, `ackOf`), the media reconciler (`createMeetingReconciler`, `MediaError`, `noMicError`) and the `MeetingView` / `OwnView` / `MeetingAdapter` contracts |

Requirements:

- The core entry is plain ES2022 and runs anywhere.
- `@holtjs/meeting/server` is typed structurally against the `Docs` module of `@holtjs/server`. It imports nothing from it at runtime and has no Cloudflare imports; you supply a `MeetingBackend` and register the result of `meetingKind(backend)` with your Docs host.
- `@holtjs/meeting/client` is typed structurally against `@holtjs/client/docs` in the same way. The reconciler works with `MediaStreamTrack` objects through ports you provide (`RoomAudioPort`, `VideoPort`, `SeatPort`), so it is meant for the browser.

Two policies ship with the package. Under the open policy, members, guests and visitors may publish audio, camera or screen, and agents may publish audio only. Under the stage policy, hosts may always publish, invited speakers may publish audio and camera (and screen when allowed), and everyone else joins as a listen-only audience; switching the media path during a session is locked.

## @holtjs/whiteboard

A shared whiteboard split into an element core that runs on both sides, a client sync engine, and server helpers. Free-form text in notes and text elements can be merged with Yjs; everything else works without it.

```bash
pnpm add @holtjs/whiteboard
# only for live merged text editing:
pnpm add yjs
```

| Import Path | Purpose |
|---|---|
| `@holtjs/whiteboard` | The core, no dependencies: element validation (`clean`, `cleanText`), fractional-index ordering (`zBetween`, `zValid`, `zCmp`), text diffing that does not split surrogate pairs (`textDiff`), geometry and layout (`bounds`, `boundsAll`, `freeSpot`), board discovery and proximity (`boardsOf`, `boardDist`, `canUse`, `deckBoardNear`), palettes, and protocol limits (`LIMITS`, `WB_PROTO`, `ID`, `IMAGE_ID`) |
| `@holtjs/whiteboard/client` | The optimistic sync engine (`BoardSync`, `strip`). No DOM and no `yjs` import; it accepts a structural `YTextApi` for live text |
| `@holtjs/whiteboard/client/ytext` | The Yjs `Y.Text` adapter for `BoardSync` (`newDoc`, `textOf`, `applyRemote`, `edit`, `onLocal`, `undoer`, `merge`, `anchor`, `indexOf`). Needs `yjs` |
| `@holtjs/whiteboard/server` | Re-exports everything in `server/text` and `server/images` |
| `@holtjs/whiteboard/server/text` | Stateless validation and application of Yjs text updates (`B64`, `ytBytes`, `ytNew`, `ytText`, `ytApply`, `ytEdit`). Needs `yjs` |
| `@holtjs/whiteboard/server/images` | A PNG / WebP envelope and dimension validator (`validateBoardImage`, `BoardImage`). No dependencies |

Requirements:

- `yjs` (`^13.6.0`) is an optional peer dependency. It is needed for `client/ytext`, `server/text` and therefore `server`. The core, `client` and `server/images` do not import it.
- The server helpers use no Node.js APIs. They run on Cloudflare Workers, Node.js and in browsers.

`BoardSync` applies local operations immediately and sends them with a counter; the server's order is authoritative. A remote change to a field that still has a local change in flight is held back until that change is acknowledged. With protocol 2 and the Yjs adapter present, it sends per-field changes and merges text live; otherwise it falls back to whole-element operations.

## @holtjs/spatial

2D spatial indexing for worlds with many moving entities, and the server-side helpers that decide which of them each subscriber is sent.

```bash
pnpm add @holtjs/spatial
```

| Import Path | Purpose |
|---|---|
| `@holtjs/spatial` | A uniform spatial hash in compressed-row form that allocates nothing after setup: `SpatialHashGrid`, or the functions under it (`createSpatialHashBuffers`, `rebuildSpatialHash`, `querySpatialNeighborhood`, `querySpatialRadius`, `querySpatialRect`, `accumulateSpatialSeparation`) |
| `@holtjs/spatial/server` | Area-of-interest (AOI) helpers: viewport and earshot cell culling (`cellCoord`, `bucketByCell`, `collectAoiRows`, `mergeExtraIds`, `viewRings`), a region key so subscribers with the same view share one encoded frame (`aoiRegionKey`), crowd-adaptive broadcast delay (`adaptiveRoomDelayMs`), far-frame rate throttling (`farFrameIntervalMs`), and the defaults (`SPATIAL_AOI_DEFAULTS`) |

Requirements:

- No dependencies, no DOM and no Cloudflare imports. Both entries run in browsers, Web Workers, Node.js and Cloudflare Workers.

The grid is rebuilt from two coordinate arrays (`xs`, `ys`) each tick. Queries call a visitor with entity indexes and stop when the visitor returns `true`. `accumulateSeparation` writes the push-apart vector for one entity against its neighbors into an object you pass in.

On the server, `adaptiveRoomDelayMs(peerCount)` returns `undefined` up to 40 peers (keep your own default), 100 ms above 40 and 250 ms above 100; the thresholds can be overridden.

## @holtjs/navigation

Collision and movement geometry for a tile map with a walking body: a grid collider, exact swept-box clearance, and helpers for a body that already overlaps a wall.

```bash
pnpm add @holtjs/navigation
```

| Import Path | Purpose |
|---|---|
| `@holtjs/navigation` | The grid: `BODY` (the body's feet box), `SEA_MARGIN`, `feet`, `gridCollider`. Swept-box geometry: `boxFits`, `sweepClear`, `CLEAR`. Overlap recovery: `escapeClear`, `recoveryPositions`. Planner error classes: `NavigationUnavailable`, `NavigationCancelled`, `NavigationInvalidated` |

Requirements:

- Plain JavaScript (ESM). The package ships no type declarations; a TypeScript project has to declare the module itself.
- No dependencies. The code is neutral between browser and server.

Positions are the sprite's top-left corner in tiles. `gridCollider(map)` reads the map on every call, so it keeps working after the map's rows or bounds are replaced. It returns `inMap`, `water`, `footOk`, `solid` and `boxFree`; the geometry functions take `solid` as their first argument. The package does not contain a path planner.

## @holtjs/browser

Despite the general name, this package does one thing: tracing and real-user monitoring for a page. It creates one W3C trace id per page load, adds a `traceparent` header to the page's own requests, and emits events that carry the trace id. It has no dependencies, does nothing at import, and its entry points do not throw.

```bash
pnpm add @holtjs/browser
```

| Import Path | Purpose |
|---|---|
| `@holtjs/browser` | The core: `init`, `event`, `traceId`, `newSpan`, `traceparent`, `installFetchTrace`, `route`, `firstScreen`, `page`. In its default mode, events are handed to the RUM script that the Holt platform injects into the page (`window.holtRum`) |
| `@holtjs/browser/sender` | For an app that is not hosted on Holt: its own `init` and `event`, which collect rows and send them in batches to a path on the page's own origin. Re-exports the core's `route`, `firstScreen`, `page`, `traceId`, `newSpan`, `traceparent` and `installFetchTrace`, and exports `stats` |
| `@holtjs/browser/pseudonym` | Optional module: a random per-session identifier, kept in `sessionStorage`; never set on a signed-out page |
| `@holtjs/browser/excerpt` | Optional module: a scrubbed, shortened error message for error rows (`scrub`) |
| `@holtjs/browser/device` | Optional module: device class and browser name derived from the user agent; the user agent string itself is not sent |
| `@holtjs/browser/vitals` | Optional module: LCP, INP and CLS, sent when the page is first hidden |
| `@holtjs/browser/resource` | Optional module: timing rows for static files, from Resource Timing |
| `@holtjs/browser/csp` | Optional module: Content Security Policy violations, by directive and blocked origin |
| `@holtjs/browser/console` | Optional module: counts of `console.error` and `console.warn` calls |

Requirements:

- Browser only.
- The two modes are separate entry points. A page uses either `@holtjs/browser` (Holt-hosted) or `@holtjs/browser/sender` (your own endpoint), and in sender mode only one copy of the package should be on the page.
- In sender mode you host the receiving endpoint. Batches go only to the configured same-origin path, are never retried or stored, and a failed batch is dropped and counted in `stats.dropped`.

```ts
import { init, route, firstScreen, event, stats } from "@holtjs/browser/sender";
import pseudonym from "@holtjs/browser/pseudonym";
import excerpt from "@holtjs/browser/excerpt";
import device from "@holtjs/browser/device";

init({
  endpoint: "/api/web/telemetry",   // a path on the page's own origin
  service: "myapp-web",
  version: BUILD_SHA,
  environment: "production",        // production | staging | development
  routes: ["/", "/login", "/projects/:id"],
  trace: { paths: ["/api/"] },      // same-origin requests that get traceparent
  custom: ["ws.close"],             // allow-list of custom event names
  modules: [pseudonym, excerpt, device],
});

route("/projects/:id");             // on each in-app navigation, not the first view
firstScreen();                      // when the app considers the first screen shown
event("ws.close", { code: 1006, clean: false });
stats;                              // { dropped, capped }
```

The sender's `init` also installs the fetch wrapper, so `fetch` calls to the paths under `trace.paths` carry `traceparent`. A missing or invalid `service`, `version` or `environment`, or an endpoint that is not a same-origin path, turns telemetry off rather than throwing.

## More

The package READMEs on npm: [meeting](https://www.npmjs.com/package/@holtjs/meeting), [whiteboard](https://www.npmjs.com/package/@holtjs/whiteboard), [spatial](https://www.npmjs.com/package/@holtjs/spatial), [navigation](https://www.npmjs.com/package/@holtjs/navigation), [browser](https://www.npmjs.com/package/@holtjs/browser).
