# banana3-25d-parallax

[简体中文](README.md) | **English**

> 𝕏 **Follow [@maobao_ai](https://x.com/maobao_ai) on X** for more controllable AI visual skills.

> **Turn ONE flat image into a 60fps 2.5D parallax reel using Nano Banana 3 native RGBA layer decomposition — real 3D depth, zero AI morphing.**

> 🔥 **Part 2 Sister Skill**: Want to turn product photos or portraits into 60fps commercial 3D spatial typography motion posters with auto selling-point copy? Check out [banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster).

![2.5D Parallax Showcase](assets/showcase_promo.png)

![5-Layer Native RGBA Decomposition & Composite QA](assets/showcase_layers.png)

---

## Features

* **Adaptive Depth Layering (3–6 Layers)**: Inspects the scene's depth planes and VFX edge cases (outer borders, watermarks, ground reflections, static rain streaks, foreground occlusion order) before choosing the optimal layer count dynamically.
* **Rate-Limited Batched RGBA Extraction (Max 3 Concurrent)**: Invokes Antigravity's built-in `Nano Banana 3` (`image-generator`) in sequential batches capped at **3 concurrent calls** (waiting for each batch to finish before starting the next) to prevent rate-limit / anti-abuse throttling — directly outputting true 4-channel transparent PNGs with auto-inpainted backgrounds and zero green-screen keying.
* **Automatic Prompt Archiving**: Saves `prompts.md` and `prompts.json` for every task (both single-request web prompts and per-layer prompts) so you can seamlessly split or replace individual layers manually if quota limits hit.
* **60fps True Perspective 3D Renderer (3 Depth Tiers: `low` / `medium` / `high`)**: Built-in `OpenCV` + `FFmpeg` camera projection renderer with 3 selectable 3D intensity presets (`low`, `medium` [default], `high`), custom Z-depth planes, per-layer micro-motion (floating, swaying, slow vortex rotation), and subtle 3D atmospheric FX (fireflies, stardust, rain) — every pixel stays locked to your original artwork with zero redrawing or face drift.
* **Timestamped Task Workspaces**: Automatically creates an isolated `YYYYMMDD_HHMMSS` folder per run for source images, prompts, QA sheets, and final MP4 output.

---

## Requirements

1. **Agent Environment**: [Google Antigravity](https://antigravity.google/) (with built-in `Nano Banana 3` image editing, or any compatible Agent Skills runner)
2. **Python 3.10+** & dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   *(Packages: `pillow`, `numpy`, `opencv-python`)*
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
Use banana3-25d-parallax to turn this image into a 2.5D parallax video
```

The agent runs the full pipeline automatically:
1. Creates `./25d-tasks/YYYYMMDD_HHMMSS/` and auto-crops solid outer borders;
2. Plans depth layers and saves `prompts.md` / `prompts.json`;
3. Calls Nano Banana 3 in batches of up to 3 concurrent requests (queuing remaining layers to avoid rate limits) to extract native RGBA PNG layers;
4. Verifies alpha channels and builds a composite QA sheet (`qa/qa_layers_composite.png`);
5. Writes `scene_config.json` and renders `output/parallax_25d_60fps.mp4` plus a 4-frame QA sheet.

---

## Output Directory Structure

```text
25d-tasks/20261210_002600/
├── original_raw.jpg          # Original source backup
├── original_clean.png        # Border-cropped clean base image
├── prompts.md                # Depth analysis + web & per-layer prompts
├── prompts.json              # Structured layer manifest
├── scene_config.json         # 3D camera, Z-depth, micro-motion & FX config
├── layers/                   # L1.png .. LN.png (native RGBA transparent PNGs)
├── qa/                       # Layer composite QA + 4-frame video QA
└── output/
    └── parallax_25d_60fps.mp4
```

---

## Author

* X (Twitter): [@maobao_ai](https://x.com/maobao_ai)
* License: [MIT](LICENSE)
