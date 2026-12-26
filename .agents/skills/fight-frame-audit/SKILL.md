---
name: fight-frame-audit
description: Audit combat changes, new moves, animation timing or balance.
---

# Fight Frame Audit

Inspect repository instructions and discover actual test commands before proceeding. Run the checks, fix issues in scope, then rerun.

Select both fighters on each side. Generate frame tables from the current move data. For every changed attack execute point blank, maximum range and one unit outside. Record startup, first and last active ticks, recovery, hit/block advantage and legal cancels. Test trade, whiff, corner, armor or invulnerability when applicable. Repeat after a facing switch.

Compare the actual first actionable tick for each fighter with the published table. Count hitstop consistently. Check duplicate hits and attempt to loop the strongest confirm until resources run out. Add minimal failing input tapes as regression fixtures.

Pass only when the published values agree with simulation, contact matches the striking limb, and every high reward option has a demonstrated defense. Report exact replay paths and flags for balance review.

## Evidence

Record the build, fixture or input tape, actual commands, artifact paths and PASS, FAIL or UNVERIFIED per check in STATUS.md. If the project is still empty, implement the relevant fixture when its feature lands. Never treat a missing prerequisite as a pass.
