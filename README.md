# webgl lab

Single-file GPU demos, no build step, no dependencies. Each one is a folder with an
`index.html` you can open offline; they share nothing but this repository. The root
`index.html` is a card list with a category filter (`field` / `life` / `math` / `phys` /
`render`) and a search box over names and techniques.

**Adding a demo:** drop a folder with one `index.html`, then add a card to the root page with
`data-cat` and `data-k` (space-separated keywords, both languages) or the filter will not find
it. Give the card unique i18n keys — two demos sharing a prefix silently overwrite each other
and one card shows the other's text.

<https://yusiwen.cn/webgl-lab/>

Everything is bilingual: the index and both demos carry a `中 / EN` button in the top-left
corner (`?lang=zh|en` also works). The choice is stored in `localStorage` under
`webgl-lab.lang`, so it follows you from the index into a demo — and it is duplicated as a
20-line inline script in each file rather than shared, because a demo must stay runnable as
a single file.

| demo | what it is | live |
|---|---|---|
| **Fluid** | WebGL2 stable fluids you can stir with the mouse | <https://yusiwen.cn/webgl-lab/fluid/> |
| **Lenia** | continuous cellular life — colonies that grow and colonise the dish | <https://yusiwen.cn/webgl-lab/lenia/> |
| **Particle Life** | asymmetric pairwise forces; cells, membranes, chases | <https://yusiwen.cn/webgl-lab/particle-life/> |
| **Reaction** | Gray-Scott reaction-diffusion — coral, labyrinths, worms | <https://yusiwen.cn/webgl-lab/reaction/> |
| **Julia** | escape-time fractal; the pointer sets `c` | <https://yusiwen.cn/webgl-lab/julia/> |
| **Slime** | 262k Physarum agents, one rule each — a transport network | <https://yusiwen.cn/webgl-lab/slime/> |
| **Blob** | raymarched SDF liquid metal, smooth-min spheres | <https://yusiwen.cn/webgl-lab/blob/> |
| **Lorenz** | chaotic attractor — 37k particles, one ODE | <https://yusiwen.cn/webgl-lab/lorenz/> |
| **Cloth** | Verlet + constraint relaxation, drag it around | <https://yusiwen.cn/webgl-lab/cloth/> |
| **Galaxy** | Barnes-Hut N-body — 10k stars, O(n log n) | <https://yusiwen.cn/webgl-lab/galaxy/> |
| **Boids** | 3D flocking — separation, alignment, cohesion | <https://yusiwen.cn/webgl-lab/boids/> |
| **Ripple** | 2D wave equation — ping-pong floats, refraction | <https://yusiwen.cn/webgl-lab/ripple/> |
| **Mandelbulb** | 3D fractal — distance estimator + orbit traps | <https://yusiwen.cn/webgl-lab/bulb/> |
| **Curl** | Divergence-free flow field + accumulative trails | <https://yusiwen.cn/webgl-lab/curl/> |
| **Clouds** | Volumetric raymarching — fBm density, light march | <https://yusiwen.cn/webgl-lab/clouds/> |
| **Sand** | Falling-sand cellular automaton — 6 materials | <https://yusiwen.cn/webgl-lab/sand/> |
| **Rigid** | 2D rigid-body physics — SAT + sequential impulses | <https://yusiwen.cn/webgl-lab/rigid/> |
| **Truchet** | Endless arc loops — tiles that join into closed paths | <https://yusiwen.cn/webgl-lab/truchet/> |

---

## Fluid — WebGL2 stable fluids

[![Fluid — WebGL2 stable fluids](fluid/assets/screenshot.jpg)](fluid/index.html)

Live demo: **<https://yusiwen.cn/webgl-lab/fluid/>**

A single-file fluid simulation you can stir with the mouse. Everything runs on the GPU:
semi-Lagrangian advection, vorticity confinement, a 20-iteration Jacobi pressure solve,
dye advected at 1024², and a thresholded 5-level bloom. No build step, no dependencies,
no network access — `index.html` is the whole thing.

![demo](fluid/assets/demo.gif)

## Run

```sh
open fluid/index.html      # macOS
xdg-open fluid/index.html  # Linux
# or serve the whole lab, if your browser dislikes file:// + WebGL:
python3 -m http.server 8000
```

Requires a browser with WebGL2 and `EXT_color_buffer_float`. Without it the demo falls
back to RGBA8 targets and looks distinctly worse.

## Controls

| | |
|---|---|
| drag (mouse / touch) | inject velocity; the dye just makes it visible |
| PALETTE | six colour presets; each new stroke takes one colour |
| SWIRL | vorticity confinement strength (default 30) |
| GLOW | bloom strength (default 1.0) |
| TURB | dye dissipation (default 1.35) |
| CLEAR | wipe the dye field |
| ☰ | collapse the panel |

Until the first interaction the simulation drives itself with random bursts.

## How it works

Per frame, in this order:

```
curl → vorticity confinement → divergence → 20× Jacobi pressure → subtract gradient
     → advect velocity → advect dye → bloom prefilter → 5× down → 5× up → composite
```

| piece | what it is |
|---|---|
| advection | trace backwards along the velocity, sample the old field; stable for any `dt`, at the price of blur |
| projection | Helmholtz–Hodge: solve `∇²p = ∇·w` approximately, then `u = w - ∇p` |
| vorticity confinement | `f = ε·(N × ω)` with `N = ∇|ω|/|∇|ω||`; puts swirls back that advection ate |
| bloom | soft-knee threshold, then a 5-level downsample/upsample chain added on top of the dye |
| composite | `1 - exp(-c)` tone curve, a little saturation push, vignette, gamma 2.2, dithering |

Two decisions do most of the work:

- **Velocity runs at 192², dye at 1024²** (28× more dye texels than simulation cells). The
  dye only needs a smooth velocity field to ride; the eye watches the dye, not the solver.
- **Bloom starts with a threshold**, not a blur. Without the prefilter the whole frame is
  low-passed and added back to itself, i.e. fog.

## Parameters

| constant | value | note |
|---|---|---|
| `SIM_RES` | 192 | grid resolution of the short side |
| `DYE_RES` | 1024 (512 on touch) | dye texture, short side |
| `PRESSURE_ITER` | 20 | Jacobi iterations per frame |
| `BLOOM_LEVELS` | 5 | mip count of the bloom chain |
| velocity dissipation | 0.22 | per second |
| DPR cap | 1.75 | canvas backing store |
| splat radius | 0.0017 | gaussian sigma is `sqrt(radius)/2` |

## What vorticity confinement is worth

Same splat, 150 frames, `dt = 1/60`, a 351×192 grid (67 392 cells), only `curl` changed.
`Σ|ω|` is summed over the whole grid after the run:

| curl | Σ\|ω\| | mean \|ω\| | cells with vorticity |
|---:|---:|---:|---:|
| 0 | 844.27 | 0.0125 | 34 444 / 67 392 |
| 30 | 51 207.39 | 0.7600 | 65 156 / 67 392 |
| 60 | 317 624.38 | 4.7131 | 67 332 / 67 392 |

Left alone, advection flattens half the field to zero vorticity; the confinement term
brings it back roughly 60× over the same interval. That is the difference between smoke
that curls and smoke that fades.

## Caveats

- **20 Jacobi iterations is not converged.** No residual was measured. It looks fine because
  the error lives in the low frequencies the eye ignores; it is wrong for anything physical.
- **Vorticity confinement is not physics.** It is a visual correction (Fedkiw et al. 2001)
  that pumps energy back in at small scales.
- A four-vertex `TRIANGLE_STRIP` left a wedge unpainted on one ANGLE backend, which quietly
  poisoned every framebuffer each frame. The fullscreen pass uses six vertices and
  `TRIANGLES`.
- The dye dissipates instead of being conserved: this is a picture, not a solver.

## References

- J. Stam, *Stable Fluids*, SIGGRAPH 1999 — semi-Lagrangian advection and the projection scheme.
- R. Fedkiw, J. Stam, H. W. Jensen, *Visual Simulation of Smoke*, SIGGRAPH 2001 — vorticity confinement.
- A. J. Chorin, *Numerical solution of the Navier–Stokes equations*, Math. Comp. 22 (1968) — the projection method.
- M. J. Harris, *Fast Fluid Dynamics Simulation on the GPU*, GPU Gems ch. 38, 2004.
- P. Dobryakov, [WebGL-Fluid-Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) (MIT) — the parameter
  choices, bloom prefilter and palette idea follow this well-known implementation.

## Lenia — continuous life

[![Lenia](lenia/assets/screenshot.jpg)](lenia/index.html)

Live: **<https://yusiwen.cn/webgl-lab/lenia/>**

Bert Chan's *Lenia* (2019): Conway's Game of Life with a continuous state, a ring-shaped
convolution kernel and a smooth growth function, iterated on a torus.

```
A(t+dt) = clamp( A + dt * ( 2 * exp( -( (K*A - mu) / sigma )^2 / 2 ) - 1 ), 0, 1 )
```

`K*A` is the neighbourhood average weighted by a ring peaking at `R/2`, normalised so the
field is compared against `mu` on a `0..1` scale. Nothing else happens: no velocity, no
particles, no advection. Everything you see is that one line.

![demo](lenia/assets/demo.gif)

### Controls

| | |
|---|---|
| drag (mouse / touch) | paint a blob; colonies grow out of it |
| preset | four parameter regimes, different "species" |
| MU / SIGMA | growth centre and width — the two numbers that decide what lives |
| R | kernel radius in cells |
| SPEED | simulation substeps per frame |
| SEED / RANDOM / CLEAR | respawn colonies / new random parameters / empty the dish |

### Species

| preset | mu | sigma | R | what it does |
|---|---:|---:|---:|---|
| CELLS | 0.145 | 0.024 | 13 | packed round cells with bright membranes |
| FOLDS | 0.250 | 0.035 | 7 | convoluted folds with beaded chains |
| WORMS | 0.300 | 0.035 | 15 | thick meandering tubes |
| SPECKS | 0.100 | 0.015 | 11 | small dotted cells, tissue-section look |

### Notes

- **The grid is 192², square and independent of the canvas.** The field is drawn centred, so
  creatures keep their shape on a wide screen instead of being stretched.
- **Colonies always fill the dish.** With these parameters single-channel Lenia is bistable:
  a seed either dies or spreads until the torus is saturated. There is no sparse-glider
  regime at this scale — the famous roaming orbium needs its exact 26×26 seed, which is why
  this demo grows colonies from noise instead.
- **A blob smaller than the kernel dies.** The brush radius is ~12 cells for `R = 13`; paint
  thinner than that and the growth term never sees enough neighbourhood to fire.
- **Cost:** the convolution is a direct gather of `(2R+1)²` taps, no separable trick (the ring
  kernel is not separable). At `R = 13` that is 729 taps × 36 864 cells ≈ 27 M texture reads
  per substep, about 0.5 ms on an M4, so two substeps per frame is free.

### References

- B. W. Chan, *Lenia: Biology of Artificial Life*, Complex Systems 28(3), 2019.
- S. Rafler, *Generalization of Conway's Game of Life to a continuous domain — SmoothLife*, 2011.
- The kernel/growth parameterisation and the creature sets come from Chan's paper and the
  [Lenia repository](https://github.com/Chakazul/Lenia) (MIT).

## Particle Life

[![Particle life](particle-life/assets/screenshot.jpg)](particle-life/index.html)

Live: **<https://yusiwen.cn/webgl-lab/particle-life/>**

![demo](particle-life/assets/demo.gif)

`n` species on a torus, one asymmetric matrix `A` where `A[i][j]` is how much `i` likes `j`.
For a pair closer than `rMax` (normalised to the shorter side of the viewport):

```
f(r) = r/beta - 1                            if r < beta          (hard core, always repels)
f(r) = A[i][j] * (1 - |2r - 1 - beta| / (1 - beta))   otherwise   (a ring that peaks at r = 0.5)
```

Nothing else. Cells with membranes, chains, and predators chasing prey all come out of the
matrix. `RANDOM` re-rolls `A` and the whole ecosystem changes.

Neighbour search is a uniform grid rebuilt every frame (counting sort into flat typed
arrays), so 4 200 particles cost ~4.3 ms of physics plus ~1.8 ms of canvas drawing per frame.

Two notes worth keeping:

- **The first version was a hot gas.** The force scale was ~50× too large: particles crossed
  the interaction radius in a single frame, so no structure could ever form. A particle-life
  matrix is a *low*-acceleration system; the fix was scaling the acceleration down and
  capping speed at 0.55 % of the screen per frame.
- **Trails instead of clearing.** Fading the previous frame with `rgba(5,7,10,0.22)` plus
  additive particles gives the phosphor look for free, and hides that particles are 1.5 px.

## Reaction (Gray-Scott)

[![Reaction-diffusion](reaction/assets/screenshot.jpg)](reaction/index.html)

Live: **<https://yusiwen.cn/webgl-lab/reaction/>**

```
du/dt = Du·∇²u − u·v² + F·(1 − u)
dv/dt = Dv·∇²v + u·v² − (F + K)·v
```

Two-channel float ping-pong at 512², three iterations per frame, `Du = 0.16`, `Dv = 0.08`,
`dt = 1`, and a 9-point Laplacian whose weights sum to zero (centre −1, orthogonal 0.2,
diagonals 0.05). Only `F` and `K` matter for the shape:

| preset | F | K | pattern |
|---|---:|---:|---|
| CORAL | 0.0545 | 0.0620 | dense connected labyrinth |
| MITOSIS | 0.0367 | 0.0649 | isolated blobs that keep dividing |
| SPOTS | 0.0300 | 0.0620 | round spots on a lit field |
| WORMS | 0.0780 | 0.0610 | long thin worms that never close |

Notes:

- **`readPixels(RG, FLOAT)` on an `RG16F` attachment fails silently on ANGLE** — it returns
  zeros without setting an error you would notice. Health checks read the canvas back as
  RGBA8 instead, which is always valid.
- **Colour gain is a trap.** Mapping `v` with a gain of 4.4 pushed every band onto the top
  palette stop, so the whole field turned cream. At 2.1 the mid stops (the actual colour)
  survive.

## Julia

[![Julia set](julia/assets/screenshot.jpg)](julia/index.html)

Live: **<https://yusiwen.cn/webgl-lab/julia/>**

One fragment shader, no sim state: iterate `z ← z² + c` and colour by escape time. The
pointer sets `c`, the wheel zooms, and an idle auto-drift walks `c` along a Lissajous curve
so the picture never sits still.

- **Smooth colouring:** `n + 1 − log₂(log|z| / log 2)` instead of the raw iteration count —
  without it you get hard concentric bands.
- **`smooth` is a reserved word in GLSL.** The shader refused to compile until the variable
  was renamed; the fragment shader never ran, and the page just looked like a black canvas.
- Fill-rate bound, so the device pixel ratio is capped at 1.5 and the default is 240
  iterations; pushing to 600 still runs but drops frames on integrated GPUs.

## Slime (Physarum)

[![Slime mould](slime/assets/screenshot.jpg)](slime/index.html)

Live: **<https://yusiwen.cn/webgl-lab/slime/>**

![demo](slime/assets/demo.gif)

262 144 agents live in a 512² float texture — **one agent per texel**, updated by a fragment
shader that reads its own state with `texture()`. Each frame an agent:

1. senses the trail map at three points (`±sensorAngle` around its heading, at `reach` texels);
2. turns by `turn` towards the strongest smell, or picks a random side when both are equal;
3. steps forward by `speed` texels.

A second pass draws one point sprite per agent (positions come from `gl_VertexID` →
`texelFetch`), additively into a 1024² trail map, and a 9-tap pass diffuses the trail and
multiplies it by `decay`. That is the whole simulation — no neighbour lists, no sorting.

Defaults are the interesting regime: `sensorAngle 0.35 rad`, `turn 0.95 rad`, `reach 7`,
`decay 0.930`, `speed 0.9`. Costs **1.2 ms/frame** including the readback stall.

Notes:

- **Turn rate is what decides the shape.** At `turn 0.62` the agents lock into parallel
  lanes — a maze of stripes with no junctions, which looks fine but is a frozen state. Around
  `turn 0.95` with a shorter reach the network keeps branching and healing; that is the
  slime-mould look.
- **Diffuse less than you think.** Blending 55 % of a 9-tap average every frame erases the
  thin strands within a second; 42 % keeps them and still lets veins thicken where many
  agents pass.
- **Deposit is a low number.** 0.30 per agent per frame against `decay 0.93`, so a busy vein
  settles around a trail value of ~1 and a rare one fades out — the thinning is what makes it
  read as a network rather than as fog.

## Blob (raymarched SDF)

[![Liquid metal](blob/assets/screenshot.jpg)](blob/index.html)

Live: **<https://yusiwen.cn/webgl-lab/blob/>**

No geometry at all: a signed distance function that smooth-unions `lobes` spheres orbiting
the origin, and 110 steps of sphere tracing (`p += d * 0.92`) per pixel. Normals come from
four extra `map()` taps, occlusion from five more, and the metal reflects an analytic studio
built out of a horizon line and a ceiling of softbox panels.

- **A smooth gradient makes metal look like wet clay.** The first version reflected a plain
  sky gradient and read as plastic no matter how the tint changed — a mirror needs *edges* to
  reflect. Adding a hard horizon line and a `fract()` grid of bright panels (reflected as
  long bands across the sphere) is what finally looked like polished metal, and it costs four
  lines.
- **Blending is the toy.** `blend` drives `smin()`: at 0.1 the spheres stay separate marbles,
  at 0.8 they melt into one amoeba. Watching the moment they neck together is the demo.
- **`smoothstep` bands beat noise.** Both the panel grid and the horizon are two `smoothstep`
  calls; there is no texture in the file.
- Raymarching is fill-rate bound: DPR capped at 1.5, ~3.2 ms/frame at 1280×800 on an M4 Pro.

## Lorenz

[![Lorenz attractor](lorenz/assets/screenshot.jpg)](lorenz/index.html)

Live: **<https://yusiwen.cn/webgl-lab/lorenz/>**

![demo](lorenz/assets/demo.gif)

36 864 particles (192² state texture) each integrate the same three equations with midpoint
RK2, then deposit a point sprite into a 1024² trail canvas that decays by 0.972 per frame:

```
dx/dt = σ(y − x)          dy/dt = x(ρ − z) − y          dz/dt = x·y − β·z
```

`ρ`, `σ`, `β` are the panel sliders — move `ρ` from 28 to 40 and the two wings unwind into a
single spiral; near `ρ ≈ 24` the attractor collapses towards a fixed point. That is the demo.

- **Accumulate in a canvas, but clear it when the projection changes.** The trail canvas holds
  a *projection*; rotating the camera leaves everything on it in the old orientation, so a drag
  turns into a double-exposed mess. Clearing on `pointerdown` and decaying at 0.94 while
  dragging keeps the drag clean without blanking the view.
- **Deposit is tiny.** 0.0042 per particle per frame against `decay 0.972`: thousands of
  particles landing on the same pixel saturate an `RGBA16F` target to white within two seconds
  if you scale this up (the first version used 0.055 and the whole screen went white). The
  budget is set by `1 − decay`, not by intuition.
- **Seed on a slab, then forget the slab.** Particles start on a ring around the attractor so
  the butterfly appears in ~2 s; after 420 warm-up frames the canvas is cleared once, so the
  opening image shows orbits rather than the seeded ring.
- Cost 0.5–0.8 ms/frame.

## Cloth

[![Cloth](cloth/assets/screenshot.jpg)](cloth/index.html)

Live: **<https://yusiwen.cn/webgl-lab/cloth/>**

![demo](cloth/assets/demo.gif)

2 816 points on a 64×44 grid, integrated with position-based Verlet — there is no velocity
variable at all, only the last position:

```
x' = x + (x - x_prev)·damping + a·dt²
```

Then six relaxation passes over ~15 000 constraints of three families: **structural** (right and
down neighbours), **shear** (both diagonals) and **bend** (two cells away). Each pass moves both
endpoints halfway back to the rest length, and the pin at the top edge has infinite mass. Normals
come from finite differences on the grid; the surface is shaded two-sided.

- **Bend constraints are not optional.** With structural + shear only, the sheet folds into a
  string of spaghetti the moment it is pushed; the two-away constraints are what give it the
  memory of a flat sheet. They also make the `stiffness` slider meaningful: `1×` is almost
  liquid, `12×` is nearly inextensible.
- **Do not cull back faces.** The sheet is a two-sided surface, and `CULL_FACE` with the grid's
  winding makes half the cloth disappear as it curls towards the camera.
- **A dragged point must be a spring, not a pin.** Snapping the grabbed vertex to the pointer
  every frame turns the sheet into a one-pixel needle within 16 ms — the fix is a target the
  vertex chases at ~30 % per frame, which is also what makes the pull feel like fabric.
- **Wind has to be in the same units as gravity** (`force · dt²`). The first version scaled the
  wind term by `dt²` alone and it was two orders of magnitude too small — the sheet was perfectly
  still at every slider position.
- Physics costs ~2 ms/frame for 2 816 points × 6 iterations in plain JS; the GPU only draws.

## Galaxy (Barnes-Hut N-body)

[![Galaxy](galaxy/assets/screenshot.jpg)](galaxy/index.html)

Live: **<https://yusiwen.cn/webgl-lab/galaxy/>**

![demo](galaxy/assets/demo.gif)

10 000 stars on circular orbits in an exponential disk, integrated with velocity Verlet. The
only interesting part is the force evaluation:

```
open a quadtree node; d = distance to its centre of mass
if (nodeSize / d < θ)  treat it as one point mass      // 20 000 nodes -> a few hundred
else                   descend into its four children
```

θ = 0.95 leaves ~150 nodes visited per star instead of 10 000. The tree lives in flat typed
arrays (`nMass`, `nComX/Y`, `nCx/Y`, `nHalf`, `nBody`, `nChild` with four slots per node),
built in one pass and aggregated bottom-up in reverse BFS order — no objects, no allocation
per frame.

| θ | build | force | total, 10k stars |
|---|---:|---:|---:|
| 0.70 | 0.9 ms | 7.1 ms | 8.0 ms |
| 0.95 | 0.9 ms | 4.7 ms | 5.6 ms |
| 1.15 | 0.8 ms | 3.2 ms | 4.0 ms |

- **One tree build and one force evaluation per step, not two.** The textbook
  kick-drift-kick needs a fresh force after the drift; reusing the accelerations for the next
  step's opening half-kick is the same second-order scheme for half the cost. Doing it the
  book way doubled the frame time for no visible difference.
- **`smoothstep` on density makes a white square.** The core saturates, `smoothstep(0.7, 1.6, d)`
  clips it to a flat plateau and the brightest object in the scene becomes a rectangle. Mapping
  through `1 - exp(-d)` saturates softly and keeps a round core.
- **Tint by orbital radius, not by speed.** Inside a disk every star moves at a comparable
  speed, so a speed ramp paints the whole galaxy one colour; radius gives the warm-centre /
  cool-arms look for free.
- The pointer is just an extra point mass (0.02 of the total) added inside `computeForces` — no
  special case elsewhere in the loop.

## Boids (3D flocking)

[![Boids](boids/assets/screenshot.jpg)](boids/index.html)

Live: **<https://yusiwen.cn/webgl-lab/boids/>**

![demo](boids/assets/demo.gif)

3 000 birds in a box, three local rules, one spatial hash rebuilt every frame (linked lists in
two `Int32Array`s, one cell per perception radius, 3×3×3 scan). Each bird sums its neighbours'
velocities and positions and turns the result into an acceleration; the only non-local terms are
a soft shove back from the walls and the pointer.

- **Align to the average *direction*, not the average velocity vector.** This one cost an hour:
  summing neighbour velocities and steering at the mean looks right, but when headings cancel the
  mean vector collapses to zero, so the only effect left is a brake — and the minimum-speed clamp
  then rescales every bird back along the heading it already had. The flock freezes as a gas at
  polarisation ≈ 0.08 no matter how the weights are tuned. Normalising the mean direction first
  (desired velocity = mean direction × cruise speed) took the *same* code from 0.08 to 0.51–0.77.
- **Measure the flock, do not squint at it.** `polarisation = |Σ v̂| / N` (1 = one flock, ~0 = gas)
  plus the bounding extent turned "it feels wrong" into a number to sweep; a brute-force
  neighbour probe proved the spatial hash was fine and the force assembly was not.
- **The hash cell size must equal the perception radius**, or the 3×3×3 scan misses neighbours the
  rules are supposed to see. Let it follow the slider instead of hard-coding 0.45.
- **`gl_PointSize` is not set for you.** The birds were single invisible pixels until the vertex
  shader set it — and a literal previous→current segment is 0.012 units long, i.e. sub-pixel, so
  the trail is an exponential tail over ~10 frames rather than the last position.
- Separation has to be a unit vector per neighbour, never `1/d²`: at close range the raw
  inverse-square reaches hundreds and the flock detonates.
- ~2 ms/frame for 3 000 birds in plain JS; the GPU draws 6 000 line vertices plus 3 000 points
  additively.

## Ripple (2D wave equation)

[![Ripple](ripple/assets/screenshot.jpg)](ripple/index.html)

Live: **<https://yusiwen.cn/webgl-lab/ripple/>**

![demo](ripple/assets/demo.gif)

A 512² height field stepped with `h_next = 2h - h_prev + c²∇²h` on a five-point stencil,
ping-ponged between two RGBA16F textures (the two previous heights live in `.r` and `.g`, so one
texture is enough state). Walls mirror their inside neighbour, so waves reflect instead of dying at
the edge; the pointer and the rain queue up to eight gaussian impulses that the step pass stamps in.

The surface is shaded by refracting a procedural tiled floor through it: normals from the height
gradient, a displaced lookup into the tile pattern, plus a Blinn-ish specular and a crest glow.

- **An array uniform has to be looked up with its `[0]` index.** `getUniformLocation(p, "uDrop")`
  returns `null` for `uniform vec4 uDrop[8]` on some drivers, and `gl.uniform4fv(null, …)` is a
  **silent no-op** — no error, no warning, the drops simply never arrive and the water stays a
  mirror. Look the location up from `getActiveUniform().name` (which may or may not carry the
  suffix) and fall back to `name + "[0]"`. Same family of bug as `readPixels` on a float
  attachment: WebGL prefers to do nothing quietly.
- **Check the units of a gaussian blob.** The drop radius was authored in uv (0.02) but used as a
  texel radius, so the impulse was ~1/50 of a texel wide and `exp(-400)` rounded it to exactly
  zero at every sample. Cost: an hour of staring at a field that "should" be moving. The fix is one
  multiply (`r = dp.z * SIM`).
- **Measure the field, not the picture.** `probe()` reads the RGBA16F state back with
  `readPixels(RGBA, FLOAT)` — this *does* work on ANGLE where RG16F did not — and reports min/max/
  mean. A `raw` mode that paints `abs(h)` straight to the screen separates "the sim is dead" from
  "the shading is dead"; without it the flat image is ambiguous.
- Amplitude tuning is real work: a -0.02 dent is invisible once it is turned into a normal
  (`hx * 46`), so the visible scale is ~0.2–0.3, and the normal/refraction multipliers have to come
  down as the amplitude goes up or the water turns into blobs of glass.
- Two explicit steps per frame keeps the wave scheme stable at 60 Hz (c²·dt² stays small) and makes
  the propagation read as water rather than syrup.

## Mandelbulb (3D fractal)

[![Mandelbulb](bulb/assets/screenshot.jpg)](bulb/index.html)

Live: **<https://yusiwen.cn/webgl-lab/bulb/>**

![demo](bulb/assets/demo.gif)

Nothing is tessellated: `bulb()` runs the power-p iteration and carries the derivative `dr`, so
`0.5 · log(r) · r / dr` is a lower bound on the distance to the surface. The main loop takes
0.85 × that step until it lands inside a tolerance — the fractal *is* the geometry. Normals come
from six extra DE evaluations, ambient occlusion from four more along the normal, and the colour
from an orbit trap (the closest each orbit came to an axis) plus the iteration at which it
escaped.

- **Sample the middle of the frame when you measure.** `stats()` read a 160×100 block at the
  origin of the framebuffer, which is the **bottom-left corner** — pure background. Everything
  looked black, and I spent a while hunting a shading bug in a renderer that was working
  perfectly. Read the centre, or the whole frame.
- **A palette needs hue separation, not brightness separation.** Mixing orange (`0.62, 0.13, 0.03`)
  with cream (`1.0, 0.74, 0.38`) gives one flat brown no matter how wide the banding range is;
  two warm tones of different lightness are the same brown. Blue→amber or violet→pink read as
  colour, and the trap bands finally show.
- **A high-frequency driver on a low-resolution render is sandpaper.** `sin(log(trap) * 2.6)`
  oscillates faster than the pixel grid, so it aliased into grain that looked like noise rather
  than surface. Escape depth (smooth, low frequency) for the albedo regions, plus a slow marble
  vein, is what makes a fractal read as a material.
- **Ambient occlusion has to eat the ambient term.** Tinting the albedo and leaving a constant
  ambient is what turns a fractal into a potato; `amb = 0.14 + 0.52·ao²` and a key light scaled by
  `0.4 + 0.6·ao` gives depth with the same geometry.
- Render below native resolution (80 % here) into an FBO and upscale with a single bilinear tap —
  the 5-tap blur I tried first ate exactly the fine filaments that make it look like a fractal.
- Cost: 0.8 × 1280×800, 10 iterations, ~6–19 ms/frame on an M4 Pro depending on how much of the
  frame is filled. The detail slider is the performance knob.

## Curl (divergence-free flow field)

[![Curl](curl/assets/screenshot.jpg)](curl/index.html)

Live: **<https://yusiwen.cn/webgl-lab/curl/>**

![demo](curl/assets/demo.gif)

180² particles (32 k) live in an RGBA16F state texture: `.xy` position, `.z` life, `.w` age. A step
pass evaluates `curl(potential)` with six finite differences of 3D simplex noise, advects each
particle, respawns the dead or escaped ones, and ping-pongs. A second pair of textures holds the
trail: every frame it is multiplied by `fade^(dt·60)` and the particles are splatted into it
additively; the trail is what makes motion visible as silk rather than as dots.

- **Curl is what makes it look like flow.** Advecting by plain noise vectors produces sinks and
  sources where the smoke piles into blobs; the curl of a vector potential is divergence-free by
  construction, so the field can only circulate.
- **`EXT_float_blend` lied.** Blending additively into an RGBA32F target silently produced almost
  nothing on ANGLE even though the extension reported available (`litPct` fell from 96 % to 5 %
  with no GL error). Half-float accumulates correctly; the 32-bit path is not usable here. Measure
  the trail (`readPixels` on the float target works) before blaming the splat maths.
- **Bind your attribute locations explicitly.** `gl.bindAttribLocation(p, 0, 'aUv')` before linking:
  with no attributes bound the linker assigns locations itself and `vertexAttribPointer(0, …)` is
  pointing at whatever it felt like.
- Trail buffer keeps the canvas aspect (rebuilt when it drifts): a square buffer stretched to 16:10
  turns every vortex into an ellipse.
- Fade with `pow(fade, dt·60)` so the trail length is frame-rate independent, and the particles'
  brightness (`0.115` per splat) plus point size is what sets "dots" versus "silk".
- Cost: 32 k points, one 180² step pass, a 768×480 fade and a 16:10 upscale — the GPU work is
  trivial. Measure frame rate with `requestAnimationFrame`, not with `performance.now()` around
  the GL calls: the calls only queue, and `gl.finish()` does not block here, so both report ~0 ms
  while the real rate is whatever the compositor gives you.

## Clouds (volumetric raymarching)

[![Clouds](clouds/assets/screenshot.jpg)](clouds/index.html)

Live: **<https://yusiwen.cn/webgl-lab/clouds/>**

![demo](clouds/assets/demo.gif)

A slab of fog between y=0 and y=1, density from 4-octave value-noise fBm with an erosion pass at
higher frequency. Each ray takes 56 jittered steps; at every step with density it marches 5 more
toward the sun to accumulate shadow, then adds `sun·T·phase` and multiplies transmittance by
`exp(-d·dt·k)`. Everything the eye reads as "a cloud" — bright edges, dark bases, silver lining —
comes out of that integral.

- **`up = dir × right`, not `right × dir`.** The wrong order points the camera's up vector at the
  floor and renders the entire scene upside down, which looks exactly like "the cloud slab is
  above the camera" and sends you tuning density for an hour. Print the basis vectors.
- **Remap the density against something measurable.** `base - detail - (1 - cover)` with `base` ≈ 0.5
  and `detail` ≈ 0.17 leaves `d ≈ -0.05` almost everywhere: the slab renders as an empty sky with
  one bright seam. Scale the difference up and the thresholds down before adding knobs.
- **The phase function is tiny in absolute terms.** Henyey-Greenstein at 0.62 is ~0.05; a physically
  scaled sun gives a nearly black sky. Multiply the sun term by ~9 (and the ambient by ~1) until the
  deck is daylight-bright — this is a look, not a radiometric simulation.
- **Grazing rays pile up at the horizon.** Along the slab they integrate for ever and leave a bright
  sparkly seam. Cap the integrated distance (`t1 = min(t1, t0 + 9)`) instead of fighting it with
  damping.
- **Aerial perspective is one line**: `haze = 1 - exp(-t0·k)` and mix the cloud colour toward the sky
  by it. Without it the far deck is a flat white plateau.
- Keep the camera outside the slab — from inside, the top and bottom planes cut the frame with a
  hard line that no amount of noise hides.
- 56 steps × (1 + 5) density lookups at 50 % resolution is the sweet spot; the FBO/upscale trick
  from the Mandelbulb applies unchanged.

## Sand (falling-sand automaton)

[![Sand](sand/assets/screenshot.jpg)](sand/index.html)

Live: **<https://yusiwen.cn/webgl-lab/sand/>**

![demo](sand/assets/demo.gif)

Six materials in one `Uint8Array` — sand, water, stone, fire, plant, smoke — plus a per-cell shade
byte so a heap is not one flat colour. Each frame sweeps every cell once, bottom-up for the
fallers and always in an alternating left-to-right / right-to-left order, and a `moved` byte stops
a grain from being processed twice after it swaps into a cell the sweep has not reached yet.

- **One cell per frame turns a poured stream into a dashed line.** Grains must fall up to 4–5 cells
  in a frame when the column below is clear; then the stream is continuous and gravity looks like
  gravity.
- **Alternate the sweep direction per row.** A fixed left-to-right order makes every pile drift
  left by one cell per frame — a bug that looks exactly like "the sand is being blown sideways".
- **Water needs a spread rate below 1.** Spreading every frame makes it behave like a gas; `0.55`
  of the time, plus a diagonal preference, is what reads as liquid.
- **Let materials swap rather than push.** Sand sinking through water, fire rising through smoke,
  water boiling into steam: all of it is a straight `swap(i, j)` of both value arrays.
- **`putImageData` clips to the canvas size.** An offscreen canvas defaults to 300×150; render into
  it without setting `.width/.height` and you get a quarter of the field. Resize it whenever the
  grid is reallocated.
- Scale the grid up with `drawImage(..., 0, 0, W, H, 0, 0, cw, ch)` plus
  `imageSmoothingEnabled = false`, and use `ffmpeg -vf scale=...:flags=neighbor` for the still —
  any bilinear step turns crisp cells into mush.

## Rigid (2D rigid-body physics)

[![Rigid](rigid/assets/screenshot.jpg)](rigid/index.html)

Live: **<https://yusiwen.cn/webgl-lab/rigid/>**

![demo](rigid/assets/demo.gif)

Boxes with mass, inertia `m(w²+h²)/12` and an angle. Four substeps a frame: integrate, collect
contacts (SAT over four axes, then manifold points), prepare, then ten iterations of sequential
impulses with accumulated impulses and warm starting. Friction is clamped inside the Coulomb cone of
the normal impulse; overlap beyond a slop is removed with a small velocity bias.

- **A solver that forgets its impulses cannot stack.** Without accumulation the tower sank 15 units
  into itself and collapsed; with accumulated impulses and warm starting the same tower stands and
  the worst overlap drops to 0.85 (the slop). This is the single change that made the demo work.
- **`const` on a reassigned array is a runtime TypeError, not a lint error** — and it fired inside
  the collision routine on every substep, so the world simply froze with a canvas that never
  resized. An unhandled throw in the first `requestAnimationFrame` callback stops the loop for good;
  check that the loop is actually alive (`fps` stuck at `–`, canvas at its default 300×150).
- **Contact points from vertices-inside-the-other-box** is far less code than face clipping and
  behaves fine for boxes: a face rest gives two corners (the lever arm that stops rocking), a corner
  hit gives one. Keep the two furthest apart when more fall inside.
- **Restitution only above a velocity threshold** (~60 units/s), otherwise a resting stack buzzes.
- **Remove the obstacle before the test.** The first tower test built 10 boxes directly on top of a
  300-unit pillar: they spawned overlapping, the solver blasted them apart at 2800 units/s, and it
  looked exactly like "the solver is unstable".
- Loose boxes creep for a while after settling (`restlessness` counts down from ~500 to <10). That is
  drift, not instability — measure it instead of judging by eye.
- Stepping the world from a debug hook does not schedule a repaint: call `draw()` yourself before
  taking a screenshot, or you capture the previous frame.

## Truchet (endless arc loops)

[![Truchet](truchet/assets/screenshot.jpg)](truchet/index.html)

Live: **<https://yusiwen.cn/webgl-lab/truchet/>**

![demo](truchet/assets/demo.gif)

Two quarter circles per tile, each centred on a corner with radius = half the tile. A hash per cell
picks which diagonal pair of corners is used; because every arc starts and ends on the *midpoint of
a tile edge*, neighbours always line up and the plane becomes one set of closed loops. Three layers
at different scales, all evaluated procedurally in the fragment shader.

- **The quadrant mask is the whole trick.** An arc centred at `(0,0)` only exists in the quadrant
  where `d.x > 0 && d.y > 0`, and each of the four corners needs its own sign pair —
  `sign = (c.x > 0.5 ? -1 : 1, c.y > 0.5 ? -1 : 1)`. Getting that from one axis (as I first wrote)
  draws half the arcs in the wrong quadrant and the loops stop connecting, which looks like a
  hashing bug.
- **The flow is an angle, not a distance.** Arc length is `angle × radius`, so a phase in `atan2`
  gives dashes that travel along the tube; a phase in linear coordinates just slides a texture.
- Multiply the uv by `uRes / uRes.y` before tiling, or the arcs turn into ellipses on a non-square
  canvas.
- Extra layers want much smaller gains than the first (1.0 / 0.34 / 0.20 here): additive layers
  saturate to flat white long before the eye reads them as depth.
- Tonemap with `col / (1 + col·0.85)`; without it the tubes clip and the glow turns into a solid
  slab of colour (mean brightness 131 vs 92).

## License

MIT — see [LICENSE](LICENSE).
