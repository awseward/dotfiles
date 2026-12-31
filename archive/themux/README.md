# themux (archived)

An experiment in theming tmux from Dhall (`theme + tmux = themux`). Retired in favor of two plain files, `config/tmux/tmux.light.conf` and `tmux.dark.conf`, switched by `local/bin/tmux-appearance` (see `theme-toggle`). Nothing in here is deployed: `archive/` is excluded in `rcrc`.

## Contents

- `tmux-themes/`: the five themes (`tropic`, `indie`, `smoke`, `contrast`, `toad`) as plain tmux config, one `.conf` each (`source-file` them directly), plus `themes.json` with the four palette colors per theme (`bg`, `fg`, `accent1`, `accent2`). The `.conf` files are the actual output of rendering `src/themes.dhall` (dhall 1.42.3 via nix); `themes.json` was transcribed by hand from the same file.
- `src/`: the original Dhall project (`themux.sh`, `themes.dhall`, `lib/`, `qnd_setup.sh`) and its README.
- `themux-edit`: the live-editing helper that was in `local/bin`.
- `theme_name`: the last selected theme (`toad`).

## Reviving

Copy `src/` back out and follow its README (`qnd_setup.sh up`), or skip Dhall and `source-file` one of the `tmux-themes/*.conf` files. Note that themux writes `~/.config/tmux/tmux.conf.colors`, which `tmux.conf` sources through a glob and which would conflict with `tmux-appearance`.

`tool-versions` pins `dhall 1.42.0` via asdf, but that install is broken on macOS (the plugin finds no macOS release assets). `nix shell nixpkgs#dhall` works.
