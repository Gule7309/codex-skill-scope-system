# Placement Rules

Place a skill in the narrowest scope that fully covers the task.

## Decision order

1. `project-local`
2. `cross-project`
3. `global`

## Choose `project-local` when

- the skill depends on one repo's private paths
- the skill depends on repo-specific commands or scripts
- the skill depends on local naming or business rules

## Choose `cross-project` when

- the same workflow repeats across multiple repositories
- the skill belongs to a team or domain standard
- the skill does not depend on one repo's private implementation

## Choose `global` when

- the guidance is reusable everywhere
- the skill does not assume any project-specific context
- the skill is general tooling, hygiene, or process

## If two scopes fit

Choose the narrower one.
