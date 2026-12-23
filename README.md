# Deepz QA Panel 2026

Desktop and standalone HTML 3D model QA viewer for inspecting FBX models, checking dimensions, running automatic QA checks, and comparing ambient colors against a reference image.

## Files

- `Deepz QA Panel 2026 v1.1.exe` — Windows desktop executable (v1.1)
- `Deepz QA panel 2026.html` — Standalone HTML viewer

## Features

- **QA Overview**: Automatic pass/fail summary across 8 QA checks
- **Automatic Checks**: Polygon count, N-gons, ZIP size, FBX filename, and `Textures/` folder verification
- **Dimensions & Pivot**: Width, Length, and Height readout with unit toggle (`in` / `cm`), bounding box overlay, and pivot plane selector
- **Reference Comparison**: Side-by-side reference image viewer with product region isolation
- **Ambient Color Matching**: Compares reference and model color swatches using ΔE76 (lower is closer)
- **Viewport Tools**: Lighting/background presets, grid, wireframe, zoom presets (`Fit`, `200%`, `400%`), texture folder loader, screenshot capture, and click-to-measure

## Previews

### Dimensions & Automatic Checks
![Deepz QA Panel 2026 - Dimensions and Automatic Checks](docs/dimension-preview.jpg)

### Reference Image & Ambient Color Matching
![Deepz QA Panel 2026 - Reference and Ambient Colors](docs/ambient-color-preview.jpg)
