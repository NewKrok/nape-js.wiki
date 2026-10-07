# Contributing & Project Layout

The canonical contributor document is
**[CONTRIBUTING.md](https://github.com/NewKrok/nape-js/blob/master/CONTRIBUTING.md)** —
read that before opening a PR. This page is the orientation around it: how the
repo is shaped, where things live, and what to expect from review.

---

## Repo layout

nape-js is an npm-workspaces monorepo. The root `package.json` is private and
fans scripts out with `npm run <x> --workspaces --if-present`.

```
packages/
  nape-js/          # @newkrok/nape-js — the published engine
    src/            #   public API wrappers + native/ internals
    tests/          #   vitest suites
    dist/           #   build output (tsup)
  nape-pixi/        # @newkrok/nape-pixi — PixiJS v8 integration
templates/
  platformer/       # runnable multi-renderer starter (Canvas2D / Three.js / PixiJS)
benchmarks/         # cross-package performance suite
docs/               # GitHub Pages site (napejs.org)
  demos/            #   85 demo sources — one file each
  guides/           #   cookbook, troubleshooting, anti-patterns, architecture, …
scripts/            # repo tooling (release driver, site page generator)
```

Each published package owns its own `package.json` and build config, and is
versioned and released independently.

### Inside `packages/nape-js/src/`

```
phys/  shape/  constraint/  callbacks/  dynamics/  geom/  space/   ← public API wrappers
native/                                                            ← internal ZPP_* classes
core/engine.ts → ZPPRegistry.ts + bootstrap.ts                     ← registration
```

The two-layer split is inherited from the original Haxe engine: a public wrapper
object holds a `zpp_inner` pointing at the internal implementation. The
[architecture guide](https://github.com/NewKrok/nape-js/blob/master/docs/guides/architecture.md)
explains the registration flow, the factory-callback pattern, the ESM circular
dependency constraints, and the rules about where `any` is allowed. Read it
before touching anything under `native/`.

---

## Development setup

```bash
git clone https://github.com/NewKrok/nape-js
cd nape-js
npm install          # installs all workspaces
npm test             # vitest across both packages
```

To work on the docs site and demos, serve the `docs/` directory with any static
server and open it in a browser; demos are plain ES modules with no build step.

---

## The pre-push checklist

All five must pass before a push. CI runs the same set, so running them locally
just saves a round trip.

```bash
npm run format:check   # Prettier (auto-fix with `npm run format`)
npm run lint           # ESLint
npm test               # Vitest — thousands of engine tests plus the pixi adapter suite
npm run typecheck      # tsc --noEmit on both packages — catches what the tsup DTS build tolerates
npm run build          # tsup — DTS generation must succeed
```

`npm run typecheck` builds nape-js first, because nape-pixi resolves its types
from `dist/`.

---

## Commit conventions

Releases are automated from conventional-commit prefixes, so the prefix you
write decides the version bump:

| Prefix | Bump |
|---|---|
| `fix:` | patch |
| `refactor:`, `perf:` | patch |
| `feat:` | minor |
| `!:` or `BREAKING CHANGE` | major |
| `docs:`, `test:`, `chore:` | no release on its own |

Tags are per package: `nape-js-v3.42.3`, `nape-pixi-v0.1.4`. A package only
releases when commits since its own last tag touched files under
`packages/<name>/`. Preview what would publish with:

```bash
node scripts/ci/release.mjs --dry-run
```

---

## How review works

Every PR is reviewed collaboratively with [Claude Code](https://www.anthropic.com/claude-code)
using a checked-in playbook
([`.claude/skills/pr-review/SKILL.md`](https://github.com/NewKrok/nape-js/blob/master/.claude/skills/pr-review/SKILL.md)).
The review covers scope, the linked issue's acceptance criteria item by item,
engine safety, the full pre-push checks on a rebased branch, and a runtime smoke
test. You don't run it yourself — but knowing what's checked helps.

**Blockers** — engine changes that weaken existing invariants or mid-step
guards; unmet acceptance criteria; security problems; failing checks; reverts of
unrelated code (the classic stale-fork symptom).

**Housekeeping** — needs a rebase, Prettier formatting, a missing `Closes #N`.

**Nits** — style alignment, redundant defensive code, doc polish. Suggestions,
not requirements.

One rule worth repeating: **don't change engine source in a test-only PR.** If a
test needs the engine to permit something it currently throws on, that's a design
discussion — open an issue first.

---

## Good first contributions

- **A demo.** The `docs/demos/` directory has 85 single-file demos; adding one is
  self-contained and doesn't touch the engine. Several open issues are demo
  requests. Run `npm run build:site-pages` afterwards to regenerate the site pages.
- **A cookbook recipe.** If you solved something non-obvious, the
  [cookbook](https://github.com/NewKrok/nape-js/blob/master/docs/guides/cookbook.md)
  is the right home for it.
- **Tests.** Coverage sits around 96% statements / 90% branches, and CI fails
  if it drops below the floors in `packages/nape-js/vitest.config.ts`. Much of
  what is left is defensive or numerically unreachable, so prefer behavioural
  tests checked against an independent oracle over chasing the number — see the
  [testing guide](https://github.com/NewKrok/nape-js/blob/master/docs/guides/testing.md#coverage).
- **A troubleshooting entry.** If something cost you an afternoon, it will cost
  someone else one too.

Check the [open issues](https://github.com/NewKrok/nape-js/issues) — demo
requests are labelled by their `P<N>` roadmap number and are usually
well-specified.

---

## Roadmap and direction

[ROADMAP.md](https://github.com/NewKrok/nape-js/blob/master/ROADMAP.md) tracks
priorities, and is unusually explicit about what was *cancelled* and why — worth
reading before proposing a large feature. The active priorities are demo /
example growth and test coverage; bundle-size reduction (a slim core entry) and
a Phaser adapter were cancelled in 2026-09, and a React/R3F integration sits in
the long tail.

Demo-front growth is deliberately paused: the grid is saturated, and the
investment has shifted toward discoverability and onboarding rather than feature
depth.

---

## Questions

Open a [discussion](https://github.com/NewKrok/nape-js/discussions) or an issue.
Draft PRs are welcome — push early, request review when ready.
