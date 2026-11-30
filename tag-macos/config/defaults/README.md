# Planning: generalize Rectangle prefs sync into a domain-agnostic `prefs-sync`

Roadmap doc, not yet implemented. Captures the intent to turn the Rectangle-specific preference round-trip into a general `defaults` <-> rcm utility that can manage any macOS app's preferences. Tracked in-repo; auto-excluded from rcm deployment because it's a `README.md` (basename already in `EXCLUDES`).

> [!NOTE]
> Deliberately deferred until a **second** app actually needs this. A one-domain registry is speculative generality — the second app is what proves the shape. This doc exists so the plan isn't lost in the meantime.

## Why this exists

macOS preferences live at `~/Library/Preferences/<domain>.plist`, but the file is owned by `cfprefsd`, which flushes by writing a temp file and `rename()`-ing over the path — clobbering symlinks and ignoring in-place edits. So the only reliable way to version-control prefs is through the daemon: `defaults export` / `defaults import`. The authoritative direction is live -> repo (`save`), run regularly so the committed copy tracks the UI. `restore` (repo -> live) is opt-in, to avoid re-clobbering live settings.

## Current state (Rectangle-specific)

| File | Role |
|---|---|
| `tag-macos/local/bin/rectangle-prefs.ysh` | `save` / `restore` for `com.knollsoft.Rectangle`; strips generic churn keys |
| `tag-macos/config/rectangle/com.knollsoft.Rectangle.plist` | the captured, stripped prefs (repo data, excluded from deploy) |
| `tag-macos/local/bin/hygiene-daily.ysh` (`snapshot` proc) | calls `rectangle-prefs.ysh save` on the daily run |
| `hooks/post-up` (base repo) | fresh-machine-only seed: `restore` iff the domain doesn't exist yet |
| `rcrc` (`EXCLUDES`) | keeps the plist from deploying as an unread `~/.config/rectangle/` symlink |

Almost nothing here is actually Rectangle-specific: the churn filter is generic AppKit (`NSWindow Frame`, `NSNav*`, `NSStatusItem*`) and Sparkle (`SU*`) noise that applies to most Mac apps. The only irreducibly per-app facts are the domain and the app name to relaunch.

## Target design

### The one new piece: a registry

Source of truth for which domains are managed and the two facts not derivable from a domain. Repo data (not deployed), e.g. `tag-macos/config/defaults/registry`:

```
# domain                     relaunch-app   extra-churn (ERE, optional)
com.knollsoft.Rectangle      Rectangle
com.someapp.Thing            Thing          ^(ThingCache|lastFooSeen)
```

| Column | Why |
|---|---|
| `domain` | the `defaults` domain / bundle id |
| `relaunch-app` | `killall` / `open -a` target — not inferable (`com.knollsoft.Rectangle` -> `Rectangle`). Empty = don't relaunch (e.g. `NSGlobalDomain`). |
| `extra-churn` | per-app noisy keys on top of the generic baseline; usually empty |

The baseline churn filter stays a universal constant; only the extra patterns are per-domain.

## Steps

1. **Registry** — add `config/defaults/registry` with the schema above.
2. **Storage + EXCLUDES** — move `config/rectangle/<domain>.plist` to `config/defaults/<domain>.plist`; broaden the rcrc exclude from the single file to `config/defaults/*` (covers the registry and every plist in one line).
3. **Script rewrite** — rename `rectangle-prefs.ysh` -> `prefs-sync.ysh`; verbs take a domain and look up the rest from the registry:
   - `prefs-sync save <domain>` — export, strip (baseline OR the domain's extra-churn), convert to xml, write `config/defaults/<domain>.plist`.
   - `prefs-sync restore <domain>` — import, then relaunch via the registry's app name (skip if blank).
   - `prefs-sync save` / `restore` with no domain — loop the registry (the all-domains driver).
4. **Rewire call sites** — hygiene `snapshot` -> `prefs-sync save` (all domains); base `hooks/post-up` -> loop the registry, seeding each domain only if `! defaults read <domain>` (per-domain fresh-machine guard).
5. **Migrate Rectangle** — register it, move its plist, delete `config/rectangle/`.
6. **Onboard the next app** — add a registry row, run `prefs-sync save <domain>`, eyeball the diff over a couple of runs, push any newly discovered churn keys into that row's extra-churn column.

## Gotchas

> [!WARNING]
> Renaming the script orphans the deployed `~/.local/bin/rectangle-prefs.ysh` symlink — `rcup` adds the new name but never removes the old one. After the rename, delete the stale link (and any stray `~/.config/rectangle/`).

> [!NOTE]
> Keep the baseline churn list small and conservative. It's safe for Rectangle, but a blanket `NSWindow Frame` / `NSNav` strip can drop meaningful state for apps that store real config under `NS*` keys (toolbar layouts, saved splits). That's what the per-domain extra-churn column is for — additions on top of the baseline, decided per app at onboarding.
