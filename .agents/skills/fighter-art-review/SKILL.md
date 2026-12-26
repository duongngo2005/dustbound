---
name: fighter-art-review
description: Use when creating or revising fighter models, lighting, arena materials or graphics presets.
---

# Fighter Art Review

1. Choose a single replay frame showing both faces, hands, grounded feet and ropes. Use the same camera, aspect ratio, animation tick and exposure across comparisons.
2. Review silhouette-only, flat lighting, final PBR and HUD-on outputs at 720p and the highest available resolution. Check guard separation, face shading, skin roughness, shadow attachment and occlusion by foreground ropes. In a mirror match verify identification without depending on hue.
3. Advance through a high kick and crouch. Check joint collapse, foot sliding, glints that flicker and outline shimmer. Correct source skinning, tangent data or light placement before adding post effects.
4. Compare WebGL2 and WebGPU where available. Save labeled pairs, backend, browser, viewport, quality, tick and any remaining visual defects. Recheck frame cost with browser-frame-budget.
5. Block visual sign-off for proxies, missing textures or obscured gameplay. Continue independent engineering. Mark unavailable backends unverified.

## Evidence

Record the build, fixture or input tape, actual commands, artifact paths and PASS, FAIL or UNVERIFIED per check in STATUS.md. If the project is still empty, implement the relevant fixture when its feature lands. Never treat a missing prerequisite as a pass.
