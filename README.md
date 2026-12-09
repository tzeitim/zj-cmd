# zj-cmd

![zj-cmd demo: fuzzy-pick a zellij action, run it, then open the keybinding cheat sheet](demo/demo.gif)

Two small shell scripts that give [zellij](https://zellij.dev) a tmux-style command prompt and a keybinding cheat sheet, each in a floating pane.

Neither keeps its own list of commands or keys. Both read what your zellij install and config provide, so they stay current when zellij adds actions or you change bindings.

| Script | What it shows | Where the data comes from |
|---|---|---|
| `zj-cmd` | fzf over every `zellij action`, with that action's `--help` as a preview. Pick one, edit the arguments, Enter. | `zellij action --help` |
| `zj-keybinds` | Your keybindings grouped by mode, your comments shown dimmed, plus zellij's defaults for the modes you choose. | The config file zellij loads (`zellij setup --check`) and `zellij setup --dump-config` |

## Requirements

- zellij 0.44 or later (older versions may work; untested)
- bash 4 or later, awk, less. macOS ships bash 3.2, so install a newer one (`brew install bash`).
- [fzf](https://github.com/junegunn/fzf) for `zj-cmd`

## Install

1. Put both scripts in a folder on your `PATH`:

   ```sh
   git clone https://github.com/tzeitim/zj-cmd.git ~/src/zj-cmd
   mkdir -p ~/.local/bin
   ln -sf ~/src/zj-cmd/bin/zj-cmd ~/src/zj-cmd/bin/zj-keybinds ~/.local/bin/
   ```

   If `~/.local/bin` is not on your `PATH` yet, add this line to your shell's rc file (for example `~/.bashrc`), then open a new terminal:

   ```sh
   export PATH="$HOME/.local/bin:$PATH"
   ```

2. Start a new zellij session. A session keeps the `PATH` it started with, so an old session does not find the scripts.

3. Check that it works before you bind keys. In a pane inside the new session, run `command -v zj-cmd`. It should print the path of the script. Then run `zj-cmd`. You should see the fzf list of actions.

4. Bind the keys, as shown below.

Bind them in your `config.kdl`. It is usually `~/.config/zellij/config.kdl`, and `zellij setup --check` prints the path zellij uses. If the file does not exist, create it. A file with only the `keybinds` block below is valid, and zellij keeps its default bindings. This works with any setup: `Alt x` opens the command prompt and `Alt /` the cheat sheet, from every mode except Locked. Neither key is taken by zellij's defaults.

```kdl
keybinds {
    shared_except "locked" {
        bind "Alt x" { Run "zj-cmd" { floating true; close_on_exit true; name "zellij action"; }; SwitchToMode "Normal"; }
        bind "Alt /" { Run "zj-keybinds" { floating true; close_on_exit true; name "keybinds"; }; SwitchToMode "Normal"; }
    }
}
```

If you use zellij's tmux mode (`Ctrl b`) as a prefix, you can bind them tmux-style instead, as prefix `:` and prefix `?`:

```kdl
keybinds {
    tmux {
        bind ":" { Run "zj-cmd" { floating true; close_on_exit true; name "zellij action"; }; SwitchToMode "Normal"; }
        bind "?" { Run "zj-keybinds" { floating true; close_on_exit true; name "keybinds"; }; SwitchToMode "Normal"; }
    }
}
```

If a key does nothing:

- The pane closes at once on an error, because of `close_on_exit true`. Remove `close_on_exit true;` from the binding to see the error.
- If the error is "command not found", use the absolute path in `Run`, for example `Run "/home/you/.local/bin/zj-cmd"`.
- On macOS, the terminal must send Option as Alt (Meta) for `Alt x` to reach zellij.

## Usage

**`zj-cmd`**
- Type to filter the actions. The preview shows the selected action's options.
- Enter asks for each argument the action needs, for example `rename-tab NAME:`, then runs it.
- Leave an argument empty to get the whole command on an editable line instead, where you can add options.
- An action that needs no argument goes to the editable line at once, so you can add options or press Enter.
- The floating pane hides itself before running, so `close-pane`, `new-pane` and similar act on the pane you came from.
- If the action prints anything, such as `query-tab-names` or an error, the output opens in a floating `less`. Actions that only return the ID of what they created, like `new-pane`, don't open one.
- `zj-cmd --list` prints the action list without fzf.

**`zj-keybinds`**
- `q` closes it. `/` searches.
- `ZJ_KEYBINDS_DEFAULT_MODES="tab scroll"` (the default) picks which modes get zellij's default bindings appended. Set it to empty to skip them. They're skipped anyway when your config uses `keybinds clear-defaults=true`.
- `ZJ_KEYBINDS_CONFIG=path` reads a different config file.
- When piped, it prints plain text instead of opening `less`.

## Known limits

- Running a `zj-cmd` action also hides any other floating panes that were open.
- `zj-keybinds` reads KDL line by line, not with a full parser. It expects one `bind` per line and the 4-space indentation zellij writes. Unusual formatting may show up oddly.
- Descriptions come straight from `zellij action --help`, mistakes included.

## Problems

If it does not work for you, please [open an issue](https://github.com/tzeitim/zj-cmd/issues/new?template=not-working.yml). The form asks for your versions and the error text, which is what we need to find the cause.

## Demo GIF

Recorded with [VHS](https://github.com/charmbracelet/vhs) in a throwaway session with its own config. From the repo root:

```sh
vhs demo/demo.tape
```

If vhs cannot start its browser, use the official VHS container with podman (or docker). The image has no zellij, fzf or less, so mount yours read-only. zellij is a static binary; fzf and less need only libraries that the image has.

```sh
podman run --rm --userns=keep-id --security-opt label=disable -e HOME=/tmp \
  -v "$PWD":/vhs -w /vhs \
  -v "$(command -v zellij)":/usr/local/bin/zellij:ro \
  -v "$(command -v fzf)":/usr/local/bin/fzf:ro \
  -v "$(command -v less)":/usr/local/bin/less:ro \
  ghcr.io/charmbracelet/vhs demo/demo.tape
```

`--userns=keep-id` makes the GIF belong to you, not to root. `--security-opt label=disable` lets the container read the repo on SELinux systems such as Fedora and RHEL.

## Test

```sh
bash ~/src/zj-cmd/tests/check.sh
```

The test runs against your installed zellij.

## License

MIT
