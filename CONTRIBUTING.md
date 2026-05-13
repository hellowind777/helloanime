# Contributing

## Scope

Contributions should strengthen the Japanese 2D anime-series master system already in this repository.

Accepted changes include:

- clearer prompt routing
- better module boundaries
- stronger continuity rules for derivative assets
- more accurate storyboard or directing constraints
- fixes to wording, structure, or discoverability

Avoid changes that weaken the core style system or blur the difference between character, scene, prop, and storyboard modules.

## Rules

- Keep the skill name and repository name as `helloanime`
- Preserve the master constraints in `references/prefix.md`
- Preserve the txt export convention in `references/output_convention.md`
- Do not replace the repository with generic “anime style” prompts
- Keep derivative modules identity-safe and continuity-oriented
- Prefer small, explicit edits over broad rewrites

## Validation

Before submitting changes:

1. Make sure `SKILL.md` still matches the repository structure
2. Keep reference paths valid
3. Keep user-facing wording concise and accurate
4. Run the skill validator if you change skill metadata or structure

## Commit style

Use short conventional commits, for example:

- `feat: expand storyboard routing`
- `fix: correct director reference paths`
- `docs: refine readme structure`
