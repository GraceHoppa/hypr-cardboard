# hypr-cardboard

Play a PC game in a Google Cardboard headset with your phone.

```
  PC (Hyprland)                                 phone in Cardboard
  ┌────────────────┐   Sunshine    Moonlight    ┌───────┬───────┐
  │   game, full-  │ ──────────────────────────▶│ left  │ right │
  │     screen     │   shader splits the screen │  eye  │  eye  │
  └────────────────┘   into two eyes            └───────┴───────┘
```

Hyprland draws the game twice, side by side. Sunshine streams that picture to
the phone, and Moonlight shows it inside the Cardboard viewer. It was made for
FPV sims like Liftoff, but any game works.

## What you need

| Where | What |
|---|---|
| PC | Hyprland with the **Lua config** (`hyprctl eval` must work) |
| PC | [Sunshine](https://github.com/LizardByte/Sunshine) (Arch: AUR `sunshine` or `sunshine-bin`) |
| PC | `python3` |
| PC | for the launcher entry: `chromium` and `notify-send` (Arch: `libnotify`) |
| Phone | [Moonlight](https://moonlight-stream.org/) and a Cardboard-style headset |

## Install

```sh
git clone https://github.com/GraceHoppa/hypr-cardboard
cd hypr-cardboard
./install.sh
systemctl --user try-restart app-dev.lizardbyte.app.Sunshine   # only if it is running
```

It never asks for root. It does these things:

- copies `cardboard-sbs` and `cardboard-app` to `~/.local/bin`
- copies the shader to `~/.local/share/hypr-cardboard`
- adds a **Cardboard VR** launcher entry
- adds a **Cardboard** app to `~/.config/sunshine/apps.json`, leaving your other apps alone
- sets `capture = kms` in `~/.config/sunshine/sunshine.conf`, unless you already chose a capture. Sunshine's portal capture opens a share picker and waits on it at startup, and `wlr` capture streams the picture without the shader, so the phone never splits

Remove it with `./install.sh uninstall`.

## Play

1. Open **Cardboard VR** from your launcher. It starts Sunshine and shows its
   web UI in a window of its own (this needs `chromium`). Sunshine runs only
   while that window is open: close it and the stream and Sunshine both stop.
2. Start the game and make it **truly fullscreen**, with the game's own
   fullscreen mode or Hyprland's fullscreen. Maximized doesn't count, because
   the bar would still be in the picture.
3. In Moonlight, open the **Cardboard** app. The first time, pair the phone:
   make a user in the Sunshine web UI, then type the PIN Moonlight shows into
   its **PIN** page.
4. Put the phone in the headset.

The split is on only while the game is focused **and** fullscreen. Alt-tab
away and the normal picture comes back. Quit the app in Moonlight, or close
the Cardboard VR window, and everything resets. Only disconnecting leaves the
app running, so the split still follows the game.

### Another game

The default game is Liftoff (window class `Liftoff.x86_64`). To use another
game:

1. Focus the game and run `hyprctl activewindow`. Note the `class:` line.
2. In `~/.config/sunshine/apps.json`, find the Cardboard app's `do` command
   (`setsid -f .../cardboard-sbs auto`) and add the class at the end:
   `... auto <class>`.
3. Restart Sunshine. Running `install.sh` again keeps your edit.

## By hand

```sh
cardboard-sbs on        # split now
cardboard-sbs off       # back to normal
cardboard-sbs toggle    # flip it (handy on a keybind)
cardboard-sbs auto      # follow the game, Ctrl+C to quit
cardboard-sbs auto <class>
cardboard-sbs stop      # end a running auto and turn the split off
```

Example keybind for `hyprland.lua`:

```lua
hl.bind("SUPER + SHIFT + V", hl.dsp.exec_cmd("cardboard-sbs toggle"))
```

## How it works

```
bin/cardboard-sbs     turns the split on and off
bin/cardboard-app     runs Sunshine for as long as its web UI window is open
share/cardboard.frag  the shader that does the split
share/cardboard.desktop  the launcher entry for cardboard-app
install.sh            copies the above, adds the Sunshine app
```

- **Shader.** Hyprland can run one fragment shader over the whole monitor
  (`decoration:screen_shader`). `cardboard.frag` cuts out the centre square of
  the screen and draws it twice, once per eye, with black bars above and
  below.
- **Aspect ratio.** The shader has the screen's aspect ratio written into it.
  Each time the split turns on, `cardboard-sbs` writes a copy with your
  monitor's real ratio to `$XDG_RUNTIME_DIR/cardboard-sbs.frag`.
- **Following the game.** `auto` listens on Hyprland's event socket. On every
  focus, fullscreen or window change, it asks whether the focused window is
  the game and is fullscreen, then turns the shader on or off.
- **Cursor.** The hardware cursor is drawn after the shader, so it wouldn't be
  split. While the split is on, the cursor is drawn in software and shows up in
  both eyes. Turning the split off sets `no_hardware_cursors` to 2 (auto),
  Hyprland's default, so a different value of yours needs `hyprctl reload`.
- **Sunshine.** The Cardboard app is your normal desktop stream with a prep
  command: `cardboard-sbs auto` runs when the stream starts and
  `cardboard-sbs stop` runs when it ends.

## Limits

- The shader covers the whole monitor, because Hyprland has no per-window
  shaders. Anything drawn on top of the game, like notifications, is split too.
- Both eyes get the same flat picture. It's not real stereo 3D.
- With several monitors, every monitor is split, and the ratio comes from the
  focused one.
- A screen shader of your own (night light and the like) is replaced, and
  turning the split off leaves none. `hyprctl reload` brings yours back.
- Lua-config Hyprland only.

## License

MIT
