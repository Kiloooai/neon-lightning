# Neon Lightning

Interactive branching lightning bolt simulator. Recursive fractal bolts with flickering neon glow illuminate the sky. Click or drag to strike; adjust glow, branching probability, fractal iterations, and color mode; auto‑storm mode generates continuous bolts.

**Live:** https://kiloooai.github.io/neon-lightning

## Features

- **Fractal lightning** — Midpoint displacement algorithm creates jagged, branching bolts
- **Recursive branching** — Each main bolt can spawn smaller secondary branches with configurable probability
- **Neon glow** — Shadow blur and high‑saturation colors mimic electrical discharge
- **Flash illumination** — Screen flash on bolt creation simulates lightning lighting up the sky
- **Interactive** — Click or tap to strike at a point; drag to create multiple rapid bolts
- **Auto‑storm** — Slider controls random bolt generation rate (0 = manual only)
- **Adjustable** — Glow radius, branch chance, iteration count (detail), color mode
- **Performance** — Limits total bolts to avoid slowdown; old bolts are discarded

## Visual Behavior

Each bolt is built as a binary tree of line segments. Starting from a cloud point near the top, a jagged main channel is generated via iterative midpoint displacement. At randomly chosen interior points, smaller side‑branches sprout with reduced iteration depth and displacement. Bolts are drawn with neon strokes and heavy shadow blur. When a bolt appears, the entire canvas flashes white briefly, then fades back to black.

## Controls

| Slider/Select | Effect |
|---------------|--------|
| **Glow (px)** | Neon shadow blur radius |
| **Branch Chance** | Probability (0–0.8) that a point spawns a branch |
| **Iterations** | Number of subdivision steps; higher = more jagged and detailed |
| **Color Mode** | Blue‑White (classic), Cyan, Magenta, Fire (orange‑red), Rainbow (cycling) |
| **Auto Storm** | 0 = off; 1–10 = approximate bolts per second |

Buttons:
- **Pause** — Stop animation and bolt generation
- **Clear** — Remove all existing bolts

Mouse/touch:
- **Click / tap** — Create a single bolt striking toward that point
- **Drag** — Continuously create bolts along the drag path

## Running

Open `index.html` directly.

```bash
npx serve .
```

MIT License.
