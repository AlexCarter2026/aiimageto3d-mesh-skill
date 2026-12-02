# AIImageTo3D Agent Skill (`aiimageto3d-mesh-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **single-image 3D reconstruction, watertight STL slicing, and PBR GLB asset preparation** powered by [AIImageTo3D](https://aiimageto3d.net).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. AIImageTo3D Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI Image to STL & GLB Converter](https://aiimageto3d.net/image-to-stl) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/aiimageto3d-mesh-skill.git ~/.claude/skills/aiimageto3d-mesh-skill
```

Then invoke the skill whenever your task involves single-image 3D reconstruction, watertight STL slicing, and PBR GLB asset preparation. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Watertight Manifold** | `0 non-manifold edges` | Required for FDM/SLA slicers (PrusaSlicer, Bambu Studio, Cura) |
| **Triangle Budget (Web/AR)** | `15k–45k tris` | Keeps GLB under 8 MB with Draco compression |
| **Triangle Budget (3D Print)** | `80k–250k tris` | Preserves bevels and fine relief without slicer lag |
| **Wall Thickness (FDM)** | `>= 1.2 mm` | 3 perimeters on a standard 0.4 mm nozzle |
| **Overhang Threshold** | `<= 45 deg` | Minimizes support scarring on matte PLA/PETG |
| **UV Texel Density** | `2048x2048 px` | Balanced PBR sharpness for e-commerce and Unity/Three.js |

## Supported Formats

- **Primary Formats**: GLB (glTF 2.0 binary), STL (binary), OBJ + MTL, 2K/4K PNG PBR maps (BaseColor, Normal, Roughness, Metallic)
- **Verification Standard**: Aligned with [AIImageTo3D Verification Methodology](https://aiimageto3d.net/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (E-Commerce Product Photo to Web-Ready PBR GLB) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (Tabletop Miniature Concept Art to Watertight STL) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Recovering Reflective Glass or Glossy Metal Inputs) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [AIImageTo3D](https://aiimageto3d.net)
- **Primary Workflow Tool**: [AI Image to STL & GLB Converter](https://aiimageto3d.net/image-to-stl)
- **Quality & Testing Methodology**: [AIImageTo3D Methodology](https://aiimageto3d.net/methodology)
- **Maintainer**: [Alex Carter](https://aiimageto3d.net/author/alex-carter) · [Walkthrough / Docs](https://youtu.be/FeC3nin8Hrs)

## License

MIT — see [`LICENSE`](./LICENSE).
