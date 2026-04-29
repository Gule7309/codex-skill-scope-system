---
name: scope-router
description: Skill selection router for choosing the most specific applicable global, cross-project, or project-local skill. Use when deciding which skill should handle a task, when multiple skills could apply, or when you need consistent scope precedence across projects.
---

# Scope Router

Use this skill to route work to the most specific applicable skill scope.
It does not perform the task itself. It defines how an agent should choose
between global, cross-project, and project-local skills.

## Scope precedence

Choose the narrowest skill scope that still fully covers the request:

1. `project-local`
2. `cross-project`
3. `global`

If a more specific skill exists and fits the task, prefer it.
Do not use a broader skill when a narrower one can answer the request.

## Selection rules

Use these tests in order:

1. `project-local` if the task mentions a specific repo, package, app, folder, script, schema, or naming convention that only applies to one project.
2. `cross-project` if the task depends on a reusable team or domain workflow that repeats across several repositories, but not on one repo's private details.
3. `global` if the task is general, reusable, or applies everywhere without project-specific assumptions.

## Trigger language

Use scope language explicitly in skill descriptions and prompts:

- Global skill: "Use for any project unless a more specific skill applies."
- Cross-project skill: "Use across multiple repos or teams, but not for one repo's private rules."
- Project-local skill: "Use only for this project and its local conventions."

## Routing behavior

When multiple skills match:

1. Prefer the most specific applicable skill.
2. If two skills are equally specific, prefer the one whose description names the task more directly.
3. If still ambiguous, use the skill with the narrower scope.
4. If no skill fits, fall back to the global skill pattern or ask for clarification only if the task truly depends on missing context.

## Writing rule for new skills

When creating or updating a skill, write its description so the intended scope is obvious:

- Say what it does.
- Say when to use it.
- Say whether it is global, cross-project, or project-local.
- Include the strongest disambiguating keywords in the description.

## Placement rule for new skills

Choose the storage location from the scope:

- Global skill -> shared global skills directory
- Cross-project skill -> a shared team or domain skills directory used by multiple repos
- Project-local skill -> `.<project>\.codex\skills\`

Use this decision order:

1. If the skill needs repo-private paths, commands, data, or conventions, place it in project-local.
2. If the skill applies to several repositories with the same team workflow, place it in cross-project.
3. If the skill is reusable everywhere without project assumptions, place it in global.
4. If a skill could reasonably fit two scopes, choose the narrower one.

## Example mental model

- A task about "this repo's build script" is project-local.
- A task about "our team's TypeScript backend workflow" is cross-project.
- A task about "general code review or refactoring hygiene" is global.
