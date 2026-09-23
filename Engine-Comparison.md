# Engine Comparison

Choosing a 2D physics engine for JavaScript is mostly a question of *which
trade-off you want*, not which engine is "best". This page is written by the
nape-js maintainer, so read it with that in mind — it tries to be honest about
where nape-js is the wrong choice.

> Versions as of this writing: nape-js 3.42.x · Matter.js 0.20.0 · Planck.js 1.5.0 ·
> Rapier 2D 0.20.x · Box2D-WASM 7.0.0. Check npm for current numbers.

---

## The short version

| You want… | Use |
|---|---|
| Maximum raw performance, thousands of bodies | **Rapier** (Rust/WASM) |
| The battle-tested Box2D simulation model, exact | **Planck.js** or **Box2D-WASM** |
| The largest tutorial/StackOverflow corpus | **Matter.js** |
| Fluids, deterministic replay, first-class TypeScript, rich constraint set, no WASM | **nape-js** |
| To port an existing Haxe Nape project | **nape-js** (see [[Migrating from Nape (Haxe)]]) |

---

## Feature matrix

| | nape-js | Matter.js | Planck.js | Rapier 2D | Box2D-WASM |
|---|---|---|---|---|---|
| Language | TypeScript | JavaScript | TypeScript | Rust → WASM | C++ → WASM |
| Types | Native, `strict` | `@types` community | Native | Native | Generated |
| Runtime | Pure JS | Pure JS | Pure JS | WASM | WASM |
| License | MIT | MIT | MIT | Apache-2.0 | Zlib |
| Convex polygons | ✅ | ✅ | ✅ | ✅ | ✅ |
| Circles | ✅ | ✅ | ✅ | ✅ | ✅ |
| Capsules | ✅ | ➖ | ➖ | ✅ | ✅ |
| Joint types | 8 + `UserConstraint` | 1 (constraint) | 8 | 5 | 8 |
| Continuous collision (CCD) | ✅ | ➖ | ✅ | ✅ | ✅ |
| Convex sweep / shapecast | ✅ | ➖ | ➖ | ✅ | ✅ |
| Fluid simulation (buoyancy + drag) | ✅ | ➖ | ➖ | ➖ | ➖ |
| Sleeping bodies | ✅ | ✅ | ✅ | ✅ | ✅ |
| Deterministic mode | ✅ (same platform) | ➖ | ✅ | ✅ | ✅ |
| Built-in serialization | ✅ JSON + binary | ➖ | ➖ | ✅ | ➖ |
| Built-in replay (record/scrub/play) | ✅ | ➖ | ➖ | ➖ | ➖ |
| Web Worker helper | ✅ | ➖ | ➖ | ➖ | ➖ |
| Character controller | ✅ | ➖ | ➖ | ✅ | ➖ |

✅ built in · ➖ not built in (may be achievable in user code or via a third-party add-on)

---

## Where nape-js is genuinely differentiated

**Fluid simulation.** Mark a shape `fluidEnabled` and it becomes a body of water
with density and viscosity — buoyancy and drag are solved by the engine. No
other mainstream JS 2D engine ships this. See the
[fluid-buoyancy demo](https://napejs.org/examples/fluid-buoyancy/).

**Replay as a first-class feature.** `Recorder` / `Player` record an input log
plus periodic keyframes, encode to a binary blob, and support random-access
scrubbing. Useful for ghost replays, bug reports and netcode rollback.
See the [replay guide](https://github.com/NewKrok/nape-js/blob/master/docs/guides/replay-guide.md).

**The constraint set.** Pivot, Distance, Weld, Angle, Motor, Line, Pulley,
Spring — plus `UserConstraint` for writing your own solver. Matter.js in
particular has a single generic constraint, which makes mechanisms (cranes,
pulleys, geared linkages) considerably more work.

**TypeScript without a WASM boundary.** Types are written by hand alongside the
code, not generated or contributed separately. And because it's plain JS, you
can step into the solver in a debugger, there is no `.wasm` asset to serve, no
COOP/COEP headers to configure, and no async init before your first frame.

**Helpers most engines leave to you.** `CharacterController` (slopes, coyote
time, one-way platforms, moving platforms), `buildTilemapBody` (greedy-meshed
collision from a tile grid), `fractureBody` (Voronoi shatter),
`ParticleEmitter`, `RadialGravityField`, `TriggerZone`, `createConcaveBody`.

---

## Where nape-js is the wrong choice

**You need maximum throughput.** Rapier's Rust solver compiled to WASM will beat
a pure-JS solver on large scenes. If you are simulating thousands of active
bodies and it's the bottleneck, use Rapier. nape-js is comfortable in the
hundreds-of-active-bodies range typical of a 2D game.

**Bundle size is your hard constraint.** nape-js's published main entry is
roughly **166 KB gzip** because it eagerly registers the whole engine. Matter.js
is meaningfully smaller. A slim core entry is the top roadmap item
([#154](https://github.com/NewKrok/nape-js/issues/154)) — until it lands, budget
for the full engine. (The *source* module graph is tree-shakeable; the published
`dist/` entry is not.)

**You need an existing framework plugin today.** Matter.js has a Phaser
integration in the box. nape-js ships a PixiJS v8 package
([`@newkrok/nape-pixi`](https://www.npmjs.com/package/@newkrok/nape-pixi)); a
Phaser adapter is [planned but not shipped](https://github.com/NewKrok/nape-js/issues/153).

**You need cross-platform bit-identical determinism.** nape-js is deterministic
*on the same platform* — same machine, same browser, replays and rollback work.
It is **not** bit-identical across platforms, because `Math.sin`/`Math.cos`
differ by an ULP between V8 builds. True cross-platform P2P rollback would need
fixed-point math (deferred, see the roadmap). Engines with a WASM core have an
easier time here.

**You want a big community.** Matter.js has years of tutorials, StackOverflow
answers and YouTube videos. nape-js has thorough first-party docs and 85 demos,
but if you get stuck, you are mostly talking to the maintainer — which is fast,
but it's one person.

---

## A note on the Haxe lineage

nape-js is a rewrite of Nape, whose simulation model was itself designed as a
Box2D alternative with a stronger constraint system. If you have used Nape
before, the mental model transfers exactly — see [[Migrating from Nape (Haxe)]].
The original Haxe engine's last release was 2016 and its last commit the same
year; the community's `nape-haxe4` fork last shipped in 2020. nape-js is the
actively maintained continuation.

---

## Benchmarking it yourself

Don't take a maintainer's word for performance. The repo has a benchmark suite:

```bash
git clone https://github.com/NewKrok/nape-js
cd nape-js && npm install
npm run benchmark
```

If you benchmark nape-js against another engine, be careful to match sub-steps,
iteration counts and sleeping behaviour — the defaults differ between engines
and an unmatched comparison mostly measures configuration. See the repo's
[benchmark protocol notes](https://github.com/NewKrok/nape-js/tree/master/benchmarks)
for the methodology used internally (scene randomness alone can produce 60%+
noise if you're not careful).
