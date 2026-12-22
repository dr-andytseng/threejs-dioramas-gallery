# Boston Zakim Bridge

## Brief
- Status: reconstruction prompt (best-effort, based on current output)
- Scene: Boston / Zakim Bridge floating-island day-night voxel diorama

## Submissions
| Version | Model | File | Notes |
|---|---|---|---|
| v1 | Inkling-2-Mini | `animations/boston-zakim-bridge_inkling-2-mini-v1.html` |  |

## Prompt
```text
Build a single self-contained HTML file (inline CSS + JS, no build tools/external assets, CDN libraries only) for an interactive 3D voxel diorama: “BOSTON, MASSACHUSETTS” — a floating-island cityscape suspended in a sky dome.

Tech/format
- Three.js r160 via importmap (cdn.jsdelivr.net): `three.module.js` + `three/addons/` (EffectComposer, RenderPass, UnrealBloomPass, ShaderPass, OutputPass, RoundedBoxGeometry).
- GSAP 3.12.5 CDN for camera/lighting/phase transition tweens.
- Fixed logical scene 1280x720 in a responsive centered 16:9 stage; DPR capped at 2.
- All models are primitives (box/cylinder/sphere/plane) built via InstancedMesh batches with per-instance colors; procedural canvas textures only (micro-noise, brick mortar, stone strata, wood grain, waterfall streaks, wake chevrons, light-shaft gradients). ACES tone mapping, MSAA 4x HalfFloat composer target.

Scene — the floating island
- A round voxel island (radius ~23x21) floats in the void: grass/park green on top, banded rock strata (alternating rock/rockBand tones) tapering downward ~9 layers, causeway lobes extending north/south for the bridge approaches.
- The Charles River cuts through the island and runs out over both rims as waterfalls: streaked alpha-scrolling sheets with mist puffs and pulsing foam discs where each fall hits the void.
- Floating rock clusters orbit the island slowly, bobbing.
- A distant skyline islet sits downstream: mini Boston landmarks (Prudential stepped crown, Hancock dark tapered trapezoid, TD Garden slanted roof, Old North Church steeper spire, gold-crowned tower), its whole material tinted by time of day (warm at dusk, cool blue-grey at night).

Scene — on the island
- Hero: Zakim/Bunker Hill Memorial Bridge as an inverted-Y cable-stay: two tapered four-sided masts on inverted-Y towers (straight legs above deck, converging into a pointed V below), planar cable fans with anchor shoes on the deck, 18-degree approach ramps on extended causeway land, I-93 gantry signs, street lamps that glow on in sequence, blinking red aviation beacons, and a night color-wash uplighting gradient on the masts (foot-to-tip).
- Bunker Hill Monument: one smooth tapered four-sided obelisk with pyramidion cap on a stepped grass mound; museum portico with slim stone columns + pediment; Prescott statue on its plinth.
- Town: brick/brownstone row houses with pitched roofs, block buildings with per-pane window timing (each room has its own switch-on time, brightness and warm/cool tint; ~72% of rooms go dark in the small hours).
- Esplanade: Hatch Shell bandshell (concave toward the river), picnic table, kiosk, promenade with joggers.
- USS Constitution berthed along the south bank: wood-grain hull, white stripe, three masts with yards and furled sails.
- Mini Longfellow Bridge downstream: salt-and-pepper through-truss sides, river piers with towers, Red Line portals at both ends, 3-car train crossing.
- Trees, rocks, a duck boat, sailboats, gulls.

Motion system
- Three separately accumulated clocks, each scaled by its own slider multiplier: a vehicle clock (cars), a boat clock (sailboats + Red Line train + duck boat), and a pedestrian clock (peds + runners + NPCs). Skaters and gulls run on unscaled wall-clock time.
- 12 instanced cars on a 56-unit loop (z -28..28), two lanes at x = ±1.15, speed 2.48–3.44 u/s; twin head/tail lamps per car, tinted-glass cabins on a separate material, fading out at the ramp landings so the wrap is never seen.
- 8 pedestrians on the bridge footpaths (x = ±1.80) at 1.36–1.84 u/s, running on a FIXED 120 Hz simulation with render interpolation: a heavily smoothed dt and a clamped synthetic dt (never above 1/20) feed a fixed-step accumulator, so frame-time spikes stretch real time but never the walkers’ feet.
- 3 sailboats on long bank-side stadium loops (straights at z = ±2.6, semicircular turns at x = ±14), each on its own phase offset.
- 1 duck boat on an oval river circuit (turn radius ~1, turn centers at x = ±15.8), a full lap in 21 s at 1x, with a fading chevron wake trailing astern.
- 3-car Red Line train crossing the Longfellow span on a 5 s boat-clock period, phased so a car is always mid-bridge; it keeps running in winter while the boats hide.
- 4 joggers on out-and-back promenade lanes, 5 town NPCs on fixed waypoint loops (town street, back lane, both river-promenade segments), 3 ice skaters on Lissajous loops over the frozen river, 6 gulls gliding straight over the bridge at 3.2–4.4 u/s.
- Winter snowfall: ~1,400 soft flakes drifting down through a volume around the island, recycled top-to-bottom with a slow sideways sway, dimming at night so they never outshine the lamps.

Palette cues
- bridge white #E6E8E4, brick #A64B3C, brownstone #8A5947, stone #D9CFB7, river #568896, park #5E7D42, window warm #FFA94D, deck #8E9494, quay #C7BCA2, trunk #6B4A33, gold #E3A93F, rock #6E5B4B, rockDark #5D5248, rockBand #7A6A58, riverbed #4E5A55, slate #8F8778.

Day/night cycle
- Period 144 s, seamless, drives a gradient sky dome (top/mid/horizon/low bands + two drifting fbm cloud layers), fog, hemisphere + sun + moon directional lights, water tint, emissive windows/bridge lamps/beacons/headlights/lantern glints. Sun/moon glow sprites; stars at night; sunset light shafts over the bridge; occasional fireworks over the river at night.
- Window “curfew”: as the city sleeps (~2am–5am), most rooms fade out; a stubborn few burn all night.

Lighting & transitions
- Every light, sky, fog, water, window and emissive value is DAMPED toward its per-phase target each frame (exponential approach, never a snap): sun/moon position and color, hemisphere sky/ground, fill, fog color/near/far, water tint/roughness, bloom strength/radius, exposure, star opacity, cloud cover and tint, and the islet/skyline tint all lerp smoothly toward wherever the current phase points them.
- Smoothed environment factors (daylight, night, dark, glow) are each eased with the same damping, so lights never pop when the phase changes; the first frame snaps to the target, then every change is a damped lerp.
- Window colors are recomputed per frame from each room’s own threshold, gain and warm/cool tint, multiplied by the curfew and winter-frost factors, so the facades read as lived-in rather than a uniform grid of bulbs.

Winter mode (toggle)
- Snow accumulation blankets grass, rooftops and tree canopies (per-surface amounts); ice skaters glide Lissajous loops on the frozen river; frosted windows cool down and dim; the waterfalls freeze (texture scroll eases to a stop, sheets turn paler/more opaque, spray fades); ~1,400 snowflakes drift down; boats and sailboats hide but the Red Line train keeps running.

UI (dark glass panel, top-right)
- Title top-left: “BOSTON, MASSACHUSETTS” / “Zakim Bunker Hill Memorial Bridge · interactive voxel diorama · GSAP camera + lighting”.
- Controls: `cycle: on/off` + clock label (`HH:MM · day/sunset/night`); `phase` scrub 0–1 (default 0.30); `cars` 0.25–6 default 1.00×; `boat` 0.25–6 default 1.00×; `peds` 0.5–5 default 1.00×.
- Scene button cycles Day/Sunset/Night with icon + 3 pips (day #ffd36a, sunset #ff9a5c, night #8fb3ff). Scene presets map to phase ~0.25/0.50/0.75.
- `winter: off/on` toggle, `auto-orbit: on/off` (default on), `reset view`.
- Hint: “drag to orbit · wheel to zoom · space pause · ←/→ phase · W winter · GSAP lighting”.
- Keyboard shortcuts: Space = cycle pause, ←/→ = phase nudge, W = winter.
- localStorage persistence of all settings.

Camera/feel
- Drag orbit (elevation clamped 0.10–1.25), wheel zoom (radius 26–95), both damped; auto-orbit when enabled (~0.028 rad/s); reset returns default framing (az 158°, el 0.52, r 72, target (0, 2.5, 0)); intro establishing shot eases into the signature view over 7 s.
- PostFX: mild adaptive bloom + subtle horizontal-major tilt-shift blur pass above/below the island’s focal band, selling the miniature-diorama feel.
- Keep performant via reused geometries/materials/instancing; snow/ice/winter updates only run while the blend is actually changing.
```