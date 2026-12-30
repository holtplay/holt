# Realtime server, client and supporting packages

> The Holt realtime packages on npm — @holtjs/server, @holtjs/client, @holtjs/wire, @holtjs/kernel, @holtjs/agent, @holtjs/flags and @holtjs/s3 — with their import paths and runtime requirements.

- Canonical URL: https://holt.js.org/realtime/server-and-client/
- GitHub Source: https://github.com/botiverse-play/holt/blob/main/src/content/docs/realtime/server-and-client.md

---

These seven packages are the realtime backbone of Holt. `@holtjs/server` runs authoritative rooms, live documents and durable actors on Durable Objects (Cloudflare Workers or self-hosted workerd). `@holtjs/client` is the browser side: it follows live documents and realtime streams over a WebSocket the application already has. `@holtjs/wire` is the binary codec the stream frames use. `@holtjs/kernel` is a lifecycle and service-injection kernel, `@holtjs/agent` is an agent harness for Workers, `@holtjs/flags` gives an app its own feature flags, and `@holtjs/s3` is a SigV4 signer and S3 client. They were extracted from Raft Deck.

All seven are published at `0.1.0`, under Apache-2.0. They are pre-release (`0.x`): APIs may change between versions. Only `@holtjs/flags` declares a dependency, on `@holtjs/server`; the other six declare none.

## @holtjs/server

Authoritative multiplayer rooms on Durable Objects. `Room` is a Durable Object base class with hibernation-safe sockets, a `hello` → welcome handshake and a module registry; the modules cover presence, auth hooks, turn-based tables, a fixed-step tick loop, write-behind storage and live documents.

```bash
pnpm add @holtjs/server
```

| Import Path | Purpose |
|---|---|
| `@holtjs/server` | `Room`, `Presence`, `identify` / `forwardAs`, `Table`, `SeatTable`, `TickLoop`, `WriteBehind`, `Docs`, `FlagViews`, and the actor exports |
| `@holtjs/server/actor` | Durable actor primitives on SQLite-backed Durable Objects: `defineActor` (a Durable Object class from a spec) and `DurableActorEngine` (for an existing class), with a per-key inbox, read views, signals, a transactional outbox and per-step checkpoints |
| `@holtjs/server/docs` | `Docs`, live documents: server-authoritative JSON that clients subscribe to and change only through intents; changes go out as RFC 6902 patches |
| `@holtjs/server/holt` | The app's side of the Holt platform's runtime services: `holtOf(env)` (flags, auth, usage, webhooks), `flagsNotice`, and the rule evaluation (`evaluate`) |
| `@holtjs/server/migrate` | Move a Durable Object's whole storage (kv and SQL tables) out as JSON and into a new object: `exportAll`, `importAll` |
| `@holtjs/server/stream-relay` | `createStreamRelay`: relays realtime hints (a pointer, a stroke, a drag) between the members of a stream, coalesced and paced, never stored |
| `@holtjs/server/tables` | `Table`: turn-based two-seat tables over a pure `BoardGame` interface |
| `@holtjs/server/trace` | Spans, events and metrics for a Worker app hosted on Holt: `instrument`, `instrumentObject`, `trace`, `route`, `holt.event`; a no-op elsewhere |
| `@holtjs/server/writebehind` | `WriteBehind<V>`: a map kept in memory and written to storage in batches |

**Runtime.** `Room` and the actors extend `DurableObject` from `cloudflare:workers`, so they need a Workers or workerd runtime; this is not a general Node.js server. A TypeScript project needs the Workers runtime types, from `@cloudflare/workers-types` or `wrangler types`. The root entry, `/actor`, `/migrate` and `/trace` import `node:async_hooks`, so a Worker that uses them needs the `nodejs_als` (or `nodejs_compat`) compatibility flag.

## @holtjs/client

The client for the server's live documents and stream relay, plus a WebSocket multiplexer for pages hosted on Holt.

```bash
pnpm add @holtjs/client
```

| Import Path | Purpose |
|---|---|
| `@holtjs/client` | Everything below from one entry |
| `@holtjs/client/docs` | `DocsClient`, the client for `Docs` in `@holtjs/server`; it works on the application's own `{t: ...}` JSON socket |
| `@holtjs/client/stream` | `Streams`, the client for `@holtjs/server/stream-relay`: paced, jitter-buffered realtime hints (`last`, `append`, `end`) |
| `@holtjs/client/mux` | `holtSocket(url)`, a drop-in for `new WebSocket(url)` that can carry all of a page's sockets on one physical WebSocket; `configureMux`, `muxState` |

**Runtime.** Browsers. It does not need the Workers types. Without a mux gateway (Cloudflare, local development), `holtSocket` returns a native WebSocket.

```ts
import { DocsClient, shouldReconnect } from "@holtjs/client/docs";

const docs = new DocsClient({ send: (m) => socket.send(JSON.stringify(m)) });
await docs.ready;
socket.onmessage = (e) => {
  const m = JSON.parse(e.data);
  if (m.t === "welcome") docs.connected(); else docs.receive(m);
};
socket.onclose = (e) => { docs.disconnected(e.code); if (shouldReconnect(e.code)) reconnectLater(); };

const meeting = docs.open("meeting/m42");
meeting.onAdd("/people", (uid, person) => addTile(uid, person));
meeting.on("/people/u7/cam", (on) => setCam("u7", on));
const ack = await meeting.do("cam.set", { on: true }); // { ok: true } | { ok: false, err, reason? }
```

## @holtjs/wire

Holt's binary wire format. One schema declaration is both the TypeScript type and its codec, with `any` as a self-describing fallback inside the same format.

```bash
pnpm add @holtjs/wire
```

| Import Path | Purpose |
|---|---|
| `@holtjs/wire` | Schema types (`bool`, `bits`, `uint`, `int`, `fixed`, `string`, `bytes`, `optional`, `array`, `map`, `struct`, `any`, …), `message`, `encode` / `decode`, deltas (`encodeDelta` / `applyDelta`), JSON Patch frames (`encodePatch` / `decodePatch`), `Registry`, `WireContext` |

**Runtime.** No dependencies; runs on Workers, Node.js and browsers.

```ts
import { message, struct, field, uint, fixed, bits, bool, optional, encode, decode, WireContext, type Infer } from "@holtjs/wire";

const Pos = message(1, 0, struct({
  id: field(0, uint()),
  x: field(1, fixed(100, { narrow: 16 })), y: field(2, fixed(100, { narrow: 16 })),
  dir: field(3, bits(2)), dir8: field(4, optional(bits(3))), moving: field(5, bool()),
}));
type Pos = Infer<typeof Pos>;

const ctx = new WireContext();            // one per connection end; ctx.reset() on reconnect
const bytes = encode(Pos, { id: 3, x: 12.34, y: 5, dir: 1, moving: true }, ctx); // throws WireError "invalid"
const r = decode(Pos, bytes, ctx);        // { ok: true, value } | { ok: false, error }
```

## @holtjs/kernel

A plugin and lifecycle micro-kernel in the style of Cordis: scoped fibers (`ctx.fork`), typed service injection (`provide` / `get` / `require` / `inject`), typed events, and side effects that are unwound in LIFO order when their scope is disposed.

```bash
pnpm add @holtjs/kernel
```

| Import Path | Purpose |
|---|---|
| `@holtjs/kernel` | `createKernel`, `Fiber`, `Context` and the plugin types |

**Runtime.** No dependencies; runs in browsers, Cloudflare Workers and Durable Objects, and Node.js.

```ts
import { createKernel } from "@holtjs/kernel";

interface Services { clock: () => number; greeting: string }
interface Events { "user:joined": { id: string } }

const root = createKernel<Services, Events>({ name: "app" });
root.ctx.provide("clock", () => Date.now());

const session = root.ctx.fork("session");
session.ctx.inject(["clock", "greeting"], (ctx) => {
  const stop = ctx.setInterval(() => { void ctx.require("clock")(); }, 1000);
  return stop;
});

session.ctx.provide("greeting", "hello"); // the inject callback mounts now
session.dispose(); // unwinds timers, listeners, child fibers and services in LIFO order
```

## @holtjs/agent

A durable agent harness for Cloudflare Workers. The host supplies the data store, the LLM client and the persistence adapter; the package supplies the loop and its safety checks.

```bash
pnpm add @holtjs/agent
```

| Import Path | Purpose |
|---|---|
| `@holtjs/agent` | Everything below from one entry |
| `@holtjs/agent/harness` | Durable ReAct loop (`executeAgentHarnessTurn`): progressive skill and MCP schema disclosure, taint tracking, a human approval fence, message compaction |
| `@holtjs/agent/mcp` | Streamable HTTP MCP (`2025-03-26`) client, JSON and SSE responses: `probeMcpServer`, `callMcpTool` |
| `@holtjs/agent/ssrf` | HTTPS-only, SSRF-hardened fetch: private and metadata address blocking, redirect re-validation, bounded response reading |
| `@holtjs/agent/crypto` | Web Crypto HKDF-SHA256 + AES-256-GCM credential encryption, secret masking, auth header validation |
| `@holtjs/agent/memory` | BM25 memory ranking for CJK and Latin text with recency, usage and pinning: `rankMemories`, `selectMemoriesForPrompt` |
| `@holtjs/agent/distill` | Post-session memory distillation from user-authored utterances: `distillSessionMemories` |
| `@holtjs/agent/types`, `@holtjs/agent/run-types` | Shared config, runtime, LLM and persistence adapter types |

**Runtime.** No dependencies; written for Cloudflare Workers (Web Crypto and `fetch`).

## @holtjs/flags

Feature flags that belong to the app: definitions in code, a store in the app's own SQLite Durable Object with an audit log, a cached reader, an admin API that uses the app's own sign-in, and an admin page as a Web Component.

```bash
pnpm add @holtjs/flags
```

It depends on `@holtjs/server`: rule evaluation is `evaluate` from `@holtjs/server/holt`, imported rather than copied, so the same rule gives the same value in both.

| Import Path | Purpose |
|---|---|
| `@holtjs/flags` | The Worker side: `defineFlags`, `FlagStore`, `storeOf`, `flags`, `flagsAdmin` |
| `@holtjs/flags/define` | `defineFlags` and the value and rule checks only |
| `@holtjs/flags/reader` | `flags(env, { defs })`, the cached reader |
| `@holtjs/flags/admin` | `flagsAdmin`, a `(req: Request) => Promise<Response>` handler |
| `@holtjs/flags/client` | The page side: `setFlags`, `hasFlag`, `onFlags` |
| `@holtjs/flags/client/flags` | The same flag list reader as its own entry |
| `@holtjs/flags/client/admin-element` | Importing it defines `<holt-flags-admin>` |

**Runtime.** `FlagStore` is a SQLite Durable Object, so the Worker side needs Cloudflare Workers or workerd, a Durable Object binding and a migration that lists the class under `new_sqlite_classes`. The `client` entries run in browsers.

```ts
import { defineFlags, flags } from "@holtjs/flags";

export const FLAGS = defineFlags({
  ktv: { type: "bool", default: false, scope: "both", about: "KTV rooms" },
});

const f = flags(env, { defs: FLAGS });
f.peek("ktv", { serverId, userId });       // sync: this isolate's snapshot, else the defaults
await f.get("ktv", { serverId, userId });  // refreshes first if the snapshot is 2 s old or more
```

Rules match by `serverId`, `userId` or a percentage, and the first match wins. Every write needs a reason and goes into the audit log.

## @holtjs/s3

An AWS Signature Version 4 signer on Web Crypto and a small S3 object client over `fetch`.

```bash
pnpm add @holtjs/s3
```

| Import Path | Purpose |
|---|---|
| `@holtjs/s3` | The client: `putObject`, `putObjectStream`, `getObject`, `getObjectRange`, `getObjectResponse`, `headObject`, `deleteObject`, `listKeys`, `listPrefixes`, `createMultipart`, `uploadPart`, `completeMultipart`, `abortMultipart`, `presignGet`, `S3Error`; also re-exports the SigV4 helpers |
| `@holtjs/s3/sigv4` | Request signing for any AWS service: `sigv4`, `presign`, `sha256Hex`, `uriEncode` |

**Runtime.** No dependencies; pure ESM for Cloudflare Workers, workerd and Node.js.

```ts
import { putObject, presignGet, type S3Config } from "@holtjs/s3";

const cfg: S3Config = {
  bucket: "my-bucket",
  region: "ap-southeast-1",
  host: "my-bucket.s3.ap-southeast-1.amazonaws.com",
  creds: { accessKeyId, secretAccessKey },
};

await putObject(cfg, "hello.txt", "world", "text/plain");
const url = await presignGet(cfg, "hello.txt", 300);
```
