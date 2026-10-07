# FAQ

---

## About the project

### Is this the same as the original Nape?

Yes — it's a rewrite of [Nape](https://github.com/deltaluca/nape), Luca
Deltodesco's Haxe engine, in pure TypeScript. The simulation model, class names
and semantics were preserved deliberately. See
[[Migrating from Nape (Haxe)]].

### Is the original Nape dead?

The Haxe engine's last release was 2016, and its last commit that same year. The
community's Haxe 4 fork, `nape-haxe4`, last shipped in 2020. nape-js is the
actively maintained continuation.

### Is nape-js production ready?

It's used in shipped games (see the
[showcase](https://napejs.org/showcase/)), carries thousands of tests at ~96%
statement coverage (enforced in CI), and has an automated per-package release pipeline. It is
maintained by one person in their own time — factor that into your risk
assessment, and note that it's MIT licensed, so you can fork it if that
calculation ever changes.

### Who maintains it, and how is it funded?

[@NewKrok](https://github.com/NewKrok) (Istvan Krisztian Somoracz), unpaid, in
his own time. [GitHub Sponsors](https://github.com/sponsors/NewKrok) and
[Ko-fi](https://ko-fi.com/newkrok) exist if it saves you time. Starring the repo
and filing good bug reports genuinely help too.

### Should I use this or Matter.js / Planck / Rapier?

Depends on what you're optimising for — see [[Engine Comparison]], which is
explicit about where nape-js is the wrong choice.

---

## Setup

### Does it work in Node.js? In a browser? With TypeScript? With CommonJS?

All of them. Node ≥ 18, every modern browser, ESM and CJS builds with separate
type declarations, zero runtime dependencies, no DOM access, no WASM, no build
step, no async init.

### Do I need a bundler?

No. It's plain ES modules — you can load it from a CDN in a `<script type="module">`
and it works. A bundler is convenient, not required.

### Why is my import erroring with a missing internal function?

Almost certainly because you imported `/serialization` or `/replay` without
importing the package root first. Those entry points deliberately don't
bootstrap the engine:

```typescript
import "@newkrok/nape-js";                                    // ← required
import { spaceToJSON } from "@newkrok/nape-js/serialization";
```

### What's this "Multiple instances of @newkrok/nape-js" warning?

Two copies of the engine loaded into one page — usually mixed ESM/CJS builds, a
bundler duplicating the dependency, or two different cache-busting URLs. Two
copies means two class registries and objects from one won't work with the
other. Treat it as an error, not a warning.

### How big is it?

About 174 KB gzip for the published main entry, which always includes the full
engine. A slim core entry was investigated and closed as not planned
([#154](https://github.com/NewKrok/nape-js/issues/154)). If bundle size is a
hard constraint, see [[Engine Comparison]].

---

## Using the engine

### Why won't my object stop moving?

`body.force` is a property that persists across steps, not a one-shot event.
Assign it every frame it should act and clear it when it shouldn't. There is no
`applyForce()` method — see [[Known Issues & Gotchas]].

### How do I make a player character?

Not with forces on a dynamic body. Either use the `CharacterController` helper
(ground/slope/wall raycasts, coyote time, one-way platforms, moving-platform
inheritance), or set `body.velocity` directly and set
`body.allowRotation = false` so the character doesn't topple over. The
[cookbook](https://github.com/NewKrok/nape-js/blob/master/docs/guides/cookbook.md#platformer-character)
has both.

### My bodies fall through the floor.

In order of likelihood: a variable or very large `dt` (always step with a fixed
timestep); a fast body without `body.isBullet = true`; too few sub-steps
(`space.subSteps = 4`); or exactly zero friction. The
[troubleshooting guide](https://github.com/NewKrok/nape-js/blob/master/docs/guides/troubleshooting.md#bodies-fall-through-walls--floors)
walks through each.

### My raycast returns null even though bodies are there.

Query after at least one `space.step()` — before that, the broadphase is empty.
The same applies to `space.interactionType()`, which returns `null` until a step
has validated body masses.

### How do I detect "is the player on the ground?"

Either inspect `space.arbiters` / `body.arbiters` for a contact whose normal
points upward — remembering to normalise for arbiter order — or cast a short ray
downward. And check `body.isSleeping`: **a sleeping body has zero arbiters**, so
a contact-based check reports "not grounded" for a character standing perfectly
still.

### How do I stop two objects from colliding?

Two options. `InteractionFilter` bitmasks give you fine-grained global rules.
`InteractionGroup` with `ignore = true` is simpler when you just want a set of
bodies to not collide with each other — ragdoll limbs being the classic case —
and doesn't consume filter bits.

### How do I make a trigger / pickup zone?

Set `shape.sensorEnabled = true` and listen for `InteractionType.SENSOR`, or use
the `TriggerZone` helper, which wraps the BEGIN/ONGOING/END plumbing behind
`onEnter` / `onStay` / `onExit`.

For a simple "is A touching B?" check, polling `body.interactingBodies()` each
step is often simpler than any listener (remember to `.clear()` the returned
list).

### Can I add or remove bodies inside a collision callback?

Yes — the engine handles it. But some properties are locked mid-step and throw
(rotating a static body already in a space, for instance). For anything beyond
adding or removing, queue the change and apply it after `space.step()` returns;
it also makes the logic far easier to reason about.

### Which joint do I use?

The cookbook has a
[decision table](https://github.com/NewKrok/nape-js/blob/master/docs/guides/cookbook.md#constraint-reference--which-joint-to-use).
Briefly: `PivotJoint` to pin two bodies together, `DistanceJoint` for ropes and
rigid links, `WeldJoint` to fix position *and* angle, `AngleJoint` to limit
relative rotation, `MotorJoint` to drive rotation, `LineJoint` to slide along an
axis, `PulleyJoint` for cranes, `SpringJoint` for springs. `UserConstraint` if
you need to write your own solver.

### My joint jitters or explodes.

Usually a stiff constraint fighting another constraint or the floor. Soften it:
`stiff = false` plus `frequency` and `damping`. A rigid `PulleyJoint` with one
end resting on the ground is the canonical case.

### My `AngleJoint` doesn't pull toward the target angle.

With `jointMin < jointMax` it's a pure range limit — no force at all inside the
window. Set `jointMin === jointMax` for a constraint that always pulls.

### How do I make things bounce more?

`Material` elasticity. Above roughly 0.9 it starts looking wrong and can inject
energy into the simulation.

### How do I do water / buoyancy?

Set `fluidEnabled = true` on a shape and give it `FluidProperties` (density and
viscosity). The engine solves buoyancy and drag. This is one of nape-js's
genuinely unusual features — see the
[fluid demo](https://napejs.org/examples/fluid-buoyancy/).

---

## Performance

### How many bodies can it handle?

Hundreds of *active* bodies comfortably; sleeping bodies are nearly free, so a
large settled scene is cheap. If you need thousands of simultaneously active
bodies and it's your bottleneck, a WASM engine like Rapier will beat a pure-JS
solver. Measure with your own scene — `npm run benchmark` in the repo, or
`space.profilerEnabled = true` plus `space.metrics` in your game.

### How do I find what's slow?

```typescript
space.profilerEnabled = true;   // ~14 performance.now() calls per step
space.step(1 / 60);
console.log(space.metrics);     // per-phase timings
```

Or drop in `PerformanceOverlay` from `@newkrok/nape-js/profiler`. The cookbook
has a [profiling section](https://github.com/NewKrok/nape-js/blob/master/docs/guides/cookbook.md#performance-profiling).

### Should I run physics in a Web Worker?

If physics is genuinely your main-thread bottleneck, yes —
`PhysicsWorkerManager` from `@newkrok/nape-js/worker` handles it, using
SharedArrayBuffer for zero-copy transform sharing when COOP/COEP headers allow,
falling back to `postMessage` otherwise. If physics *isn't* your bottleneck, a
worker will make things slower, not faster: you add message-passing latency and
lose direct access to body state.

### Which broadphase should I use?

The default `DYNAMIC_AABB_TREE` is right for most scenes. `SPATIAL_HASH` wins on
dense scenes of similarly sized shapes. `SWEEP_AND_PRUNE` is there for
completeness. Measure before switching.

---

## Advanced

### Is it deterministic? Can I do rollback netcode?

Set `space.deterministic = true` and you get reproducible results on the **same
platform** — enough for replays, save/load, regression tests and rollback against
a single authoritative server. It is *not* bit-identical across platforms
(`Math.sin`/`Math.cos` differ by an ULP between V8 builds), so peer-to-peer
lockstep across heterogeneous clients won't work. See
[[Known Issues & Gotchas]] and the
[multiplayer guide](https://github.com/NewKrok/nape-js/blob/master/docs/guides/multiplayer-guide.md).

### Can I save and restore a simulation?

Yes — `spaceToJSON` / `spaceFromJSON`, or `spaceToBinary` / `spaceFromBinary`
for the compact form. Two caveats: a `UserConstraint` is only saved through a
`UserConstraintCodec` you pass to both calls (since 3.43.0; skipped otherwise),
and binary snapshots don't carry `userData`.

### Can I record and replay a session?

Yes — `Recorder` and `Player` from `@newkrok/nape-js/replay` record an input log
plus periodic keyframes, encode to a binary blob, and support random-access
scrubbing via `stepTo()`. Your `applyInput` callback must be a pure function of
`(input, space, frame)` for the replay to stay deterministic. See the
[replay guide](https://github.com/NewKrok/nape-js/blob/master/docs/guides/replay-guide.md).

### How do I render this? Does it come with a renderer?

No, deliberately — nape-js has zero DOM dependencies. Either read
`body.position` / `body.rotation` and draw your own sprites, or implement the
abstract `DebugDraw` interface and call `space.debugDraw(drawer, flags)`.
Reference implementations for Canvas2D, Three.js, PixiJS and p5.js live in the
demos, and [`@newkrok/nape-pixi`](https://www.npmjs.com/package/@newkrok/nape-pixi)
is a full PixiJS v8 integration.

### Is there a Phaser / React / Three.js integration?

PixiJS v8: yes, `@newkrok/nape-pixi`. Phaser
([#153](https://github.com/NewKrok/nape-js/issues/153)) and React/R3F are on the
roadmap but not shipped. Three.js works fine without a dedicated package — several
demos render in Three.js.

### Can I destroy / fracture bodies?

`fractureBody` does Voronoi-based polygon shatter with configurable fragment
count, explosion impulse and deterministic seeding. See the
[fracture demo](https://napejs.org/examples/fracture/) and
[destructible-terrain](https://napejs.org/examples/destructible-terrain/).

### Can I use concave shapes?

Not directly — the engine is convex-only, like every comparable 2D engine. Use
`createConcaveBody` to decompose a concave outline into convex pieces packed
into one body. For tile-based levels, `buildTilemapBody` greedy-meshes a grid
into far fewer shapes than one-polygon-per-tile.

---

## Contributing & help

### I'm using an LLM to write nape-js code and it keeps inventing APIs.

Feed it [`llms.txt`](https://napejs.org/llms.txt) or
[`llms-full.txt`](https://napejs.org/llms-full.txt) first — machine-readable API
digests maintained alongside the code. Without them, models default to
Box2D/Matter.js shapes and confidently produce `applyForce()`, which doesn't
exist here.

### I found a bug. What do you need?

The version (`Debug.version()`), a minimal reproduction — ideally a CodePen or
StackBlitz forked from a demo — and what you expected versus what happened.
[Open an issue](https://github.com/NewKrok/nape-js/issues). Reproductions from
real projects are the most valuable reports this project gets.

### How can I help?

Demos and cookbook recipes are self-contained and don't touch the engine; tests
fill real coverage gaps; troubleshooting entries save the next person an
afternoon. See [[Contributing & Project Layout]].

### Where do I ask a question?

[Discussions](https://github.com/NewKrok/nape-js/discussions) for questions and
ideas, [issues](https://github.com/NewKrok/nape-js/issues) for bugs and feature
requests.
