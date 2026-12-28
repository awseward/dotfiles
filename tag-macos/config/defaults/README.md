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

## Externalize the churn patterns (do as part of the steps above)

Today the churn filter is one inline regex, `_volatile`, in `rectangle-prefs.ysh`. It should move into a loaded data file once there is a second domain or the regex stops fitting on a readable line (roughly 15 to 20 alternations). It is not worth doing earlier.

### Proposed shape

- One pattern per line, `#` comments allowed, so each entry records why the key is noise and which app showed it. Example: `com[.]apple[.]WebPrivacy[.]  # WebKit content-rule-list version; appears in apps that embed a web view (seen: Rectangle)`.
- A baseline file plus the per-domain extras from the registry's `extra-churn` column. Either the registry points at per-domain pattern files, or extras stay inline in the registry; decide at step 1.
- The script joins the non-comment lines with `|` and feeds the result to the existing `awk` match in `_volatile_keys`. Nothing else in `_strip_volatile` changes.
- Lives in `config/defaults/`, so the planned `config/defaults/*` exclude already keeps it out of rcm deployment. The script finds it relative to its own real path, as it does for `_repo_file`.
- Fail closed: a missing or unreadable patterns file aborts `save`. Running with an empty filter would commit all the noise.

### Constraints learned so far

> [!IMPORTANT]
> Patterns are ERE matched by `awk` against top-level key names, but deletion is by `PlistBuddy`, not `plutil -remove`. `plutil` treats dots as key-path separators and cannot remove keys like `com.apple.WebPrivacy.*`. `PlistBuddy` needs spaces in keys backslash-escaped, and a key containing a colon would still break it (none seen yet).

- In ysh, write a literal dot as `[.]`, not `\.`; a backslash in a plain string is an error (OILS-ERR-20).
- Only top-level keys are matched, so noise nested inside a dict is not filterable with this design.

### Candidate patterns (observed, not yet adopted)

Found by looking at keys in other apps' live domains on this machine (iTerm2, Ghostty, VS Code). Treat these as leads to verify, not a vetted list.

| Pattern | Seen in | Likely churn? | Note |
|---|---|---|---|
| `SUUpdateRelaunchingMarker` | iTerm2 | Yes (inference) | Sparkle bookkeeping set around an update relaunch; same family as the `SU*` keys already stripped. |
| `SUSendProfileInfo` | iTerm2 | No (inference) | Looks like a genuine user setting (send anonymous system profile). Keep it, like `SUEnableAutomaticChecks`. |
| `NSWindow Frame ` (any suffix) | iTerm2, several | Yes, already covered | Includes `NSWindow Frame iTerm Window ...`. |
| `WebKit*` (font settings) | one app | Unclear | Could be real configuration; do not add to the baseline. Decide per app. |
| `com.apple.WebPrivacy.` | Rectangle | Yes, already covered | Now in `_volatile`. |

Also seen in the global domain (not a managed app, so only relevant if `NSGlobalDomain` is ever onboarded): `NSLinguisticDataAssets*`, `com.apple.gms.availability.*`. These look system-managed. Do not strip them blindly there, because the same prefix family includes real settings such as `NSAutomatic*Enabled` and `com.apple.trackpad.*`.

### Open questions

- Should the baseline be a single file with an `app:` annotation per pattern, or only domain-agnostic patterns in the baseline and everything app-specific in the registry?
- Is a dry-run mode worth adding (`save --show-stripped`) so a new pattern's effect is visible before it deletes anything from the saved plist?
