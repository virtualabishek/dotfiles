# Agent Notes

Repo memory for coding agents working in these dotfiles. Keep this file short and current.

## Pending: "the huge change"

The user has announced a large upcoming change but has **not specified the full details yet**.
Known part: move `Mod + P` from `ytm-rs` to a **`yt-dlp`-based** music flow (`yt-dlp` is
currently **not installed**; `ytm-rs` lives at `~/.local/bin/ytm-rs`). More hotkey changes
are expected. When a request refers to "the big/huge change" without specifics, ask for
the concrete scope instead of guessing.

Update this section as decisions are made, and remove it once the migration is finished.

## Source of truth for keybinds

- `niri/.config/niri/config.kdl` — the actual bindings.
- `README.md` → **Keybinds → ⭐ Important Hotkeys** — the hand-maintained list of
  non-default binds. Keep this table in sync with the config.
- Every custom bind must keep a `hotkey-overlay-title="..."` so it appears in the
  `Mod + Shift + /` niri hotkey overlay.

Manual spawn binds currently defined: `Mod+Return`, `Mod+Shift+Return` (kitty),
`Mod+B` (Zen), `Mod+Shift+B` (Brave), `Mod+E` (Luciole), `Mod+W` (ZapFast),
`Mod+P` (ytm-rs today, yt-dlp planned), `Mod+Ctrl+T` (btop), plus Noctalia bindings
(`Mod+Shift+L`, `Mod+Shift+T`, `Mod+Escape`, `Mod+Ctrl+C`) and `F8`/`XF86AudioMicMute`.

## Switchers

- `Alt+Tab` and `Mod+Ctrl+Tab` → Noctalia window switcher.
- `Mod+Shift+Tab` → niri's built-in recent-windows switcher (configured in the
  `recent-windows { binds { ... } }` block).
- Adding a `recent-windows` binds block removes other default recent-window binds;
  re-add any you want explicitly.
- Deferred idea: a named `fix` workspace for Telegram/ZapFast/yt-dlp, with Noctalia's
  `shell.window_switcher.current_workspace_only = true` to hide them from Alt+Tab.
  Not implemented yet.

## Layout / rules

- GNU Stow packages: `bin fish fontconfig gtk kitty niri noctalia nvim`.
- Do not hardcode theme colors; Noctalia injects them (see `kitty`/`gtk` notes).
- Preserve user customizations when editing configs; prefer targeted edits.
- After changing binds, verify KDL validity and that README matches.
- Telegram: main window rule floats `org.telegram.desktop` at 1000x800; a separate
  `title="^Media viewer$"` rule forces the media viewer to stay floating
  (`open-fullscreen false`) instead of covering the screen.

## Useful commands

```bash
stow bin fish niri noctalia kitty gtk fontconfig nvim
niri validate -c ~/dotfiles/niri/.config/niri/config.kdl
git status --short
```
