# AIImageTo3D Production Troubleshooting Matrix

Common real-world failure modes encountered during **single-image 3D reconstruction, watertight STL slicing, and PBR GLB asset preparation**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Floating shells or disconnected islands in STL** | Background clutter in source photo reconstructed as debris | Crop tightly to the hero object on a clean, high-contrast background before generation and run slicer 'Split to Objects' cleanup. |
| 2 | **Hollow underside or non-manifold base** | Single-view occlusion hides the bottom face | Use a 3/4 elevated front photo and enable watertight base capping before exporting binary STL. |
| 3 | **Blurry or smeared back-side textures in GLB** | Low-resolution input image (< 512 px) or harsh directional shadows | Provide a diffuse-lit 1024–2048 px PNG input with neutral white balance so PBR albedo estimation stays clean. |
| 4 | **Inverted face normals in Blender/Three.js** | Mixed winding order after manual decimation | Recalculate outside normals (Shift+N in Blender) and verify backface culling before web deployment. |
| 5 | **Oversized GLB (> 25 MB) stalling mobile viewers** | Uncompressed 4K PNG textures + 300k raw triangles | Decimate to 30k tris and compress textures to WebP/KTX2 with gltf-transform. |
| 6 | **Model scales to 1 mm in slicer** | Unit mismatch between meters (glTF) and millimeters (STL) | Scale uniformly to target bounding height (e.g., 80–120 mm) and apply transforms prior to slicing. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [AIImageTo3D Verification Methodology](https://aiimageto3d.net/methodology) and test in the actual target player, slicer, browser, or print preflight tool.
