# First frames

In first-frame mode, the first frame fixes the set, light, positions and framing. Make every first frame from the plate for its direction plus cards, then show them as one storyboard before shooting.

## Method that works

`generate-image` reference edit: **image 1 = the plate for this shot's direction**, then character and prop cards (4 pictures in all). The prompt starts with "Keep the first picture: the same place, the same camera and framing, the same light." and then says what to add, where, how big, in what pose and facing which way. [EP16 2026-12-05: storyboard v2 and v3]

- Size characters by a landmark ("no taller than the door handle"), not by numbers alone.
- Name counts ("exactly three cubs").
- End with the style line and "no text, no other animals".
- Write in English; this is what EP16 used.

## Methods that failed

- **People mode** (`--people` with x / height / facing) pasted a front-facing standing figure, ignored size, could not lie or crawl, and often dropped the scene for a grey room. Do not use it for first frames. [EP16 2026-12-05]
- **New camera angle by editing a setting picture**: the camera mostly stays. [EP16 2026-12-05]
- **Grey block sketch as image 1 + setting card as image 2** (T0 kitchen, 5 frames, one take each) [TEST 2026-12-06]:
  - close-up and insert (k4, k5): framing and landmark sides followed the sketch; usable apart from leftover blocks;
  - reverse medium (k2): the room kept the card's angle; only the squirrel moved;
  - close-up (k3): flat sketch blocks were painted into the frame (a blue cube, a pink platform);
  - every frame that followed the sketch kept some block colour.
  - Next to try: outline-only sketch, empty room first then characters, per-direction plates.

## Kitchen T1 [TEST 2026-12-06]

- Reverse first frame = reverse plate as image 1 + character cards: the room stayed reversed and the characters landed where asked (k2).
- All 8 first-frame takes held their frame from frame 0 to the end; prompts described only what was in frame.

## Repairs

- One region wrong and the model cannot change only it: composite locally from two generations. [EP16 2026-12-05]
- Character facing wrong in an otherwise good frame: let the motion text turn them, or redraw; do not ship a frame that contradicts the plan's table. [EP16 2026-12-05]
- Re-check the whole board after any fix; the creator caught ice footprints, wrong direction, extra hooks and window panes that were missed.

## Stills with several characters (EP16 v7, 2026-12-10)

Blocking stills for reference mode, made with `generate-image` at 1376×768:

- **Two steps, not one.** One edit that added a squirrel, a mother badger, three cubs and a sack gave a tiny mother with open eyes and awake cubs. Step 1: plate + badger + cub cards → the family asleep (check eyes and count zoomed in). Step 2: that result + squirrel card + sack card → add only those two. Each step changes fewer things, so fewer things drift. [EP16 v7 st-08]
- **Counts drift on re-edits.** Editing a finished still again added a fourth cub, then a second squirrel. Stop editing and **composite locally** instead: take the base still, paste regions from other approved stills with soft masks (`den_composite.py`: mother's raised head from `bed-up`, empty floor from `st-08a`). The squirrel can stay out of the still and be placed by the prompt. [EP16 v7 st-10w]
- **Derive stills from each other to lock a position.** The 11c still was made from the 13 wide still plus the cub card, so the mother stands on exactly the spot where 13 shows her. A 4-picture edit for the same still came back as a grey studio. [EP16 v7 st-11c]
- **Things hidden by a prop.** Moving the sack in front of the sleeping mother covered her face; say where the prop goes relative to faces ("on the floor in the middle, well left of the mother's head"). [EP16 v7]
- **Scale between a tall and a tiny character.** With the hunter standing beside the knee-high robot, the robot came out hip-high. Put the tall character near the camera at the frame edge and the small one far away by a landmark of known size (the flower pot); then check its height against that landmark. [EP16 neon-bloom st-04]
- **"In front of" needs the camera's point of view.** "The robot stands in front of the lean-to" put it beside the pot. Write "between the camera and the pot, hiding the lower half of the pot". [EP16 neon-bloom st-05b]
- **Name the grip for every handed-over prop.** An umbrella "held by the robot" floated above it; "both grippers closed around the black handle, the handle in front of its chest" fixed it. [EP16 neon-bloom st-10a]
- **Gaze direction by the nose, not by "toward her".** His close-up with "he looks toward her (frame left)" came out looking right twice; "his nose points toward the LEFT edge of the picture" worked on the next try. [EP16 last-train st-03h]
- **Reference edits keep the composition.** Asking for a different arrangement on top of a still returns the same layout with small changes; fix layout problems by mirroring, cropping or starting from the plate again, not by re-editing. [EP16 last-train st-02]
- **Reflections: make the reflection first, add the foreground after.** One edit for "her head from behind, the window reflects only him and an empty seat" drew her standing and him as a solid figure. Step 1: plate + his card → the window reflection only; step 2: add her head in the foreground. The video still reflected her (see [shot-prompts.md](shot-prompts.md#reflections-and-light-events)). [EP16 last-train st-05]
- **Close-ups as crops**, redrawn sharp ("This is an enlarged crop: redraw it sharp … keep everything in place") worked again for the bed shots; then a second edit changed only the pose (head down → head up, eyes open). [EP16 v7 bed-down/bed-up]

## Continuity between shots

- The end position in one shot is the start position in the next. Check the plan's marks, not just the previous frame. [EP16 2026-12-02: the fox walked in again at the start of shot 2]
- *Untested:* take the last frame of the approved previous take and edit it into the next framing as the next first frame. FreeVideo's guide recommends this for faces ("a frame of an earlier shot edited into the new framing (media.first with edit)").
- Approved production frames are better continuity anchors than concept cards for lighting, rendered costume and room scale; reuse them as references for later shots while keeping the clean cards for identity. [SRC: Reddit post, see [reference-mode.md](reference-mode.md)]

## Look jump at the start [creator 2026-12-06, kitchen T1]

In first-frame takes, the first frame looked slightly different from the rest of the take (a visible jump as the video settles into its own look). Likely cause: the still is made by H3 Image with other settings than the video. The creator preferred reference mode for this reason. If first-frame mode is needed: trim the first few frames in the edit, or (untested) take first frames from approved video takes (`freevideo agent frame`) so they already have the video model's look.
