---
name: keyboard-match-flow
description: Use for keyboard input, menu navigation, training, local multiplayer and online room changes.
---

# Keyboard Match Flow

1. In a clean profile complete title to training, return to local play and rematch using only keys. Verify visible focus, settings persistence, remap conflict handling, both facing directions and non-numpad P2 layout.
2. Replay down and up events between two ticks, auto-repeat, opposing keys, held parry, diagonal motions, chords, blur during a dash and refocus. Assert a short tap is registered once, releases are honored, no stuck movement and no scroll during play. Synthetic input cannot establish physical keyboard rollover. Mark that check separately.
3. Open two independent browser contexts. Create and join a private room, ready both, finish a round, rematch and disconnect. Verify Escape cannot pause the opponent. Check offline modes still work without the room service.
4. Save repro steps, key bindings, browser, viewport and traces for failures. Require playable keyboard-only paths and repeatable results before sign-off.

## Evidence

Record the build, fixture or input tape, actual commands, artifact paths and PASS, FAIL or UNVERIFIED per check in STATUS.md. If the project is still empty, implement the relevant fixture when its feature lands. Never treat a missing prerequisite as a pass.
