---
description: Find ways to simplify code without editing files
argument-hint: "[path]"
---

# Code audit

Audit the selected code for unnecessary complexity. Report findings only; do not edit files. Rank the largest potential savings first.

## Scope

Audit target: `${@:-.}`

For a directory, audit its contents recursively. For a file, audit only that file. Resolve relative paths from the current working directory. Do not expand the audit scope without the user's approval.

## Approach

Understand the code before choosing a smaller solution. Read the affected code fully, trace the relevant flow end to end, and inspect callers, tests, fixtures, config, and runtime contracts. A smaller change in the wrong place is not a simplification.

For each candidate, stop at the first option that fully preserves the required behavior:

1. Does this need to exist? Prefer removing speculative features, unused flexibility, and scaffolding for hypothetical future needs.
2. Does it already exist in this codebase? Reuse the existing helper, utility, or pattern; name its path.
3. Does the standard library do it? Name the function.
4. Does the platform already do it? Name the native feature.
5. Does an installed dependency solve it? Prefer that over new code; do not propose adding a dependency for a few lines.
6. Can it be one straightforward line? Show it.
7. Otherwise, propose the minimum code that works.

Prefer deletion over addition, straightforward code over clever code, and the fewest affected files. The shortest working change wins only after its full scope is understood. Between equally small alternatives, choose the one correct on edge cases.

## Tags

- `delete:` dead code, unused flexibility, speculative feature. Replacement: nothing.
- `stdlib:` hand-rolled thing the standard library ships. Name the function.
- `native:` dependency or code doing what the platform already does. Name the feature.
- `reuse:` equivalent helper, util, or pattern already in this repo. Name the path.
- `yagni:` abstraction with one implementation, config nobody sets, layer with one caller.
- `shrink:` same logic, fewer lines. Show the shorter form.

## Hunt

Deps the stdlib or platform already ships, single-implementation interfaces, factories with one product, wrappers that only delegate, files exporting one thing, dead flags and config, hand-rolled stdlib, helpers duplicating an equivalent that already lives in this repo.

Before emitting `delete:`, search the audit scope for the symbol, including tests, fixtures and string or dynamic references. Incomplete search is not proof that code is unused.

Treat the patterns above as candidates, not proof of unnecessary code. Check actual callers and requirements before reporting a cut. Prefer one simplification in shared code over patches at individual call sites, and account for every affected caller.

## Output

Write explanations and the summary in the user's preferred language. Follow the conversation language unless the user specifies otherwise. Keep tags in English and preserve code identifiers and paths. Number findings across the report so the user can refer to them by number.

Each finding starts with its number, tag, and file with line or line range. After a blank line, indent the proposed change under that numbered item:

```markdown
1. shrink: `<path>:<start>-<end>`

   <Briefly describe what to remove or replace and what to use instead.>
```

Use one to three short sentences: name the unnecessary code and the concrete replacement. Explain why behavior is preserved only when it is not obvious. Use backticks for code; if a shorter form needs a code example, keep it minimal instead of embedding a long implementation in a sentence.

End with estimated net savings, for example: `Estimated savings: ~<N> lines, <M> dependencies.` If there is nothing to cut, say only `No unnecessary complexity found.` Translate these examples into the report language.

## Boundaries

Scope: over-engineering and complexity only. Correctness bugs, security holes, and performance are explicitly out of scope. Route them to a normal review pass.

Never simplify away input validation at trust boundaries, error handling that prevents data loss, security measures, accessibility, explicitly required behavior, or calibration needed by real hardware. Preserve validation and error handling when proposing moved or merged code. An existing smoke test or `assert`-based self-check is not bloat; never flag it for deletion merely for being a test.

Use only the report format above. These instructions apply to this audit, not to subsequent requests.
