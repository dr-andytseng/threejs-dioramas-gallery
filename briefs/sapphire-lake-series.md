# Sapphire Lake Series

## Brief
- Status: reconstruction prompts (best-effort, based on current outputs)
- Theme: Sapphire Lake golden-hour scenes (same base environment, different hero structure)

## Scenes / Submissions

### The Gilded Spire
| Version | Model | File | Notes |
|---|---|---|---|
| v1 | Qwen4-35B-A3B | `animations/sapphire-lake-gilded-spire_qwen4-35b-a3b-v1.html` |  |
| v1 | SubQ Savant 1.4 | `animations/sapphire-lake-gilded-spire_subq-savant-1.4-v1.html` | Prompt sent 2026-12-22T03:38:41Z; completed 2026-12-22T03:57:43Z (~19m 2s) |

#### Prompt
```text
Build a single self-contained HTML file (inline CSS/JS) for a cinematic Three.js diorama.

Tech/format
- Three.js 0.160.0 via importmap (unpkg) + OrbitControls, Reflector, EffectComposer, RenderPass, UnrealBloomPass.
- No external assets; procedural canvas backdrop/textures.

UI
- Fullscreen canvas. Vignette + film-grain overlays.
- Caption: “The Gilded Spire” (“Gilded” in gold #ffcf7d) / subtitle “a sapphire lake at golden hour — cherry bloom & autumn leaves”.
- Hint: “drag to orbit · scroll to zoom”. Error overlay on load failure.

Scene
- Golden-hour sapphire lake: mirror-still Reflector water plane (340x300), subtle blue tint.
- Sunset sky: procedural backdrop + sky dome; warm horizon glow, sun near horizon.
- Headland: weathered rocky cliff, grass crown, sandy beach edge; low-poly/faceted natural materials.
- Hero: elegant golden fantasy castle/spire on headland (warm gold stone, arched windows/door, pennants). Strong silhouette, warm interior/castle point light.
- Cherry trees in full pink bloom around castle; falling autumn leaves and cherry blossom petals (particle sprites/points).

Lighting/camera
- Warm sun/directional key + cool fill/rim + bounce; balanced for golden-hour look. Soft UnrealBloom.
- Camera start around (7.0, 5.6, 37), target (0, 6.4, -30), OrbitControls minDistance 18, maxDistance 60, maxPolarAngle ~1.72.

Style
- Painterly stylized realism, calm cinematic mood, rich sapphire/gold/pink/amber palette.
```

### The Tenshu at Dusk (Japanese Castle)
| Version | Model | File | Notes |
|---|---|---|---|
| v1 | Qwen4-35B-A3B | `animations/sapphire-lake-japanese-castle_qwen4-35b-a3b-v1.html` |  |

#### Prompt
```text
Build a single self-contained HTML file (inline CSS/JS) for a cinematic Three.js diorama (same series as Gilded Spire).

Tech/format
- Three.js 0.160.0 via importmap (unpkg) + OrbitControls, Reflector, EffectComposer, RenderPass, UnrealBloomPass.
- No external assets; procedural canvas backdrop/textures.

UI
- Fullscreen canvas with vignette/grain overlays.
- Caption: “The Tenshu at Dusk” (“Tenshu” in gold) / subtitle “a sapphire lake at golden hour — cherry bloom & autumn leaves”.
- Hint: “drag to orbit · scroll to zoom”.

Scene
- Reuse the same Sapphire Lake golden-hour base: reflective lake (Reflector), sunset backdrop/sky dome, warm sun + cool fill + cliff fill lighting, misty atmosphere, rocky headland with grass crown and sandy shore.

Hero: Japanese castle tenshu
- Stone ishigaki base (tapered stone foundation).
- White/cream plaster walls with dark wood trim/beams.
- Layered curved hip roofs (blue-gray tiles, lifted eave corners), gabled top roof; cream eave underside visible beneath roof edges; small gegyo pendant at gable apex.
- Compound wall with tiled caps; corner yagura turrets.
- Warm window/door glow; cherry blossom trees and falling autumn leaves/petals.

Camera/post
- OrbitControls orbit+zoom with limits; camera framed to show tenshu and lake reflection.
- Soft bloom postprocessing, responsive resize.
```

### The Meridian at Dusk (Chinese Gate)
| Version | Model | File | Notes |
|---|---|---|---|
| v1 | Qwen4-35B-A3B | `animations/sapphire-lake-chinese-gate_qwen4-35b-a3b-v1.html` |  |

#### Prompt
```text
Build a single self-contained HTML file (inline CSS/JS) for a cinematic Three.js diorama (same Sapphire Lake series).

Tech/format
- Three.js 0.160.0 via importmap (unpkg) + OrbitControls, Reflector, EffectComposer, RenderPass, UnrealBloomPass, BufferGeometryUtils (merge) as needed.
- No external assets; procedural canvas backdrop/textures.

UI
- Fullscreen canvas with vignette/grain overlays.
- Caption: “The Meridian at Dusk” (“Meridian” in gold) / subtitle “the Meridian Gate at golden hour — sapphire water & autumn leaves”.
- Hint: “drag to orbit · scroll to zoom”.

Scene
- Same Sapphire Lake golden-hour base: reflective sapphire water (large plane), sunset pano backdrop/sky dome, warm key + cool fill + cliff fill + castle/sky fill lights, subtle haze/mist.
- Rocky headland/cliff, grass crown, shore.

Hero: Forbidden City–inspired Meridian Gate
- Oxblood-red gate wall with three real arched portals (dark portal interiors).
- Imperial yellow/gold glazed curved roof shells, thick/watertight layered eaves.
- Three-tier marble terrace/platform and central stair: solid stepped mass, cheek walls, ramp feel.
- Wall-top marble deck and balustrade; repeated balusters efficiently instanced/merged.
- Lattice panels, plaques, painted beam ends, decorative red/gold details.
- Warm glow accents; autumn leaves/petals in the air; lake reflection visible.

Camera/post
- OrbitControls drag orbit / scroll zoom; framed to show gate mass and reflection.
- Soft bloom, responsive resize.
```
