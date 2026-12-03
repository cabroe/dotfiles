# Syncing these dotfiles with Omarchy Settings Sync

Human documentation for the settings catalog. The Omarchy Settings Sync plugin
(`community.agent-settings`) reads `features.toml` and `machines/<name>.toml`;
this file explains the mapping and the conditions. The catalog is the inventory
the plugin uses — keep it and this file in sync when adding or changing features.

Validate after editing:

```bash
python3 ~/.config/omarchy/plugins/community.agent-settings/plugin/features.py validate <this checkout>
```

## Layout

- `features.toml` — the catalog: one `[[feature]]` per behavior the user recognizes.
- `machines/<name>.toml` — per-machine on/off choices, edited by the plugin.
  `omarchy-home` records that none of the repository's files are applied there
  (stock Omarchy shell, no `~/.gitconfig`, no `~/.vimrc`, ...), so every feature is off.
- `bootstrap.sh`, `.bash_profile`, `.bashrc` — the classic manual install path
  (rsync into `~`). The catalog does **not** install `.bash_profile`/`.bashrc`
  wholesale; see "Shell wiring" below.

## Shell wiring

The repository's `.bash_profile` sources `~/.{path,bash_prompt,exports,aliases,functions,extra}`.
The catalog replaces that loop with one marked block per feature in `~/.bashrc`,
because Omarchy terminals run interactive non-login shells, which read `~/.bashrc`
and not `~/.bash_profile`. Each block is a single guarded source line, e.g.:

```bash
[ -r "$HOME/.aliases" ] && [ -f "$HOME/.aliases" ] && source "$HOME/.aliases"
```

wrapped in `# >>> settings-sync <feature>/1 >>>` markers so the plugin can remove
it exactly. `bash-shell-options` carries the rest of `.bash_profile`: `~/bin` on
`$PATH`, loading of the user-local `~/.path`/`~/.extra`, the `shopt` settings and
the completion snippets.

Ordering: `shell-prompt` must load before `shell-exports`, because `.exports`
reads `$yellow` (set by the prompt) for `LESS_TERMCAP_md`. The catalog lists the
features in that order; the plugin applies them in catalog order.

## Source → destination

| Feature | Source | Destination | Applies when |
|---|---|---|---|
| shell-prompt | `.bash_prompt` | `~/.bash_prompt` + source block in `~/.bashrc` | always |
| shell-exports | `.exports` | `~/.exports` + source block in `~/.bashrc` | always |
| shell-aliases | `.aliases` | `~/.aliases` + source block in `~/.bashrc` | always |
| shell-functions | `.functions` | `~/.functions` + source block in `~/.bashrc` | always |
| bash-shell-options | `.bash_profile` (minus the sourcing loop) | block in `~/.bashrc` | always |
| readline-inputrc | `.inputrc` | `~/.inputrc` | always |
| git-aliases | `.gitconfig` `[alias]` | block in `~/.gitconfig` | always |
| git-colors | `.gitconfig` `[color]*` | block in `~/.gitconfig` | always |
| git-workflow | `.gitconfig` `[apply]` `[core]` `[diff]` `[diff "bin"]` `[help]` `[merge]` `[push]` | block in `~/.gitconfig` | always |
| git-gpg-sign | `.gitconfig` `[commit]` | block in `~/.gitconfig` | always (default off) |
| git-url-shorthands | `.gitconfig` `[url]*` | block in `~/.gitconfig` | always |
| git-global-ignore | `.gitignore` | `~/.gitignore` | always |
| git-attributes | `.gitattributes` | `~/.gitattributes` | always |
| vim-config | `.vimrc`, `.vim/` | `~/.vimrc`, `~/.vim/` | `command:vim` |
| gvim-config | `.gvimrc` | `~/.gvimrc` | `command:gvim` |
| sublime-text-settings | `init/Preferences.sublime-settings` | `~/.config/sublime-text/Packages/User/Preferences.sublime-settings` | `command:subl` |
| tmux-config | `.tmux.conf` | `~/.tmux.conf` | `command:tmux` |
| screen-config | `.screenrc` | `~/.screenrc` | `command:screen` |
| curl-defaults | `.curlrc` | `~/.curlrc` | `command:curl` |
| wget-defaults | `.wgetrc` | `~/.wgetrc` | `command:wget` |
| gdb-config | `.gdbinit` | `~/.gdbinit` | `command:gdb` |
| hg-ignore | `.hgignore` | `~/.hgignore` | `command:hg` |
| editorconfig | `.editorconfig` | `~/.editorconfig` | always |
| hushlogin | `.hushlogin` | `~/.hushlogin` | always |
| macos-defaults | `.macos` | runs the script (agent) | `command:defaults` (macOS only) |
| homebrew-packages | `brew.sh` | runs the script (agent) | `command:brew` (macOS only) |
| macos-terminal-profiles | `init/Solarized Dark.itermcolors`, `init/Solarized Dark xterm-256color.terminal` | iTerm2 DynamicProfiles + Terminal.app import (agent, optional) | `command:osascript` (macOS only) |

Notes:

- The git features share the `~/.gitconfig` destination. The file's sections are
  partitioned into one marked block per feature, so two features never write the
  same key and turning one off never touches the others or the user's own content.
- `bin/subl` is a symlink into `/Applications` (macOS Sublime Text) and `.osx` is
  a legacy redirect stub to `.macos`; neither is installed anywhere and neither is
  in the catalog. `bootstrap.sh` remains the manual installer for non-Omarchy use.

## Conditions and defaults

- `when` conditions hide a feature where it cannot apply (e.g. `command:vim`).
  The macOS-only features (`command:defaults`, `command:brew`, `command:osascript`)
  can never apply on Omarchy and default to off.
- Defaults for machines that have not chosen yet: shell, git and app features
  `ask`; `git-gpg-sign` `off` (commits fail without a GPG key); macOS-only `off`.
- This repository has no hardware-specific components (no monitor, GPU, driver or
  peripheral settings), so no machine-specific adaptations are needed.

## Turning a feature off

The plugin removes its marked blocks and lines, and deletes only the files it
created; pre-existing files such as Omarchy's stock `~/.bashrc` return
byte-identical. The full enable→disable round trip was verified with the plugin's
own applier in a sandbox home directory before publishing.
