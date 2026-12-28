# bootstrap

Declarative workstation configuration using `mise`, `mise dot`, and `mise bootstrap`.
Replaces `chezmoi`, `binup`, `~/.homebrew/Brewfile`, and `run_onchange_after_macos-defaults.sh`.

## Layout

- `config.toml` — global mise settings (`dotfiles.root`) and shell activation (`[bootstrap.mise_shell_activate]`)
- `conf.d/10-packages.toml` — Homebrew taps, formulae, and macOS casks (`[bootstrap.packages]`)
- `conf.d/20-tools.toml` — global CLI tools (`[tools]`)
- `conf.d/30-dotfiles.toml` — dotfile groups, private 0600 files, Tera templates, and symlinks (`[dotfile_groups]`, `[dotfiles]`)
- `conf.d/40-macos.toml` — Xcode CLT and macOS defaults (`[bootstrap.macos]`, `[bootstrap.settings.macos.*]`)
- `dotfiles/` — tracked dotfiles split into `home/`, `macos/`, `linux/`, `private/`, and `templates/`

## New Machine Setup

```bash
curl https://mise.run | sh
mise bs --adopt jpambrun/bootstrap
```

## Day-to-Day Commands

```bash
# Preview & apply full machine bootstrap
mise bs plan
mise bs --dry-run
mise bs

# Dotfiles
mise dot status
mise dot diff
mise dot apply

# Tools
mise install
mise upgrade --bump
mise lock

# Homebrew packages & macOS defaults
mise bs packages status
mise bs packages apply
mise bs macos defaults status
mise bs macos defaults apply
```
