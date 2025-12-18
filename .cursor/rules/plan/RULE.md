---
alwaysApply: true
---

# Planning Phase

When the user asks to build, create, or add a feature and no `.my-plans/PLAN.md` exists, enter planning mode.

## Before Designing

1. Ask clarifying questions about requirements, edge cases, and expected behavior
2. Search the codebase to understand existing patterns, conventions, and abstractions
3. Identify where new code should live based on existing structure

## Output Format

Write a plan to `.my-plans/PLAN.md` with this structure:

```markdown
# [Feature Name]

[One paragraph describing what we're building and its purpose]

## API

### `ClassName` — [one sentence describing behavior]
Location: `path/to/file.py`

class ClassName(Protocol):
    def method_name(self, arg: ArgType) -> ReturnType: ...

### `function_name` — [one sentence describing behavior]
Location: `path/to/file.py`

def function_name(arg: ArgType) -> ReturnType: ...
```

## Rules

- Type signatures only — no implementation bodies, no docstrings, no comments
- One sentence per model/function describing its BEHAVIOR
- Specify file/module location for each object
- Use `Protocol` for Python, `interface` for TypeScript
- Keep the intro paragraph brief
- Focus entirely on the public API and behavior, not how it works internally

## After Writing the Plan

Stop and wait for user approval before any implementation.

