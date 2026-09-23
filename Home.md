# nape-js Wiki

**A fully typed 2D physics engine for TypeScript & JavaScript** — the actively
maintained successor to [Nape](https://github.com/deltaluca/nape), Luca
Deltodesco's Haxe physics engine, rewritten from the ground up in pure
TypeScript.

```bash
npm install @newkrok/nape-js
```

- 📦 [npm](https://www.npmjs.com/package/@newkrok/nape-js) · 🌐 [napejs.org](https://napejs.org/) · 📖 [API reference](https://napejs.org/api/) · 🎮 [85 live demos](https://napejs.org/examples/)

---

## What this wiki is

The wiki is the **orientation layer**. The reference documentation lives on
[napejs.org](https://napejs.org/) and in the repo under `docs/guides/` — this
wiki exists to answer the questions that come *before* the reference:
*Is this the right engine for me? How do I get from Haxe Nape to nape-js? Why
does my body fall through the floor? What does "arbiter" mean?*

Pages here are hand-written and wiki-only. Where the repo already says it
better, we link rather than copy — so nothing here goes stale behind the code.

---

## Start here

| If you are… | Read |
|---|---|
| New to nape-js | **[[Getting Started]]** — install, first simulation, the render loop |
| Coming from Haxe Nape | **[[Migrating from Nape (Haxe)]]** — what changed, what didn't, what's new |
| Comparing engines | **[[Engine Comparison]]** — nape-js vs Matter.js, Planck.js, Rapier, Box2D |
| Stuck on something | **[[FAQ]]** · **[[Known Issues & Gotchas]]** |
| Unsure what a term means | **[[Glossary]]** |
| Wanting to contribute | **[[Contributing & Project Layout]]** |

---

## The official documentation

Everything below is maintained in the repository and published to the docs site.
These are the canonical sources — the wiki never duplicates them.

### Reference

| Doc | What's in it |
|---|---|
| [API Reference](https://napejs.org/api/) | Generated TypeDoc for every public class, method and type |
| [README](https://github.com/NewKrok/nape-js/blob/master/README.md) | Install, quick start, the full class tables, helpers, serialization, replay, worker |
| [`llms.txt`](https://napejs.org/llms.txt) / [`llms-full.txt`](https://napejs.org/llms-full.txt) | Machine-readable API digest — paste into an LLM to give it accurate nape-js knowledge |

### Guides

| Guide | What's in it |
|---|---|
| [Cookbook](https://github.com/NewKrok/nape-js/blob/master/docs/guides/cookbook.md) | ~35 copy-paste recipes: platformer character, ragdoll, rope, vehicle, fluid, raycast, fracture, particles, conveyor, breakable joints, save/load, replay, worker, CCD, profiling |
| [Troubleshooting](https://github.com/NewKrok/nape-js/blob/master/docs/guides/troubleshooting.md) | Symptom-first fixes — tunneling, null raycasts, jitter, unstable stacks, slope sliding, slow worker, fluid not working |
| [Anti-Patterns](https://github.com/NewKrok/nape-js/blob/master/docs/guides/anti-patterns.md) | What *not* to do, and the measured reason why |
| [Architecture](https://github.com/NewKrok/nape-js/blob/master/docs/guides/architecture.md) | Internals — the public/ZPP layer split, registration flow, factory callbacks, tree shaking |
| [Multiplayer](https://github.com/NewKrok/nape-js/blob/master/docs/guides/multiplayer-guide.md) | Server-authoritative architecture, binary protocol, client prediction, deployment |
| [Replay](https://github.com/NewKrok/nape-js/blob/master/docs/guides/replay-guide.md) | `Recorder` / `Player` / `encodeReplay`, the determinism contract, scrubbing, sizing |
| [Testing](https://github.com/NewKrok/nape-js/blob/master/docs/guides/testing.md) | Vitest setup, test patterns, coverage |
| [Workflow](https://github.com/NewKrok/nape-js/blob/master/docs/guides/workflow.md) | Build system, CI/CD, commit conventions, release pipeline |

### Demos

The docs site is a ladder from engine technique to shipped product:

| Tier | What | Where |
|---|---|---|
| Physics demos | Technique demos — joints, fluids, fracture, raycasting, soft body, determinism | [examples?cat=physics](https://napejs.org/examples/?cat=physics) |
| Gameplay slices | Playable demos isolating one mechanic — character controller, pinball, slingshot, vehicles | [examples?cat=game](https://napejs.org/examples/?cat=game) |
| Complete games | Multi-system games in one file each — AI, waves, cameras, 3D rigs | [napejs.org/games](https://napejs.org/games/) |
| Shipped games | Released titles running nape-js in production | [napejs.org/showcase](https://napejs.org/showcase/) |

Every demo has its own page with a full-size canvas, Canvas2D / Three.js /
PixiJS renderers, the source, and CodePen / StackBlitz export.

---

## Packages

| Package | What it is |
|---|---|
| [`@newkrok/nape-js`](https://www.npmjs.com/package/@newkrok/nape-js) | The physics engine — rigid bodies, constraints, collision, fluids, deterministic simulation |
| [`@newkrok/nape-pixi`](https://www.npmjs.com/package/@newkrok/nape-pixi) | PixiJS v8 integration — `BodySpriteBinding`, `FixedStepper`, `PixiDebugDraw`, `WorkerBridge` |

The repo also ships [`templates/platformer/`](https://github.com/NewKrok/nape-js/tree/master/templates/platformer)
— a runnable multi-renderer starter you can clone or open in StackBlitz.

---

## Getting help

- 🐛 [Issues](https://github.com/NewKrok/nape-js/issues) — bugs and feature requests
- 💬 [Discussions](https://github.com/NewKrok/nape-js/discussions) — questions and ideas
- 🗺️ [Roadmap](https://github.com/NewKrok/nape-js/blob/master/ROADMAP.md) — what's planned and what was deliberately cancelled

## Credits & license

Originally created in Haxe by **Luca Deltodesco**. Ported to TypeScript and
maintained by **Istvan Krisztian Somoracz** ([@NewKrok](https://github.com/NewKrok)).
MIT licensed.

If nape-js saves you time, you can support the work via
[GitHub Sponsors](https://github.com/sponsors/NewKrok) or [Ko-fi](https://ko-fi.com/newkrok).
