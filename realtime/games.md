# @holtjs/game and @holtjs/games — Game Engine and Rules

> A declarative turn and phase game engine with timers, per-seat views, seeded randomness and a replayable action log, and the rules and bots of 14 games built for it or as pure functions.

- Canonical URL: https://holt.js.org/realtime/games/
- GitHub Source: https://github.com/botiverse-play/holt/blob/main/src/content/docs/realtime/games.md

---

`@holtjs/game` (`v0.1.0`) is a game engine in TypeScript with zero dependencies: a game is declared as phases, turns, moves and timers, and a deterministic reducer runs it. `@holtjs/games` (`v0.1.0`) holds the rules and bots of 14 games, taken out of Raft Deck. Ten are pure functions over a JSON state; four are `@holtjs/game` definitions.

Both packages are pre-release (0.x). Their APIs may change between versions.

## @holtjs/game

### Installation

```bash
pnpm add @holtjs/game
```

### Concepts

- **Definition.** `defineGame<G, S>(def)` takes a `GameDef`: `name`, `version`, `minPlayers` / `maxPlayers`, `setup(ctx, setupData)` that returns the game's own state `G`, `startPhase`, `phases` and `views`. It checks that the start phase and every `next` phase named as a string exist.
- **State.** `GameState` is `{ G, core }`, plain JSON. `core` is the engine's part: the phase, the play order and the current player, the timers, the players, the RNG state and the result (`over`).
- **Phases.** A `PhaseDef` has `moves`, `onBegin` / `onEnd`, `endIf`, `next` (a name or a function), a `timeout`, and `stages` for players who act outside the turn order (`ctx.events.setActivePlayers`). A phase marked `secret` leaves who may act, and its clocks, out of the public view.
- **Turns.** A `TurnDef` has an `order`, `onBegin` / `onEnd`, `endIf` and a `timeout`. `TurnOrder.once()` gives each player one turn and then ends the phase; `TurnOrder.roundRobin()` goes round until the rules end the phase. A phase with `turn: null` has no current player.
- **Moves.** A move is `(G, ctx, args) => void | string`. It changes `G` in place (the reducer works on a copy) and ends turns, phases or the game through `ctx.events`. Returning a string refuses the move, and nothing changes. A move can be declared as `{ run, args, description, anyone, spectators }`.
- **Views.** `views.public(G, ctx)` is what everyone may see; `views.seat(G, ctx, id)` is what one player may see on top of it. The state itself holds every secret and stays on the server.
- **Timers.** Timers are part of the state, and the rules never read a clock. `timeout` on a turn or a phase sets the engine's `@turn` and `@phase` timers; when one fires, `onTimeout` runs (by default the turn or the phase ends). `ctx.timer.set(name, ms, payload)` schedules a handler listed under `timers`.
- **Randomness.** `ctx.random` (`float`, `int`, `chance`, `pick`, `shuffle`) draws from a ChaCha20 state seeded from the game's seed string and stored in `core.rng`.
- **Log and replay.** `step(def, state, action)` returns the new state and the effects the rules emitted, or `{ ok: false, reason }`. Actions are `move`, `timer`, `join`, `hold`, `back` and `leave`, each with its time `at`. The same state and action always give the same result, so `replay(def, header, log)` rebuilds a game from its header (seed, players, setup data) and its log.
- **Effects.** `ctx.emit(type, data, to?)` tells the host something that is not state. `GameHost` keeps `say` effects as a feed in the views, public or for the players named in `to`.

### Main exports

| Export | Purpose |
|---|---|
| `defineGame`, `TurnOrder`, `INVALID`, `WATCHERS` | Write a definition |
| `initState`, `step`, `replay`, `movesFor`, `viewCtx` | The reducer |
| `GameHost`, `MemoryStore` | Drives one game on a server: stores the header, state and log at every accepted action, runs timers from a deadline (`deadline()` / `onAlarm()`), holds seats, limits moves per player, builds the views (`view(id)`), and answers `mayHear` for voice |
| `GameRoomModule` | Serves games as live documents of a Holt room |
| `runGame` | A `GameHost` with a virtual clock and an in-memory store, for tests |
| `seedRng`, `randomOf` | The seeded RNG outside a game |
| `botRng`, `botSeed`, `runBotWithFallback`, `checkedBot`, `BOT_LEVELS` | Helpers for rule-based bots |

A definition may also carry a `bot` (`pick`, `fallback`, `delay`): the engine schedules a bot seat's move as a timer and plays it through the same reducer as a player's move.

### Example

A pile of counters: take one to three on your turn; whoever takes the last one wins.

```ts
import { defineGame, runGame, TurnOrder } from "@holtjs/game";

interface NimG { pile: number; secret: Record<string, number> }

const nim = defineGame<NimG, { pile?: number }>({
  name: "nim",
  version: "1",
  minPlayers: 2,
  maxPlayers: 4,
  setup: (ctx, setup) => ({
    pile: setup?.pile ?? 12 + ctx.random.int(10),
    secret: Object.fromEntries(ctx.players.map((p) => [p.id, ctx.random.int(100)])),
  }),
  startPhase: "play",
  phases: {
    play: {
      turn: { order: TurnOrder.roundRobin(), timeout: () => 30_000 },
      moves: {
        take(G, ctx, args: { n?: number }) {
          const n = Number(args.n);
          if (!(n >= 1 && n <= 3) || n > G.pile) return "bad_count"; // refused: nothing changes
          G.pile -= n;
          ctx.emit("say", { code: "took", params: { id: ctx.seat, n } });
          if (G.pile === 0) ctx.events.endGame({ winner: ctx.seat });
          else ctx.events.endTurn();
        },
      },
    },
  },
  views: {
    public: (G) => ({ pile: G.pile }),
    seat: (G, _ctx, id) => ({ secret: G.secret[id] }),
  },
});

const game = runGame(nim, {
  seed: "any string",
  players: [{ id: "ann", name: "Ann" }, { id: "bo", name: "Bo" }],
  setupData: { pile: 5 },
});

game.act("bo", "take", { n: 1 });  // { ok: false, reason: "not_your_turn" }
game.act("ann", "take", { n: 9 }); // { ok: false, reason: "bad_count" }
game.act("ann", "take", { n: 3 }); // { ok: true }
game.next();                       // the clock moves to Bo's 30 s deadline: the turn passes

const v = game.view("ann");
// v.current: "ann"; v.view: { pile: 2 }; v.me: { you: "ann", moves: ["take"], view: { secret: … }, feed: [] }

game.act("ann", "take", { n: 2 });
game.host.over;     // { winner: "ann" }
game.host.verify(); // true: the header and the log replay to the same state
```

`runGame` returns a `Runner`: `act`, `advance(ms)`, `next()`, `join`, `hold`, `back`, `leave`, `view(id)`, `effects`, `G` and the `host` itself. In production, construct a `GameHost` with your own `Store` and call `onAlarm()` when `deadline()` comes due.

## @holtjs/games

### Installation

```bash
pnpm add @holtjs/games @holtjs/game
```

`@holtjs/game` is its one dependency: the seeded randomness, the bot helpers, and what the party games are defined with.

### Entry points

Each game is an entry point of its own, so an app takes in only the games it plays.

| Import Path | Game | Exports |
|---|---|---|
| `@holtjs/games` | (shared) | Types `BoardRules`, `TableRules`, `Refusal`, `GameAction`; `reasonOf`, `refusalFrom`, `moveOf`, grid helpers |
| `@holtjs/games/gomoku` | Gomoku, freestyle or renju | `gomoku`, `GOMOKU_ACTIONS`, `SIZE`, `fiveAt` |
| `@holtjs/games/fourline` | Four in a row | `fourline`, `FOURLINE_ACTIONS`, `COLUMNS`, `ROWS` |
| `@holtjs/games/othello` | Othello | `othello`, `OTHELLO_ACTIONS`, `SIZE` |
| `@holtjs/games/chess` | Chess | `chess`, `CHESS_ACTIONS` |
| `@holtjs/games/xiangqi` | Xiangqi (Chinese chess) | `xiangqi`, `XIANGQI_ACTIONS`, `XQ_MAX_PLIES` |
| `@holtjs/games/go` | Go on 9, 13 or 19 lines | `go`, `GO_ACTIONS`, `GO_SIZES`, `KOMI`, `areaScore`, `maxPlies` |
| `@holtjs/games/mahjong` | Mahjong for four, two rule sets | `mahjong`, `MAHJONG_ACTIONS`, `RULESETS`, tile helpers |
| `@holtjs/games/doudizhu` | Doudizhu for three | `doudizhu`, `DOUDIZHU_ACTIONS`, `combos`, `beats`, `hints`, `parseCards` |
| `@holtjs/games/holdem` | No-limit Texas hold'em, two to eight | `holdem`, `HOLDEM_ACTIONS`, `rebuy`, `resetStacks`, `nextSeats`, `stakes`, `chen`, `handStrength`, `outs` |
| `@holtjs/games/mines` | Mines, two to five | `mines`, `MINES_ACTIONS`, `CARDS`, `DECK`, `goneTurn` |
| `@holtjs/games/werewolf` | Werewolf, six to twelve | `werewolfGame` (a `GameDef`), `voiceOf`, its clocks and points |
| `@holtjs/games/spy` | Undercover, three to sixteen | `defineSpy(words)`, its clocks and points |
| `@holtjs/games/pictionary` | Pictionary, two to forty | `definePictionary(words)`, `judge`, `categoryOf`, `roundsOf` |
| `@holtjs/games/mind` | Mind reader, three to ten | `defineMind(words)`, `allIn`, `organizerGone` |
| `@holtjs/games/cards` | (shared by the card games) | `shuffle`, `SUITS`, `RANKS`, poker hands ranked: `best`, `cmp`, `rankOf` |

The six board games are `BoardRules` objects (two sides, `apply(state, move)`). Mahjong, doudizhu, hold'em and mines are `TableRules` objects (numbered seats, hidden hands, `apply(state, seat, move, rand)`).

### Design rules

- **Pure functions over a JSON state.** `init` makes a state, `apply` plays a move, `result` or `live` says whether it is over, `restore` checks a saved state. Moves are strings: `"7 7"` in gomoku, `"e2e4"` in chess, `"h2e2"` in xiangqi, `"raise 60"` in hold'em.
- **Refusals are codes.** `apply` returns `null` when the move went through, or a `Refusal` such as `{ code: "E_RENJU", params: { rule: "double3" } }` and leaves the state as it was. The app words it for its reader. `reasonOf("board", refusal)` turns one into a `@holtjs/game` move reason (`"board:e_renju:rule.double3"`), and `refusalFrom` reads it back.
- **Randomness is passed in.** A board bot takes a `() => number` such as `botRng(seed)`; table games take a `(n) => number` such as `randomOf(seedRng(seed)).int`. The same seed plays the same game.
- **No DOM, no clock, no language.** Nothing in the package reads the time, touches a page or contains words to show. No bot search is limited by time: it is capped by depth and a count of positions.
- **Hidden hands stay in the state.** For a `TableRules` game, send a player only `view(state, seat)` (`-1` for a watcher).
- **Actions for agents.** `GOMOKU_ACTIONS` and the like list the moves as named actions with typed arguments; `moveOf(action, args)` makes the move string.

Known limits: chess has no threefold-repetition rule (the 50-move rule ends such a game) and xiangqi has no repetition or perpetual-check rule (a draw after `XQ_MAX_PLIES`, 300 moves). Go has simple ko only and is scored as it stands after `maxPlies(size)` moves. The party games have no bots.

### A board game

```ts
import { botRng, runBotWithFallback } from "@holtjs/game";
import { gomoku } from "@holtjs/games/gomoku";

const s = gomoku.init({ renju: true });
gomoku.apply(s, "7 7"); // null: played, `s` is changed
gomoku.apply(s, "7 7"); // { code: "E_OCCUPIED" }: `s` is as it was
gomoku.toMove(s);       // 2

const rand = botRng(7);
while (!gomoku.result(s)) {
  const moved = runBotWithFallback(
    () => gomoku.bot(s, "normal", rand),
    (move) => gomoku.apply(s, move)?.code ?? null,
    () => gomoku.legalMoves(s),
  );
  if (!moved) break; // black under renju, with every empty point forbidden
}
console.log(gomoku.ascii(s).join("\n"), gomoku.result(s)); // { winner, reason, line }
```

A bot's move goes through `runBotWithFallback` because the rules may still refuse it; the fallback is the list of legal moves.

### A game that takes its words from the app

Undercover, pictionary and mind reader need word lists, and the package has none. The app passes them in, and gets a `GameDef` back.

```ts
import { runGame } from "@holtjs/game";
import { defineSpy } from "@holtjs/games/spy";

const spy = defineSpy({
  // the word pairs for the language asked for, and the language they are in
  bank: () => ({ lang: "en", pairs: [["tea", "coffee"], ["cat", "dog"]] }),
  // does a description give the word away?
  hasWord: (text, word) => text.toLowerCase().includes(word),
});

const players = ["Ann", "Bo", "Cy", "Di"].map((name) => ({ id: name.toLowerCase(), name }));
const game = runGame(spy, { seed: "any string", players });

const speaker = game.view(null).current as string; // whose turn it is to describe
game.view(speaker).me; // { you, moves: ["say"], view: { word, alive, voted }, feed }

const word = game.G.words[speaker]; // the state: server side only
game.act(speaker, "say", { text: `It is a ${word}` });          // { ok: false, reason: "word" }
game.act(speaker, "say", { text: "You can keep one at home" }); // { ok: true }
```

A seat view carries the player's own word and nobody else's, and does not say whether that player is the undercover. `definePictionary({ words, categories, fold })` works the same way: `fold` makes a guess and a word comparable (case, spaces, punctuation). The strokes of a drawing are not part of the game; the app sends them its own way.

The lines these games emit are `say` effects with a code and params for the app to word, and a finished game emits a `record` effect. A refused move's `reason` is a short code such as `word`, `bad_target` or `empty`, next to the engine's own (`not_your_turn`, `not_now`, `over`).
