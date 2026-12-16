# ghostty-config

A Ghostty setup for macOS and Linux: the Tokyo Night theme, roomier padding, and new splits, tabs and windows that open in the directory you were in.

## Install

Needs Ghostty 1.3 or newer.

```sh
curl -fsSL https://raw.githubusercontent.com/jorden-parker/ghostty-config/main/install | sh
```

Then quit and reopen Ghostty.

The command works from any directory and any shell. It downloads the config and writes it to Ghostty's config path, `~/.config/ghostty/config`. Nothing is cloned.

Installing replaces any Ghostty config you already have:

- Your old `~/.config/ghostty` is kept beside it as `~/.config/ghostty.replaced-<date>`.
- On macOS, `config` and `config.ghostty` in `~/Library/Application Support/com.mitchellh.ghostty` are moved aside the same way. Ghostty loads those last, so they would override this config.
- Ghostty checks the config, and the installer prints anything it rejects.

## Update and uninstall

To update, run the install command again. If you have edited the installed config, your edited copy is kept beside it as `config.replaced-<date>`.

To uninstall:

```sh
curl -fsSL https://raw.githubusercontent.com/jorden-parker/ghostty-config/main/install | sh -s uninstall
```

It removes this config and puts your previous one back.

## From a clone

`./install` installs the clone's own `config`, so you can try a change before publishing it. `./install update` installs the published version, and `./install uninstall` removes it.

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
| Close a split | `cmd+w` | `ctrl+alt+w` |
| Close a tab | `cmd+opt+w` | `ctrl+shift+w` |

This config adds two shortcuts that Ghostty lacks on Linux: `ctrl+shift+super+=` to equalize splits, and `ctrl+alt+w` to close a split, because Ghostty's `ctrl+shift+w` closes the whole tab. Both work on macOS too, where super is cmd and alt is opt. Every other shortcut is a Ghostty default.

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

It runs `install` in throwaway home directories and asks Ghostty, when it is installed, to check the config.
