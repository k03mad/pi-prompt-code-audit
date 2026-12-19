<p align="center">
  <a href="https://github.com/k03mad/pi-cmd-btw">cmd-btw</a> · <a href="https://github.com/k03mad/pi-cmd-context">cmd-context</a><br>
  <strong><code>prompt-code-audit</code></strong> · <a href="https://github.com/k03mad/pi-prompt-codex-image">prompt-codex-image</a> · <a href="https://github.com/k03mad/pi-prompt-deps-rollout">prompt-deps-rollout</a><br>
  <a href="https://github.com/k03mad/pi-tool-background">tool-background</a> · <a href="https://github.com/k03mad/pi-tool-recall">tool-recall</a> · <a href="https://github.com/k03mad/pi-tool-reload">tool-reload</a> · <a href="https://github.com/k03mad/pi-tool-todo">tool-todo</a> · <a href="https://github.com/k03mad/pi-tool-web">tool-web</a><br>
  <a href="https://github.com/k03mad/pi-ui-bell">ui-bell</a> · <a href="https://github.com/k03mad/pi-ui-clean-copy">ui-clean-copy</a> · <a href="https://github.com/k03mad/pi-ui-edit">ui-edit</a> · <a href="https://github.com/k03mad/pi-ui-footer">ui-footer</a> · <a href="https://github.com/k03mad/pi-ui-rounded">ui-rounded</a> · <a href="https://github.com/k03mad/pi-ui-shell">ui-shell</a> · <a href="https://github.com/k03mad/pi-ui-sidebar">ui-sidebar</a> · <a href="https://github.com/k03mad/pi-ui-timer">ui-timer</a><br>
  <a href="https://github.com/k03mad/pi-session-name">session-name</a> · <a href="https://github.com/k03mad/pi-session-temp">session-temp</a><br>
  <a href="https://github.com/k03mad/pi-agents-md">agents-md</a> · <a href="https://github.com/k03mad/pi-config-backup">config-backup</a> · <a href="https://github.com/k03mad/pi-openai-fast">openai-fast</a>
</p>

# Pi Prompt Code Audit

Ask [Pi](https://pi.dev) what you can remove or simplify without changing behavior. `/code-audit` asks for a numbered report ranked by how much each change reduces complexity and maintenance cost. It does not apply the changes.

## Install

```bash
pi install npm:@k03mad/pi-prompt-code-audit
```

## Usage

```text
/code-audit
/code-audit src
/code-audit src/utils/paths.ts
/code-audit "packages/web app"
```

With no argument, the audit covers the current directory recursively. Pass one file or directory to narrow the scope. The prompt focuses on unnecessary complexity, not bugs, security or performance.

## Example report

1. stdlib: `src/utils/paths.ts:8-24`

   Replace `extensionOf` with `path.extname`. Both return the final extension including the dot, and an empty string for extensionless files.

2. reuse: `src/export.ts:42-51`

   Use `formatDate` from `src/dates.ts` instead of maintaining a second copy of the same UTC formatting logic.

Estimated savings: ~25 lines, 0 dependencies.

## Acknowledgments

Inspired by [@DietrichGebert](https://github.com/DietrichGebert)’s [ponytail](https://github.com/DietrichGebert/ponytail).
