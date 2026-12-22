# Boston Zakim Bridge

## Brief
- Status: reconstruction prompt (best-effort, based on current output)
- Scene: Boston / Zakim Bridge day-night voxel diorama

## Submissions
| Version | Model | File | Notes |
|---|---|---|---|
| v1 | Inkling-2-Mini | `animations/boston-zakim-bridge_inkling-2-mini-v1.html` |  |

## Prompt
```text
Build a single self-contained HTML file (inline CSS + JS, no build tools/external assets) for an interactive 3D voxel diorama: “BOSTON, MASSACHUSETTS”.

Tech/format
- Three.js r160 via importmap (cdn.jsdelivr.net): `three.module.js` + `three/addons/` (EffectComposer, RenderPass, UnrealBloomPass, ShaderPass).
- GSAP 3.12.5 CDN for camera/lighting/phase transition tweens.
- Fixed logical scene 1280x720 in a responsive centered 16:9 stage; DPR capped at 2.
- All models are primitives (box/cylinder/sphere/plane), procedural canvas textures only.

UI (dark glass panel, top-right)
- Title top-left: “BOSTON, MASSACHUSETTS” / “Zakim Bunker Hill Memorial Bridge · interactive voxel diorama · GSAP camera + lighting”.
- Controls: `cycle: on/off` + clock label (`HH:MM · day/sunset/night`); `phase` scrub 0–1 (default 0.30); `cars` 0.25–6 default 1.00×; `boat` 0.25–6 default 1.00×; `peds` 0.5–5 default 1.00×.
- Scene button cycles Day/Sunset/Night with icon + 3 pips (day #ffd36a, sunset #ff9a5c, night #8fb3ff). Scene presets map to phase ~0.25/0.50/0.75.
- `winter: off/on` toggle, `auto-orbit: on/off`, `reset view`.
- Hint: “drag to orbit · wheel to zoom · space pause · ←/→ phase · W winter · GSAP lighting”.

Scene/content
- Stylized voxel Boston diorama: Zakim/Bunker Hill Memorial Bridge as hero over Charles River; Bunker Hill Monument area; riverbanks/harborwalk/quay; brick/brownstone buildings; small skyline/islet; trees; rocks; boats; cars on bridge; pedestrians.
- Palette cues: bridge white #E6E8E4, brick #A64B3C, brownstone #8A5947, stone #D9CFB7, river #568896, park #5E7D42, window warm #FFA94D, deck #8E9494, quay #C7BCA2, trunk #6B4A33, gold #E3A93F.
- Day/night cycle period 144s, seamless, drives sky gradient/cloud-noise dome, fog, hemisphere+sun+moon directional lights, water tint, emissive windows/bridge lamps/beacons/headlights/lantern glints. Sun/moon glow sprites; stars at night.
- Winter mode: snow cover/cooler look, but same layout.
- Motion: cars cross bridge, boat moves on river, pedestrians walk; speed sliders scale motion.

Camera/feel
- Drag orbit, wheel zoom, clamped; auto-orbit when enabled; reset returns default framing.
- PostFX: mild bloom + subtle tilt/vignette pass. Keep performant via reused geometries/materials/instancing.
```
