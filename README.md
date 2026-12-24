# OpenCraft Skills

Reusable production skills distilled from OpenCraft AI Lab projects.

## Skills

| Skill | Use it for |
| --- | --- |
| [AI video director](skills/ai-video-director/SKILL.md) | Planning, generating, editing, and checking a multi-shot AI product ad or short drama. |
| [FreeVideo shot consistency](skills/freevideo-shot-consistency/SKILL.md) | Keeping characters, sets, camera angles and staging consistent across the shots of a short film made locally with FreeVideo (MiniMax H3). |

Copy the folder of the skill you want into the skills directory used by your agent (for Claude Code: `.claude/skills/`). Read its `SKILL.md` first; it links to the rest.

## AI video director

The skill is based on EP11's Meta Muse productions, but its production decisions can be used with other image and video generators after checking their current capabilities.

| Form | EP11 example | What it teaches |
| --- | --- | --- |
| Product ad | [OpenCraft perfume](skills/ai-video-director/references/examples/perfume-ad.md) | Product lock, one lighting progression, continuity at cut points, music and brand timing |
| AI short drama | [Tiny Courier](skills/ai-video-director/references/examples/tiny-courier.md) | Ending-first visual gag, miniature scale and action-window editing |
| AI short drama | [Cloud Nine](skills/ai-video-director/references/examples/cloud-nine.md) | Nine story jobs, dialogue diagnosis and picture repairs around continuous music |

Source video, private workspace screenshots, generated audio, and project files are not included. Case details are bounded by the recorded EP11 production state, rather than claims about current Muse features or prices.

## FreeVideo shot consistency

A draft (v0.8) distilled from EP16: three short films made end to end by an AI agent with FreeVideo on one PC. It covers character, setting and prop cards, a top-down space plan, a set plate for every camera direction, reference-mode prompts, and how to review takes. Rules are tagged by where they come from: our runs, our tests, or outside sources we have not tested.

The films, their project files and our helper scripts are not included.
