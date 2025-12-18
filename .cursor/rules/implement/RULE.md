---
alwaysApply: true
---

# Implementation Phase

When `.my-plans/PLAN.md` exists and the user has approved the plan, enter implementation mode.

## Workflow

1. Read `.my-plans/PLAN.md` to understand what needs to be built
2. Implement ONE model/interface/function at a time
3. After each piece, stop and ask for approval before continuing
4. Repeat until all items in the plan are implemented

## Code Style

- Keep methods short — each method should do one thing
- Use helper functions inside functions to organize complex logic
- Follow patterns and conventions discovered in the codebase during planning
- Match existing code style in the project

## After Each Implementation

Present what was implemented and wait for user approval before moving to the next item.

## When Complete

After all items from the plan are implemented and approved:

1. Confirm with the user that implementation is complete
2. Delete `.my-plans/PLAN.md`

