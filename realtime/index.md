# Realtime & Collaboration Packages

> The @holtjs packages for multiplayer rooms, live documents, binary wire, turn-based games, meetings, whiteboards and spatial queries, and how they fit together.

- Canonical URL: https://holt.js.org/realtime/
- GitHub Source: https://github.com/botiverse-play/holt/blob/main/src/content/docs/realtime/index.md

---

Next to the rendering engine (`@holtjs/stage`), the asset baker (`@holtjs/craft`) and voice (`@holtjs/live`), Holt publishes the packages a multiplayer or collaborative app is built from: the server that owns shared state, the client that follows it, the wire between them, and the rules of what happens in a room. They were extracted from Raft Deck, a virtual office with spatial voice, meetings, whiteboards and games, and each one is published on its own.

All of them are TypeScript ES modules under the Apache-2.0 license. They are pre-release (`0.x`): the APIs may change between minor versions.

## The packages

### Server, client and wire

| Package | Version | What it is |
|---|---|---|
| [`@holtjs/server`](./server-and-client/#holtjsserver) | `0.1.0` | Authoritative multiplayer rooms and live documents on Durable Objects (Cloudflare, or self-hosted workerd), where AI agents can join as players |
| [`@holtjs/client`](./server-and-client/#holtjsclient) | `0.1.0` | The client side: live documents, streams and multiplexed sockets |
| [`@holtjs/wire`](./server-and-client/#holtjswire) | `0.1.0` | Binary wire codec: one schema declaration gives the TypeScript type and its codec (full frames, deltas, JSON Patch) |
| [`@holtjs/kernel`](./server-and-client/#holtjskernel) | `0.1.0` | Zero-dependency micro-kernel: scoped fibers, service injection, typed events and revertible effects |
| [`@holtjs/agent`](./server-and-client/#holtjsagent) | `0.1.0` | Agent harness for Cloudflare Workers: durable tool loop, approval fence, MCP client, memory recall |
| [`@holtjs/flags`](./server-and-client/#holtjsflags) | `0.1.0` | App-owned feature flags: definitions in code, a Durable Object store with an audit log, an admin API and Web Component |
| [`@holtjs/s3`](./server-and-client/#holtjss3) | `0.1.0` | Web Crypto AWS SigV4 signer and a small S3 client for Workers, workerd and Node |

### Games

| Package | Version | What it is |
|---|---|---|
| [`@holtjs/game`](./games/#holtjsgame) | `0.1.0` | Declarative game rules (phases, turns, moves, timers, per-seat views) run by a deterministic reducer with a seeded RNG and an action log |
| [`@holtjs/games`](./games/#holtjsgames) | `0.1.0` | Rules and bots of fourteen games: ten table games as pure functions over a JSON state, four party games as `@holtjs/game` definitions |

### Collaboration and space

| Package | Version | What it is |
|---|---|---|
| [`@holtjs/meeting`](./collaboration/#holtjsmeeting) | `0.1.0` | Meeting room floor policy, a live-document state machine for the server, and a client SDK with a media reconciler; no media vendor built in |
| [`@holtjs/whiteboard`](./collaboration/#holtjswhiteboard) | `0.1.0` | Collaborative whiteboard core, client sync engine and Yjs text adapters |
| [`@holtjs/spatial`](./collaboration/#holtjsspatial) | `0.1.0` | 2D spatial hash and neighbor separation, and server-side area-of-interest culling |
| [`@holtjs/navigation`](./collaboration/#holtjsnavigation) | `0.1.0` | Collision grid and swept-box geometry (plain JavaScript, no type declarations) |
| [`@holtjs/browser`](./collaboration/#holtjsbrowser) | `0.2.0` | A page's tracing and real-user monitoring: one trace id per page load, carried on the app's own requests |

## Installing

Each package is installed by itself:

```bash
pnpm add @holtjs/server @holtjs/client
pnpm add @holtjs/game @holtjs/games
```

Two of them depend on a sibling, which the package manager installs with them: `@holtjs/games` on `@holtjs/game`, and `@holtjs/flags` on `@holtjs/server`. `@holtjs/whiteboard` has `yjs` as an optional peer dependency, needed only for its text adapters.

## Where each one runs

- **Anywhere JavaScript runs** (browser, Workers, Node, Bun): `wire`, `kernel`, `game`, `games`, `spatial`, `navigation`, and the shared parts of `meeting` and `whiteboard`. They have no DOM and no network; the game rules and the codecs never read a clock (`GameHost` in `@holtjs/game` defaults to `Date.now` and accepts your own).
- **Cloudflare Workers or workerd**: `server` and `flags`. Their Durable Object entries import `cloudflare:workers`, so those load only there; the page for each package says which entries are free of that import. `agent` is written for Workers but needs only Web Crypto and `fetch`.
- **The browser**: `client`, `browser`, `@holtjs/meeting/client` and the `<holt-flags-admin>` element of `flags`. `@holtjs/whiteboard/client` has no DOM dependency.

## How they fit

A room is a Durable Object from `@holtjs/server` that owns the state and is the only writer. Browsers follow it with `@holtjs/client`; what travels between them is encoded by `@holtjs/wire`. What the room *is* comes from the packages above it: a game (`@holtjs/game` running rules from `@holtjs/games` or your own), a meeting (`@holtjs/meeting`), a whiteboard (`@holtjs/whiteboard`). A world people walk around in adds `@holtjs/spatial` to decide who sees and hears whom, and `@holtjs/live` for the voice itself.

None of this is required as a set. The rules in `@holtjs/games` are plain functions you can call from any server; `@holtjs/wire` encodes any schema; `@holtjs/spatial` is a data structure.
