# Fluid — WebGL2 stable fluids

[![Fluid — WebGL2 stable fluids](assets/screenshot.jpg)](index.html)

Live demo: **<https://yusiwen.cn/fluid-webgl/>**

A single-file fluid simulation you can stir with the mouse. Everything runs on the GPU:
semi-Lagrangian advection, vorticity confinement, a 20-iteration Jacobi pressure solve,
dye advected at 1024², and a thresholded 5-level bloom. No build step, no dependencies,
no network access — `index.html` is the whole thing.

![demo](assets/demo.gif)

## Run

```sh
open index.html            # macOS
xdg-open index.html        # Linux
# or serve it, if your browser dislikes file:// + WebGL:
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

## License

MIT — see [LICENSE](LICENSE).
