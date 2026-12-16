# ghostty-config

A Ghostty setup for macOS and Linux: the Tokyo Night theme, roomier padding, and new splits, tabs and windows that open in the directory you were in.

## Install

Needs Ghostty 1.3 or newer.

```sh
curl -fsSL https://raw.githubusercontent.com/jorden-parker/ghostty-config/main/install | sh
```

Then quit and reopen Ghostty.

The command works from any directory and any shell. It clones this repository to `~/src/ghostty-config` and installs from there. If the clone is already there, it updates it and installs again.

Installing replaces any Ghostty config you already have:

- Your old `~/.config/ghostty` is kept beside it as `~/.config/ghostty.replaced-<date>`.
- `~/.config/ghostty/config` becomes a link to this clone, so keep the clone where it is.
- On macOS, `config` and `config.ghostty` in `~/Library/Application Support/com.mitchellh.ghostty` are moved aside the same way. Ghostty loads those last, so they would override this config.
- Ghostty checks the config, and the installer prints anything it rejects.

## Update and uninstall

```sh
sh ~/src/ghostty-config/setup update
sh ~/src/ghostty-config/setup uninstall
```

`update` pulls the latest version and installs it. `uninstall` removes the link and puts your previous config back.

## Shortcuts

| Action | macOS | Linux |
| --- | --- | --- |
| Split right | `cmd+d` | `ctrl+shift+o` |
| Split down | `cmd+shift+d` | `ctrl+shift+e` |
| Equalize splits | `cmd+ctrl+=` | `ctrl+shift+super+=` |
| Zoom a split | `cmd+shift+enter` | `ctrl+shift+enter` |
| Move between splits | `cmd+opt+arrow` | `ctrl+alt+arrow` |
| Resize a split | `cmd+ctrl+arrow` | `ctrl+shift+super+arrow` |
| New tab | `cmd+t` | `ctrl+shift+t` |
| New window | `cmd+n` | `ctrl+shift+n` |
| Close a split or tab | `cmd+w` | `ctrl+shift+w` |

This config adds `ctrl+shift+super+=`, because Ghostty has no shortcut for equalizing splits on Linux. It works on macOS too, where super is cmd. Every other shortcut is a Ghostty default.

## Opening in the same directory

A new split, tab or window starts in the directory of the one you opened it from.

Ghostty learns that directory from its shell integration, which is automatic in zsh, fish, elvish, nushell and bash (except the old bash that ships with macOS). It cannot follow a directory you changed to inside tmux or over ssh.

## What else it sets

- The built-in `TokyoNight Night` theme.
- Balanced padding around the terminal.
- A steady cursor, a pointer that hides while you type, and selections copied to the clipboard.
- Slightly dimmed unfocused splits.
- On macOS: tabs in the title bar, left Option as Alt, and windows, tabs and splits restored when Ghostty reopens.

## Tests

```sh
./test
```

It runs `install` and `setup` in throwaway home directories and asks Ghostty, when it is installed, to check the config.
