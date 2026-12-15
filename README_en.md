# banana3-25d-parallax

[简体中文](README.md) | **English** | [日本語](README_ja.md)

> 𝕏 **Follow [@maobao_ai](https://x.com/maobao_ai) on X** for more controllable AI visual skills.

> **Turn ONE flat image into a 60fps multi-plane 2.5D parallax reel with Nano Banana 3 native RGBA layer decomposition, Original Pixel Grafting, quantitative SSIM QA, and 6 cinematic camera presets.**

> 🔥 **Part 2 Sister Skill**: Want to turn product photos or portraits into 60fps commercial 3D spatial typography motion posters with auto selling-point copy? Check out [banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster).

![2.5D Parallax Showcase](assets/showcase_promo.png)

![5-Layer Native RGBA Decomposition & Composite QA](assets/showcase_layers.png)

---

## Features

* **Adaptive Depth Layering (3–6 Layers)**: Inspects the scene's depth planes and VFX edge cases (outer borders, watermarks, ground reflections, static rain streaks, foreground occlusion order) before choosing the optimal layer count dynamically.
* **Rate-Limited Batched RGBA Extraction (Max 3 Concurrent)**: Invokes Antigravity's built-in `Nano Banana 3` (`image-generator`) in sequential batches capped at **3 concurrent calls** to prevent rate-limit throttling — outputting native 4-channel transparent PNGs with auto-inpainted backgrounds and zero green-screen keying.
* **Auto Alignment + Original Pixel Grafting**: Generative layer splitting can introduce subtle coordinate shifts, exposure drift, or slight facial redrawing. `verify_layers.py` runs masked ECC sub-pixel alignment and uniform tone matching (preventing parallax background seams), then **grafts exact RGB pixels from `original_clean.png`** onto unoccluded opaque subject interiors (`L2..LN`) while preserving soft AI alpha edges and occluded inpainting (raw outputs are backed up to `layers_raw/`).
* **Automated Error Detection + Agent Visual Review**: Computes overall and foreground-subject fidelity (**SSIM / PSNR / MAE**), generates a 4× amplified `qa_diff_heatmap.png` and 1:1 `qa_detail_crops.png`, and lets the agent visually inspect error hotspots and re-extract only a single faulty layer when needed.
* **6 Cinematic Camera Presets + 6.3× Faster Multiprocess 60fps Renderer**: Built-in OpenCV 3D pinhole multi-plane perspective renderer + FFmpeg encoder featuring 6 camera presets (`figure8_loop`, `aerial_roll`, `push_in`, `pull_out`, `pan_drift`, `dolly_zoom`), vision-directed auto-camera selection, optional flying-subject arc motion (`motion.flight`), 3 depth tiers (`low` / `medium` / `high`), automatic border-safe zoom guard, multiprocessing, and quarter-resolution glow optimization.
* **Automatic Prompt Archiving & Timestamped Workspaces**: Saves `prompts.md` and `prompts.json` inside isolated `YYYYMMDD_HHMMSS` workspaces so individual layers can be replaced or resumed seamlessly.

---

## Benchmarks & Scope

### 1. Subject Fidelity Verification (Real 5-Layer Anime Scene via `verify_layers.py`)
| Stage | Subject Fidelity (SSIM ↑) | Pixel Error (MAE ↓) | Overall Fidelity (SSIM ↑) | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Raw AI layers re-composited | `0.8100` (81.0%) | `12.58` | `0.8312` | Mild tone shift & fine detail redraw |
| **After Alignment + Tone Lock + Pixel Grafting** | **`0.9685` (96.9%)** | **`1.76` (7.1× lower error)** | **`0.9316`** | Subject interiors locked to original pixels; background stays seamlessly inpainted |

*(Under an artificial `+6px / -4px` shift stress test on the hero layer, ECC automatically detected and corrected `-5.93px / +3.81px`, restoring layer NCC from `0.7878` to `0.9965`.)*

### 2. Render Performance (`1080×1920@60fps`, 8.0s / 480 frames, 5 layers + embers glow)
| Version | Wall Time | Speedup |
| :--- | :---: | :---: |
| v1.0 Single-threaded `float32` + full-res glow | `168.82s` | 1.0× |
| **v1.1 Multiprocess (8 workers) + `uint8` warp + 1/4-res glow** | **`26.79s`** | **6.3×** |

### 3. Technical Scope
* **Architecture**: Uses **multi-plane RGBA cards projected through a 3D pinhole camera (2.5D Perspective Homography)** rather than monocular depth-map mesh displacement — avoiding rubber-sheet edge stretching on finalized illustrations and photos.
* **Best for**: Adding slow cinematic pushes, pans, Hitchcock dolly-zooms, and subtle atmospheric FX to finalized illustrations, portraits, concept art, and posters for establishing shots, transitions, and motion reels.
* **Not designed for**: Lip-sync dialogue, full-body character acting, or large 360° viewpoint changes (use I2V or avatar models for those).

---

## 6 Built-in Camera Presets (`camera.preset` or `--camera`)

When no camera preset is specified, the agent inspects the composition, subject pose, and edge framing to pick the best-fitting move automatically — or you can specify any preset directly:

| Preset | Motion Style | Ideal For |
| :--- | :--- | :--- |
| `figure8_loop` | Seamless 3D figure-8 parallax sway | Quiet portraits, ambient social loops, live wallpapers |
| `aerial_roll` | Drone-chase banking roll keeping hero centered while depth planes tilt & swirl | Flying subjects, sky vortices, kinetic action |
| `push_in` | Smooth Steadicam dolly push-in along Z | Deep corridors, forests, atmospheric intros |
| `pull_out` | Cinematic reveal pulling back from hero to wide scene (pairs with `motion.flight` Bezier ascent) | Establishing reveals, fly-away closing shots |
| `pan_drift` | Wide lateral 3D camera track with counter-yaw | Panoramas, cityscapes, layered side-scrolls |
| `dolly_zoom` | True optical Hitchcock Vertigo (hero stays constant size while background expands +45%–65%) | Dramatic hero focus, suspense/reveal shots |

*(CLI override: `python scripts/render_25d_parallax.py --config scene_config.json --camera aerial_roll`. Set `"ping_pong": true` for round-trip loops, or `"dissolve_loop_frac": 0.12` for one-way flying subjects so they never rewind backwards.)*

---

## Requirements

1. **Agent Environment**: [Google Antigravity](https://antigravity.google/) (with built-in `Nano Banana 3` image editing, or any compatible Agent Skills runner)
2. **Python 3.10+** & dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   *(Lightweight packages only: `pillow`, `numpy`, `opencv-python`)*
3. **FFmpeg**: Installed and available in your system `PATH` (for 60fps H.264 MP4 encoding)

---

## Installation

### Option 1: Global Install in Antigravity (Recommended)

**Windows (PowerShell):**
```powershell
git clone https://github.com/maobao-ai/banana3-25d-parallax.git "$env:USERPROFILE\.gemini\config\skills\banana3-25d-parallax"
pip install -r "$env:USERPROFILE\.gemini\config\skills\banana3-25d-parallax\requirements.txt"
```

**macOS / Linux:**
```bash
git clone https://github.com/maobao-ai/banana3-25d-parallax.git ~/.gemini/config/skills/banana3-25d-parallax
pip install -r ~/.gemini/config/skills/banana3-25d-parallax/requirements.txt
```

### Option 2: Workspace-Local Install
```bash
git clone https://github.com/maobao-ai/banana3-25d-parallax.git .agents/skills/banana3-25d-parallax
```

---

## Usage

After installation, drop any flat image into Antigravity and send a single prompt:

```text
Use banana3-25d-parallax to turn this image into a 2.5D parallax video (auto-selects best camera, or specify dolly_zoom / aerial_roll / push_in)
```

The agent runs the full workflow automatically:
1. Creates `./25d-tasks/YYYYMMDD_HHMMSS/` and auto-crops solid outer borders;
2. Plans depth layers and saves `prompts.md` / `prompts.json`;
3. Calls Nano Banana 3 in batches of up to 3 concurrent requests to extract native RGBA PNG layers;
4. Runs `verify_layers.py` for auto alignment, tone lock, Original Pixel Grafting, fidelity QA, and visual inspection (`qa_diff_heatmap.png` + 1:1 `qa_detail_crops.png`), re-extracting only a single faulty layer if needed;
5. Picks the best camera move for the composition (or uses your requested preset), writes `scene_config.json`, and renders `output/parallax_25d_60fps.mp4` plus a 4-frame QA sheet.

---

## Output Directory Structure

```text
25d-tasks/20261210_002600/
├── original_raw.jpg          # Original source backup
├── original_clean.png        # Border-cropped clean base image (source for splitting & pixel grafting)
├── prompts.md                # Depth analysis + web & per-layer prompts
├── prompts.json              # Structured layer manifest
├── scene_config.json         # 3D camera preset, Z-depth, micro-motion & FX config
├── layers_raw/               # Untouched raw AI layer backups
├── layers/                   # Verified, aligned & pixel-grafted L1.png .. LN.png
├── qa/                       # Layer composite + 4x diff heatmap + 1:1 crops + video keyframes
└── output/
    └── parallax_25d_60fps.mp4
```

---

## Author

* X (Twitter): [@maobao_ai](https://x.com/maobao_ai)
* License: [MIT](LICENSE)
