# Space plan and set plates

## Why

Text alone did not hold space together: in the den test, light direction and positions changed from cut to cut (the squirrel came in from the entrance, then the badger was centre frame). The creator asked for one plan per location before any camera is chosen. [EP16 2026-12-06]

*Hell Grind* did the same in text: a `GEOMETRY` section in every shot, and an axis rule such as `CAMERA AXIS — always shoots from the Jax/Rein side … NEVER cross past Roco` repeated in hundreds of prompts. [SRC: XiaoHu archive]

## The plan

One script per location holds the geometry (a small Python script is enough):

- room size; walls; landmarks with positions; the one key light;
- character marks per beat, and movement as start → path → end;
- the camera axis (the line between the two characters who face each other); every camera stays on one side of it;
- every shot's camera: position, look-at point, horizontal field of view (≈70° wide, 55° medium, 35–40° close-up).

It writes:

1. `plan.png`, top-down, for the creator;
2. `shots.md`, a table: for each shot, which landmark and character is screen-left / centre / right / off-screen / behind the camera, and where the light comes from;
3. optional `sketch-<shot>.png`, a perspective block sketch per camera.

Check the coordinate handedness on the first render: in T0 the first version mirrored left and right. With x east, y up, z north, camera right = up × forward. [TEST 2026-12-06]

Screen directions in prompts come **from the table**, never from memory, and only in camera terms ("frame left"). Models misread a character's own left and right. [SRC video 2]

## Set plates

A setting card shows one direction. When a shot faces the other way, the model has never seen what was behind the first camera, so it either keeps the card's angle or invents a new wall each time. [TEST 2026-12-06 k2; creator 2026-12-06]

Reference editing does not change the camera: of 14 "new angle from this setting picture" edits, most came back almost identical to the reference. [EP16 2026-12-05]

So, before shots:

1. List the directions the cameras face (from the plan). Usually two: front and reverse.
2. Make one **empty plate per direction**:
   - front: the setting card itself;
   - reverse: `generate-image` with the front card as image 1 **for look only** ("use its materials, colours, door, table … but NOT its camera angle and NOT its window") plus a full text description of what this direction sees, naming the shared objects as the same ones. [TEST 2026-12-06 kitchen plates]
     - The front card's most striking landmark comes along unless removed in words: with "the window is behind the camera" both takes still painted the round window, next to the door. Do not describe objects behind the camera at all, and state their absence flatly: "THERE IS NO WINDOW ANYWHERE IN THIS PICTURE". (plates v1 → v2 A)
     - Text only, no card: window gone, but door frame, peg, wall boards and light side all changed. Keep the card as a look reference. (plates v2 B)
3. Cross-check shared objects between plates, **handed details first** (which side the door knob and hinges are on). Mark the detail on both pictures side by side before judging, and show the creator before "fixing" it: in the kitchen test Claude misread the front view and flipped a door that was already right. [TEST 2026-12-06] Then check shape, colour and hardware of doors and windows; tablecloth pattern; wall colour; floor-board direction; light side. Redo until they match.
4. A detail the model cannot fix alone (one wrong pane, an extra hook) gets fixed by local compositing. [EP16 2026-12-05]
5. Close-ups can be crops of a wide frame, upscaled and redrawn with "It is an enlarged crop: redraw it sharp and detailed … keep her face exactly like image 2". Worked for both directions in the kitchen test. [EP16 2026-12-05; TEST 2026-12-06]
6. The plan script picks each shot's plate by camera facing.

Outdoor plates, EP16 v7 (2026-12-10):

- **Reverse view outdoors: text only.** With the oak card as image 1, the reverse view came back framed by tree trunks on both sides (the "hollow frame" the creator had rejected). A text-only prompt with "an open view, no tree trunks at the sides, no frame" fixed it. Indoors keep the card as a look reference (see above); outdoors there are few shared objects to lose. [EP16 v7 oak-s-rev]
- **A state change can delete neighbouring props.** Editing the kitchen to "door open outward" first drew the panel inward, then removed the empty peg beside the door. Paste the lost prop back from the closed-door plate (`peg_composite.py`). After any state edit, list every prop of the plate and check each one. [EP16 v7 kitchen-open]
- **Tracks on ice/water.** Three edits kept painting prints on the frozen stream. Fix: a plate with a narrow stream, an edit that removes every print, then a local composite that pastes the prints back only where the snow mask is (`stream_composite.py`). [EP16 v7 stream]
- **Name what must stay when adding tracks.** Adding paw prints to the oak plate removed the boulder until the prompt said "keep the boulder LEFT of the door". [EP16 v7 oak-w-prints]
- **Light side** is a common silent failure in outdoor plates (den entrance v1 had the sun on the wrong side); check it on every plate against the plan. [EP16 v7 den-out]

Symmetric interiors, EP16 last-train (2026-12-12):

- **Mirror a plate instead of generating the reverse.** A subway car looks the same from both ends, so the west-facing plate is the east-facing plate flipped (`car-w` = `car-e` mirrored). No drift between the two by construction. Only do this where the set really is symmetric; mirrored signs or lettering would give it away (the plates had none). [EP16 last-train]
- **When a still contradicts a later framing, mirror the still and move the camera in the plan.** The wide still put her at the far end of her bench, so the planned two-shot had no seat for him on her east side, and two re-edits kept the same composition. Flipping the still, re-reading the camera as looking west and moving his start mark made every later shot agree; re-run the plan script so all sides are derived again. [EP16 last-train st-02]


## Lens

H3 has no dependable focal-length control. Decide shot size when making the first frame, and in the video prompt write only camera motion (static, slow push in). Use dolly words for a move, not zoom. [SRC: Leeveo; not tested]

Lens-by-intent table from *Hell Grind*, as a starting point for shot sizes: 15 mm space and POV, 24–35 mm group action, 50 mm two-shots, 85 mm emotional close-ups. [SRC]
