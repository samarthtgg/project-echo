# Android Device Test Plan

Run these checks before calling the prototype playable on a phone.

## Setup

- [ ] Record the Godot 4 version.
- [ ] Record Android version and device model.
- [ ] Import `project.godot` from the extracted starter folder.
- [ ] Wait for the editor to finish importing assets.
- [ ] Run the main scene from the editor.

## Gameplay checks

- [ ] Main scene opens without errors.
- [ ] Player can move forward, backward, and sideways.
- [ ] Camera look responds to touch.
- [ ] Movement and camera controls do not block each other.
- [ ] Flashlight can be toggled and illuminates the nearby area.
- [ ] INTERACT button responds when close to an object.
- [ ] Keys can be collected and the key counter updates.
- [ ] The front exit remains locked until all required keys are collected.
- [ ] The exit can be opened after collecting all keys.
- [ ] Monster pursuit and game-over state work as expected.
- [ ] Escape state appears after reaching the exit.

## Stability checks

- [ ] No persistent white screen or frozen frame.
- [ ] No script errors in the Godot debugger.
- [ ] Touch controls remain usable after pausing/resuming.
- [ ] Performance is acceptable on the target phone.
- [ ] App can be closed and reopened without losing the project.

## Record a bug

For each failure, note:
- Godot version
- Phone model and Android version
- Exact steps before the problem
- Expected result
- Actual result
- Screenshot or short screen recording, if available

Do not mark a check as passed until it has been tested on the target device.
