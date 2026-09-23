# Getting Started

Install, first simulation, render loop, and the handful of things that trip
everyone up on day one.

```bash
npm install @newkrok/nape-js
```

No build step, no WASM asset, no async init, no dependencies. Works in Node.js
(≥ 18) and every modern browser, as ESM or CJS.

---

## 1. Your first simulation — no renderer

Before wiring anything to a canvas, confirm the physics works. This runs in
plain Node.js:

```typescript
import { Space, Body, BodyType, Vec2, Circle, Polygon } from "@newkrok/nape-js";

// A world with downward gravity (y grows downward, screen convention)
const space = new Space(new Vec2(0, 600));

// A static floor — infinite mass, never moves
const floor = new Body(BodyType.STATIC, new Vec2(400, 550));
floor.shapes.add(new Polygon(Polygon.box(800, 20)));
floor.space = space;

// A dynamic ball that will fall onto it
const ball = new Body(BodyType.DYNAMIC, new Vec2(400, 100));
ball.shapes.add(new Circle(20));
ball.space = space;

for (let i = 0; i < 120; i++) space.step(1 / 60);

console.log(ball.position.y.toFixed(2)); // → 520.20 — resting on the floor
```

`520.20` is exactly right: the floor's centre is at 550, its half-height is 10,
and the ball's radius is 20. If you see that number, the engine is working.

The three lines that matter:

- `new Space(gravity)` — creates the world.
- `body.space = space` — adds a body to it. (`space.bodies.add(body)` is
  equivalent.)
- `space.step(dt)` — advances the simulation by `dt` seconds.

---

## 2. The anatomy of a body

A `Body` has no shape of its own. It carries position, rotation, velocity and
mass; the geometry lives in `body.shapes`:

```typescript
const body = new Body(BodyType.DYNAMIC, new Vec2(100, 50));

body.shapes.add(new Circle(20));                        // a ball
body.shapes.add(new Polygon(Polygon.box(40, 40)));      // a box
body.shapes.add(new Capsule(60, 20));                   // a capsule (TOTAL width, height)

// A body with several shapes is a "compound" — one rigid object, complex outline
```

`Capsule(width, height)` takes **total** dimensions tip-to-tip, not a radius —
`new Capsule(60, 20)` is 60 long and 20 thick, giving a radius of 10. Passing a
radius where a width belongs produces a sliver that wedges into everything.
`width` must be >= `height`.

Three body types:

| Type | Behaviour | Use for |
|---|---|---|
| `STATIC` | Infinite mass, never moves | Floors, walls, level geometry |
| `DYNAMIC` | Full simulation — gravity, forces, collisions | Everything that moves and reacts |
| `KINEMATIC` | Infinite mass, but *you* drive it via `velocity` | Moving platforms, elevators, doors |

For kinematic bodies, set `velocity` — not `position`. Assigning position
teleports the body and the solver never sees the motion, so it won't push
anything.

Shapes carry the surface properties:

```typescript
import { Material } from "@newkrok/nape-js";

// Material(elasticity, dynamicFriction, staticFriction, density, rollingFriction)
const bouncy = new Material(0.8, 0.5, 0.8, 1.0);
ball.shapes.add(new Circle(20, null, bouncy));
```

`density` must be greater than 0 — a density of 0 gives a zero-mass dynamic body
and an error.

---

## 3. The render loop

The pattern that works, in the browser:

```typescript
const FIXED_DT = 1 / 60;
let accumulator = 0;
let last = performance.now();

function frame(now: number) {
  requestAnimationFrame(frame);

  // Clamp: a backgrounded tab can produce a huge delta
  const elapsed = Math.min((now - last) / 1000, 0.25);
  last = now;

  accumulator += elapsed;
  while (accumulator >= FIXED_DT) {
    space.step(FIXED_DT);      // ← always a FIXED dt
    accumulator -= FIXED_DT;
  }

  render();
}
requestAnimationFrame(frame);
```

**Always step with a fixed `dt`.** Passing the frame delta straight in makes your
game behave differently on a 60 Hz and a 144 Hz monitor, breaks determinism, and
on a tab that was backgrounded will hand the engine a `dt` of several seconds —
at which point bodies tunnel through everything. nape-js will also throw if `dt`
is NaN or non-positive, which is usually how people discover this.

To draw, read the transforms off the bodies:

```typescript
function render() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  for (const body of space.bodies) {
    ctx.save();
    ctx.translate(body.position.x, body.position.y);
    ctx.rotate(body.rotation);
    // …draw your sprite or shape here…
    ctx.restore();
  }
}
```

A render pass must **never** mutate body state — no moving bodies, no setting
velocities. Do that in the step loop.

---

## 4. Seeing what the engine sees

Rather than writing your own shape drawing, implement `DebugDraw`:

```typescript
import { DebugDraw, DebugDrawFlags, type DebugVec2 } from "@newkrok/nape-js";

class CanvasDebugDraw extends DebugDraw {
  constructor(private ctx: CanvasRenderingContext2D) { super(); }

  drawSegment(p1: DebugVec2, p2: DebugVec2) {
    this.ctx.beginPath();
    this.ctx.moveTo(p1.x, p1.y);
    this.ctx.lineTo(p2.x, p2.y);
    this.ctx.stroke();
  }
  drawCircle(c: DebugVec2, r: number) {
    this.ctx.beginPath();
    this.ctx.arc(c.x, c.y, r, 0, Math.PI * 2);
    this.ctx.stroke();
  }
  drawPolygon(verts: DebugVec2[]) {
    this.ctx.beginPath();
    verts.forEach((v, i) => i ? this.ctx.lineTo(v.x, v.y) : this.ctx.moveTo(v.x, v.y));
    this.ctx.closePath();
    this.ctx.stroke();
  }
  // also available: drawSolidCircle, drawSolidPolygon,
  // drawCapsule, drawSolidCapsule, drawPoint
}

const debug = new CanvasDebugDraw(ctx);
space.debugDraw(debug, DebugDrawFlags.ALL);
```

Every method has an empty default body, so override only what you need. Pick
what gets drawn with `DebugDrawFlags`: `SHAPES`, `JOINTS`, `CONTACTS`, `AABB`,
`CENTER_OF_MASS`, `VELOCITIES`, `ALL`.

Using PixiJS? Don't write one —
[`@newkrok/nape-pixi`](https://www.npmjs.com/package/@newkrok/nape-pixi) ships
`PixiDebugDraw` plus `BodySpriteBinding` and `FixedStepper`.

---

## 5. Reacting to collisions

Tag interactors with a `CbType`, then listen for interactions between tags:

```typescript
import { CbType, CbEvent, InteractionType, InteractionListener } from "@newkrok/nape-js";

const PLAYER = new CbType();
const COIN   = new CbType();

playerBody.cbTypes.add(PLAYER);
coinBody.cbTypes.add(COIN);

space.listeners.add(
  new InteractionListener(
    CbEvent.BEGIN,               // BEGIN | ONGOING | END
    InteractionType.COLLISION,   // COLLISION | SENSOR | FLUID | ANY
    PLAYER,
    COIN,
    (cb) => {
      console.log("coin collected");
      // Don't remove bodies here — see the warning below
    },
  ),
);
```

Adding and removing bodies from inside a callback **is** allowed — the engine
defers the change safely. But some properties are locked while a step is in
flight and will throw: rotating a static body already in a space, for instance.
If you are doing anything more involved than adding or removing, the safest
pattern is still to queue the work and apply it after the step returns:

```typescript
const pending: Body[] = [];
// …in the callback: pending.push(coinBody);

space.step(1 / 60);
for (const b of pending) b.space = null;   // apply after the step
pending.length = 0;
```

This also keeps your game logic out of the middle of the solver, which makes
behaviour much easier to reason about.

For simple "is A touching B?" checks, you may not need a listener at all —
polling `body.interactingBodies()` each step is often simpler.

---

## 6. Moving things

```typescript
// Impulse — an instantaneous kick. Jumps, hits, explosions.
body.applyImpulse(new Vec2(0, -400));

// Force — continuous push. NOTE: it persists across steps.
body.force = new Vec2(100, 0);   // set it every frame it should act…
body.force = new Vec2(0, 0);     // …and clear it when it shouldn't

// Direct velocity — for characters, usually the right answer
body.velocity.x = 200;
```

There is **no `applyForce()` method** — assign `body.force` directly. And
because force persists, a one-off assignment keeps pushing forever. This is the
most common "why won't my object stop" bug.

For a player character, don't try to drive a dynamic body with forces — use the
`CharacterController` helper, or set velocity directly and set
`body.allowRotation = false` so the character doesn't topple over.

---

## 7. Things that will bite you on day one

| Symptom | Cause |
|---|---|
| Body falls through the floor | Fast body without `isBullet = true`, or a variable/huge `dt`. Raise `space.subSteps` too |
| Object drifts forever | `body.force` assigned once and never cleared |
| Character tips over | Missing `body.allowRotation = false` |
| "Index out of bounds" on `space.arbiters.at(0)` | The list is empty — check the count first (and note `.length` is not the property you want) |
| Throw inside a collision callback | A property locked mid-step (e.g. rotating a static body already in the space) — queue the change until after `step()` |
| Ground check fails randomly | The body fell asleep; a sleeping body has zero arbiters. Check `body.isSleeping` |
| Nothing collides | `InteractionFilter` masks don't match, or the shape is a sensor |

The [troubleshooting guide](https://github.com/NewKrok/nape-js/blob/master/docs/guides/troubleshooting.md)
covers each of these properly, and [[Known Issues & Gotchas]] has the
engine-specific ones.

---

## 8. Where to go next

**Learn by reading working code.** There are 85 single-file demos, each with a
live canvas, three renderers and a CodePen/StackBlitz export:

- [Physics techniques](https://napejs.org/examples/?cat=physics) — joints, fluids, fracture, raycasting, soft body
- [Gameplay slices](https://napejs.org/examples/?cat=game) — character controller, pinball, slingshot, vehicles
- [Complete games](https://napejs.org/games/) — multi-system games in one file each

**Start from a template.** [`templates/platformer/`](https://github.com/NewKrok/nape-js/tree/master/templates/platformer)
is a runnable multi-renderer starter (Canvas2D / Three.js / PixiJS).

**Copy a recipe.** The [cookbook](https://github.com/NewKrok/nape-js/blob/master/docs/guides/cookbook.md)
has ~35 of them — platformer character, ragdoll, rope, vehicle, fluid pool,
raycasting, fracture, particles, conveyor, breakable joints, save/load, replay,
web worker, CCD, profiling.

**Read what not to do.** The [anti-patterns guide](https://github.com/NewKrok/nape-js/blob/master/docs/guides/anti-patterns.md)
is short and will save you more time than the cookbook.

**Using an LLM to write nape-js code?** Feed it
[`llms.txt`](https://napejs.org/llms.txt) or
[`llms-full.txt`](https://napejs.org/llms-full.txt) first — they are
machine-readable API digests maintained with the code. Without them, models
confidently invent Box2D-shaped APIs that don't exist here (`applyForce()` being
the favourite).

---

## Advanced entry points

When you need them:

```typescript
import "@newkrok/nape-js";   // ← the engine bootstrap. Import this FIRST.

import { spaceToJSON, spaceFromJSON } from "@newkrok/nape-js/serialization";
import { Recorder, Player } from "@newkrok/nape-js/replay";
import { PhysicsWorkerManager } from "@newkrok/nape-js/worker";
import { PerformanceOverlay } from "@newkrok/nape-js/profiler";
```

`/serialization` and `/replay` do **not** bootstrap the engine themselves — the
root import must come first. See [[FAQ]] if you hit an error about a missing
internal function.
