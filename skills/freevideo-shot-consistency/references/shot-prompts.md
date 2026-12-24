# Shot prompts

Default is **reference mode** (creator 2026-12-06). FreeVideo turns a `drama` screenplay into H3 prompts (outline, per-scene `blocking`, `continuity`, per-shot `cuts` with time, framing, action, camera and lines); for a raw `submit` you write the prompt yourself. `freevideo agent guide` gives the current format.

## Reference mode (default)

The ref2va prompt has six sections in this order, each `name: text`, separated by a blank line: `subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, `overall_soundscape`, `non_diegetic_music`. Pattern from kitchen T1, which gave three consistent cuts in one 15 s job [TEST 2026-12-06]:

1. **subject_definitions: one job per picture.** "<Subject 1> is the squirrel shown in <Picture 1>. Preserve her exact face, fur colours … scarf." Same for each character, with relative size ("much bigger than the squirrel"). Then the location as a subject: "<Picture 3> is the spatial blocking reference and the view toward the window: [landmarks left → right]. Use it to preserve where the subjects stand: …". "<Picture 4> is the same kitchen seen the other way: [landmarks]; there is no window in that view." End with "none of them is a first frame".
2. **summary:** one sentence: place, who, what happens.
3. **retention_analysis:** the number of cuts and the screen direction that must hold: "the squirrel always on the left facing right, the badger always on the right facing left".
4. **detailed_description:** style line; geography rule ("the window side is the squirrel's side, the door side is the badger's side; sunlight comes only through the window"); acting and count ("restrained, no walking, exactly two animals"); then the shots:
   - `[Shot 1]` size, camera, "like <Picture 3>", positions, one action;
   - `[Shot 2] At 00:05.000, cut to …`; `[Shot 3] At 00:10.000, cut to the reverse angle like <Picture 4> …`;
   - each shot names who is in frame, where, looking at whom (off-screen targets by side: "looks left toward the squirrel off-screen");
   - close with "Do not move furniture or characters between angles."
5. **overall_soundscape / non_diegetic_music:** room tone and the few sounds; "None" for music if none.

Directions come from the plan's table; landmarks are named in every shot so the model knows which plate it is in. Untested: movement, entrances, 3+ characters, production-frame references, a ~1 s still establishing beat. [SRC video 2]

### Lines, voice and text (FreeVideo 0.6.25 guide, EP16 v7)

- Spoken words go in `<d>[English] …</d>`, with the speaker named before it as S1, S2 ("the cub (S1) says shyly: <d>[English] For you.</d>"). Do not put lines in quotes: quoted words get drawn on screen. Add a dialogue rule such as "only the middle cub (S1) speaks, only the line below, once". All 6 line clips in v7 spoke their lines exactly. **But words in the rule can be spoken too:** in 13 both takes said "Word for word!" aloud before the real line (the rule said "word for word"). Keep catchy phrases out of the rule text (whether plainer wording avoids the leak is untested), and always Whisper the whole take, not only the line. [EP16 v7]
- End `detailed_description` with "No subtitles, no on-screen text." and set `non_diegetic_music` to "N/A. No music." No text appeared in 30 forest takes [EP16 v7]; in a neon city it did not stop invented signs with letter-like shapes (06, 07, 08 in neon-bloom): no subtitles appeared, but plan on cropping signs (review.md). [EP16 neon-bloom]
- **Voice reference:** cut 5 s of the character's line from an approved take, loudnorm it, `freevideo agent upload`, and add it to `media.references` as `{"file": …}`, called `<Audio 1>` in the prompt. The upload check said `usable:false, too_little_speech`, but the job ran and the voice held (squirrel 552 Hz vs 593 Hz in the source take). [EP16 v7]
- **Size:** width and height must be multiples of 32; 1366×768 → **1376×768**. Quality `high` = 16 steps, ~22 min per 14 s take on a 12 GB card; a 15-clip × 2-take batch ran ~7 h.

## First-frame mode: write only what the frame shows

Use only when exact framing matters (first-frame takes start with a slight look jump [creator 2026-12-06]).


With `first`, the prompt must not mention people or objects that are outside the first frame. A scene-wide blocking that described the whole den made 3c, 3e and 3f cut away from the first frame after about 4 frames to a wide "whole den" composition. Fix: give such shots their own blocking that describes only what is in frame. [EP16 2026-12-05/06]

Likewise, blocking that mentions an absent character or car made the model invent them (a woman in a dress and a second pink car). [EP16 2026-11-29]

## Staging, three layers

Write space first, then people, then camera style. [SRC video 2]

1. **Layout:** camera position and height, facing; foreground / midground / background elements; landmarks; key-light direction.
2. **Staging:** each character's frame position (left / centre / right) and depth (fore / mid / back); real position relative to a landmark, distance in metres, what they touch; torso facing whom; gaze on whom.
   Example: "He stands frame right in the midground, half a metre from the car's nose, right hand on the bonnet; torso turned to his partner in the left foreground, eyes on her."
3. **Motion:** start → path → end for anything that moves; one main action per shot; what must stay the same across the cut (space, gaze target, light side).

## Pin everything that can multiply or vanish

- Declare the cast count and forbid extras: "exactly two characters, no other animals". *Hell Grind*: `EXACT 3 CHARACTERS NO DUPLICATES`. [SRC]
- Object actions with exact counts and directions: "three rings, only into the bag, never out", "throws once, one note". Our failures: rings appearing from nowhere, a sack taken out and put back, money thrown three times. [EP16 2026-11-30, 12-02]
- Object sounds: at most two per shot, tied to the moment; say the rest is silent. [EP16 2026-12-02]
- Motion verbs that conflict with state words fail ("is parked" + drives off: the car did not move). [EP16 2026-11-30, inference]
- Mark the constraint most likely to fail; *Hell Grind* used ⚠ to ⚠⚠⚠. [SRC]

## Camera

- Locked-off or one simple move per shot; write moves as prose (push in, pan, tracking, static) with amplitude and speed, per the FreeVideo guide.
- Every cut in the screenplay must be a real change of framing. A run of single-character close-ups with nobody interacting felt disconnected; plan two-shots where characters react to each other. [EP16 2026-11-30]

## Characters

- Re-state each character's current state in every shot (wounds, clothes, props in hand). The model has no memory. [SRC]
- Prefer restrained acting words; "exaggerated" faces read as AI. [EP16 2026-11-30]

## A missing prop that is named in the prompt

If a line or action names a prop that must NOT be seen ("did someone take my sack?"), the model tends to paint it somewhere in frame, typically in an open doorway or empty space. "No sack anywhere" did not stop it (EP16 03 v5, both takes, 2026-12-09). Remove the space where it could appear instead: keep the door shut, frame the empty spot out, or cut before the reveal. [EP16 12-09]

## Reflections and light events

- **A character in the shot gets reflected.** Both takes of the reflection shot (her head in the foreground, the window "reflecting only him and an empty seat") drew her reflection in the window; t2 also put a faint face in the next window. The reshoot left her out of the shot entirely (camera on the empty opposite bench, the window shows him and an empty seat) and both takes worked. Rule: the character who must be missing from a reflection must not be in the shot at all. [EP16 last-train 05 → 05r]
- **See-through reflections read as reflections.** "The reflection is faint and see-through over the dark tunnel wall passing outside" gave tunnel lights showing through the glass; the shot reads as a window, not as a view into a second car. [EP16 last-train 05r]
- **Check a reflection's sides by mirror geometry, not by the previous shot.** Facing the window, a mirror keeps left and right as the camera sees them: he sits east of her, the camera faces north, so he is on the right in the reflection, although he is on the left in the south-facing two-shot. [EP16 last-train]
- **Light events are not drawn as written.** "The lights flicker" (a faint flicker in 02, a hard flicker and blackout in 07) came back as steady light (02) or a soft dim and slow fade (07). The lights coming back on from black did render (08, both takes start dark and fade up). Plan flickers and blackouts for the edit (`assemble.py` `dim` / `black_from`). [EP16 last-train]
- **Moving trains pass signs.** Station boards with text-like lines and lit panels go past the windows (06 t2 at 1.5–2.25 s) despite "no on-screen text"; plan a trim, or keep windows out of the frame for long lines. [EP16 last-train]
- **Extra personal props appear.** A handbag (03 t2) that no card had; give every character's carried items in the card, or say "her hands are empty, nothing on the bench beside her". [EP16 last-train]
