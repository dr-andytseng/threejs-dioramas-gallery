# Floating Pagoda Island

## Brief
- Status: reconstruction prompt (best-effort, based on current output)
- Scene: Floating pagoda island above a cloud sea

## Submissions
| Version | Model | File | Notes |
|---|---|---|---|
| v1 | Qwen4-35B-A3B | `animations/floating-pagoda-island_qwen4-35b-a3b-v1.html` |  |

## Prompt
```text
Build a single self-contained HTML file (inline CSS + JS, no build tools/external assets) for an interactive low-poly floating-island diorama.

Tech/format
- Three.js r160 via importmap (cdn.jsdelivr.net) + OrbitControls addon only.
- Procedural geometry and CanvasTextures only (no models/images/audio). Seeded RNG for stable layout.
- Fullscreen responsive canvas, antialias, DPR cap `min(devicePixelRatio, 2)`.

UI
- Top-left brand block: “FLOATING PAGODA ISLAND”, thin gold rule, “An Immersive Art Demo”, H1 “Above the cloud sea.”, paragraph “A quiet world of pink clouds, falling blossoms & endless sky.” Gentle entrance animation.
- Bottom-center pill control bar (small text, one line desktop): `Day/Sunset/Night/Snow` cycle button (icon swaps sun/sunset/moon/snowflake), `Smart Auto-Orbit` toggle, `Overall View`, `Pagoda View`, `Garden View`.

Scene/content
- Floating island above pink cloud sea: grassy top, soil/rock underside/cliffs, soft cloud puffs around/below.
- Hero 5-tier red/wood pagoda with curved eaves, gold accents, glowing windows at night. Also: tea house, red torii gate, stone lanterns with glow at night, cherry blossom trees (pink), bushes, stone path/stepping stones, pond, stream, small waterfall spilling into clouds.
- Ambient falling cherry petals; distant birds subtle.

Camera/views (OrbitControls, damping, no pan, zoom clamped)
- Target default (0, 6.2, 0).
- Overall View: position (-77, 21.5, 77), target (0, 6.2, 0) (wide, low angle).
- Pagoda View: position (-2, 15, 42), target (-2, 9, -2) (frames full pagoda).
- Garden View: position (15, 9, 16), target (4.2, 1.2, 6.2).
- Intro auto-orbit; user interaction pauses; resumes after 10s idle when Smart Auto-Orbit is enabled. Double-click resets. Smooth camera preset transitions.

Day cycle (smooth ~6s transition, cycles in order)
- Day: bright daylight sky/sun, blossoms and petals active.
- Sunset: warm orange/pink sky and lighting.
- Night: deep blue night, stars/moon, lanterns and pagoda windows glow warm.
- Snow: pale overcast winter daylight (cooler/foggy), falling snow particles, snow caps on pagoda roofs/tea house roof/torii/lantern caps, frosted grass/trees/paths, pond/stream looks frozen/icy, waterfall muted, cherry petals fade out; warm window/lantern glow remains. Returning to Day restores original colors/materials fully.

Constraints
- Keep seeded layout stable (no visual jump from RNG changes). Reuse meshes/materials; no heavy postprocessing needed.
```
