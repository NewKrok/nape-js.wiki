# Glossary

Terms you will meet in the nape-js API, the guides and the error messages.
Physics-engine vocabulary is not standardised across engines, so this page says
what each word means *here*.

---

## Core objects

**Space** — the physics world. Owns bodies, constraints, gravity and the
broadphase; `space.step(dt)` advances the simulation. Everything else lives
inside a Space.

**Body** — a rigid body: a position, rotation, velocity and mass. A Body has no
shape of its own; it carries a list of Shapes. Bodies are `STATIC`, `DYNAMIC` or
`KINEMATIC` (see below).

**Shape** — the collision geometry attached to a Body: `Circle`, `Polygon` or
`Capsule`. A Body with several shapes is a *compound*. Shapes carry the
`Material`, `InteractionFilter` and `FluidProperties`.

**Compound** — a container grouping bodies and constraints so they can be added
to or removed from a Space as a unit. Note: a "compound body" (one body, many
shapes) and the `Compound` class are different things.

**Interactor** — anything that can take part in an interaction: a Body, a Shape
or a Compound. Callback listeners are registered against interactors.

---

## Body types

**STATIC** — infinite mass, never moves, never wakes. Floors, walls, level
geometry. Moving a static body at runtime is legal but you must re-add it or
wake neighbours for the change to register cleanly.

**DYNAMIC** — the normal case. Has mass, responds to gravity, forces, impulses
and collisions. Everything the player can knock over.

**KINEMATIC** — infinite mass, but *you* drive it by setting `velocity`. It
pushes dynamic bodies and is never pushed back. Moving platforms, elevators,
doors. Set `velocity`, not `position` — setting position teleports it and the
solver never sees the motion (see [[Known Issues & Gotchas]]).

---

## Simulation

**Step** — one advance of the simulation by `dt` seconds. `space.step(1/60)`.
A fixed `dt` is strongly preferred; variable `dt` makes behaviour
frame-rate-dependent and breaks determinism.

**Sub-step** — `space.subSteps = n` splits each `step(dt)` into `n` internal
passes at `dt/n`. Costs roughly n× the time; buys stability for fast bodies,
thin walls and tall stacks.

**Iterations** — how many times the solver sweeps over all constraints and
contacts within a step, refining the impulses. More iterations = tighter joints
and less stack squish, at linear cost.

**Solver** — the code that computes contact and constraint impulses.
nape-js uses a sequential-impulse (Gauss–Seidel) velocity solver with a position
correction pass — the same family as Box2D.

**Sleeping** — a body that has barely moved for long enough is put to sleep and
skipped by the solver until something wakes it. This is the single biggest
performance win in a settled scene. A sleeping body has zero arbiters, which
matters when you use contacts for ground detection.

**Determinism** — `space.deterministic = true` makes the engine sort internal
lists so that the same inputs produce the same outputs. In nape-js this holds on
the **same platform** (same machine/browser build); it is not bit-identical
across platforms because trig functions differ by an ULP between V8 builds.

---

## Collision

**Broadphase** — the cheap first pass that finds *candidate* overlapping pairs
using bounding boxes. Selected with `space.broadphase = Broadphase.X`, where X is
`DYNAMIC_AABB_TREE` (the default, good general purpose), `SWEEP_AND_PRUNE`, or
`SPATIAL_HASH` (best for dense scenes of similarly sized shapes).

**Narrowphase** — the exact second pass on the candidate pairs: does this circle
really touch that polygon, and if so where and along which normal?

**AABB** — axis-aligned bounding box. The cheap rectangle around a shape used by
the broadphase and spatial queries.

**Arbiter** — the object representing an ongoing interaction between two
shapes. Holds the contact points, the collision normal and the accumulated
impulses. `space.arbiters` and `body.arbiters` expose them — the usual way to
answer "what is this body touching, and how hard?"

**Contact** — a single point of touch inside an arbiter, with its own normal and
tangent impulse.

**Collision normal** — the direction along which two shapes are being pushed
apart. Its sign depends on which body is `body1` vs `body2` in the arbiter, so
ground-detection code must normalise for that.

**CCD (continuous collision detection)** — sweeping a fast body along its path
within a step instead of only testing its start and end positions. Prevents
tunneling. Opt in with `body.isBullet = true`; it is not free, so use it on
bullets, not on everything.

**Tunneling** — a fast or thin body passing through a wall because at the start
of the step it was in front of it and at the end behind it, with no overlap
sampled in between.

**TOI (time of impact)** — the fraction of the step at which a swept body first
touches something. What CCD computes.

**Sensor** — a shape that detects overlaps but produces no collision response.
Trigger volumes, pickup zones, checkpoints. `shape.sensorEnabled = true`, or use
the `TriggerZone` helper.

---

## Materials & filtering

**Material** — elasticity (bounciness), dynamic friction, static friction,
density, and rolling friction. Constructor order is
`Material(elasticity, dynamicFriction, staticFriction, density, rollingFriction)`
— a density of 0 gives a zero-mass body and an error.

**Elasticity** — restitution/bounciness. 0 = no bounce, 1 = (theoretically)
no energy loss. Values above ~0.9 tend to look wrong and can inject energy.

**InteractionFilter** — bitmask-based rules deciding which shapes collide,
sense or interact as fluid with which. Four pairs of `collisionGroup` /
`collisionMask` style fields (collision, sensor, fluid). Two shapes interact
when each one's group is in the other's mask.

**InteractionGroup** — a hierarchical alternative to bitmasks: put shapes in a
group with `ignore = true` and they stop colliding with each other (ragdoll
limbs being the classic case) without spending filter bits.

**FluidProperties** — density and viscosity carried by a shape with
`fluidEnabled = true`. Bodies submerged in it get buoyancy and drag.

---

## Forces & motion

**Force** — continuous push, applied over time, measured in mass × distance /
time². `body.force = new Vec2(x, y)`. It **persists across steps** — assign it
every frame while it should act, and clear it when it shouldn't. There is no
`applyForce()` method.

**Impulse** — an instantaneous change of momentum: a hit, a jump, an explosion.
`body.applyImpulse(new Vec2(x, y))`.

**Torque / angular velocity** — rotational equivalents. `body.angularVel` is
radians per second.

**Centre of mass (COM)** — the mass-weighted centre of a body. Note that
`shape.localCOM` means *offset from the body origin* for Circle and Capsule, but
the polygon's *centroid* for Polygon — a classic renderer bug.

---

## Constraints

**Constraint / joint** — a rule restricting the relative motion of two bodies,
solved every step. nape-js has Pivot, Distance, Weld, Angle, Motor, Line,
Pulley and Spring joints, plus `UserConstraint` for writing your own.

**Anchor** — the attachment point of a joint, given in each body's *local*
coordinates.

**Stiff vs soft** — a stiff constraint is solved as a hard rule; a soft one
(`stiff = false`, plus `frequency` and `damping`) behaves like a spring. Softening
is the standard fix for jitter when a joint fights another constraint, such as a
rope pulling against the floor.

**Breakable constraint** — set `breakUnderForce` (with `maxForce`) or
`breakUnderError` (with `maxError`) and the joint breaks when the limit is
exceeded, firing a `BREAK` event to a `ConstraintListener`. Without the
`breakUnder*` flag the limit only clamps the joint.

**Slack** — a joint whose current state is inside its allowed range applies no
force at all. An `AngleJoint` with `jointMin < jointMax` is a pure range limit
with no spring inside the window; use `jointMin === jointMax` when you want a
force that always pulls toward a target.

---

## Callbacks

**CbType** — a tag you attach to interactors so listeners can filter on it
("player", "enemy", "pickup"). Listeners match on CbType, not on object
identity.

**CbEvent** — `BEGIN`, `ONGOING`, `END`, `WAKE`, `SLEEP`, `BREAK`.

**InteractionListener** — fires on collision/sensor/fluid interactions between
two CbTypes.

**PreListener** — runs *before* the collision is solved and can accept, ignore
or defer it. This is how one-way platforms and conditional pass-through work.

**ListenerType / InteractionType / OptionType** — the enums selecting which kind
of listener, which kind of interaction (`COLLISION`, `SENSOR`, `FLUID`, `ANY`)
and which CbType sets a listener applies to.

---

## Queries

**Raycast** — shoot an infinitely thin ray and find what it hits.
`space.rayCast` (first hit) / `rayMultiCast` (all hits).

**Convex cast / shapecast** — sweep an entire shape along a path rather than a
ray. Answers "would this character fit if it moved here?"

**Point / AABB query** — `bodiesUnderPoint`, `bodiesInAABB`, `shapesInAABB`, etc.

---

## nape-js internals

**ZPP_\*** — the internal implementation classes (`ZPP_Space`, `ZPP_Body`, …).
`zpp_` is a Haxe-era prefix meaning "private package". Every public object has a
`zpp_inner` pointing at its internal counterpart. You normally never touch
these; the renderers and some demos do, which is why they can't be renamed.

**Weak Vec2** — `Vec2.weak(x, y)` creates a vector that the engine automatically
disposes after consuming it. Convenient for one-shot arguments; never keep a
reference to one.

**Pooling** — the engine recycles Vec2s, arbiters and internal nodes rather than
allocating fresh objects, to keep GC pressure low. This is why `dispose()`
exists and why using a disposed object throws.
