---
name: freevideo-shot-consistency
description: "Keep characters, sets and staging consistent across the shots of a short film made with FreeVideo and its local MiniMax H3 / H3 Image models. Use when planning or generating a multi-shot scene in FreeVideo: building character, setting and prop cards, drawing a top-down space plan, making first frames for new camera angles or lenses, writing shot prompts that pin where characters stand and what they do, and checking takes for drift. Also use when a take shows a character changing, a room changing between angles, people swapping sides, extra characters, or the shot jumping away from its first frame."
---

# FreeVideo shot consistency

**Status: draft v0.8 (2026-12-12).** Built from the trial runs for OpenCraft AI Lab's EP16 (three full agent-only films: the forest *Snow Thief*, the cyberpunk *Acid Rain Bloom* and the realistic subway ghost story *Last Train*), the kitchen tests T0–T1, two analysis videos on the AI feature *Hell Grind*, a Reddit post on role-labelled references, and web research. Every rule carries a tag:

- **[EP16]**: seen in our own FreeVideo runs, with the date or the film's name. Observed on our setup (FreeVideo 0.6.18–0.6.25, 12 GB card); check it again on another version.
- **[TEST]**: one of our own controlled tests. Trust it for the case tested.
- **[SRC]**: from the videos or web sources, not yet tried in FreeVideo. Treat it as a hypothesis.

"The creator" is the person directing the film, the one your agent works for. Names such as `assemble.py`, `rev.sh` or `pitch.py` are our own helper scripts. They are not included; the text around each name says what it does, so an agent can write its own. Clip numbers (04, 11c, st-08) belong to our films and only show where a rule comes from.

## The one constraint that shapes everything

In FreeVideo a video job takes **either** a first frame (and optional last frame) **or** reference pictures/videos, never both. If both are given, one kind is dropped. Source: FreeVideo `docs/zh-CN/使用说明.md`. [EP16 2026-12-05: with `first`, the character cards reach the shot as text only]

So there are two modes, and the scene's plan picks one per shot:

| Mode | Holds well | Weak at | Use for |
| --- | --- | --- | --- |
| **First frame** (`first`) | framing, set, light, positions at t=0 | faces drift over the clip; anything outside the frame is invented | when exact framing per shot matters; may show a look jump at the start (creator 2026-12-06) |
| **References with roles** (identity, environment, blocking still, previous production frame; a reference video ≤15 s) | identity every shot; geography if a blocking still is given | exact framing; experimental in FreeVideo; tested with 2 characters standing still only | **default** (creator 2026-12-06): multi-shot generations, dialogue coverage → [references/reference-mode.md](references/reference-mode.md) |

Both modes depend on the same groundwork: cards, a space plan, plates for every direction, and a still that shows everyone in place. In first-frame mode that still *is* the first frame; in reference mode it is a blocking reference beside clean identity references. Kitchen test T1 [TEST 2026-12-06]: with a plate per direction, both modes held set, sides, light and identity across front, reverse and close-ups. Reference mode (2 identity cards + blocking still + reverse plate = 4 pictures, accepted) made three consistent cuts in one 15 s job, including the reverse angle. Creator verdict on the stitched cuts: **reference mode looked better**; first-frame takes start with a slight look jump because the still comes from H3 Image, not the video model. Default to reference mode; use first-frame mode only when exact framing matters.

## Workflow

1. **Cards.** Character, setting and prop cards that are neutral and complete. → [references/cards.md](references/cards.md)
2. **Space plan.** One top-down plan per location: landmarks, the single key light, character marks, the camera axis, a camera for every shot. A script derives what is screen-left/centre/right in each shot and where the light comes from. → [references/space-plan.md](references/space-plan.md)
3. **Set plates for every direction the cameras face.** A setting card shows one direction; the model cannot see what is behind that camera. Make a plate for each facing used (at least front and reverse) and cross-check the shared objects before any shot. → [references/space-plan.md](references/space-plan.md#set-plates)
4. **Stills.** Reference edits that start from the plate for the shot's direction, then add characters and props: a wide spatial still for the scene, and first frames per shot if using first-frame mode. Fix poses by editing the still, never by re-rolling video. → [references/first-frames.md](references/first-frames.md), [references/reference-mode.md](references/reference-mode.md)
5. **Shot prompts.** First-frame mode: describe only what the first frame shows. Reference mode: say what each picture is for, restate the geography, cut with `[Shot N] At 00:05.000`. Both: pin positions, facing, gaze, counts and one action. → [references/shot-prompts.md](references/shot-prompts.md)
6. **Review.** The agent checks every generated picture full size against the plan before using or showing it (landmarks, sides, handed details, counts, look); then every take at frame 0, about frame 4, mid and last. → [references/review.md](references/review.md)
   Watch for the known take failures: grey-studio collapse from grey cards, the card pose at the start of a take, the foreground character crossing the axis in reverses, invented signs with letters (crop them), invented mumbling or the prompt read aloud. → [references/review.md](references/review.md#second-agent-only-run-ep16-neon-bloom-2026-12-11)
7. **Retake rounds** after a creator review: a state table per clip and its neighbours (cast, props, door, start/end pose); check derived stills against the whole row; show new stills and framings to the creator before submitting; review every take at 4 fps; compare frames across every cut; Whisper every take and mute no-line clips. → [references/review.md](references/review.md#retake-rounds-fixing-clips-after-a-creator-review)

Show the creator the plan (step 2), the plates (step 3) and the stills (step 4: the blocking still, or the storyboard of first frames) before shooting. `drama` jobs wait for their confirmation in the FreeVideo window; raw `submit` jobs do not, so get approval first.

## Running FreeVideo from the agent

- CLI: `freevideo agent <command>` (same API as MCP). Useful commands: `cast create|get|update|generate`, `generate-image`, `drama plan|start`, `wait`, `frame`, `whitebox`, `guide`. `freevideo agent guide` prints the current H3 prompt guide; read it when the FreeVideo version changes.
- Pictures passed to `generate-image --images` must live under ComfyUI `input/freevideo-image/` (copy card pictures there first; card folders give `invalid_media`). [EP16 2026-12-05]
- At most 4 pictures per `generate-image`; the prompt calls them image 1, image 2, … Description fields on cards are ≤1000 characters; prompts ≤2000. [EP16 2026-12-01]
- After a reshoot, read the job's actual prompt: in 0.6.18 a reshoot `note` on a `cuts` shot was dropped silently. [EP16 2026-11-29]
- Raw `submit` jobs start at once; `drama` films wait for the creator's confirmation in the FreeVideo window. Only submit raw jobs the creator has approved. [TEST 2026-12-06]
- Generation is local and free, but it occupies the GPU for minutes per picture and 10–20 min per 15 s take on a 12 GB card. Batch, and say how long it will take.

## Changelog

- 2026-12-12 v0.8: third agent-only film (EP16 last-train: realistic look, interior set, two people) — workflow carried over unchanged. space-plan.md: mirrored plates for symmetric sets; mirror a contradicting still and move the camera in the plan. first-frames.md: gaze by "nose points toward the LEFT edge", reference edits keep composition, reflection stills in two steps. shot-prompts.md: new "Reflections and light events" (a character in the shot gets reflected, see-through reflections, mirror-geometry side check, flicker/blackout added in the edit, passing station signs, extra personal props). review.md: spectrogram check for invented speech, Whisper in pieces, seam sheets from segments, blackout needs saturation off, hum matching on line-free spans.
- 2026-12-11 v0.7: second agent-only film (EP16 neon-bloom, new cast and setting) to test reuse; the workflow carried over unchanged. review.md: grey-card studio collapse, card pose at take start (negative pose rules did not hold in a reshoot), per-character axis check in reverses, invented signs with letters cropped out, splitting a clip between takes at its internal cut, prompt read aloud as narration, per-clip level matching. cards.md: grey-background leak, signs described as pictures, skyline landmark by shape, cards for small handled props. first-frames.md: tall/tiny character scale, "in front of" from the camera's view, name the grip on handed props. shot-prompts.md: no-text line does not stop invented signs in neon cities.
- 2026-12-10 v0.6: EP16 v7 full agent-only rebuild (1376×768, high, 15 clips × 2 takes). shot-prompts.md: `<d>[English]` line format, no-text line, voice reference by audio upload, rule words spoken aloud, size/time. first-frames.md: multi-character stills in two steps, local composites when counts drift, stills derived from each other. space-plan.md: outdoor text-only reverse plates, state edits deleting props, tracks on ice. review.md: agent-only review tools (4 fps sheet, word-timed Whisper, pitch check vs hallucination, J-cut for repeated actions, room tone instead of silence).
- 2026-12-09 v0.5: retake-round procedure (state table, whole-still check, creator approves new stills/framings, all takes at 4 fps, seam check, Whisper + mute) from EP16 v4 review.
- 2026-12-06 v0.4: creator verdict — reference mode preferred; first-frame takes show a look jump at the start. shot-prompts.md rewritten reference-first with the T1 prompt pattern. review.md: agent self-review of every picture before the creator sees it.
- 2026-12-06 v0.3: T1 results (both modes work with per-direction plates; 4 references accepted); handedness check rule; crop-and-redraw close-ups.
- 2026-12-06 v0.2: reference mode with roles (Reddit post); reverse-plate results (kitchen plates v1/v2).
- 2026-12-06 v0.1: first draft from EP16 logs (2026-11-24 → 12-06), the kitchen T0 test, the two *Hell Grind* videos and web sources ([references/sources.md](references/sources.md)).
