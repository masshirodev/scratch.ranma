# scratch.ranma

A plugin for [ranma](https://github.com/masshirodev/ranma), the terminal tiling window manager: named scratch programs, each toggled by a key of its own. pyprland's named scratchpads, on top of ranma's one scratchpad.

## Install

With [hako](https://github.com/masshirodev/hako.ranma), in `~/.config/ranma/lua/plugins/scratch.lua`:

```lua
return {
  "masshirodev/scratch.ranma",
  config = function()
    require("scratch").setup {
      { name = "git", argv = { "lazygit" }, key = "g" },
      { name = "top", cmd = "btop", key = "t", width = 90, height = 85 },
      { name = "calc", argv = { "python3", "-q" }, key = "c", width = 50, height = 40 },
    }
  end,
}
```

Or by hand, as ranma loads any package under `pack/*/start/`:

```sh
git clone https://github.com/masshirodev/scratch.ranma ~/.config/ranma/pack/plugins/start/scratch.ranma
```

and call `require("scratch").setup { ... }` in `init.lua`. Without a call to `setup` the plugin declares its options and does nothing else.

Needs: ranma 0.2.2 or newer (the first with `hide_workspace`).

## What it does

```text
pyprland's named scratchpads for ranma. In init.lua (or hako's `config`):

  require("scratch").setup {
    { name = "git", argv = { "lazygit" }, key = "g" },
    { name = "top", cmd = "btop", key = "t", width = 90, height = 85 },
    { name = "calc", argv = { "python3", "-q" }, key = "c", width = 50, height = 40 },
  }

leader Z (shift+z) opens the scratch folder; a spec's key toggles it:
  first press   start it, in a float centred over this workspace
  pressed again hide it, still running (focused), or focus it (shown)
  hidden        bring it back over the workspace you are on (a program
                started in another session takes you to that session)
  ended         start it again (or respawn its pane, under remain_on_exit)
A spec with multiple = true is not toggled: every press starts another one,
an ordinary float from then on (ranma's own keys hide, move and close it).
The palette's `scratch NAME` does the same, completing the names.

A spec: name (required), argv (a list of words) or cmd (a shell line), and
optionally key, width and height (percent of the workspace), cwd, desc and
multiple.
setup's second argument: { folder = "shift+z" }, or folder = false to bind each
spec's key at WM mode's top level instead.

Hidden programs are parked on a workspace of their own (scratch.workspace,
99 unless set), not in ranma's scratchpad, which stays yours. scratch hides
that workspace (hide_workspace), so the bar, the workspace switcher and
workspace next/prev pass over it. Each program's pane id is kept in
ranma.store("scratch"), so a config reload finds it again; the pane is named
after its spec, which is how a stale id is told apart.
Options (settings panel, "scratch" group): scratch.workspace, scratch.width,
scratch.height.

Needs ranma 0.2.2 or newer, the first with hide_workspace.
```

### Specs

| Field | | |
| --- | --- | --- |
| `name` | required | Letters, digits, `_`, `.` and `-`. The pane is renamed to it, and it is the palette command's argument. |
| `argv` | this or `cmd` | A list of words, run as they are (`{ "lazygit" }`). |
| `cmd` | this or `argv` | A shell command line (`"btop --utf-force"`). |
| `key` | optional | The key behind the folder (`leader Z g`). Without one, the program is only reached from the palette. |
| `width`, `height` | optional | Percent of the workspace, 10 to 100. Default: the `scratch.width` and `scratch.height` options. |
| `cwd` | optional | The directory it starts in (`~/` is your home). Default: the focused pane's. |
| `desc` | optional | What the which-key hint calls it. Default: its name. |
| `multiple` | optional | `true`: every press starts another one instead of toggling the one there is. For a launcher, whose pane becomes whatever it launched. Its panes are not renamed, parked or found again; hide one with ranma's `move_to_scratchpad`. Default: `false`. |

The program sees `RANMA_SCRATCH=<name>` in its environment. An unknown field, a duplicate name, or both or neither of `argv` and `cmd` is an error where `setup` was called.

`setup(specs, { folder = "shift+z" })` picks the folder's key. `folder = false` binds each spec's key at WM mode's top level instead, under a `scratch` heading in the hint; mind that those keys then replace any of ranma's defaults they share.

### Binds and commands

| Key / command | Does |
| --- | --- |
| `leader Z` | The `+scratch` folder (`shift+z`, in the `plugins` group), made only when a spec has a key. Not `z`, which is zen.ranma's (tmux's zoom key). |
| `leader Z <key>` | Toggle that spec's program, as above. |
| `:scratch <name>` | The same from the palette (`leader :`), completing the names. |

## How a hidden program is kept

ranma offers three places a program could wait while hidden. This plugin parks it on a workspace of its own, and hides that workspace.

- **`ranma popup`** is out. It is a blocking command for scripts: it waits for the program to end and closes the float when it does, and a bind cannot run it, since it would wait on the very ranma it asks. There is no way to hide a popup and show it again with its process alive.
- **ranma's scratchpad** (`move_to_scratchpad`, `scratchpad_toggle`) keeps a process alive, but it is one layer for every pane in it: showing one named program there would show every other one, and your own scratchpad panes with them. Using it would break the one guarantee this plugin wants, that `alt+s` stays yours.
- **A parking workspace** (`move_to_workspace_silent 99`) keeps the process running, hides that one pane alone, and leaves the scratchpad untouched. Showing it again is `move_to_workspace` back to where you are, then `float_size` and `snap center`. This is what scratch does.

scratch hides the parking workspace (`hide_workspace 99`) as it parks a program there, so the bar, the workspace switcher and `workspace next`/`prev` pass over it. `workspace 99` still goes there, and the bar shows it while you are on it. ranma keeps a hidden workspace across a config reload and an in-place upgrade (`ranma upgrade`, `install.sh`), and scratch looks again after each reload, upgrade, attach and session switch, and hides it if one of its programs waits there and it is not hidden.

Pick another number with `scratch.workspace` if 99 is yours. scratch remembers which workspaces it hid itself, per session (`ranma.store("scratch.hidden")`), so after a change the old one is shown again once no program of scratch's waits there any more (summon them, and park them again on the new one); a workspace you hid yourself is left alone.

Each session parks on its own workspace 99, and a program stays in the session it was started in: ranma cannot move one pane to another session, so summoning a program started elsewhere takes you to that session instead of bringing it to you.

A server that ends takes its programs with it. ranma's snapshot (`restore`) keeps neither the hidden flag nor the programs' names, so restoring it after a fresh start brings a plain shell back in each parked program's place, and that workspace back into the bar. scratch leaves those shells alone, since none is its own; close them, and the next program started and parked hides the workspace again.

Each program's pane id is kept in `ranma.store("scratch")`, so a config reload, which starts Lua over, still finds it. A stored id is trusted only while the pane by that id is still named after its spec, so an id left over from a restarted server never toggles somebody else's pane.

## Options

In ranma's settings panel under `scratch`, or `ranma.set { scratch = { ... } }`. hako's `opts` would set them too, but the `config` function that calls `setup` replaces that, so set them inside it: `ranma.set { scratch = { workspace = 90 } }` before `setup`.

| Option | Default | |
| --- | --- | --- |
| `scratch.workspace` | `99` | Where hidden scratch programs wait, still running (11 to 99). |
| `scratch.width` | `80` | A scratch program's width, in percent, unless its spec says. |
| `scratch.height` | `70` | A scratch program's height, in percent, unless its spec says. |

## License

MIT or Apache-2.0, as ranma.
