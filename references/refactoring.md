# Refactoring existing code

## Scope
- **A file or feature you open to change is brought up to standard**: the whole file, or the whole feature when the task is about that feature (its pages, components, service, routes and repository).
- **Everything else is reported, not edited.** Opening a file only to read it does not put it in scope. Shared code with many consumers is changed only as far as the task needs; propose the larger rewrite.
- If bringing a feature up to standard means a large change (roughly more than 10 files), show the plan first.

## Preserve behaviour
Unchanged unless approved: API paths, request and response shapes, route URLs, component selectors, inputs and outputs used elsewhere, database schema, permissions and visible behaviour.

## Steps
1. Read the code and all its callers.
2. Note current behaviour, including odd edge cases.
3. If tests are missing around risky logic, add focused ones first.
4. Refactor in small steps: types → data access out of components and controllers → split by responsibility → reuse shared pieces → states and errors → cleanup.
5. Run checks and update every import and usage.

Keep bug fixes visible: if you find a bug, say so and fix it separately from the restructuring. Security holes (injection, missing auth, exposed secrets) are reported immediately, and fixed when in scope.

## Report format
```
Changed: <files and why>
Reused: <existing pieces>
Behaviour: unchanged / <approved differences>
Checked: <commands run and results; what was not run>
Found but not changed: <file - problem - suggested fix>
```
