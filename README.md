[cmd-btw](https://github.com/k03mad/pi-cmd-btw/blob/master/README.md) · [cmd-context](https://github.com/k03mad/pi-cmd-context/blob/master/README.md)\
**`prompt-code-audit`** · [prompt-codex-image](https://github.com/k03mad/pi-prompt-codex-image/blob/master/README.md) · [prompt-deps-rollout](https://github.com/k03mad/pi-prompt-deps-rollout/blob/master/README.md)\
[tool-background](https://github.com/k03mad/pi-tool-background/blob/master/README.md) · [tool-recall](https://github.com/k03mad/pi-tool-recall/blob/master/README.md) · [tool-reload](https://github.com/k03mad/pi-tool-reload/blob/master/README.md) · [tool-todo](https://github.com/k03mad/pi-tool-todo/blob/master/README.md) · [tool-web](https://github.com/k03mad/pi-tool-web/blob/master/README.md)\
[ui-bell](https://github.com/k03mad/pi-ui-bell/blob/master/README.md) · [ui-clean-copy](https://github.com/k03mad/pi-ui-clean-copy/blob/master/README.md) · [ui-edit](https://github.com/k03mad/pi-ui-edit/blob/master/README.md) · [ui-footer](https://github.com/k03mad/pi-ui-footer/blob/master/README.md) · [ui-rounded](https://github.com/k03mad/pi-ui-rounded/blob/master/README.md) · [ui-shell](https://github.com/k03mad/pi-ui-shell/blob/master/README.md) · [ui-sidebar](https://github.com/k03mad/pi-ui-sidebar/blob/master/README.md) · [ui-timer](https://github.com/k03mad/pi-ui-timer/blob/master/README.md)\
[session-name](https://github.com/k03mad/pi-session-name/blob/master/README.md) · [session-temp](https://github.com/k03mad/pi-session-temp/blob/master/README.md)\
[agents-md](https://github.com/k03mad/pi-agents-md/blob/master/README.md) · [config-backup](https://github.com/k03mad/pi-config-backup/blob/master/README.md) · [openai-fast](https://github.com/k03mad/pi-openai-fast/blob/master/README.md)

# [Pi Prompt Code Audit](https://pi.dev/packages/@k03mad/pi-prompt-code-audit)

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
