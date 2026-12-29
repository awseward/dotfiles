# Theming: how it works and planned updates

Light/dark Alabaster across the terminal toolchain. Trial branch: `try-alabaster`.

## How it works

- `theme-toggle [light|dark|auto]` (no argument flips). State: `~/.local/state/theme-mode/{mode,ghostty}`, untracked. `auto` follows macOS appearance.
- Ghostty: `tag-macos/config/ghostty/config` sets `theme = light:alabaster-light,dark:alabaster-dark`, plus an optional include of the state file to pin a mode. The script reloads Ghostty with `SIGUSR2`. Themes are in `tag-macos/config/ghostty/themes/`.
- tmux: `tmux-appearance` sources `config/tmux/tmux.{light,dark}.conf`. It runs at startup and from `status-right` (every `status-interval`, currently 1s), and only re-sources on a mode change.
- nvim (`dchinmay2/alabaster.nvim`), pi (`"theme": "light/dark"` in `~/.pi/agent/settings.json`, not tracked) and delta follow the terminal's reported background. Plain vim still uses photon.
- pi dark colors are tuned in a custom theme, `~/.pi/agent/themes/alabaster-dark.json` (untracked; a copy of pi's built-in dark theme with higher lightness for the blue/green roles and the `violet` variable changed to a salmon, `okhsl(23 88% 64%)`). The `violet` name is historical; it drives `accent`, `mdCode`, list bullets and `syntaxType`. Verified that pi hot-reads edits to this file.
- themux is retired; see `archive/themux/README.md`.

## Planned updates / unverified

Not yet verified (as of 2026-12-28):

- Ghostty reload via `SIGUSR2`, and nvim and pi flipping live on a mode change: the user reported the result as "much better" after `theme-toggle`, but I did not verify each piece individually.
- delta: the hard-coded `syntax-theme = Nord` was removed, relying on delta's background auto-detection. Not looked at in either mode.
- fzf: `fzf.zsh` sets no colors, so it likely follows the terminal palette. Not checked.

Pending, driven by user feedback while trialing:

- Contrast tuning of the light palette (`alabaster-light` darkens ANSI 7/8 and some brights already). Dark ANSI palette is derived by hand from tonsky's Alabaster Dark; only bg/fg/selection/accent are upstream values.
- tmux light/dark status colors are hand-picked, not from upstream.
- Shell prompt colors (green user, blue path, red `err:` badge) are hard-coded and were not reviewed for the light background.
- Other tools not reviewed: bat (uses `ansi`, should follow), git/delta diff colors, Cursor, plain vim.
- `tmux-appearance` forks `defaults`/`tmux` every second from the status bar; if that matters, raise `status-interval` or split the check.
- Decide whether to keep the trial: merge `try-alabaster`, or revert the commits.

Unrelated loose end: `tool-versions` pins `dhall 1.42.0` but the asdf install is broken on macOS. See `~/.agents/handoffs/2026-12-28-dhall-keep-or-let-go.md`.
