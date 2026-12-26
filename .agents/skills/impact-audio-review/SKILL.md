---
name: impact-audio-review
description: Use after changing combat feedback, impact audio, hitstop, camera motion or replay cues.
---

# Impact Audio Review

1. Record identical legal attack setups with miss, guard, hit and parry outcomes. Save tick-indexed event traces including attacker, move instance, hit index, contact tick, confirmation and audio scheduling.
2. Review at 1x with effects disabled, then with audio only and finally with all effects. Check that the miss has no body impact, guard has a distinct transient and a heavy counter reads even without camera shake. Inspect the master peak for clipping during a multi-hit super. If audio playback is unavailable, report trace checks separately from listening.
3. Introduce a late input changing a predicted KO to a block. Confirm zero final KO announcements for the corrected block, exactly one on a confirmed KO and no repeated cue for an unchanged event. Check that a subsequent rematch has fresh event identities.
4. Verify master mute, reduced shake, reduced flashes and focus recovery. Attach outcome table and evidence. Fail on false irreversible cues, duplicated playback, or active camera motion with shake disabled.

## Evidence

Record the build, fixture or input tape, actual commands, artifact paths and PASS, FAIL or UNVERIFIED per check in STATUS.md. If the project is still empty, implement the relevant fixture when its feature lands. Never treat a missing prerequisite as a pass.
