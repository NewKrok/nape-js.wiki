# Migrating from Nape (Haxe)

nape-js is a rewrite of [Nape](https://github.com/deltaluca/nape), not a
reimagining. The simulation model, the class names, the constructor signatures
and the semantics are preserved deliberately — if you know Haxe Nape, you
already know nape-js.

This page covers what you actually have to change.

> Verified against nape-js **3.42.x**. Line references point at
> [`packages/nape-js/src/`](https://github.com/NewKrok/nape-js/tree/master/packages/nape-js/src).

---

## The short version

| | Haxe Nape | nape-js |
|---|---|---|
| Imports | `import nape.phys.Body;` | `import { Body } from "@newkrok/nape-js";` |
| Namespaces | `nape.geom.Vec2` | Flat named exports — no namespace |
| Types | Haxe static types | TypeScript, `strict` |
| `space.step(dt, vi, pi)` | same | **same**, now argument-validated |
| `body.space = space` | same | **same** |
| `Vec2.weak()` / `dispose()` | same | **same** |
| Shapes | `Circle`, `Polygon` only | **+ `Capsule`**, a new third primitive |
| Rendering | `nape.util.ShapeDebug` | `DebugDraw` + `space.debugDraw()` |
| `nape.Config` | public | **not exported from the package root** |

Nearly everything else is a straight translation.

---

## 1. Imports and namespaces

Haxe Nape's package namespaces are gone. Everything is a flat named export from
the package root:

```haxe
// Haxe
import nape.space.Space;
import nape.phys.Body;
import nape.phys.BodyType;
import nape.shape.Circle;
import nape.geom.Vec2;
```

```typescript
// nape-js
import { Space, Body, BodyType, Circle, Vec2 } from "@newkrok/nape-js";
```

There is an internal `nape.*` namespace object in the engine, but it is not
part of the public API — it exists so the internal classes can resolve each
other. Don't reach for it.

The export list is grouped the same way the Haxe packages were: geometry,
physics, shapes, space, dynamics, callbacks, constraints, utilities — plus a
`helpers` group that is new (see §7).

---

## 2. What translates literally

This is the bulk of a port. No semantic change:

```typescript
const space = new Space(new Vec2(0, 600));

const body = new Body(BodyType.DYNAMIC, new Vec2(100, 50));
body.shapes.add(new Circle(20));
body.space = space;                       // same as Haxe

space.step(1 / 60);                       // same defaults: 10 velocity, 10 position iterations
```

- **`Space.step(deltaTime, velocityIterations = 10, positionIterations = 10)`** —
  identical signature and defaults. It now *validates*: NaN or non-positive
  `deltaTime`, or an iteration count below 1, throws instead of misbehaving
  quietly. If your Haxe code ever passed a bad `dt`, you'll find out now.
- **Adding to a space** — both `body.space = space` and `space.bodies.add(body)`
  work, exactly as in Haxe. Same for `constraint.space`.
- **Shapes** — `Circle`, `Polygon` (with `Polygon.box()`, `.rect()`, `.regular()`)
  and `Edge`. Same constructors. (`Capsule` is **new** — see §6.5.)
- **Constraints** — `PivotJoint`, `DistanceJoint`, `AngleJoint`, `WeldJoint`,
  `MotorJoint`, `LineJoint`, `PulleyJoint`, `SpringJoint`, `UserConstraint`.
  All present, same anchors-in-local-coordinates model, same `stiff` /
  `frequency` / `damping` / `maxForce` softening and breaking.
- **Callbacks** — `CbType`, `CbEvent`, `InteractionListener`, `BodyListener`,
  `ConstraintListener`, `PreListener`, `ListenerType`, `InteractionType`,
  `OptionType`, `PreFlag`. Same registration model.
- **Materials & filtering** — `Material(elasticity, dynamicFriction,
  staticFriction, density, rollingFriction)`, `InteractionFilter(collisionGroup,
  collisionMask, sensorGroup, sensorMask, fluidGroup, fluidMask)`,
  `InteractionGroup(ignore)`. Same argument order, same defaults.
- **Fluids** — `FluidProperties`, `shape.fluidEnabled`. Unchanged.
- **Compounds**, **`space.visitBodies` / `visitConstraints` / `visitCompounds`**,
  **all the spatial queries** — present and behaving as before.

---

## 3. Vec2 pooling and weak references — unchanged

The Haxe memory model survived the port intact, which surprises people expecting
JS to drop it:

```typescript
const v = Vec2.get(10, 20);   // from the pool
v.dispose();                  // back to the pool

space.gravity = Vec2.weak(0, 600);  // auto-disposed once the engine consumes it
```

- `Vec2.get(x, y, weak?)`, `Vec2.weak(x, y)`, `dispose()`, `fromPolar`,
  `fromAngle`, `copy(weak)`, `reflect(vec, weak)` — all with the same trailing
  `weak` parameter as Haxe.
- Weak vectors are auto-disposed by the consuming call, exactly as before.
- Using a disposed Vec2 throws `"Vec2 has been disposed and cannot be used!"`.
- Disposing a live property vector (e.g. `body.position`) throws
  `"This Vec2 is not disposable"`.

**Difference:** `AABB` and `Vec2List` have **no `dispose()`** in nape-js
(Haxe's `AABB.dispose()` is gone). They're ordinary garbage-collected objects.
`RayResult`, `ConvexResult`, `GeomPoly` and `Vec3` do still have `dispose()`.

---

## 4. Rendering: `ShapeDebug` / `BitmapDebug` are gone

This is the one change that will definitely break your port.

Haxe Nape shipped Flash-oriented renderers, `nape.util.ShapeDebug` and
`nape.util.BitmapDebug`, driven by `nape.util.Debug`. **None of them are
ported.** nape-js is renderer-agnostic and has no DOM dependency at all.

The replacement is an abstract `DebugDraw` interface you implement against
whatever renderer you use:

```typescript
import { DebugDraw, DebugDrawFlags, type DebugVec2 } from "@newkrok/nape-js";

class CanvasDebugDraw extends DebugDraw {
  constructor(private ctx: CanvasRenderingContext2D) { super(); }

  drawSegment(p1: DebugVec2, p2: DebugVec2, colour?: number) {
    this.ctx.beginPath();
    this.ctx.moveTo(p1.x, p1.y);
    this.ctx.lineTo(p2.x, p2.y);
    this.ctx.stroke();
  }
  // drawCircle, drawSolidCircle, drawPolygon, drawSolidPolygon,
  // drawCapsule, drawSolidCapsule, drawPoint …
}

space.debugDraw(new CanvasDebugDraw(ctx), DebugDrawFlags.ALL);
```

`DebugDrawFlags` lets you pick what gets drawn: `SHAPES`, `JOINTS`, `CONTACTS`,
`AABB`, `CENTER_OF_MASS`, `VELOCITIES`, `ALL`. Every `DebugDraw` method has an
empty default body, so you only override the primitives you care about.

If you use PixiJS, don't write one —
[`@newkrok/nape-pixi`](https://www.npmjs.com/package/@newkrok/nape-pixi) ships
`PixiDebugDraw`. Reference implementations for Canvas2D, Three.js, PixiJS and
p5.js also live in the [demos](https://napejs.org/examples/).

### ⚠️ The `Debug` name collision

`Debug` **is** exported from nape-js — but it is a completely different class
from Haxe's `nape.util.Debug` renderer. It has exactly two static methods:

```typescript
Debug.version();           // "nape-js 3.42.3"
Debug.clearObjectPools();  // reset internal object pools, e.g. between scenes
```

Code that imports `Debug` will compile and then do nothing you expect. Watch for
it.

---

## 5. `Config` is not exported

Haxe Nape exposed `nape.Config` for tuning global thresholds — `sleepDelay`,
`linearSleepThreshold`, `angularSleepThreshold`, `collisionSlop`,
`elasticThreshold`, the CCD thresholds.

The `Config` class still exists internally with all the same fields and
defaults (`sleepDelay: 60`, `linearSleepThreshold: 0.2`,
`angularSleepThreshold: 0.4`, …), but **there is no public export path from the
package root**. If you relied on tuning these,
[open an issue](https://github.com/NewKrok/nape-js/issues) describing which
field and why — that's the input needed to expose it deliberately rather than
by accident.

Note that the sleeping parameters are *not* on `Space` either; don't go looking
for `space.sleepDelay`.

---

## 6.5. New shape: `Capsule`

Haxe Nape had exactly **two** shape primitives. Its `ShapeType` enum is closed at
two values:

```haxe
// deltaluca/nape — cx-src/nape/shape/ShapeType.cx
Flags(ShapeType,
    prop(CIRCLE,0)
    prop(POLYGON,1)
)
```

nape-js adds `Capsule` as a first-class `Shape` subtype, with a third
`ShapeType.CAPSULE` member:

```typescript
new Capsule(width, height);   // TOTAL dims tip-to-tip; width >= height
```

Capsules are the natural collider for characters and wheels — rounded ends mean
they don't catch on tile seams or ledge corners the way a box does, and they
don't roll away like a circle. If your Haxe project built one out of a polygon
plus circles, or lived with a box collider snagging on geometry, this replaces
that workaround.

Note the constructor takes **total** dimensions, not a radius:
`new Capsule(60, 20)` is 60 long and 20 thick, giving a radius of 10. Passing a
radius where a width belongs produces a sliver that wedges into level geometry.

`Edge`, by contrast, **is** a port — it existed in Haxe Nape
(`cx-src/nape/shape/Edge.cx`) and, in both engines, describes one edge of a
polygon rather than being a shape primitive of its own.

---

## 6. Small API differences

| Haxe | nape-js | Note |
|---|---|---|
| `BroadPhase` enum naming | `Broadphase` | Plus a third option: `SPATIAL_HASH`, alongside `DYNAMIC_AABB_TREE` (default) and `SWEEP_AND_PRUNE` |
| `AABB.dispose()` | — | Removed; plain GC object |
| `Vec2List.dispose()` | — | Removed |
| `nape.util.Debug` | `Debug` (unrelated) | See §4 |
| `nape.Config` | internal only | See §5 |
| `step()` accepted anything | validates & throws | See §2 |

`Space` also gained members Haxe never had: `deterministic`, `subSteps`,
`profilerEnabled`, `metrics` (see §7).

---

## 7. What's new — worth a look while porting

None of this existed in Haxe Nape. Some of it will let you delete code.

**A third shape primitive**, `Capsule` — see §6.5. The usual reason to reach for
it is a character or wheel collider.

**On `Space`:**

```typescript
space.deterministic = true;   // stable sorting → reproducible runs (same platform)
space.subSteps = 4;           // n internal passes per step(dt), each at dt/n
space.profilerEnabled = true; // per-phase step timing
space.metrics;                // read-only snapshot of the last step's timings
```

**Helper modules** — higher-level building blocks layered on the engine:

| Helper | Replaces |
|---|---|
| `CharacterController` | Your hand-rolled platformer movement — ground/slope/wall raycasts, coyote time, one-way platforms, moving-platform inheritance, runtime-mutable `down` for radial gravity |
| `buildTilemapBody` / `meshTilemap` | One-polygon-per-tile collision. Greedy meshing gives 5–50× fewer shapes. Includes Tiled and LDtk layer parsers |
| `TriggerZone` | Your BEGIN/ONGOING/END `InteractionListener` boilerplate |
| `fractureBody` | Hand-written destruction — Voronoi shatter with deterministic seeding |
| `ParticleEmitter` / `ParticleEmitterGroup` | Pooled physics particles with lifecycle hooks |
| `RadialGravityField` / `...Group` | Per-frame `body.force = …` gravity-well loops |
| `createConcaveBody` | Manual convex decomposition |

**Separate entry points:**

```typescript
import "@newkrok/nape-js";  // ← the engine bootstrap. Required first.
import { spaceToJSON, spaceFromJSON, spaceToBinary, spaceFromBinary }
  from "@newkrok/nape-js/serialization";
import { Recorder, Player, encodeReplay, decodeReplay }
  from "@newkrok/nape-js/replay";
import { PhysicsWorkerManager } from "@newkrok/nape-js/worker";
import { PerformanceOverlay } from "@newkrok/nape-js/profiler";
```

⚠️ **`/serialization` and `/replay` do not bootstrap the engine themselves.**
You must import the package root first, or the classes they construct will be
missing their factory wiring. This is the single most common setup mistake —
see [[FAQ]].

Serializer limitations worth knowing: `UserConstraint` instances are skipped by
`spaceToJSON`, and binary snapshots do not carry `userData`.

---

## 8. Toolchain notes

- **ESM first** (`"type": "module"`), but **CJS `require()` is fully
  supported** — the package ships both builds with separate type declarations.
- **Node ≥ 18**, build target ES2020.
- **Zero runtime dependencies.** No Flash, no DOM, no WASM, no async init.
- Types are hand-written alongside the code, not a separate `@types` package.

### Double-import detection

nape-js sets a `__NAPE_JS__` global (three.js style). If two copies of the
engine end up in one page — a mixed ESM/CJS build, or two bundled versions — you
get:

```
WARNING: Multiple instances of @newkrok/nape-js being imported (3.42.3 and 3.42.1).
```

Take it seriously: two engine instances means two registries, and objects from
one won't work with the other.

---

## Porting checklist

1. Rewrite imports to flat named imports from `@newkrok/nape-js`.
2. Replace `ShapeDebug` / `BitmapDebug` with a `DebugDraw` subclass (or
   `PixiDebugDraw`).
3. Search for `Debug` and check every hit — the name survived, the meaning
   didn't.
4. Search for `Config.` — you'll need another approach.
5. Drop `AABB.dispose()` / `Vec2List.dispose()` calls.
6. Verify no `space.step()` call can receive a NaN or non-positive `dt` — a
   variable-timestep loop with a paused tab is the classic source.
7. Run it. The physics should behave the same; if it doesn't, that's a bug worth
   [reporting](https://github.com/NewKrok/nape-js/issues).
8. *Then* look at §7 and delete the code the helpers replace.

---

## If something is missing

The port is complete as far as the maintainer knows, but "as far as the
maintainer knows" is doing real work in that sentence — Haxe Nape has corners
nobody has exercised in years. If you hit an API that existed in Haxe Nape and
doesn't here, [open an issue](https://github.com/NewKrok/nape-js/issues). Ports
from real Haxe projects are the most useful bug reports this project gets.
