# Changelog

## [0.3.0]

### Changed

- **Breaking:** `/code-audit` has been removed. Use `/audit-complexity [path]` for a numbered list of simplifications, ranked by the size of the potential cuts.

### Added

- `/audit-quality [path]` checks correctness, security, scalability, tests, performance and complexity. It groups up to 20 findings by priority and explains the impact and suggested fix for each.

## [0.2.1]

### Changed

- The README now links to the package on pi.dev and uses a Markdown menu linking directly to each guide on GitHub.

## [0.2.0]

### Added

- `merge` flags near-duplicates that must change together. `split` flags unrelated responsibilities that make code hard to read or test.

### Changed

- `/code-audit` now ranks suggestions by reduced complexity and maintenance cost. It checks runtime support, project conventions and actual usage before recommending changes.
- The audit looks for outdated fallbacks and excessive handling of unlikely cases without sacrificing safeguards or adding work at runtime.

## [0.1.1]

### Changed

- The README menu now links to npm packages on npm and repositories on GitHub.

## [0.1.0]

- Add `/code-audit [path]` to report unnecessary complexity and rank simplifications by estimated savings.
