# Known Issues & Gotchas

Engine behaviours that are surprising but *intentional*, plus the genuine
limitations. Everything here was verified against **nape-js 3.42.3** (the
`GeomPoly.cut()` entries and the 3.42.4 fixes against **3.42.4**) by running
it, not by reading the source.

For symptom-first debugging ("my body falls through the floor"), start with the
[troubleshooting guide](https://github.com/NewKrok/nape-js/blob/master/docs/guides/troubleshooting.md).
This page is for the things that look like bugs and aren't — plus the few that
are.

---

## API traps

### `applyForce()` does not exist

There is no such method. Assign the property:

```typescript
body.force = new Vec2(100, 0);      // ✅
body.applyForce(new Vec2(100, 0));  // ❌ TypeError — no such method
```

Only `applyImpulse()` exists as a method. This is the single most common mistake
LLMs make with nape-js, because Box2D and Matter.js both have `applyForce`.

### `body.force` persists across steps

Force is a property, not an event. Once assigned it keeps acting on **every**
subsequent step until you change it:

```typescript
body.force = new Vec2(100, 0);
space.step(1 / 60);   // velocity.x ≈ 5.3
space.step(1 / 60);   // velocity.x ≈ 10.6  ← still accelerating
```

If you write force per frame (a gravity field, a thruster), assign it every
frame *and* clear it when the effect should stop. "My object won't stop moving"
is almost always this.

### `Capsule(width, height)` takes total dimensions, not a radius

```typescript
new Capsule(60, 20);   // 60 long tip-to-tip, 20 thick → radius 10
new Capsule(20, 60);   // ❌ throws: width must be >= height
```

Passing a radius where a width belongs gives you a sliver that wedges into
level geometry. `width` must be `>= height`.

> ⚠️ The README currently lists `Capsule.create()` and `Capsule.createVertical()`.
> **Those static methods do not exist** — use the constructor.

### Shapes have no `rotation` property

`shape.rotation` is `undefined` — assigning it does nothing at all, silently.
To rotate collision geometry, rotate the **body**:

```typescript
body.rotation = Math.PI / 2;   // ✅
capsule.rotation = Math.PI / 2; // ❌ silently does nothing
```

To hold a shape at a fixed angle relative to its body, build the rotated
geometry into the polygon's vertices instead.

### `shape.localCOM` means different things per shape type

Verified:

| Shape | `localCOM` is… |
|---|---|
| `Circle` | the **offset** from the body origin (what you passed in) |
| `Capsule` | the **offset** from the body origin |
| `Polygon` | the polygon's **centroid** |

```typescript
new Circle(20, new Vec2(5, 7)).localCOM;        // → (5, 7)   — your offset
new Polygon(Polygon.box(40, 40)).localCOM;      // → (0, 0)   — the centroid
```

Renderers that shift shapes by `localCOM` must handle only the first case, or
every shape of a compound polygon body will pile up on the body origin.

### `space.arbiters.at(0)` throws when the list is empty

```typescript
space.arbiters.at(0);         // ❌ "Index out of bounds" if empty
space.arbiters.length;        // ✅ the count — check this first
```

Engine lists are not JS arrays, but they do expose a real `length` getter, so
guard the index with it. (`zpp_gl()` is the internal equivalent — you should not
need to reach for it.)

### `space.interactionType()` returns `null` before the first step

```typescript
space.interactionType(shapeA, shapeB);  // → null on freshly added bodies
space.step(1 / 60);
space.interactionType(shapeA, shapeB);  // → COLLISION
```

It reads raw inverse mass/inertia, which are only valid once a step has
validated the body's mass. This is faithful to the original Haxe Nape, not a
port bug — step once before querying.

The same applies to raycasts: query after at least one step, or the broadphase
has nothing in it yet.

---

## Simulation behaviours that look like bugs

### A sleeping body has zero arbiters

Ground detection built on `space.arbiters` breaks the moment the character
settles and falls asleep — the contacts are gone, so "am I on the ground?"
answers *no* while the character is visibly standing on the floor.

```typescript
const onGround = hasFloorContact(body) || body.isSleeping;
```

Check `body.isSleeping` as a fallback, or keep the character awake.

### Collision normal direction depends on arbiter order

An arbiter's normal points one way or the other depending on which body ended up
as `body1`. Normalise before testing:

```typescript
const effNy = arb.body1 === body ? -arb.normal.y : arb.normal.y;
if (effNy < -0.3) { /* the floor is below us */ }
```

Ground checks that work for some collisions and not others are usually this.

### An `AngleJoint` applies no force inside its range

`jointMin < jointMax` is a pure **range limit** — a hard stop at each end and
nothing in between. If you expected a spring pulling toward a target angle, you
get slack instead.

```typescript
new AngleJoint(b1, b2, min, max);          // range limit, no force inside
new AngleJoint(b1, b2, target, target);    // min === max → always-active soft spring
```

Set `jointMin === jointMax` (plus `stiff = false`, `frequency`, `damping`) for a
constraint that always pulls.

### `AngleJoint` can flip through the angle wrap

When `|body.rotation - target| > π` the joint takes the short way round and
yanks the body through a full turn. A hard jolt can trigger this. Clamp
`angularVel` per step if your scene can produce one.

### A rigid `PulleyJoint` jitters against a floor

When one end rests on the ground, the rope and the floor both push the body and
fight each other every step. Soften the joint (`stiff = false`, `frequency ≈ 12`,
`damping = 1`) rather than adding slack via `jointMin = 0` — slack breaks
balanced lifts.

### Joints only break when you opt in

`maxForce` and `maxError` on their own only **clamp** a joint: it holds at the
limit and never breaks, so a `BREAK` listener never fires. Breaking needs
`breakUnderForce = true` (with `maxForce`) or `breakUnderError = true` (with
`maxError`); both default to `false`. With the default `removeOnBreak = true`
the broken joint also leaves the space.

```typescript
joint.maxForce = 5000;
joint.breakUnderForce = true; // without this the joint is clamped, never broken
```

### `Material(elasticity, dynamicFriction, staticFriction, density)`

Argument order catches everyone. **`density = 0` gives a zero-mass body and an
error** — if you want a frictionless surface, set the friction arguments, not
density.

### Zero friction can cause tunneling

Bodies with `friction = 0` and horizontal velocity can slip through floors.
Keep a small minimum (`0.01`) rather than an exact zero.

---

## Helper gotchas

### `buildTilemapBody` returns a detached body

The `space:` option is ignored. Attach it yourself:

```typescript
const tm = buildTilemapBody(grid, opts);
tm.space = space;   // ← required
```

### `CharacterController` mutates the body's collision filter

It ORs a character group bit into the body's shapes' filters. If you also
filter projectiles by bitmask, account for the bit the controller added or your
masks won't behave as designed.

### Hand-resolved projectiles must collide with nothing

If you resolve bullet hits yourself with a raycast or convex cast, give the
bullet a filter mask of 0. Otherwise the engine stops the bullet on contact,
the sweep segment becomes zero-length, your manual test never fires, and the
bullet hangs in the air forever.

---

## Real limitations

### Determinism is same-platform only

`space.deterministic = true` gives reproducible results on the **same platform**
— same machine, same browser build. It is **not** bit-identical across
platforms, because `Math.sin` / `Math.cos` differ by an ULP between V8 builds
and operating systems.

That is enough for replays, save/load, rollback against a single authoritative
server, and regression tests. It is **not** enough for peer-to-peer lockstep
netcode across heterogeneous clients. True cross-platform determinism needs
fixed-point math and is deliberately deferred — see the
[roadmap](https://github.com/NewKrok/nape-js/blob/master/ROADMAP.md).

Consequence for the repo's own tests: golden determinism fixtures are pinned to
CI's Linux x64 and must be regenerated there, never from a developer's macOS
machine.

### Bundle size: ~166 KB gzip, and the published entry is not tree-shakeable

The published main entry eagerly imports the bootstrap, which registers every
engine class — so `dist/` consumers always get the whole engine regardless of
what they import. The *source* module graph **is** tree-shakeable (importing
`Vec2` alone from `src/` costs ~13 KB raw), but that doesn't help npm consumers.

A slim core entry is the top roadmap item
([#154](https://github.com/NewKrok/nape-js/issues/154)); it would bring a
typical game to roughly 95–105 KB gzip. Until then, budget for the full engine.

### Serialization does not capture everything

- `spaceToJSON` **skips `UserConstraint` instances** — a custom constraint will
  not survive a round trip.
- **Binary snapshots do not carry `userData`.** JSON snapshots do.
- Arbiters and broadphase state are not stored; they're rebuilt on the first
  step after restore. That's by design, but it means a restored space isn't
  byte-identical until it has stepped once.

### `Config` is not publicly exported

The global tuning object — `sleepDelay`, `linearSleepThreshold`,
`angularSleepThreshold`, `collisionSlop`, `elasticThreshold`, the CCD thresholds
— exists internally with the same fields and defaults as Haxe Nape, but has no
export path from the package root. If you need to tune one,
[open an issue](https://github.com/NewKrok/nape-js/issues) naming the field and
the use case.

### `GeomPoly.cut()` crashes on a zero-length cut line

If the start and end points of the cut are equal, the internal pointer walk
throws a `TypeError`. Guard against degenerate cut lines in user input (a click
without a drag is the usual source).

### `GeomPoly.cut()` through a single reflex vertex returns a pinched piece

When the cut line only *touches* a reflex vertex (both neighbours on one side,
the polygon continuing on the other), the two lobes on the touching side come
back as **one** piece pinched at that vertex — `isSimple()` is `false`, though
the areas still add up. Split such pieces yourself:

```typescript
const notch = new GeomPoly([
  new Vec2(0, 0), new Vec2(20, 0), new Vec2(20, 20), new Vec2(10, 10), new Vec2(0, 20),
]);
const pieces = notch.cut(new Vec2(-5, 10), new Vec2(25, 10)); // 200 + 100 (pinched)
for (let i = 0; i < pieces.length; i++) {
  const p = pieces.at(i);
  if (!p.isSimple()) p.simpleDecomposition(); // → the two 50-area triangles
}
```

---

## Bugs fixed in 3.42.4

Real defects found by the oracle test suites. Each is present in 3.42.3 and
earlier and fixed in **3.42.4** (verified against the published package) —
upgrade, or use the workaround on older versions.

### `CbType.ANY_CONSTRAINT` matches no constraint

Bodies, shapes and compounds carry their `ANY_*` type automatically;
constraints never received `ANY_CONSTRAINT`, so a `ConstraintListener` on it
(`BREAK`, `SLEEP`, `WAKE`) never fires. Workaround: tag the joints yourself.

```typescript
const jointTag = new CbType();
joint.cbTypes.add(jointTag);
space.listeners.add(new ConstraintListener(CbEvent.BREAK, jointTag, handler));
```

(Earlier versions of the docs presented this as intended behaviour. It wasn't.)

### `MotorJoint` turns bodies to `NaN` when neither can rotate

A `MotorJoint` between two bodies that both have no rotational freedom (static,
or `allowRotation = false`) divides by a zero effective mass and sets the
dynamic body's `angularVel` to `NaN`. Don't attach a motor to a body with
`allowRotation = false`.

### `GeomPoly.cut()` along edges or through vertices

A cut line that runs exactly along a polygon edge, or through vertices, could
leave the polygon uncut (a line along a comb tooth's side) or return two lobes
joined by a zero-width bridge (`isSimple()` is `false`). Check `isSimple()` on
the pieces and `simpleDecomposition()` the bad ones, or nudge axis-aligned cut
lines off exact vertex coordinates.

### An impure `ACCEPT_ONCE` / `IGNORE_ONCE` pre-listener stops running

A non-pure `PreListener` returning a `_ONCE` flag should keep both bodies awake
so the handler runs every step. In collision and fluid interactions this
failed whenever the static body happened to be the arbiter's first body
(depends on insertion order): the dynamic body fell asleep and the handler
stopped being called. Workaround: keep the body awake yourself with a zero
impulse before each step — re-assigning `velocity` or `angularVel` does *not*
wake it.

```typescript
body.applyImpulse(new Vec2(0, 0)); // wakes the body, no physical effect
space.step(1 / 60);
```

---

## Integration gotchas

### `/serialization` and `/replay` need the root import first

These entry points deliberately do **not** bootstrap the engine, so that they
stay tree-shakeable. Import the package root first or the classes they construct
will be missing their factory wiring:

```typescript
import "@newkrok/nape-js";                                    // ← required
import { spaceToJSON } from "@newkrok/nape-js/serialization";
```

Symptom when you forget: an error about a missing internal function (often
`_createPreCb`).

### Two engine instances break everything silently

nape-js sets a `__NAPE_JS__` global and warns when a second copy loads:

```
WARNING: Multiple instances of @newkrok/nape-js being imported (3.42.3 and 3.42.1).
```

Two instances means two class registries, and an object from one will not work
with the other. Usual causes: mixing ESM and CJS builds, a bundler duplicating
the dependency, or cache-busting query strings loading the same module twice.
Treat the warning as an error.

### A render pass must never mutate body state

Moving a body, setting a velocity or changing a filter from inside your draw
code will throw on the first real browser frame. Step-only test harnesses don't
catch it, because they never call `render()`.

---

## Reporting something not listed here

If you find behaviour that contradicts this page or the guides, that's worth an
[issue](https://github.com/NewKrok/nape-js/issues). Include:

- nape-js version (`Debug.version()` or the `VERSION` export)
- a minimal reproduction — ideally a [CodePen or StackBlitz](https://napejs.org/examples/) forked from a demo
- what you expected versus what happened

Reproductions from real projects are the most valuable reports this project
gets — there are far more corners in the engine than there are people
exercising them.
