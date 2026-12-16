<p align="center">
  <a href="https://github.com/k03mad/pi-cmd-btw">btw</a> · <a href="https://github.com/k03mad/pi-cmd-context">context</a>
  │ <a href="https://github.com/k03mad/pi-tool-background">background</a> · <a href="https://github.com/k03mad/pi-tool-recall">recall</a> · <a href="https://github.com/k03mad/pi-tool-todo">todo</a> · <a href="https://github.com/k03mad/pi-tool-web">web</a>
  │ <a href="https://github.com/k03mad/pi-ui-bell">bell</a> · <a href="https://github.com/k03mad/pi-ui-clean-copy">copy</a> · <a href="https://github.com/k03mad/pi-ui-edit">edit</a> · <a href="https://github.com/k03mad/pi-ui-footer">footer</a> · <a href="https://github.com/k03mad/pi-ui-timer">timer</a>
  │ <a href="https://github.com/k03mad/pi-session-name">name</a> · <a href="https://github.com/k03mad/pi-session-temp">temp</a>
  │ <a href="https://github.com/k03mad/pi-openai-fast">fast</a>
  │ <a href="https://github.com/k03mad/pi-config-backup">backup</a>
  │ <strong><code>audit</code></strong> · <a href="https://github.com/k03mad/pi-prompt-codex-image">image</a>
</p>

# Pi Prompt Code Audit

Ask [Pi](https://pi.dev) what you can remove or simplify without changing behavior. `/code-audit` asks for a numbered report, largest savings first, without applying the changes.

## Install

```bash
pi install npm:@k03mad/pi-prompt-code-audit
```

Run `/reload` in an open session. If you already have a `code-audit.md` prompt, rename it or move it out of your prompts directory to avoid a command name conflict.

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
