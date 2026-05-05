# Forest Environment 3D — Real-Time Rendering Optimization Demo

Interactive 3D forest scene built with Three.js to demonstrate real-time rendering optimization techniques. The project includes a full HUD, optimization toggles, before/after capture, and performance stats for reporting.

## Overview

This project is a course assignment for real-time rendering optimization. It showcases:

- A navigable 3D environment (forest)
- Real-time performance monitoring (FPS, frame time, draw calls, triangles)
- Optimization techniques with on/off controls
- Before/after capture for analysis and reporting

## Features

- **Scene management**: >20 objects, hierarchical scene graph (trees, rocks, bushes, campfire, stars, grass)
- **Lighting**: ambient + directional light, optional point lights
- **Interaction**: keyboard movement + mouse look (pointer lock)
- **Animation**: moving character and animated fire particles
- **Real-time stats**: FPS, frame time, draw calls, triangles, visible objects
- **Optimization controls**: LOD, frustum culling, instancing, texture size
- **Capture**: Before/After button to freeze performance metrics

## Optimization Techniques

- **LOD (Level of Detail)**
  - Trees switch between high/mid/low/billboard based on distance.
- **Frustum Culling**
  - Objects outside camera frustum are hidden to reduce draw cost.
- **Instancing**
  - Grass uses instanced mesh when enabled.
- **Texture Optimization**
  - Procedural textures switch between 64px and 256px sizes.

## Controls

- **W/A/S/D**: move
- **Mouse**: look (pointer lock)
- **Space**: move up
- **Shift**: move down / sprint
- **Esc**: release mouse (still can click UI)
- **Click canvas**: re-enable pointer lock

## Performance Capture

1. Turn **all optimizations OFF** (LOD, Culling, Instancing).
2. Click **Capture** under the “Before” column.
3. Turn **all optimizations ON**.
4. Click **Capture** under the “After” column.

## How to Run

No build step required.

### Option 1: Open directly

Double-click the HTML file:

- `forest_scene_optimized.html`

### Option 2: Local server (recommended for consistent FPS)

From the project folder:

```bash
python -m http.server 8000
```

Then open:

- `http://localhost:8000/forest_scene_optimized.html`

## Screenshots

![Demo Screenshot 1](Screenshot%202026-05-05%20210405.png)
![Demo Screenshot 2](Screenshot%202026-05-05%20210514.png)

## Notes

- If FPS seems capped (e.g., ~58-60), it is likely tied to display refresh rate (VSync).
- For consistent measurements, keep the tab focused and avoid power-saving modes.

## Tech Stack

- Three.js r128 (CDN)
- Vanilla HTML/CSS/JS

## License

This project is for academic use. If you plan to reuse parts, please credit the author.
