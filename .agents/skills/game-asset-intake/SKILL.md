---
name: game-asset-intake
description: Check provenance and optimize art, rigs, animation, fonts and audio before shipping.
---

# Game Asset Intake

Inspect repository instructions and discover actual test commands before proceeding. Run the checks, fix issues in scope, then rerun.

For each external asset record canonical author page, title, author, license version, evidence, attribution, modification and redistribution terms. Confirm web delivery and repository use are allowed. Reject unclear or incompatible assets, including free downloads without a usable license. Keep secrets and third-party executables out of the pipeline.

Track source and shipped sizes, conversion settings and output paths. Validate glTF, rig scale, skinning, animation names, texture color spaces, normals and mipmaps. Audition sound levels. Test loading with external network disabled. Generate credits and check every shipped asset against the manifest. Replace failures with original work or documented compatible alternatives.

## Evidence

Record the build, fixture or input tape, actual commands, artifact paths and PASS, FAIL or UNVERIFIED per check in STATUS.md. If the project is still empty, implement the relevant fixture when its feature lands. Never treat a missing prerequisite as a pass.
