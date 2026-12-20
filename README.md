# OsXLand config

This folder is the whole OsXLand config: every keybind and every setting. It is a small
[Xenith](https://github.com/jhayonline/xenith) program. OsXLand builds it, runs it, and applies
what it prints. OsXLand never writes to this folder; you edit it yourself.

## Install Xenith

This config needs Xenith 0.5.0 or newer on your `PATH`.

```sh
xcode-select --install                     # skip if the Command Line Tools are already installed
brew install openssl
brew install jhayonline/xenith/xenith      # installs xenith and xenith-analyzer
xenith --version                           # xenith 0.5.0 (edition 2028) or newer
xenith doctor                              # builds and runs a test program
```

`xenith doctor` should print three `ok` lines. If one fails, it says what to install.

To upgrade later: `brew upgrade xenith`.

From source instead of Homebrew (needs Rust):

```sh
git clone https://github.com/jhayonline/xenith
cd xenith
cargo install --path .
```

## How it works

1. You save any `.xen` or `.toml` file in this folder.
2. Within a second OsXLand runs `xenith build` here, then runs the program it built.
3. The program prints the config as JSON, and OsXLand applies it.

A rebuild takes about 0.2 s. If anything fails (a typo, a type error, a bad colour), OsXLand
keeps the last config that worked and shows a banner under the notch naming the file, line and
problem. A typo never leaves you without keybinds.

SUPER + / lists every keybind that is active right now.

## The files

```
xenith.toml         names this project and points at the osxland library
src/
  main.xen          puts the pieces together; usually no need to touch it
  settings.xen      the SUPER key, mouse and swipe, gaps, launch at login
  keymaps.xen       every keybind
  decoration.xen    focus indicator, borders, dimming, workspace slide
  rules.xen         apps that float, never tile, or live on their own workspace
  monitors.xen      which workspaces live on which screen
  extras.xen        notch, scratchpads, overlay colours, status bar export
```

Lines starting with `#` are comments. Most options sit in the files commented out with their
default value. To use one, delete the `#` and save.

The `osxland` library in `xenith.toml` is copied out of the app by OsXLand at every launch, so it
always matches the OsXLand you are running. It lists every field and action there is:

```sh
open "$HOME/Library/Application Support/OsXLand/xenith/osxland/src/lib.xen"
```

## Common edits

Add a keybind in `src/keymaps.xen`, inside one of the lists:

```xen
{ mods: [Super], key: M, action: App("Music") },
{ mods: [Super, Shift], key: Return, action: Exec({ run: "open -na Ghostty", label: "New terminal" }) },
```

Mods are `Super`, `Shift`, `Ctrl`, `Alt` and `Cmd`. Apps go by name (`"Music"`) or bundle id
(`"com.apple.Music"`).

Send an app to its own workspace in `src/rules.xen`:

```xen
homes: [
    { app: "Spotify", workspace: 9 },
],
```

Slow down the workspace slide in `src/decoration.xen`:

```xen
workspace_switch_ms: 320,
```

## Things Xenith is strict about

- **Statements end with `;`.** So do `grab` and `const`. A function or anything else that ends
  with a block doesn't need one. The conditions of `if` and `while` go in parentheses.
- **Optional fields need `Some(...)`.** Fields such as `border_color` or `launch_at_login` are
  optional, so write `border_color: Some("#ffffff")`. Plain `"#ffffff"` is a type error (XEN2001).
- **Empty lists need a type.** `return []` fails; name it first:
  `let screens: list<Monitor> = [];` and `return screens;`.
- **Numbers do not mix.** `dim_strength: 0.2` is a float and `gaps_in: 8` is an integer.
  `gaps_in: 8.0` is an error.
- **A new file has to be imported.** A function in `src/foo.xen` must be marked `export` and
  brought into another file with `grab { name } from "foo";`.

## Checking your config by hand

OsXLand does this for you, but running it yourself shows every error at once:

```sh
cd ~/.config/osxland
xenith check                        # type-check only, fast
xenith build                        # check and compile
./target/host/debug/osxland         # print the config OsXLand would apply
```

`target/` is build output. Deleting it is safe; the next build recreates it.

If OsXLand shows no banner but a change did not take effect, its log says what happened:

```sh
/usr/bin/log show --last 5m --predicate 'subsystem == "com.jhayonline.OsXLand" AND category == "xenith"' --style compact
```

Look for `config applied: N binds, M problems`.

## Editor support

`xenith-analyzer` (installed with Xenith) is a language server: completion of fields and
actions, hover, go to definition, and errors as you type. Point your editor at it for `.xen`
files over stdio. For Neovim, the Xenith repo ships filetype detection, syntax highlighting and
LSP setup in `editors/nvim`.
