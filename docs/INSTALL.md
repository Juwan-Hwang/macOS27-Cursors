# Installation

## macOS (any version supported by Mousecape)

macOS does not allow system cursors to be replaced on disk (the system volume is sealed and read-only since Big Sur). The cursors are applied at runtime with [Mousecape](https://github.com/alexzielenski/Mousecape), a free and open-source cursor manager.

1. Download and open Mousecape.
2. Double-click `macOS27-GoldenGate.cape`, or use **File → Import** in Mousecape.
3. Select *macOS 27 Golden Gate* and press **⌘↩** (Apply).
4. Optional: **Mousecape → Install Helper Tool** so the cape is re-applied after logging in.

To undo: **Mousecape → Reset to Default**.

## Windows 10 / 11

There are two packages. Pick the one that gives you the size you like:

| Pointer size | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| `macOS27-GoldenGate` (Standard) | 1x | 1.5x | 2x | 2.5x |
| `macOS27-GoldenGate-HalfStep` | 0.83x | 1.25x | 1.67x | 2.08x |

Sizes are relative to macOS at the same display scaling. Display scaling does not change these ratios.

1. Set the pointer size first: **Settings → Accessibility → Mouse pointer and touch → Size**. Moving that slider resets Windows to its default cursors, so if you change it later, just run `install.bat` again.
2. Extract the package and double-click `install.bat`, then confirm the administrator prompt. It copies every cursor to `C:\Windows\Cursors\<package name>`, registers the scheme for the current user, activates it and reloads the live cursor set — done.

The reload step matters: writing the registry alone (the classic `.inf` route) leaves the running session showing the old pointers until something forces a reload, so the script calls `SystemParametersInfo` with `SPI_SETCURSORS` at the end. Cursors that have no Windows role (open/closed hand, copy, alias, zoom, etc.) can be assigned manually with **Browse…** in Mouse settings.

Each `.cur` file contains 22 sizes from 32 to 240 px: every size Windows asks for at pointer size 1–4 and 100–300% display scaling, so Windows never has to resample a cursor. The artwork is never shrunk or cropped: the vector cursors are drawn without the baked-in macOS shadow, because Windows draws its own pointer shadow (**Mouse settings → Pointers → Enable pointer shadow**, on by default). The arrow, I-beam and spinning wait cursor are Apple's bitmaps and keep their own shadow.

Animated `.ani` frames must stay under the Windows cursor loader's size limit, so they store their images PNG-compressed (lossless) and carry as many sizes as fit, always including the largest. For the spinning wait cursor a few in-between sizes are left out; Windows then scales the next larger size down, so it is always the right size, just a touch softer at those settings.

To undo: choose the *Windows Default* scheme and click **Apply**.

## Linux

```sh
cd macOS27-GoldenGate
sh install.sh
```

The script copies the theme to `~/.icons/macOS27-GoldenGate` and activates it on GNOME (`gsettings`) and KDE Plasma (`plasma-apply-cursortheme`). On other desktops, select *macOS27-GoldenGate* in the cursor settings, or set it manually:

```sh
# X11 / XWayland
echo 'Xcursor.theme: macOS27-GoldenGate' >> ~/.Xresources
# Hyprland
hyprctl setcursor macOS27-GoldenGate 24
```

To install for all users, copy the folder to `/usr/share/icons/` instead. Log out and back in if some applications keep the old cursor.
