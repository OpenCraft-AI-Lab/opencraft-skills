# Reference mode: every reference has one job

The alternative to first-frame mode. The video job gets `media.references` (pictures, optionally a video and audio) and no first frame, so the model composes the shot itself, guided by references that each do one specific job. Main source: a Reddit post by an H3 user (["Science of Deduction", r/StableDiffusion](https://www.reddit.com/r/StableDiffusion/comments/1vtd3v4/)). Kitchen test T1 confirmed the core of it in FreeVideo: four role-labelled pictures (two identity cards, a blocking still that is also the front view, a reverse plate) gave three consistent cuts in one 15 s generation, including a reverse angle. [TEST 2026-12-06] Production-frame reuse and audio references are still [SRC].

## The idea

Stop treating references only as character references. Give each picture one job and say so in the prompt:

| Reference | Job | Where it comes from here |
| --- | --- | --- |
| Clean portrait / character card | **identity** (face, build, costume) | character card (face or front view) |
| Environment picture | **world**: the location's geography | the plate for this direction ([space-plan.md](space-plan.md#set-plates)) |
| Wide spatial frame, edited | **blocking**: who is where, distances, which seat is whose, facing, eyelines, light, scale | a wide establishing still with all characters in the real set, fixed by edits |
| Production frame from an approved shot | **continuity** with the film itself: lighting, costume as rendered, posture, room scale | `freevideo agent frame` on the approved previous take |
| Audio per speaker | **voice** | the character card's voice reference |

"Picture 6 is a production frame from the preceding shot … Do not treat it as a mandatory first frame." The production frame is a reference, not `first`.

## Pipeline

1. Character refs + environment ref, made separately (our cards and plates).
2. **Spatial reference frame**: one fairly wide establishing still with all the important characters inside the set. It does not need to appear in the film. It fixes positions, seats, distances, where the door/window/table are, facing, eyelines, screen direction, approximate light and scale. Make it from the plan's camera k1-style view.
3. **Fix the pose by editing the still, not the video.** If someone stands where they should sit, sits in the wrong chair or faces the wrong way, edit the still (the author uses Qwen Image Edit 2511; here H3 Image `generate-image` or `--model qwen-image-2.1-turbo`). Example edit prompt, verbatim: "Keep the room, character identities, clothing, lighting and camera position unchanged. Move Subject 2 naturally onto the right-side sofa in a seated position, body angled toward Subject 1. Preserve realistic anatomy, scale and perspective." Then H3 is not asked to solve identity + environment + pose + blocking + acting at once.
4. Generate shots with identity refs + environment + spatial frame (+ previous production frame).
5. **Roll the reference set forward**: once a shot has a good final frame, use it as a reference for the next shot. Keep the clean character refs as long as possible: they are the best identity anchors.

## Prompt shape

FreeVideo's ref2va format has six sections in this order, each on its own line as `name: text`, separated by a blank line: `subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, `overall_soundscape`, `non_diegetic_music`. Tags are numbered per kind: `<Picture 1>`, `<Video 1>`, `<Audio 1>`. Name subjects `<Subject 1>`, `<Subject 2>` in `subject_definitions` and reuse the labels everywhere. (`freevideo agent guide`, 0.6.22)

Subject definitions from the post (Victorian sitting room), shortened:

- "<Subject 1>" is the man shown in "<Picture 1>". Preserve his exact facial identity, hairstyle, age, build, … clothing and overall appearance.
- "<Subject 4>" is the … sitting-room environment shown in "<Picture 4>". Preserve its established geography: exterior window and writing desk on the left, fireplace near the center of the far wall, large wooden table in the central foreground, long dark sofa along the right wall, and entrance door on the far right.
- "<Picture 5>" is the spatial blocking reference for the scene. Use it to preserve the established positions and relative distances of the three subjects. "<Subject 1>" is seated near the fireplace, …
- "<Picture 6>" is a production frame from the preceding shot. Use it as an additional reference for the established lighting, costume appearance, room scale, character placement and visual continuity. Do not treat it as a mandatory first frame.
- "<Audio 1>" is the voice reference for "<Subject 1>".

Then the scene: restate the geography and who stays where; "preserve believable eyelines"; restrained acting, non-speakers react subtly; one lens family for the coverage (the post: 70–85 mm); shots as `[Shot N]` with lens and size, who looks at whom, who speaks; end with "Maintain consistent room geography across every cut. Do not arbitrarily move furniture or characters between angles." and who owns the dialogue.

Note that the environment is also written as a **subject with a geography sentence**. Write that sentence from the plan's table, in camera-neutral terms ("on the far wall", "along the right wall" as seen in the environment picture).

## FreeVideo limits to check before relying on it

- FreeVideo calls reference mode experimental; clear front pictures work best. (`使用说明.md`)
- A single 15 s job accepted **4 reference pictures** (`plan` and `submit` passed) [TEST 2026-12-06]; more is not verified. Picture jobs cap at 4; multi-part videos and continued parts carry at most 3 pictures; drama shots with cards carry one picture each for at most 3 people. The post's example uses 6 pictures + 2 audio. Budget the set: e.g. 2 identity + 1 environment + 1 spatial/production frame.
- A reference video costs about double the generation time.
- A drama shot's own `references` replace the card pictures.

## Versus first-frame mode

| | First frame | Reference mode with roles |
| --- | --- | --- |
| Framing and set at t=0 | exact | model's choice, guided |
| Multi-shot within one generation (`[Shot N]` cuts) | the cuts leave the first frame's set | designed for it |
| Identity | from the frame; drifts | from clean refs every shot |
| Off-frame things in the prompt | break the shot | allowed (the spatial frame shows them) |

Kitchen T1 [TEST 2026-12-06] ran this comparison: both held set, sides, light and identity; the creator preferred reference mode because first-frame takes start with a look jump (see [first-frames.md](first-frames.md)). Still to test: movement and entrances, 3+ characters, production-frame reuse, audio references.
