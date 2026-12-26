---
name: rollback-proof
description: Verify deterministic simulation, replay and real online match changes.
---

# Rollback Proof

Inspect repository instructions and discover actual test commands before proceeding. Run the checks, fix issues in scope, then rerun.

Record one seed and a tick-indexed input tape. Run offline and save confirmed hashes. Restore arbitrary snapshots including hitstop, launch, side switch and KO. Replay with no presentation. Compare hashes against baseline in Node and available browsers.

Connect two isolated browser contexts through the real room server. Delay the input that blocks a lethal strike until after prediction. Verify correction, no duplicate cues, no premature final KO, and identical confirmed results. Test cap overflow, loss-induced stalls, rematch and disconnect. Export seed, build ID, network schedule, first divergent tick and minimal state diff on failure.

Pass only with identical confirmed hashes and outcomes. Mark missing platforms unverified. Never hide a mismatch by copying one peer's state over the other.

## Evidence

Record the build, fixture or input tape, actual commands, artifact paths and PASS, FAIL or UNVERIFIED per check in STATUS.md. If the project is still empty, implement the relevant fixture when its feature lands. Never treat a missing prerequisite as a pass.
