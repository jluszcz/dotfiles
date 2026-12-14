# chezmoi Dotfiles

This is a [chezmoi](https://www.chezmoi.io) dotfiles repository: filename prefixes and suffixes (`dot_`,
`executable_`, `private_`, `symlink_`, `run_onchange_`, `.tmpl`, …) encode each file's target path and attributes
under `$HOME`. Edit the source files here and run `chezmoi apply`; never edit the targets directly.

## Rules of Thumb

- **New dotfile**: prefix with `dot_`; add `.tmpl` only if it needs per-machine values.
- **New personal script**: `dot_bin/executable_<name>`, no extension.
- **OS-specific config**: guard it with `{{- if eq .chezmoi.os "darwin" }}…{{- end }}` inside a `.tmpl` file.
- **Secret value** (keys, tokens, IDs): **never write the value into a file in this repo.** `private_` only
  changes permissions on the *applied* target; the source file is committed in plaintext. Create a
  `private_<name>.tmpl` that reads the value from 1Password at apply time, as
  `dot_config/envrc/private_executable_jakesky.tmpl` does. The `.tmpl` suffix is what makes this work: a
  `private_` file without it is not templated, so the value would be stored literally.

## Symlinks

A link whose target always exists is a native `symlink_` entry. One that depends on whether an app or project
clone is present is created by `run_symlinks.sh.tmpl` instead, because a `symlink_` entry would create the
target rather than skip it. `.chezmoiignore.tmpl` skips the Dropbox links when Dropbox isn't installed and leaves
any real file or folder sitting where a link would go — chezmoi would otherwise delete it to make way for the link.

## Gotchas

- **This checkout may be chezmoi's live source**: `~/Documents/Programs/dotfiles` is a symlink to
  `~/.local/share/chezmoi`, so a branch checked out there is what `chezmoi apply` applies and `chezmoi update`
  pulls. Prepare changes in a worktree (`git worktree add <dir> -b <branch> origin/main`) and leave the source on
  `main`. To try a template, render it with `chezmoi execute-template` into a scratch file and point the tool at
  that (e.g. `AWS_CONFIG_FILE`). Writing a target directly makes every later apply warn that it changed since
  chezmoi last wrote it.
- **Two copies of the global CLAUDE.md**: `dot_claude/CLAUDE.md` is the source of `~/.claude/CLAUDE.md`, so
  working here would load the same instructions twice. The `claudeMdExcludes` pattern `**/dot_claude/CLAUDE.md`
  in `dot_claude/settings.json` suppresses the source copy; it matches *absolute* paths, so the applied
  `~/.claude/CLAUDE.md` still loads.
- **`~/.claude/settings.json` diffs are noise**: Claude Code rewrites the file itself (reordering keys, escaping
  `/`), so compare the parsed JSON rather than trusting `chezmoi diff`.
- **NAS hostname**: the NAS's DDNS name resolves publicly to the WAN address, where DSM isn't exposed, and the
  router has no local DNS — hence the `/etc/hosts` pin in `run_hosts.sh.tmpl`. Its Let's Encrypt certificate only
  covers that name, so connect by name rather than IP.
- **rustup ordering**: rustup is installed with `--no-modify-path` by a `run_once_before_` script so it exists
  before the Brewfile's `cargo` entries need it; scripts that need cargo must source `~/.cargo/env`. `rustup
  update` never upgrades `cargo install`ed tools, which is why the `rustup` wrapper in `dot_zshrc.tmpl` runs
  `cargo install-update -a`.
- **Ghostty terminfo on the NAS**: Ghostty's `ssh-terminfo` compiles the entry with `tic`, which DSM doesn't ship,
  so the compiled `dot_terminfo/x/xterm-ghostty` is committed. Re-copy it from
  `Ghostty.app/Contents/Resources/terminfo/78/` when Ghostty's terminfo changes; the `+ssh-cache` entry that
  silences Ghostty's install attempts also stops it installing a newer one.

- **Roles Anywhere certificate**: the finance apps back up through a two-year certificate whose key lives only
  in the login keychain, non-extractable; its CA lives only in the 1Password item "Roles Anywhere CA". Renew it by
  re-running `roles-anywhere-cert` before it expires; backups fail with `AccessDenied` after. A Homebrew upgrade
  of `rolesanywhere-credential-helper` changes the binary the keychain trusts, so the next backup asks once to
  "Always Allow".

## Shells

Interactive shells are zsh everywhere except the Synology NAS, which logs in under POSIX `sh`;
`.chezmoiignore.tmpl` decides which files each side gets. `dot_profile` is therefore Synology-only and must stay
POSIX — `case … esac` rather than `[[ ]]`, no arrays, no `local`, no `+=`. Under `dot_bin/` the shebang decides:
bash is installed on the NAS, so `#!/usr/bin/env bash` scripts may use bashisms and `#!/usr/bin/env sh` ones may
not. shellcheck catches a bashism in the latter, but nothing lints `dot_profile` or `dot_zshrc.tmpl`.

## Checks

`pre-commit run --all-files` is the gate; CI runs the same hooks on every push and PR.

The shellcheck, JSON and TOML checks each come as a pair: one hook for plain files and a `*-templates` hook that
renders `.tmpl` files with `chezmoi execute-template` first, since the linters can't parse `{{ … }}`. Keep a new
file pattern in the right hook of the pair — a `.tmpl` pattern in the plain hook is silently cancelled by its
`.tmpl` exclusion. Rendering can't reach 1Password in CI: the JSON hook skips `private_` templates, and the TOML
hook stands `printf` in for `onepasswordRead`.

A rendered template only exercises the branches this machine selects: macOS runs check the `darwin` side, CI checks
`linux`. Run the hooks locally before pushing macOS-only changes.
