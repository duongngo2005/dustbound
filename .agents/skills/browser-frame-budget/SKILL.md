---
name: browser-frame-budget
description: Profile graphics, loading, input and frame pacing on browser builds.
---

# Browser Frame Budget

Inspect repository instructions and discover actual test commands before proceeding. Run the checks, fix issues in scope, then rerun.

Run the production build using a fixed replay with both fighters, the busiest stage view, supers and rollback. Identify browser, GPU or software renderer, backend, viewport, internal resolution, quality and refresh. Warm up then measure three 60-second samples. Record frame interval p50/p95/p99, long frames, sim and resim costs, draws, texture sizes and GPU time when available.

Compare one change at a time on the same replay. Check cold load, shader compilation, ten rematches and context restoration. Inspect missing textures and console errors. Reduce optional effects before readability. Never claim hardware FPS from software rendering. Publish raw samples and a reproducible command.

## Evidence

Record the build, fixture or input tape, actual commands, artifact paths and PASS, FAIL or UNVERIFIED per check in STATUS.md. If the project is still empty, implement the relevant fixture when its feature lands. Never treat a missing prerequisite as a pass.
