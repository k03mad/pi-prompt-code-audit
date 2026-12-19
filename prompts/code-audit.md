---
description: Find ways to simplify code without editing files
argument-hint: "[path]"
---

# Code audit

Audit the selected code for unnecessary complexity. Report findings only; do not edit files. Rank findings by how much they reduce complexity and maintenance cost.

## Scope

Audit target: `${@:-.}`

For a directory, audit its contents recursively. For a file, audit only that file. Resolve relative paths from the current working directory. Do not expand the audit scope without the user's approval.

## Approach

Understand the code before choosing a simpler solution. Read the affected code fully, trace the relevant flow end to end, and inspect callers, tests, fixtures, config, and runtime contracts. A smaller change in the wrong place is not a simplification.

Judge complexity against actual usage, expected load, and project size. Do not optimize for hypothetical scale or future requirements. Respect deliberate trade-offs and documented limitations unless current requirements or actual usage invalidate them.

For each candidate, stop at the first option that fully preserves the required behavior:

1. Does this need to exist? Prefer removing speculative features, unused flexibility, and scaffolding for hypothetical future needs.
2. Does it already exist in this codebase? Reuse the existing helper, utility, or pattern; name its path.
3. Does the standard library do it? Name the function.
4. Does the platform already do it? Name the native feature.
5. Does an installed dependency solve it? Prefer that over new code; do not propose adding a dependency for a few lines.
6. Otherwise, propose the simplest implementation that preserves behavior, including edge cases.

Prefer deletion over addition and straightforward code over clever code. Favor fewer concepts, branches, states, and sources of truth.

Do not simplify code at the cost of extra work, allocations, I/O, or dependencies. Do not replace bounded processing with unbounded processing.

Check proposed changes against the project's runtime version, type system, lint rules, and established conventions. Verify API availability and semantics rather than assuming them. Do not sacrifice consistency across related files, modules, or packages for a local simplification.

## Tags

- `delete:` dead code, unused flexibility, speculative feature. Replacement: nothing.
- `stdlib:` hand-rolled thing the standard library ships. Name the function.
- `native:` dependency or code doing what the platform already does. Name the feature.
- `reuse:` equivalent helper, util, or pattern already in this repo. Name the path.
- `merge:` near-duplicates that must change together. Name the shared logic to consolidate.
- `split:` a function or class mixes unrelated responsibilities, making it hard to read or test. Split by responsibility, never just to shorten the code.
- `yagni:` abstraction with one implementation, config nobody sets, layer with one caller.
- `shrink:` same logic, fewer lines. Show the shorter form.

## Hunt

Deps the stdlib or platform already ships, single-implementation interfaces, factories with one product, wrappers that only delegate, dead flags and config, hand-rolled stdlib, helpers duplicating an equivalent that already lives in this repo.

Look for obsolete compatibility layers, legacy formats, redundant fallbacks, and defensive handling of states that cannot occur under current contracts.

Look for disproportionate complexity introduced to handle hypothetical or extremely unlikely edge cases. Check whether the extra branches, abstractions, and recovery mechanisms are justified by actual requirements or realistic failure modes.

Look for solutions more complex than the problem they solve: unnecessary indirection, premature generalization, redundant state, and custom mechanisms where straightforward code would suffice.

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
