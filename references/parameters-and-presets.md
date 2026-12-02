# AIImageTo3D Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **single-image 3D reconstruction, watertight STL slicing, and PBR GLB asset preparation** aligned with [AIImageTo3D Methodology](https://aiimageto3d.net/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Watertight Manifold** | `0 non-manifold edges` | Required for FDM/SLA slicers (PrusaSlicer, Bambu Studio, Cura) |
| **Triangle Budget (Web/AR)** | `15k–45k tris` | Keeps GLB under 8 MB with Draco compression |
| **Triangle Budget (3D Print)** | `80k–250k tris` | Preserves bevels and fine relief without slicer lag |
| **Wall Thickness (FDM)** | `>= 1.2 mm` | 3 perimeters on a standard 0.4 mm nozzle |
| **Overhang Threshold** | `<= 45 deg` | Minimizes support scarring on matte PLA/PETG |
| **UV Texel Density** | `2048x2048 px` | Balanced PBR sharpness for e-commerce and Unity/Three.js |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
python3 -c '
import sys, struct, os
p = sys.argv[1]
size = os.path.getsize(p)
if p.lower().endswith(".stl"):
    with open(p, "rb") as f:
        f.seek(80)
        tris = struct.unpack("<I", f.read(4))[0]
    print(f"STL: {p} | Size: {size/1024:.1f} KB | Triangles: {tris}")
else:
    print(f"Asset: {p} | Size: {size/1024:.1f} KB")
' "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (GLB (glTF 2.0 binary)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [AIImageTo3D](https://aiimageto3d.net).
