# Hanging Spider (3D ASCII Point Cloud)

A generative 3D ASCII art script in Python (`turtle` + `tkinter`) that builds a multi-part point-cloud spider suspended from a silk thread, with a top-to-bottom decoding reveal, pendulum swing, continuous spin, and a cool steel-blue-to-ice-white palette.

## How It Works

### 1. Procedural 3D Point-Cloud Model (`build_model`)
- Samples surface points and outward normals using a Fibonacci sphere (`_fib_sphere`) mapped onto ellipsoids (`_ellipsoid`) and tapered cylindrical segments (`_tube`).
- Constructs:
  - **Abdomen:** Banded ellipsoid with a lighter dorsal stripe (`abd_tex`).
  - **Cephalothorax, eyes, and fangs:** Core body, small high-intensity eyes (`2.2`), and tapered fangs.
  - **Eight legs:** Four pairs (`base_angles` and `scales`) with three articulated segments each, raised knees, and hanging tips.

### 2. Kinematics, Swing & Spin (`render`)
- Simulates pendulum motion (`theta` with `SWING_AMP`) around an overhead pivot (`py = -14.0`, `THREAD_LEN = 2.6`) combined with continuous rotation around the vertical axis (`phi` via `SPIN_SPEED`).
- Transforms each model point into view space, applies perspective projection (`k0 / (DEPTH - Z)`), and resolves occlusion via a per-cell z-buffer (`zb` / `pid`).
- Draws the silk thread between the pivot and the top of the abdomen (`top = -L + 1.23`), adapting its glyph (`|`, `/`, `\`) to the current swing angle while avoiding overlap with the spider.

### 3. Lighting, Reveal & Decoding Band (`render`)
- Computes per-cell brightness (`b`) in model space using diffuse lighting (`LIGHT`), rim lighting (`rim = (1.0 - facing) ** 2`), and surface texture (`tx`), mapped across `NB = 6` brightness layers (`DEEP` to `ICE` with gamma `b ** 1.35`).
- Animates a downward reveal front (`front`) starting at `REVEAL_START` over `REVEAL_FRAMES`:
  - Cells below `front` are not yet visible.
  - A `BAND`-row decoding zone just behind `front` displays random characters from `SCRAMBLE` in `ACCENT` color.
  - Once revealed (`done`), a periodic highlight wave (`sweep`) boosts brightness as it passes through the grid.

### 4. Turtle / Tkinter Display (`main`)
- Measures a monospace font (`Consolas`, `Menlo`, `DejaVu Sans Mono`, `Cascadia Mono`, `Courier New`, or `Courier`) to size a `780px`-bounded character grid inside an `800x800` dark canvas (`#05070d`).
- Pre-creates reusable text items for each brightness layer, the scramble layer, and the telemetry HUD (`SWING` / `SPIN` angles and `3D POINT CLOUD  /  ASCII` label), updating them on a `TICK = 33` ms timer (~30 FPS) with a smooth HUD fade-in after the reveal completes.

## Requirements

- Python 3.x (uses standard library `math`, `random`, `turtle`, and `tkinter`).

## Usage

```bash
python3 Spider.py
