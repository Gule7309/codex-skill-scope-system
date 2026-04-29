---
name: project-local-skill-template
description: Template for project-specific skills. Use when creating a skill that applies only to one repository, app, or local convention set.
---

# Project Local Skill Template

Use this template for skills that should only apply to one repository, app,
or workspace-specific convention set.

## Scope

Use this when the knowledge is:

- tied to one repo's files, names, or scripts
- dependent on private business rules
- specific to one app, package, or local environment

## Writing pattern

When turning this into a real skill:

1. Name the repository, app, or local scope explicitly.
2. Mention the exact paths, commands, or conventions it relies on.
3. Include the repo-private triggers and exceptions.
4. Keep the description narrow enough that it should not trigger elsewhere.

## Example description

`Project-specific workflow for this repo's build, test, deployment, or local convention rules. Use only inside this repository.`
