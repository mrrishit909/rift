# Rift: What Does a Six-Second Rupture Look Like From Bedrock to Street?

A seismic risk and subsurface infrastructure digital twin: a scripted Blender infrastructure shaft and building kit, a synthetic fault rupture with real attenuation and cascading utility failure, and a descent through soil, sediment, rock and bedrock that hands off, without a cut, into the operational street map.

- Live demo: https://mrrishit909.github.io/projects/rift/demo/
- Case study: https://mrrishit909.github.io/projects/rift/

## What is real and what is not

Everything is synthetic: the rupture, the 36 buildings and the 14 infrastructure nodes come from a seeded generator. Not built: PostGIS (the demo reads JSON), FastAPI (a Node API serves the same contract), WebGPU compute, auth, a measurement on a physical GPU.

## What is in the repository

One repository holds the whole pipeline, from the 3D assets to the site.
- A scripted asset: `model/build.py` builds an infrastructure shaft (collar, ladder, glow cap) and a five-variant building kit, exports GLBs and renders a poster still.
- A validator: `model/validate.py` re-imports the GLBs into an empty scene and fails on a missing node, an orphan or a size budget breach.
- A domain model: deterministic stratigraphy noise, a magnitude/distance/depth attenuation function, a rupture envelope (ramp during the rupture, exponential decay after), and per-building risk plus per-edge cascading infrastructure failure, all pure and unit-tested.
- A browser runtime that colors buildings by live risk, colors infrastructure shafts by whether an adjoining line has failed, and renders the fault plane's fracture and the epicenter's energy wave as GPU shaders driven by the same simulation clock the HUD reads.
- An intro on the wall clock with a skip control from the first frame, ending in a light mask centered on the same screen point the fault occupied through the whole descent.
- Fallbacks: a poster still for no WebGL or a lost context, static keyframes for reduced motion, and a table for every canvas fact.

## Stack

- Blender 4.5 (Python, headless)
- glTF / GLB
- TypeScript
- Next.js 16 (static export)
- React Three Fiber / three.js
- GLSL stratigraphy + fault shaders
- GSAP
- Node (http + ws)
- OpenAPI 3.1
- Playwright
- 17 unit/API tests, 17 e2e tests

## Run it

Needs Node 24.

```
npm ci
npm run seed        # writes the seeded synthetic data
npm run typecheck
npm test            # unit and API tests
npm run build       # static export of the web app
npm run e2e         # Playwright, needs a build
```

`npm run model` rebuilds the 3D assets with Blender 4.5 in the background; the script expects Blender at `~/Applications/Blender.app`.

`apps/api` serves the same data over HTTP and WebSocket for a future server deployment; the public demo is static and does not use it.

## Documents

- [`docs/architecture.md`](docs/architecture.md)
- [`docs/asset-contract.md`](docs/asset-contract.md)
- [`docs/performance-report.md`](docs/performance-report.md)
- [`docs/qa-report.md`](docs/qa-report.md)
