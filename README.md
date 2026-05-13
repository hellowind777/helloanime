# HelloAnime

[中文说明](./README_CN.md)

HelloAnime is a reusable skill for turning reference images, existing art direction, or plain-language ideas into structured prompts for Japanese 2D anime series visuals.

It preserves the original master style system instead of flattening it into generic “anime prompt” output. The skill keeps the design philosophy, module boundaries, prompt structure, and visual constraints needed for consistent character, scene, prop, storyboard, and video generation.

## What it does

- Reverse-engineer Japanese TV anime style cues from reference material
- Generate reusable prompts for character design, scene design, props, and storyboard shots
- Extend a base design into derivative variants without losing identity anchors
- Keep outputs aligned with a unified anime-series visual grammar
- Preserve director-level planning constraints for lighting, color, pacing, and mood
- Save generated prompts as `.txt` files inside the current project when prompt output is part of the task

## Included modules

### Global master rules

- `references/prefix.md`
  - Global style genes
  - Color system
  - Type modules
  - Hard constraints and forbidden patterns

- `references/README.md`
  - Master positioning
  - Scope
  - Core design philosophy

- `references/output_convention.md`
  - Workspace output rules for `.txt` prompt files
  - Naming and directory conventions

### Character

- `references/art_prompt/art_character.md` — base character design
- `references/art_prompt/art_character_derivative.md` — expression, outfit, hairstyle, accessory, and state variants

### Scene

- `references/art_prompt/art_scene.md` — base scene design
- `references/art_prompt/art_scene_derivative.md` — shot scale, time-of-day, weather, and atmosphere variants

### Prop

- `references/art_prompt/art_prop.md` — standalone prop design
- `references/art_prompt/art_prop_derivative.md` — condition and damage-state variants

### Storyboard and video

- `references/art_prompt/art_storyboard_video.md` — motion, shot, and first/last-frame prompts
- `references/director_skills/director_storyboard.md` — director-oriented storyboard language
- `references/director_skills/director_storyboard_table_style.md` — storyboard-table constraints
- `references/director_skills/director_planning_style.md` — high-level directing constraints

## Design principles

- Keep Japanese 2D anime series grammar intact
- Preserve clear line art, cel shading, soft gradients, iris highlights, and layered backgrounds
- Route by task instead of loading every reference file at once
- Preserve identity anchors during derivative work
- Reject drift toward photorealism, 3D CG, game key art, or unrelated style mixing

## Repository structure

```text
helloanime/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── images/
├── references/
│   ├── README.md
│   ├── prefix.md
│   ├── art_prompt/
│   │   ├── art_character.md
│   │   ├── art_character_derivative.md
│   │   ├── art_prop.md
│   │   ├── art_prop_derivative.md
│   │   ├── art_scene.md
│   │   ├── art_scene_derivative.md
│   │   └── art_storyboard_video.md
│   └── director_skills/
│       ├── director_planning_style.md
│       ├── director_storyboard.md
│       └── director_storyboard_table_style.md
├── README.md
├── README_CN.md
├── CONTRIBUTING.md
├── COMMIT_MESSAGE.md
└── LICENSE
```

## Example triggers

- Reverse-engineer the style of this romance anime frame
- Turn this character sheet into reusable prompt modules
- Write a Japanese TV anime scene prompt for a school sunset shot
- Create derivative outfits and expressions for this base character
- Write storyboard prompts for an anime short video

## Usage notes

- Read `references/prefix.md` first for the master rules
- Then read only the module files needed for the current task
- Use the derivative references when continuity matters
- Use the director references when the task is about shot language, pacing, or planning rather than a single still image
- When the task includes real prompt generation in a project workspace, also write `.txt` files to `prompts/helloanime/`

## License

This repository is licensed under Apache License 2.0. See `LICENSE` for the full text.
