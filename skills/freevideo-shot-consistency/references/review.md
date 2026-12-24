# Reviewing pictures and takes

## Pictures: the agent reviews every picture before the creator sees it

Every generated picture (card, plate, blocking still, first frame, close-up crop) is opened **full size** by the agent and checked against the plan before it is used or shown. Do not show a board the agent has not checked: in EP16 the creator caught ice footprints, wrong footprint direction, extra hooks and window panes that had been missed. [EP16 2026-12-05]

For each picture, write down in the test notes what was checked and the verdict:

| Check | Against | Typical failure seen |
| --- | --- | --- |
| Landmarks present, in the right place and side | plan's `shots.md` row for this direction | the front card's round window painted into the reverse plate [TEST 12-06] |
| Nothing that should be behind the camera | plan | same |
| Handed details (door knob and hinges, which paw holds what, scarf side) | the other plate, **side by side, with the detail marked on both** | Claude misread the knob and "fixed" a correct door [TEST 12-06] |
| Shared objects match between plates | the other plates of this location | tablecloth pattern, jar colour, door frame, wall boards, floor direction |
| Light from the planned side, same time of day | plan | — |
| Cast count, sizes relative to landmarks, positions and facing | plan; character cards | squirrel taller than the table; a human face on an animal card [EP16] |
| Character look matches the card | card picture | grey squirrel, missing scarf [EP16 12-05] |
| Props: count, state, direction of tracks | story and shot list | ice footprints, footprints along the stream instead of across, extra hook [EP16 12-05] |
| Leftovers from the inputs | — | sketch blocks painted in (blue cube, pink platform) [TEST 12-06] |
| Text, logos, artefacts | — | garbled signs [EP16] |

Rules:

- Judge from the full-size picture, not a contact sheet thumbnail. Crop and zoom into small details.
- When unsure about a detail, say so and show the creator the marked crop; do not "fix" on a guess.
- After any fix, re-check the whole set (all plates and stills of the location), not only the fixed picture.
- Then show the creator one board per location (plates + stills) with the checks listed, and say what was not checked.

## Takes

Use `freevideo agent frame` or ffmpeg to pull frames. For every take, look at **frame 0, about frame 4, mid, and last**, full size, against the plan's `shots.md` row.

| Check | Typical failure seen |
| --- | --- |
| Frame 0 vs ~4: the composition holds | jumped to a wide shot within 4 frames when the prompt described off-frame things [EP16 12-05] |
| Screen sides and facing match the table | lawn/road side flipped between car shots [EP16 11-29] |
| Light comes from the planned side | den test, light from a new side after a cut [EP16 12-06] |
| Cast count; no duplicate or extra character | a second Vince, an extra masked man, a second squirrel at 0.7 s [EP16 11-30, 12-05] |
| Prop count and state | rings from nowhere, two bags, phone face-up [EP16 11-30, 12-02] |
| Character look: costume, colours, marks | ring on the wrong hand, hair not tied, grey squirrel [EP16 11-29, 12-05] |
| Background did not turn into a grey studio | close-ups dropped the set [EP16 11-29] |
| Garbled text, real logos | signs, car badge, taxi roof sign [EP16 11-24, 11-26] |
| End position = next shot's start | fox walked in again [EP16 12-02] |

Record each take's verdict in your notes with what was seen and what was not checked (sound, lip sync). After a reshoot, confirm the job used the new prompt.

When two retakes fail on the same thing, change the description or the first frame instead of repeating the request (FreeVideo guide). If the camera path, placement or order of actions is what keeps failing, FreeVideo's white-model draft (`whitebox`) can lock it; it must be requested by the creator.

## Retake rounds (fixing clips after a creator review)

Written after EP16 v4 (2026-12-09). In that round a derived still kept the indoor squirrel (two squirrels in one shot), a sack was missed in one take, the badger raised her head twice across a cut, and a new framing (from inside the tree hollow) reached the creator only in the finished cut. Every step below is there to stop one of those.

1. **State table per clip, before touching prompts or stills.** One row per clip being redone *and its neighbours*: who is in frame (with counts), where each key prop is (the sack: outside / in the den / gone), door open or shut, time of day/season, the **start pose** and the **end pose**. The start pose must equal the previous clip's end pose; an action already finished in the previous clip (head raised, door shut) must not be repeated in the prompt. [EP16 12-09]
2. **Reference stills are checked against the whole state row, not only the change.** A still derived from an older still inherits everything in it: list every character and prop visible in the source, and remove what the state row says is not there. Check the cast count and prop list on the full-size picture. [EP16 12-09: 1b-open kept the indoor squirrel]
3. **New framings and new stills go to the creator before submitting.** Show a board with each new still, its state row and the framing in one line ("from inside the tree hollow looking out"). Do not submit until approved. [EP16 12-09: hollow framing not wanted]
4. **Takes: review every take, not only the one that looked wrong.** Sample 4 frames per second (or every frame around the start and end), full size for cast/prop checks. Check against the state row: cast count, prop positions, start pose, end pose. [EP16 12-09: sack missed in the "good" take]
5. **Seam check.** Put the last frames of clip N beside the first frames of clip N+1 for every cut in the new order, including unchanged neighbours, and compare pose, props and cast. [EP16 12-09]
6. **Sound.** Transcribe every take (local Whisper). Scripted lines come out word for word; anything else is invented. "DIALOGUE: none" in the prompt does **not** stop invented mumbling in clips with characters, so mute the clip sound of no-line clips in the edit and add sound later; trim repeated lines. Silence produces hallucinated repeats ("Beep!", "What do you want to do?" every second); ignore those. Whisper cannot judge voice gender, yawns or effects: say so to the creator. [EP16 12-08/09]
7. **Report** per clip: which take, what was checked, what was cut or muted, and what was not verified.

## Agent-only full run (EP16 v7, 2026-12-10)

The creator asked for a full rebuild with no approvals in between, so the agent reviewed everything itself. Tools and findings:

- **`rev.sh take.mp4`**: a 4 fps contact sheet with timestamps plus a key-frame sheet (0, ~4, mid, last). Read both for every take. Compare with the previous clip's end and the plates when the framing matters (04: t1 had pulled back and invented spruces, t2 matched the `trail` plate that 11 reuses → t2).
- **Reverse shots: check what is behind the characters.** A "reverse" that shows the same door or wall as the front shot means the camera turned the wrong way (12 t1: cubs with the green door behind them while the squirrel looks out of that door). [EP16 v7]
- **Props carried across cuts.** Compare the held prop with the next clip (07: one take picked up a long forked branch, the other a short straight stick = the stick held in 08). [EP16 v7]
- **Repeated action at the start of a take.** Even with "head already up from the first frame", 09 started with the head down and lifted it again (repeating 08's end). Fix in the edit: start the picture after the action and lay the take's first words over the end of the previous shot as a **J-cut** (`assemble.py` `lay` with `take` and `duck`). Check with word-timed Whisper that no word is lost. [EP16 v7]
- **Sound, three tools:**
  - `asr_words.py`: word-timed Whisper on the CPU while the GPU generates; gives the mute windows.
  - `pitch.py file.mp4:start-end`: YIN F0 per second. Whisper writes words into pure silence or birdsong ("Thank you for listening", "I don't know"); if `pitch.py` finds no voiced audio in that span, it is a hallucination and nothing needs muting. Voiced audio at 150–350 Hz in a no-line clip is invented mumbling.
  - The same tool checks voice consistency: squirrel 552–593 Hz in 02 and 03; mother badger 155–168 Hz in 09 (low, plausible for an old woman; not heard).
- **Invented mumbling is the rule, not the exception (again in the second run: 01, 06, 09 had voiced audio in no-line clips).** With "DIALOGUE: none … no words" in every no-line prompt, 6 of 9 no-line clips had mumbling in both takes (04, 06, 07, 08, 11, 11c). Mute exactly the voiced window and fill it with room tone from a quiet part of the same take (or another take of the same place). Digital silence sounds broken; scan the cut with `rms.py` for windows below −70 dB. [EP16 v7]

## Second agent-only run (EP16 neon-bloom, 2026-12-11)

A new story (cyberpunk hunter + small robot, 10 clips, 1376×768 high, 2 takes each) built end to end with no approvals, to test that this skill carries over. What the review caught:

- **Grey-studio collapse comes from grey cards.** 3 of 20 takes turned part or all of the shot into a grey studio with the character posed like her card (04 t2, 10 t1 first 4 s, 10 t2 with a second robot walking in). The grey sheet background is leaking in as a set. Look for it on the 4 fps sheet, cut around it or reshoot; a reshoot prompt that says "never a studio, never a plain grey background; the rooftop is visible in every frame" is the current fix. [EP16 neon-bloom]
- **Identity-card pose at the start of a take.** A take can open on a pose from the card or from the blocking still before the planned action (04 t1: the robot faces the camera for 2 s, then turns to its task). Start the picture after it. A reshoot that added "the robot keeps its back to the camera, she never turns her head" opened on the same card pose and made her turn her head in both takes: negative rules about pose did not hold, trimming the original take did. [EP16 neon-bloom 04r]
- **Reverse-axis check, character by character.** In over-the-shoulder reverses the foreground character must stay on the side the plan gives it. 06 t2 and 07 t1 put the robot's head on the left (across the axis); the other take had it right. Mark the side in the verdict for every two-shot. [EP16 neon-bloom]
- **Invented signs and lettering.** The model adds neon signs the plates do not have, and they often hold letters ("TK", a "5", "NIKKA", "rV"). If a sign holds letters, crop it out (`assemble.py` `crop`, keep 16:9, stay at or above ~83 % of the frame width so the upscale holds (1140 of 1376 px was still sharp)) and check the crop at the start, middle and end of the span; if the crop would cut a character, take the shot from the other take. Splitting a clip between takes at its internal cut (shot 1 from t2, shot 2 from t1) works when both takes cut at the same moment (5.42 vs 5.46 s). [EP16 neon-bloom 06, 07]
- **Prop size drift with no prop card.** The robot's "tin can" was small in 04 and 07 but a bucket as big as the pot in 05. Any object that is handled in more than one clip needs a prop card, even a tin can. [EP16 neon-bloom]
- **Levels per clip differ by up to 25 dB** (aerial −22 dB, quiet roof −48 dB mean). Measure the mean of every chosen span (`volumedetect`) and set `gain_db` so ambience sits within a few dB before the final loudnorm. [EP16 neon-bloom]
- **A take can read the prompt aloud.** In a clip with one line, 08 t1 first spoke the action sentence of the prompt as narration ("She called to this once more and reports that the target was not found") and only then the line. Word-timed Whisper catches it; mute or take the other take. Keep action sentences short in clips that have a line. [EP16 neon-bloom 08]

## Third agent-only run (EP16 last-train, 2026-12-12)

A third story (realistic film, two people on a night subway car, 8 clips + one reshoot, 1376×768 high, 2 takes each), again with no approvals. The workflow carried over to a realistic look and an interior set unchanged; the new problems were reflections, light events and invented speech in silent clips.

- **Invented speech: confirm with a spectrogram.** Whisper on rumble gives hallucinations ("Thank you", "BELL RINGS"), but in 05r both takes held real mumbling: harmonic stacks with moving formants (`showspectrumpic=s=1000x300:stop=4000`), pitch ~119 Hz. Pitch alone was borderline (0.3–0.5 s voiced). Fix: mute the whole take and lay car hum from a voice-free span of another take of the same set (`lay` with `take` and `duck`). [EP16 last-train]
- **Whisper loops on long files.** One pass over the 61 s film repeated "I'm sorry" for the whole file. Transcribe the built film in ~10 s pieces cut at segment boundaries. [EP16 last-train]
- **Seam sheets from segments, not from seeking the film.** `-ss` seeks in the stream-copied film landed frames late at two cuts and showed the next shot; take the last frame of each segment (`-sseof -0.1`) and the first frame of the next. [EP16 last-train]
- **Blackouts need colour off too.** `eq=brightness=-1` alone left a dark-red silhouette of the face; lower saturation with the same expression (the black frame then measures Y 16, U/V 128). Check a blackout frame with `signalstats` YMAX/UMIN/UMAX, not only YAVG. [EP16 last-train]
- **Match the hum on line-free stretches.** Whole-segment means mix lines and hum; measure only spans without lines (car hum ranged −25 to −36 dB) and set `gain_db` to bring them to one level. [EP16 last-train]
- **Grey studio and invented signs again** (07 t2 grey studio; 01 t2 split-screen with a lettered sign; 06 t2 station board): the known failures from the first two runs, handled the same way (other take, trim). [EP16 last-train]
