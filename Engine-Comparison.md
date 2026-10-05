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
| Ships `llms.txt` for AI coding | ✅ | ➖ | ➖ | ➖ | ➖ |
| Live multi-renderer demo pages | ✅ 85 | ➖ | ➖ | ➖ | ➖ |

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

**AI-first documentation.** nape-js ships
[`llms.txt`](https://napejs.org/llms.txt) and
[`llms-full.txt`](https://napejs.org/llms-full.txt) — machine-readable API
digests maintained alongside the code, published *inside the npm package* and
advertised via `llms` / `llmsFull` fields in `package.json`. None of Matter.js,
Planck.js or Rapier ship anything equivalent.

This matters more than it sounds. Ask any model to write 2D physics code and it
will reach for the Box2D/Matter.js shapes it saw most during training —
`body.applyForce(...)`, `world.step()`, `Bodies.rectangle(...)`. None of those
exist in nape-js, so you get confident, plausible, non-working code. Paste
`llms-full.txt` into the context first and the model writes against the real
API instead:

```
Read https://napejs.org/llms-full.txt, then write a nape-js platformer
character using CharacterController.
```

The digests cover the full public API plus the engine's actual gotchas — the
things that cost people an afternoon, not just the signatures. They're
regenerated as part of the documented release workflow, so they track the code
rather than drifting behind it.

**85 demos, each on its own live page.** Most engines ship an examples folder —
Matter.js and Planck.js both have a good one. The difference here is the form:
every nape-js demo has a dedicated page with a full-size canvas, **three
renderers** (Canvas2D / Three.js / PixiJS) you can switch between live, the
complete source, and one-click export to CodePen or StackBlitz. They're tiered
by ambition:

| Tier | Count | What it shows |
|---|---|---|
| [Physics demos](https://napejs.org/examples/?cat=physics) | 44 | One technique each — joints, fluids, fracture, raycasting, soft body, determinism, serialization |
| [Gameplay slices](https://napejs.org/examples/?cat=game) | 20 | One mechanic each — character controller, pinball, slingshot, vehicles |
| [Complete games](https://napejs.org/games/) | 21 | Multi-system games in a single file — AI, waves, cameras, 3D rigs |

Every demo is a single self-contained file, which makes them genuinely useful
as starting points — and as context you can hand a model when you want
something similar. The demo pages also link back into the relevant cookbook and
troubleshooting sections, so a demo is an entry point into the docs rather than
a dead end.

---

## Where nape-js is the wrong choice

**You need maximum throughput.** Rapier's Rust solver compiled to WASM will beat
a pure-JS solver on large scenes. If you are simulating thousands of active
bodies and it's the bottleneck, use Rapier. nape-js is comfortable in the
hundreds-of-active-bodies range typical of a 2D game.

**Bundle size is your hard constraint.** nape-js's published main entry is
roughly **174 KB gzip** because it eagerly registers the whole engine. Matter.js
is meaningfully smaller. A slim core entry was investigated and closed as not
planned ([#154](https://github.com/NewKrok/nape-js/issues/154)), so budget for
the full engine. (The *source* module graph is tree-shakeable; the published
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

It is a rewrite rather than a transliteration, though: the original had only two
shape primitives (its `ShapeType` enum holds exactly `CIRCLE` and `POLYGON`).
`Capsule`, the character/wheel collider, is new in nape-js — as are the
deterministic mode, sub-stepping, the built-in profiler, serialization, replay,
the worker helper and the whole helper layer.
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
