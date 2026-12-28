# Umbriel + Noctalia — Full Noctalia Environment 🪽

> 🧭 **Nav:** [← Hyprland + DMS](Hyprland_DMS.md) · [Index](README.md) · [PCoIP Workaround →](PCoIP_Niri_Workaround.md)

Installing the **full Noctalia desktop**: **Umbriel** (Noctalia's own Wayland compositor) + **Noctalia** shell + **Noctalia Greeter** + **Luciole** file manager, on an existing Arch Linux install. **No Plasma/KWin required** — the whole stack is from the Noctalia project.

> **Companion guide.** Pick ONE desktop path in the main guide's §9. This one is the all-Noctalia stack — compositor, shell, greeter and file manager all from the Noctalia project. The Noctalia shell side (config TOML, greeter options, KDE-app integration) is the same as the Niri path — see `Niri_Noctalia_v5.md` for those sections.

---

## 📖 Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [First Start & Configuration](#first-start--configuration)
4. [Noctalia on Umbriel](#noctalia-on-umbriel)
5. [Luciole (File Manager)](#luciole-file-manager)
6. [Login Manager](#login-manager)
7. [Keybinds & CLI](#keybinds--cli)
8. [Uninstalling](#uninstalling)
9. [Resources](#resources)

---

## Overview

| Component | Package | Source | Purpose |
|-----------|---------|--------|---------|
| **Umbriel** | `umbriel` | `extra` (official) | Wayland compositor — scrolling / dwindle / master / stacking layouts, tab groups, scratchpads, blur & shadows, HDR/VRR, built-in Xwayland |
| **Noctalia** | `noctalia` | `extra` (official) | Desktop shell (same as the Niri path) |
| **Noctalia Greeter** | `noctalia-greeter` | `extra` (official) | greetd greeter |
| **Luciole** | `luciole` | `extra` (official) | Native Wayland file manager + portal FileChooser backend |
| **xdg-desktop-portal-umbriel** | `xdg-desktop-portal-umbriel` | `extra` (official) | Portal backend (screen sharing, GlobalShortcuts, InputCapture) — pulled by `umbriel` |
| **Portal fallback** | `xdg-desktop-portal-gtk` | `extra` (official) | GTK fallback for portal interfaces without an Umbriel backend |

**What's different from the Niri + Noctalia path:** the shell is the same Noctalia v5 — only the compositor changes. Umbriel is configured in **TOML** (`~/.config/umbriel/config.toml`) instead of niri's KDL — window rules, layer rules, keybinds and blur live there. Umbriel ships its own Xwayland (no xwayland-satellite needed). Umbriel's scrolling layout is inspired by niri's.

**Pick ONE compositor** — Niri + Noctalia or Umbriel + Noctalia. Do not mix.

---

## Installation

```bash
# Compositor + shell + greeter + file manager
sudo pacman -S --noconfirm --needed umbriel noctalia noctalia-greeter luciole

# umbriel pulls xdg-desktop-portal-umbriel + xorg-xwayland automatically;
# add the portal base + GTK fallback for portal interfaces without an Umbriel backend
sudo pacman -S --noconfirm --needed xdg-desktop-portal xdg-desktop-portal-gtk
```

> `umbriel` depends on `xdg-desktop-portal-umbriel` + `xorg-xwayland` (built-in Xwayland is on by default). `luciole` pulls gvfs (trash/remote). Optional: `ffmpeg` for video thumbnails in Luciole.

**Session entry:** the package installs `/usr/share/wayland-sessions/umbriel.desktop` (launches `start-umbriel`) — any display manager lists it.

**Terminal:** the packaged default keybinds open **kitty** with `Mod+Return` — install it or rebind:

```bash
sudo pacman -S --noconfirm --needed kitty
```

---

## First Start & Configuration

From a TTY (or from the display manager): `start-umbriel`.

Copy the packaged starting config before making changes:

```bash
mkdir -p ~/.config/umbriel
cp /usr/share/umbriel/config.toml ~/.config/umbriel/config.toml

umbriel config validate        # check the config without a running session
```

Most changes apply on save (live reload). The packaged config already binds `Mod` → Noctalia launcher, `Mod+Return` → kitty, `Mod+Q` close, `Mod+O` overview.

---

## Noctalia on Umbriel

From the official [Umbriel compositor-settings page](https://docs.noctalia.dev/noctalia/compositor-settings/umbriel/) — add to `~/.config/umbriel/config.toml`:

### Autostart

```toml
[general]
autostart = ["noctalia"]
```

### Appearance + blur

```toml
[appearance]
prefer_no_csd = true
border_width = 2
corner_radius = 10

[appearance.blur]
enabled = true
optimized = true
passes = 2
radius = 3
noise = 0.02
brightness = 0.9
contrast = 0.9
saturation = 1.1
```

> Keep `[animation.layers]` disabled (the default) — Noctalia animates its own surfaces, and compositor layer animations on top of them cause visual glitches.

### Window rules

```toml
# Blur all windows
[[window_rule]]
blur = true
blur_optimized = true

# Float Noctalia's settings window
[[window_rule]]
match.app_id = "^dev.noctalia.Noctalia$"
default_floating = true
default_size = [1020, 900]
```

> `match.app_id` is an ECMAScript regex. Umbriel combines matching rules in file order — add these to your existing rules or a dedicated included file.

### Layer rules (blur for Noctalia surfaces)

```toml
[[layer_rule]]
match.namespace = "^noctalia-(bar-[^\"]+|notification|dock|panel|attached-panel|osd)$"
blur = true
blur_ignore_alpha = 0.6
blur_optimized = false
```

> Layer-surface blur is disabled by default in Umbriel. Inspect active namespaces with `umbriel layers`.

### Noctalia IPC keybinds

```toml
[keybinds]
"Mod+Space" = "spawn noctalia msg panel-toggle launcher"
"Mod+S" = "spawn noctalia msg panel-toggle control-center"
"Mod+Comma" = "spawn noctalia msg settings-toggle"
"Alt+Tab" = "spawn noctalia msg window-switcher hold"
"Alt+Shift+Tab" = "spawn noctalia msg window-switcher hold reverse"
"Mod+Shift+A" = "spawn noctalia msg screenshot-annotate"
"Mod+Ctrl+A" = "spawn noctalia msg annotate"

"XF86AudioRaiseVolume" = "spawn noctalia msg volume-up"
"XF86AudioLowerVolume" = "spawn noctalia msg volume-down"
"XF86AudioMute" = "spawn noctalia msg volume-mute"
"XF86MonBrightnessUp" = "spawn noctalia msg brightness-up"
"XF86MonBrightnessDown" = "spawn noctalia msg brightness-down"
```

> Merge these into your `[keybinds]` table (or add a `[include]` file). The packaged defaults already toggle the Noctalia launcher with `Mod` alone — the docs block adds the explicit `Mod+Space` launcher, control center, settings, window switcher and media keys.

### Window minimisation + switcher pointer

- Noctalia tracks Umbriel's **minimise state** in the taskbar, dock, window switcher and launcher window results — needs an Umbriel build that includes the `minimized`/`minimizable` window IPC fields (1.1.0 does).
- To make the window switcher move the pointer to the focused window: set `follows_focus = true` under `[input.cursor]`.

---

## Luciole (File Manager)

```bash
sudo pacman -S --noconfirm --needed luciole
luciole            # or from the app menu
```

- Settings: `Ctrl+,` or the menu; manual config: `~/.config/luciole/config.toml`.
- Views: grid, list, Miller columns, tabs, split view, previews (images/video/text/PDF), batch rename, Trash with Undo/Redo.
- **File picker:** Luciole provides the xdg-desktop-portal FileChooser. With `xdg-desktop-portal-umbriel` installed this is **already preferred** when Luciole is present (GTK fallback) — no extra config. On a session without that portal config, add to `~/.config/xdg-desktop-portal/portals.conf`:

```ini
[preferred]
org.freedesktop.impl.portal.FileChooser=luciole;gtk
```

- Trash / remote folders need `gvfs` (+ backends like `gvfs-smb`) — already pulled by the package.

---

## Login Manager

Same as the Niri path — `greetd` + `noctalia-greeter` (see `Niri_Noctalia_v5.md` § Login Manager for the full options):

```bash
sudo pacman -S --noconfirm --needed greetd noctalia-greeter

sudo tee /etc/greetd/config.toml <<'EOF'
[terminal]
vt = 1

[default_session]
command = "/usr/bin/noctalia-greeter-session"
user = "greeter"
EOF

sudo noctalia-greeter-apply-appearance --setup-system
sudo systemctl enable greetd
```

The greeter lists `umbriel.desktop` automatically (greetd reads `/usr/share/wayland-sessions/`). SDDM + pixie also works (see Niri guide § Option B).

> The Umbriel docs also describe a private login compositor (`umbriel --greeter /usr/bin/pollen-greeter`) — that needs the `pollen-greeter` package, which isn't packaged in Arch yet. Use the Noctalia Greeter for now.

---

## Keybinds & CLI

**Umbriel default keybinds** (packaged config — `Mod` = Super, or Alt when nested):

| Shortcut | Action |
|----------|--------|
| `Mod` | Toggle the Noctalia launcher |
| `Mod+Return` | Open kitty (change under `[keybinds]`) |
| `Mod+Q` | Close the focused window |
| `Mod+O` | Toggle the overview |
| `Mod+H/J/K/L` or arrows | Focus adjacent window |
| `Mod+Shift+arrows` | Move column left/right or window up/down |
| `Mod+R` / `Mod+F` | Cycle width / toggle fullscreen |
| `Mod+T` | Toggle floating for the focused window |
| `Mod+P` | Toggle pin for the focused window |
| `Mod+W` | Toggle tabs for the focused column |
| `Mod+1..9` / `Mod+Shift+1..9` | Switch workspace / move window to workspace and follow |
| `Alt+Tab` / `Alt+Shift+Tab` | Switch windows forward / backward |
| `Print` / `Shift+Print` / `Ctrl+Print` | Capture a region / all displays / focused window |
| `Mod+Escape` | Quit (asks for confirmation) |
| `Mod+Ctrl+L` | Lock the session (needs `pollen-greeter` — see note below) |

> **Lock screen:** Noctalia has its own lock (`noctalia msg session lock` — bind it in `[keybinds]`). Umbriel's default `Mod+Ctrl+L` expects `pollen-greeter`; either bind the Noctalia lock instead or install the locker.

**CLI:**

```bash
umbriel config validate      # validate the config
umbriel outputs              # list outputs
umbriel layers               # layer namespaces (useful for the Noctalia layer rule)
umbriel windows              # window list
umbriel lock                 # lock the session
```

Docs: <https://docs.noctalia.dev/umbriel/>

---

## Uninstalling

```bash
sudo pacman -Rns umbriel noctalia noctalia-greeter luciole
rm -rf ~/.config/umbriel ~/.config/noctalia ~/.config/luciole
```

---

## Resources

| Resource | Link |
|----------|------|
| Umbriel docs | <https://docs.noctalia.dev/umbriel/> |
| Noctalia on Umbriel (compositor settings) | <https://docs.noctalia.dev/noctalia/compositor-settings/umbriel/> |
| Luciole docs | <https://docs.noctalia.dev/luciole/> |
| Umbriel GitHub | <https://github.com/noctalia-dev/umbriel> |
| Luciole GitHub | <https://github.com/noctalia-dev/luciole> |
| xdg-desktop-portal-umbriel | <https://github.com/noctalia-dev/xdg-desktop-portal-umbriel> |
