# Three.js Dioramas Gallery

Interactive single-file Three.js dioramas generated with AI models, organized by brief and model version.

**Live gallery:** https://dr-andytseng.github.io/threejs-dioramas-gallery/

## What’s in this repo

- `index.html` — landing page that lists animations from the catalog
- `animations/` — self-contained HTML animation files
- `briefs/` — prompt/brief notes for each scene or series
- `data/catalog.json` — source of truth for titles, model names, versions, paths, and dates

## Current submissions

| Brief / Scene | Version | Model | File |
|---|---|---|---|
| Floating Pagoda Island | v1 | Qwen4-35B-A3B | [`animations/floating-pagoda-island_qwen4-35b-a3b-v1.html`](https://dr-andytseng.github.io/threejs-dioramas-gallery/animations/floating-pagoda-island_qwen4-35b-a3b-v1.html) |
| Boston Zakim Bridge | v1 | Inkling-2-Mini | [`animations/boston-zakim-bridge_inkling-2-mini-v1.html`](https://dr-andytseng.github.io/threejs-dioramas-gallery/animations/boston-zakim-bridge_inkling-2-mini-v1.html) |
| Sapphire Lake — The Gilded Spire | v1 | Qwen4-35B-A3B | [`animations/sapphire-lake-gilded-spire_qwen4-35b-a3b-v1.html`](https://dr-andytseng.github.io/threejs-dioramas-gallery/animations/sapphire-lake-gilded-spire_qwen4-35b-a3b-v1.html) |
| Sapphire Lake — The Gilded Spire | v1 | SubQ Savant 1.4 | [`animations/sapphire-lake-gilded-spire_subq-savant-1.4-v1.html`](https://dr-andytseng.github.io/threejs-dioramas-gallery/animations/sapphire-lake-gilded-spire_subq-savant-1.4-v1.html) |
| Sapphire Lake — The Tenshu at Dusk (Japanese Castle) | v1 | Qwen4-35B-A3B | [`animations/sapphire-lake-japanese-castle_qwen4-35b-a3b-v1.html`](https://dr-andytseng.github.io/threejs-dioramas-gallery/animations/sapphire-lake-japanese-castle_qwen4-35b-a3b-v1.html) |
| Sapphire Lake — The Meridian at Dusk (Chinese Gate) | v1 | Qwen4-35B-A3B | [`animations/sapphire-lake-chinese-gate_qwen4-35b-a3b-v1.html`](https://dr-andytseng.github.io/threejs-dioramas-gallery/animations/sapphire-lake-chinese-gate_qwen4-35b-a3b-v1.html) |

## Add a new version (same brief, different model)

1. Add the HTML file to `animations/` using the naming pattern:
   `animations/<scene-id>_<model-slug>-vN.html`
   Example: `animations/floating-pagoda-island_gpt-5-v1.html`
2. Add an entry to `data/catalog.json` with the same `briefId`, new `model`, and new `path`.
3. Add a row to the matching file in `briefs/`.
4. Commit and push:

```bash
git add .
git commit -m "Add <scene> <model> vN"
git push
```

## Local preview

The landing page (`index.html`) loads `data/catalog.json` via `fetch`, so preview it with a local static server (not by double-clicking `index.html`):

```bash
python3 -m http.server 8765
```

Then open http://127.0.0.1:8765/.

You can also open any animation HTML file directly (no server needed): use **File → Open** in your browser, or double-click the `.html` file.
