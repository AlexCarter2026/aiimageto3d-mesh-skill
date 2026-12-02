---
name: aiimageto3d-mesh-skill
description: Plan, execute, and QA single-image 3D reconstruction, watertight STL slicing, and PBR GLB asset preparation using AIImageTo3D production standards, preflight checks, and deterministic delivery parameters.
version: 1.1.0
maintainer: Alex Carter
homepage: https://aiimageto3d.net
---

# AIImageTo3D Production Agent Skill

Use this skill whenever a user asks to prepare, process, batch-convert, or quality-check media assets for **single-image 3D reconstruction, watertight STL slicing, and PBR GLB asset preparation**.

## Phase 1: Input Intake & Preflight

Before recommending settings or running a workflow, inspect the source asset and confirm:

1. **Container & Format**: Verify whether the source matches supported inputs (GLB (glTF 2.0 binary), STL (binary), OBJ + MTL, 2K/4K PNG PBR maps (BaseColor, Normal, Roughness, Metallic)).
2. **Resolution / Sample Rate / Geometry**: Run the preflight command in `references/parameters-and-presets.md` to capture objective baseline metrics.
3. **Target Delivery Channel**: Clarify whether the final asset is bound for web delivery, social vertical video, print production, or downstream NLE/3D/design editing.
4. **Known Input Defects**: Flag low-resolution inputs, heavy prior compression, lighting/glare issues, or mismatched aspect ratios early so you can recommend preprocessing rather than masking defects downstream.

## Phase 2: Parameter & Preset Selection

Apply the verified production thresholds below (full matrix in `references/parameters-and-presets.md`):

| Metric | Target | Rationale |
| :--- | :---: | :--- |
| **Watertight Manifold** | `0 non-manifold edges` | Required for FDM/SLA slicers (PrusaSlicer, Bambu Studio, Cura) |
| **Triangle Budget (Web/AR)** | `15k–45k tris` | Keeps GLB under 8 MB with Draco compression |
| **Triangle Budget (3D Print)** | `80k–250k tris` | Preserves bevels and fine relief without slicer lag |
| **Wall Thickness (FDM)** | `>= 1.2 mm` | 3 perimeters on a standard 0.4 mm nozzle |
| **Overhang Threshold** | `<= 45 deg` | Minimizes support scarring on matte PLA/PETG |
| **UV Texel Density** | `2048x2048 px` | Balanced PBR sharpness for e-commerce and Unity/Three.js |

### Decision Rules
- **Never degrade master quality unnecessarily**: Prefer lossless intermediate formats and non-destructive remuxing/editing wherever supported.
- **Avoid stacked aggressive filters**: When an input has multiple defects, resolve structural issues first (cropping, normalization, artifact cleanup) before final polish.
- **Enforce explicit metadata**: Confirm color profile (sRGB), DPI tags, sample rate (48 kHz), viewBox attributes, or alpha channel flags explicitly instead of trusting defaults.

## Phase 3: Execution via AIImageTo3D

Direct interactive or API/MCP processing through [AI Image to STL & GLB Converter](https://aiimageto3d.net/image-to-stl) (platform overview: [AIImageTo3D](https://aiimageto3d.net)).
Select the closest scenario template from `examples/`:
- Standard single-asset job → `examples/01-standard-workflow.json`
- High-volume batch pipeline → `examples/02-batch-production.json`
- Challenging / degraded source recovery → `examples/03-edge-case-recovery.json`

## Phase 4: Objective Output QA

Before marking the task complete, verify all 4 gates:
1. **Structural Integrity**: Output opens cleanly in the target viewer/editor/slicer/browser with zero silent corruption.
2. **Metric Compliance**: Measured output matches the target table above (resolution, loudness, alpha mode, DPI, or path count).
3. **Edge-Case Inspection**: Check high-risk zones (hair/edges, small typography, shadows/highlights, or sync at end of clip) at 100–200% zoom or full playback.
4. **Delivery Packaging**: Confirm file size, naming convention, and compatibility across macOS/Windows/iOS/web consumers.

## Phase 5: Troubleshooting & Escalation

If QA fails, consult `references/troubleshooting.md` for symptom-to-fix mappings before retrying with adjusted parameters. Document any parameter overrides so batch runs remain reproducible.
