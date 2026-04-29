# Codex Skill Scope System

Organize Codex skills into a predictable three-layer model:

- `global`
- `cross-project`
- `project-local`

This repository gives you a working convention for:

- choosing the most specific applicable skill
- deciding where new skills belong
- keeping skill descriptions consistent across projects

## Why this exists

Codex skills do not have built-in hard scope permissions. This project creates
a practical convention that makes skill selection feel layered and repeatable.

## The model

Use the narrowest scope that fully covers the task:

1. `project-local`
2. `cross-project`
3. `global`

If more than one skill applies, prefer the most specific one.

## Included

- [`scope-router`](skills/scope-router/SKILL.md)
- [`cross-project-skill-template`](skills/cross-project-skill-template/SKILL.md)
- [`project-local-skill-template`](skills/project-local-skill-template/SKILL.md)
- example skills for all three scopes
- docs for naming, placement, and usage

## Quick start

1. Copy the skills you want into your Codex skills directory.
2. Use `scope-router` to decide which scope applies.
3. Use the templates when creating new skills.
4. Keep each skill description narrow and explicit.

## Installation

- Global skills -> your shared Codex skills directory
- Project-local skills -> `./.codex/skills` inside a repo
- Cross-project skills -> any shared directory you reuse across repos

## Repository layout

```text
skills/
  scope-router/
  cross-project-skill-template/
  project-local-skill-template/
  global-skill-example/
  cross-project-skill-example/
  project-local-skill-example/
docs/
  naming.md
  placement-rules.md
  faq.md
```

## Scope rules

- Repo-private paths, commands, data, or conventions -> `project-local`
- Shared workflow across multiple repos -> `cross-project`
- General reusable guidance -> `global`

## Contributing

Keep contributions focused on one of these goals:

- improve the routing rules
- improve the skill templates
- add examples that clarify scope
- refine the documentation

## License

MIT.
