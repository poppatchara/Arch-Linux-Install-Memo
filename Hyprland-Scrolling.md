# Hyprland + Noctalia / Caelestia — Native Scrolling 🪟🪽

> 🧭 **Nav:** [← Niri + Noctalia](Niri_Noctalia_v5.md) · [Index](README.md) · [Hyprland + Caelestia (Tiling) →](Hyprland-Tiling.md)

Installing Hyprland (scrolling-tiling Wayland compositor with native **Scrolling Layout**) with a desktop shell on an existing Arch Linux install. Two shell options are offered — pick **one**:

- **Noctalia** (default) — a native C++ desktop shell: bar, launcher, notifications, lock screen, idle, wallpaper, and clipboard all in one.
- **Caelestia** (secondary) — a Quickshell/QML-based shell with a fluid morphing UI, Material 3 theming, and dynamic wallpaper color extraction.

> **Prefer classic tiling?** There's a companion guide — `Hyprland-Tiling.md` — for native dwindle/master tiling with `hjkl` window management.
>
> **This guide targets Hyprland 0.57+ (Lua-only).** Lua config (`hyprland.lua`) arrived in 0.55; 0.56 deprecated the old hyprlang `hyprland.conf`, and **0.57 removed `.conf` support entirely** — `hyprland.lua` is the only config format. Check your version with `hyprctl version` before following any config examples.
>
> **Sources:** [Hyprland wiki](https://wiki.hypr.land/) (crawled 2026-08-11), [Noctalia repo](https://github.com/noctalia-dev/noctalia), [Caelestia shell](https://github.com/caelestia-dots/shell), [AUR `caelestia-shell`](https://aur.archlinux.org/packages/caelestia-shell), [SDDM](https://github.com/sddm/sddm).

---

## 📖 Table of Contents

1. [Overview](#overview)
2. [Package Stack — Lean But Feature-Rich](#package-stack--lean-but-feature-rich)
3. [Installation](#installation)
4. [Configuration (Lua)](#configuration-lua)
5. [ScrollOverview — Niri-Style Overview](#scrolloverview--niri-style-overview)
6. [HyprMod — GUI Settings](#hyprmod--gui-settings)
7. [Noctalia Shell Setup](#noctalia-shell-setup)
8. [Caelestia Shell Setup (secondary)](#caelestia-shell-setup-secondary)
9. [KDE Apps on Hyprland](#kde-apps-on-hyprland)
10. [SDDM Login Manager](#sddm-login-manager)
11. [XWayland](#xwayland)
12. [Cursor Themes](#cursor-themes)
13. [PCoIP Keyboard Passthrough](#pcoip-keyboard-passthrough)
14. [Troubleshooting](#troubleshooting)
15. [Uninstalling](#uninstalling)

---

## Overview

| Component | Package | Source | Purpose |
|-----------|---------|--------|---------|
| **Hyprland** | `hyprland` | `extra` (official) | Wayland compositor with native scrolling layout |
| **ScrollOverview** | `hyprland-scroll-overview` | plugin (hyprpm) | Niri-style overview: zoom out all workspaces, swipe gesture, ALT+Tab switcher |
| **Noctalia** *(default)* | `noctalia` | `extra` (official) | Desktop shell: bar, launcher, notifications, lock, idle, wallpaper, picker, dashboard, OSD, clipboard, night light |
| **Caelestia** *(secondary)* | `caelestia-shell` | AUR | Quickshell/QML shell: fluid morphing UI, Material 3, dynamic wallpaper colors |
| **SDDM** | `sddm` | `extra` (official) | Login manager (≥ 0.20.0 to avoid bug #1476) |
| **XDG Desktop Portal** | `xdg-desktop-portal-hyprland` | `extra` | Screen sharing / portal integration |
| **Polkit agent** | `hyprpolkitagent` | `extra` | GUI authentication dialogs |
| **XWayland** | `xorg-xwayland` | pulled by Hyprland | Legacy X11 app support (needed — keep enabled) |

**Why this stack:**
- **Pick one shell — Noctalia (default) or Caelestia (secondary).** Noctalia is a native C++ shell that replaces 6 separate tools (`hyprlock` / `hypridle` / `hyprpaper` / `hyprpicker` / `waybar` / `mako`). Caelestia is the Quickshell/QML alternative — see [Caelestia Shell Setup](#caelestia-shell-setup-secondary).
- **Scrolling layout is native** in Hyprland 0.55+ — the Niri-style infinitely-growing tape paradigm, no `hyprscroller` plugin.
- **ScrollOverview plugin adds the Niri-style overview** — zoom out to see all workspaces, trackpad swipe, and a visual ALT+Tab switcher (Hyprland has no built-in overview).
- **No `hyprsunset`** — blue light filtering not needed on this setup.

**Key differences from Niri + Noctalia:**
- Config is **Lua** (`~/.config/hypr/hyprland.lua`), not KDL/TOML
- Scrolling layout is **built into the compositor**, not a shell feature
- Noctalia is the same **native C++ v5 shell** as the Niri guide — only the compositor's config syntax differs (Hyprland = Lua, Niri = KDL)

---

## Package Stack — Lean But Feature-Rich

```
hyprland                      # compositor (official tagged release — NOT -git)
hyprland-scroll-overview      # overview plugin (via hyprpm — Niri-style overview)
noctalia                      # shell (extra — bar/launcher/notif/lock/idle/paper/picker/OSD/clipboard/nightlight)
kitty                         # terminal (GPU-accelerated — SUPER+T / SUPER+B binds)
grim slurp satty              # screenshots: capture + region select + native annotation
wl-clipboard                  # Wayland clipboard (screenshot copy)
hyprmod                       # GUI settings app (GTK4/libadwaita) — live tweak + profiles
dolphin                       # file manager (KDE — familiar, feature-rich)
xdg-utils                     # MIME type & default apps (xdg-open, xdg-mime)
gvfs-mtp                      # Android/phone file transfer (mount MTP in Dolphin)
plasma-integration kded       # KDE file dialogs + Qt platform theme (for Dolphin)
xdg-desktop-portal-hyprland   # screen share + portal
hyprpolkitagent               # polkit auth dialogs
sddm                          # login manager (>= 0.20.0)
pixie-sddm-git                # SDDM theme (AUR — Material Design 3 / Pixel UI)
```

**Caelestia shell path (ALTERNATIVE — secondary, replace `noctalia`):**

```
caelestia-shell               # shell (AUR — Quickshell/QML; pulls caelestia-cli + fish + libcava + deps)
walker elephant               # launcher + backend daemon (AUR — Wayland-native, GTK4/Rust)
```

**Deliberately NOT installed:** `hyprlock`, `hypridle`, `hyprpaper`, `hyprpicker`, `hyprsunset`, `waybar`, `mako`, `rofi`, `fuzzel`, `cliphist`, `wlsunset`, `swayidle`, `swaylock` — all provided by Noctalia. (The Caelestia path uses `walker` as its launcher instead of a built-in.)

> **Why official over AUR/git for Hyprland:** the wiki is explicit — *"heavily recommended you use what the distro packages for you, and not compiling manually or using `-git` packages."* Hyprland's ecosystem and dependencies are vast and intertwined; `-git` builds break with `.so` mismatches on every ABI-breaking dependency update (`hyprutils`, etc.).

---

## Installation

### 1. Install the compositor (official)

```bash
sudo pacman -S hyprland
```

This pulls `xorg-xwayland` (XWayland support), `aquamarine`, `hyprutils`, `hyprlang`, etc. automatically.

### 2. Install the ecosystem packages

```bash
sudo pacman -S xdg-desktop-portal-hyprland hyprpolkitagent sddm kitty
```

> **Why:** `xdg-desktop-portal-hyprland` (XDPH) enables screen sharing under Wayland (also required for DBus global shortcuts). `hyprpolkitagent` shows GUI auth dialogs (e.g. package managers). `sddm` is the login manager.

### 3. ScrollOverview plugin (install deps now, enable after login)

```bash
# Build dependencies only — the plugin itself is built from inside a running
# Hyprland session (hyprpm needs the live compositor; see the section below).
sudo pacman -S --noconfirm --needed cmake cpio pkg-config
```

> **Why split like this:** `hyprpm` (Hyprland's plugin manager) talks to the **running** compositor over its instance socket — it needs the `HYPRLAND_INSTANCE_SIGNATURE` environment variable that Hyprland only sets inside a launched session. From a bare TTY or SSH you'll get `HYPRLAND_INSTANCE_SIGNATURE was not set` and `failed to get the current hyprland version`. `g++`/`gcc`/`git` are already present via `base-devel` (installed with `yay` in §6.3 of the main guide); the three packages above are the remaining build tools. The actual `hyprpm add/update/enable` steps live in the [ScrollOverview](#scrolloverview--niri-style-overview) section — run them after your first login.

### 4. Install screenshot stack (native)

```bash
sudo pacman -S grim slurp satty wl-clipboard
```

> **Why:** `grim` captures the screen (Wayland-native, freedesktop), `slurp` selects a region, `satty` annotates (native GTK/Adwaita, OpenGL-accelerated, wlroots — Hyprland wiki's recommended annotation tool), `wl-clipboard` copies to the Wayland clipboard. No portal needed — this is the lean, native stack. (Flameshot works but is X11-first and relies on portal support on Wayland.)

### 5. Install Noctalia shell (official extra)

```bash
sudo pacman -S --noconfirm --needed noctalia
```

> **Noctalia v5 is stable** (5.x, official `extra` repo — no AUR needed). It's a **native C++** rewrite of the shell (not Quickshell/QML) — one package, no heavy Quickshell dependency tree. Binary is `noctalia` (in `$PATH`). If you still have the old AUR `noctalia-git` installed, remove it first (`yay -Rns noctalia-git`) — it `provides`/`conflicts` `noctalia`.

### 5b. Caelestia shell (ALTERNATIVE — secondary, instead of step 5)

Skip this step unless you chose the Caelestia path — do **not** install both shells.

```bash
yay -S caelestia-shell        # shell (AUR) — pulls caelestia-cli, fish, libcava, ddcutil, brightnessctl, aubio
yay -S walker elephant        # launcher (walker UI) + elephant backend daemon (AUR)
elephant service enable       # start the launcher backend with the graphical session
```

> **AUR policy — review the PKGBUILD first** (same checklist as above): `yay -S caelestia-shell --editmenu` or `yay -G caelestia-shell` before building. Caelestia is a **Quickshell/QML** shell (the Quickshell-based alternative to Noctalia's native C++ rewrite). The shell binary is `caelestia` — start it with `caelestia shell -d`, and configure it via `~/.config/caelestia/shell.json`. It depends on `caelestia-cli` (the `caelestia install`/`caelestia update` tool) which `yay` pulls in automatically.
>
> **Why Walker as the launcher:** Caelestia's built-in launcher is a simple app grid; Walker adds calculator, file browsing, clipboard history, symbol picker, command runner, and Arch package search in one fuzzy-search box. The `elephant` daemon supplies the data providers.

### 6. Install HyprMod (GUI settings app)

```bash
yay -S hyprmod
```

> **Why:** HyprMod is a native GTK4/libadwaita settings app for Hyprland — tweak any option with **live preview**, undo with Ctrl+Z, and save/share complete configs as **profiles**. It writes only to its own `hyprland-gui.conf`, never touching your main config. Requires Python 3.12+, GTK4, libadwaita (pulled automatically on Arch).

### 7. Install Dolphin (file manager)

```bash
sudo pacman -S dolphin xdg-utils gvfs-mtp plasma-integration kded
```

> **Why Dolphin:** familiar from the KDE/Niri setup — split view, tabs, terminal panel, search. `xdg-utils` makes "Open With" work (MIME + default apps), `gvfs-mtp` adds Android/phone transfer, `plasma-integration` + `kded` give KDE apps proper theming, file dialogs, trash support, and KIO network transparency. See [KDE Apps on Hyprland](#kde-apps-on-hyprland) below for the full integration setup.

### 8. Enable SDDM

```bash
sudo systemctl enable sddm --now
```

> **Why ≥ 0.20.0:** SDDM bug [#1476](https://github.com/sddm/sddm/issues/1476) causes 90-second shutdowns. Arch's `sddm` package is current (0.21+), so this is already satisfied — just don't downgrade.

### 9. Verify

```bash
hyprctl version
# expect: Hyprland X.Y.Z (tagged release, not git)
```

---

## Configuration (Lua)

Hyprland 0.55+ reads `~/.config/hypr/hyprland.lua` (not `.conf`). It hot-reloads **the moment you save**. Split config across files with `require()` — each file is a separate Lua scope, so an error in one file doesn't kill the others.

```
~/.config/hypr/
├── hyprland.lua          # main: hl.config + require all
├── keybinds.lua          # hl.bind() — scrolling binds included
├── rules.lua             # hl.window_rule + hl.workspace_rule
├── animations.lua        # hl.animation + hl.gesture
└── noctalia.lua          # shell autostart + launch/lock binds
```

### 4.1 Main config (`hyprland.lua`)

```lua
-- ~/.config/hypr/hyprland.lua
local mainMod = "SUPER"   -- the main mod key, used everywhere

require("keybinds")
require("rules")
require("animations")

-- Pick exactly one desktop-shell module:
-- require("noctalia")  -- default path
require("caelestia")    -- Caelestia secondary path

hl.config({
  general = {
    border_size = 2,
    gaps_in = 5,
    gaps_out = 10,
    layout = "scrolling",          -- native scrolling layout as the default
    ["col.active_border"] = "0xff89b4fa",
    ["col.inactive_border"] = "0xff45475a",
  },
  decoration = {
    rounding = 10,
    blur = { enabled = true, size = 8, passes = 3 },
    shadow = { enabled = true, range = 20 },
  },
  animations = {
    enabled = true,
  },
  input = {
    kb_layout = "us",
    follow_mouse = 1,
    touchpad = { natural_scroll = true },
  },
})

-- Custom curves/animations — 0.57 Lua API: hl.curve() + hl.animation()
-- (the old `bezier = { "name, x1, y1, x2, y2" }` / `animation = { "leaf, ..." }`
--  string arrays inside hl.config are silently ignored)
hl.curve("myBezier", { type = "bezier", points = { {0.05, 0.9}, {0.1, 1.0} } })
hl.animation({ leaf = "windows",    enabled = true, speed = 6, bezier = "myBezier" })
hl.animation({ leaf = "fade",       enabled = true, speed = 6, bezier = "default" })
hl.animation({ leaf = "workspaces", enabled = true, speed = 6, bezier = "myBezier" })

-- Scrolling layout (native, 0.55+)
hl.config({
  scrolling = {
    direction = "right",           -- new windows appear + scroll to the right
    column_width = 0.5,            -- default column width [0.1-1.0]
    follow_focus = 1,              -- 0/1/2 (int since 0.57) — 1: focus may move the tape, clicks always move it
    follow_min_visible = 0.4,      -- min visible fraction before following
    wrap_focus = true,             -- focus l/r wraps at the ends
    wrap_swapcol = true,
    fullscreen_on_one_column = true,
  },
})
```

> **Scrolling layout explained:** windows live on an infinitely growing tape (Niri-style). `direction` controls where new windows appear and which way the layout scrolls. **`follow_focus` changed from bool to int in 0.57** — `0` = focus never moves the tape, `1` = focus may move the tape + clicks always move it, `2` = focus may move the tape only. `follow_min_visible` only applies to soft input.

### 4.2 Keybinds (`keybinds.lua`)

> **Niri-style:** these binds mirror the Niri muscle memory — `SUPER+T` terminal, `SUPER+Space` launcher, `SUPER+H/J/K/L` + arrows for column/window focus, `SUPER+Home/End` first/last column, `SUPER+Ctrl+H/L` move column, `SUPER+F`/`SUPER+Shift+F` maximize/fullscreen, `SUPER+C` center, `SUPER+E` file manager, `SUPER+Tab` overview, `SUPER+U/I` + `SUPER+Shift+scroll` workspace navigation, `SUPER+scroll` column focus, `SUPER+Shift+S` region screenshot, `Super+Alt+L` lock, `SUPER+Shift+E` logout.

```lua
-- ~/.config/hypr/keybinds.lua
local mainMod = "SUPER"

--  Launch (Niri: Mod+T terminal, Mod+Space launcher)
hl.bind(mainMod .. " + T", hl.dsp.exec_cmd("kitty"))             -- terminal
hl.bind(mainMod .. " + Space", hl.dsp.exec_cmd("noctalia msg panel-toggle launcher"))  -- launcher
hl.bind(mainMod .. " + B", hl.dsp.exec_cmd("kitty -e nvim"))     -- editor

--  Window management (Niri: Mod+Q close, Mod+V float)
hl.bind(mainMod .. " + Q", hl.dsp.window.close())                    -- close window
hl.bind(mainMod .. " + V", hl.dsp.window.float({ action = "toggle" }))  -- toggle floating

--  Mouse drag (bindm): SUPER+drag move, SUPER+right-drag resize
hl.bind("SUPER + mouse:272", hl.dsp.window.drag(), { mouse = true })    -- SUPER + LMB drag: move window
hl.bind("SUPER + mouse:273", hl.dsp.window.resize(), { mouse = true })  -- SUPER + RMB drag: resize window

--  Scrolling layout: focus columns (Niri: Mod+H/L/Home/End, arrows)
hl.bind(mainMod .. " + H", hl.dsp.layout("focus l"))
hl.bind(mainMod .. " + L", hl.dsp.layout("focus r"))
hl.bind(mainMod .. " + Left", hl.dsp.layout("focus l"))
hl.bind(mainMod .. " + Right", hl.dsp.layout("focus r"))
hl.bind(mainMod .. " + Home", hl.dsp.layout("fit tobeg"))          -- first column
hl.bind(mainMod .. " + End", hl.dsp.layout("fit toend"))           -- last column

--  Scrolling layout: focus window up/down within column (Niri: Mod+J/K, arrows)
hl.bind(mainMod .. " + J", hl.dsp.focus({ direction = "d" }))
hl.bind(mainMod .. " + K", hl.dsp.focus({ direction = "u" }))
hl.bind(mainMod .. " + Down", hl.dsp.focus({ direction = "d" }))
hl.bind(mainMod .. " + Up", hl.dsp.focus({ direction = "u" }))

--  Scrolling layout: move column l/r (Niri: Mod+Ctrl+H/L = move-column)
hl.bind(mainMod .. " + CTRL + H", hl.dsp.layout("swapcol l"))
hl.bind(mainMod .. " + CTRL + L", hl.dsp.layout("swapcol r"))
hl.bind(mainMod .. " + CTRL + Left", hl.dsp.layout("swapcol l"))
hl.bind(mainMod .. " + CTRL + Right", hl.dsp.layout("swapcol r"))

--  Scrolling layout: scroll tape
hl.bind(mainMod .. " + period", hl.dsp.layout("move +col"))        -- scroll right by column
hl.bind(mainMod .. " + comma", hl.dsp.layout("move -col"))         -- scroll left by column

-- Mouse wheel: SUPER scroll focuses columns; SUPER+SHIFT scroll switches workspace
hl.bind("SUPER + mouse_down", hl.dsp.layout("focus r"))                -- scroll down → next column
hl.bind("SUPER + mouse_up", hl.dsp.layout("focus l"))                  -- scroll up → prev column
hl.bind("SUPER + SHIFT + mouse_down", hl.dsp.focus({ workspace = "+1" }))   -- shift+scroll down → next workspace
hl.bind("SUPER + SHIFT + mouse_up", hl.dsp.focus({ workspace = "-1" }))     -- shift+scroll up → prev workspace

--  Scrolling layout: column width + fit (Niri: Mod+R preset, Mod+F maximize, Mod+Shift+F fullscreen, Mod+C center)
hl.bind(mainMod .. " + R", hl.dsp.layout("colresize +conf"))       -- cycle width presets
hl.bind(mainMod .. " + F", hl.dsp.layout("fit expand"))            -- maximize window to free space
hl.bind(mainMod .. " + SHIFT + F", hl.dsp.window.fullscreen({ action = "toggle", layout_aware = true }))  -- fullscreen
hl.bind(mainMod .. " + C", hl.dsp.layout("fit_into_view"))         -- center/fit active column into view

--  Workspaces
hl.bind(mainMod .. " + Tab", function()
  hl.plugin.scrolloverview.overview("toggle all")   -- Niri-style overview
end)
for i = 1, 9 do
  hl.bind(mainMod .. " + " .. i, hl.dsp.focus({ workspace = i }))
  hl.bind(mainMod .. " + SHIFT + " .. i, hl.dsp.window.move({ workspace = i }))
end
hl.bind(mainMod .. " + E", hl.dsp.exec_cmd("dolphin"))             -- file manager (Niri: Mod+E)
hl.bind(mainMod .. " + N", hl.dsp.focus({ workspace = "e+1" }))                -- next empty workspace
hl.bind(mainMod .. " + U", hl.dsp.focus({ workspace = "+1" }))                 -- next workspace (Niri: focus-workspace-down)
hl.bind(mainMod .. " + I", hl.dsp.focus({ workspace = "-1" }))                 -- prev workspace (Niri: focus-workspace-up)
hl.bind(mainMod .. " + SHIFT + U", hl.dsp.window.move({ workspace = "+1" }))   -- move window to next workspace
hl.bind(mainMod .. " + SHIFT + I", hl.dsp.window.move({ workspace = "-1" }))   -- move window to prev workspace

--  Screenshots (Niri: Print full, Mod+Shift+S region)
hl.bind("Print", hl.dsp.exec_cmd('grim - | satty -f -'))                      -- fullscreen → annotate
hl.bind(mainMod .. " + SHIFT + S", hl.dsp.exec_cmd('grim -g "$(slurp)" - | satty -f -'))  -- region → annotate
hl.bind("CTRL + Print", hl.dsp.exec_cmd('grim -g "$(slurp -d)" - | wl-copy'))  -- screen → clipboard

--  System (Niri: Super+Alt+L lock, Mod+Shift+E logout)
hl.bind(mainMod .. " + ALT + L", hl.dsp.exec_cmd("noctalia msg session lock"))  -- lock (Noctalia)
hl.bind(mainMod .. " + SHIFT + E", hl.dsp.exit())    -- logout / relaunch session
hl.bind(mainMod .. " + X", hl.dsp.exec_cmd("shutdown now"))                     -- power off
```

> **Why `layout_aware = true` on fullscreen:** on scrolling workspaces this lets you **scroll away from a fullscreen window without unfullscreening it** (layout-handled fullscreen).
>
> **Keybind callbacks must not block** — the compositor event loop runs them. Use `hl.dsp.exec_cmd(...)` for anything external; don't call `wl-paste`/`io.popen`/network I/O inside a bind function (a hung bind freezes the whole desktop).

#### Niri → Hyprland shortcut map

These binds mirror Niri muscle memory (verified against a real Niri config). `SUPER` = Niri's `Mod`.

| Action | Niri | Hyprland (this guide) |
|--------|------|----------------------|
| Terminal | `Mod+T` | `SUPER+T` |
| Launcher | `Mod+Space` / `Mod+D` | `SUPER+Space` (Noctalia) |
| Close window | `Mod+Q` | `SUPER+Q` |
| Toggle floating | `Mod+V` | `SUPER+V` |
| File manager | `Mod+E` | `SUPER+E` (Dolphin) |
| Focus column L/R | `Mod+H/L` + arrows | `SUPER+H/L` + arrows |
| Focus window U/D | `Mod+J/K` + arrows | `SUPER+J/K` + arrows |
| First/last column | `Mod+Home/End` | `SUPER+Home/End` |
| Move column L/R | `Mod+Ctrl+H/L` | `SUPER+Ctrl+H/L` (swapcol) |
| Scroll column focus | `Mod+WheelScroll*` | `SUPER+mouse_up/down` |
| Scroll workspace | `Mod+Shift+WheelScroll*` | `SUPER+SHIFT+mouse_up/down` |
| Column width presets | `Mod+R` / `Mod+Shift+R` | `SUPER+R` (forward) |
| Maximize | `Mod+F` | `SUPER+F` (`fit expand`) |
| Fullscreen | `Mod+Shift+F` | `SUPER+Shift+F` |
| Center column | `Mod+C` | `SUPER+C` (`fit_into_view`) |
| Overview | `Mod+Tab` / `Mod+O` | `SUPER+Tab` (ScrollOverview) |
| Workspace 1-9 | `Mod+1..9` | `SUPER+1..9` |
| Move window to ws | `Mod+Ctrl+1..9` | `SUPER+SHIFT+1..9` |
| Focus ws up/down | `Mod+U/I` | `SUPER+U/I` |
| Move to ws up/down | `Mod+Shift+U/I` | `SUPER+SHIFT+U/I` |
| Screenshot full | `Print` | `Print` (grim + satty) |
| Screenshot region | `Mod+Shift+S` | `SUPER+Shift+S` |
| Lock | `Super+Alt+L` | `SUPER+Alt+L` (Noctalia) |
| Logout | `Mod+Shift+E` | `SUPER+Shift+E` |

**Not mapped (Hyprland scrolling has no direct equivalent):** monitor navigation (`Mod+Shift+arrows`), move column to monitor (`Mod+Shift+Ctrl+arrows`), column width ±10% (`Mod+Minus/Equal`), window height ±10%, tabbed display (`Mod+W`), power-off monitors (`Mod+Shift+P`), consume/expel window (`Mod+Comma/Period`). Scroll tape moves are still on `SUPER+period/comma`.

### 4.3 Rules (`rules.lua`)

```lua
-- ~/.config/hypr/rules.lua
-- Per-app scrolling column width
hl.window_rule({ name = "kitty_starting_width", match = { class = "kitty" }, scrolling_width = 0.5 })

-- Float certain dialogs
hl.window_rule({ match = { class = "pavucontrol" }, float = true })
hl.window_rule({ match = { title = "^(Open File)" }, float = true })

-- Per-workspace scrolling direction (e.g. workspace 2 grows downward)
hl.workspace_rule({ workspace = "2", layout_opts = { direction = "down" } })

-- Monitor setup (adjust to your hardware)
hl.monitor({ output = "DP-1", mode = "2560x1440@144", position = "0x0", scale = 1 })
hl.monitor({ output = "eDP-1", mode = "1920x1080@60", position = "2560x0", scale = 1 })
```

> **Window rules match by** `class`, `title`, `name`, or more (see wiki). Monitor names are `DP-*`, `eDP-*`, `HDMI-A-*` — run `hyprctl monitors` to list yours.

### 4.4 Animations & gestures (`animations.lua`)

```lua
-- ~/.config/hypr/animations.lua
hl.config({ animations = { enabled = true } })

-- Curves + animations are the 0.57 Lua API (string arrays inside hl.config are ignored)
hl.curve("myBezier", { type = "bezier", points = { {0.05, 0.9}, {0.1, 1.0} } })
hl.curve("linear",   { type = "bezier", points = { {0, 0}, {1, 1} } })

hl.animation({ leaf = "windows",    enabled = true, speed = 6, bezier = "myBezier" })
hl.animation({ leaf = "windowsOut", enabled = true, speed = 6, bezier = "default", style = "popin 80%" })
hl.animation({ leaf = "fade",       enabled = true, speed = 6, bezier = "default" })
hl.animation({ leaf = "workspaces", enabled = true, speed = 6, bezier = "myBezier" })
hl.animation({ leaf = "border",     enabled = true, speed = 8, bezier = "default" })

-- Touchpad 3-finger swipe between workspaces (Lua gesture API)
hl.gesture({ fingers = 3, direction = "horizontal", action = "workspace" })
```

> **Why gesture config exists:** touchpad swipe between workspaces feels natural on a scrolling layout — set `hl.gesture({ fingers = 3, direction = "horizontal", action = "workspace" })` and swipe horizontally to move between columns/workspaces.

### 4.5 Noctalia integration (`noctalia.lua`)

First, enable the **polkit authentication agent** — a user service that shows GUI auth dialogs (e.g. package manager prompts, system settings). It starts automatically with the Hyprland graphical session:

```bash
systemctl --user enable --now hyprpolkitagent
```

> **Why:** `hyprpolkitagent` ships a systemd user unit (`/usr/lib/systemd/user/hyprpolkitagent.service`, `WantedBy=graphical-session.target`) but it is **disabled by default** — without enabling it, apps that need root privileges have no GUI auth dialog (the Hyprland welcome screen flags it as "Authentication agent missing"). The binary lives at `/usr/lib/hyprpolkitagent/hyprpolkitagent`, not in `$PATH`.

```lua
-- ~/.config/hypr/noctalia.lua
-- Autostart the Noctalia shell (daemon)
hl.on("hyprland.start", function()
  hl.exec_cmd("noctalia")
end)
```

> **IPC is via `noctalia msg` (socket), not DBus GlobalShortcuts.** The shell runs as the `noctalia` process; keybinds send commands to the running instance with `noctalia msg <command>`. The launcher/lock binds in keybinds.lua already use these (`SUPER+Space` → `noctalia msg panel-toggle launcher`, `SUPER+Alt+L` → `noctalia msg session lock`). Other useful commands:
>
> ```bash
> noctalia msg panel-toggle launcher      # app search / calculator / emoji
> noctalia msg panel-toggle control-center
> noctalia msg settings-toggle            # GUI settings editor
> noctalia msg session lock          # lock screen
> noctalia msg volume-up / -down / -mute  # audio OSD
> noctalia msg brightness-up / -down      # brightness OSD
> ```
>
> Run `noctalia msg` (with no command) to see the full list on your install.

---

## ScrollOverview — Niri-Style Overview

[ScrollOverview](https://github.com/yayuuu/hyprland-scroll-overview) adds what Hyprland lacks out of the box: a **Niri-style overview** — zoom out to see all workspaces at once, like macOS Mission Control. It also provides a trackpad swipe gesture and a visual ALT+Tab switcher.

### Install & enable (inside a running Hyprland session)

> ⚠️ **Run these from a terminal *inside* Hyprland — not SSH or a bare TTY.** `hyprpm` needs the live compositor (the `HYPRLAND_INSTANCE_SIGNATURE` env var). Build deps (`cmake`, `cpio`, `pkg-config`) were installed in [§3](#3-scrolloverview-plugin-install-deps-now-enable-after-login) of the Installation section.

```bash
# Add the plugin repository, build it, and enable it
hyprpm add https://github.com/yayuuu/hyprland-scroll-overview.git
hyprpm update
hyprpm enable scrolloverview
```

> **Why:** Hyprland has no built-in overview (unlike Niri's `Mod+R`). ScrollOverview adds the Niri-style zoomed-out overview of all workspaces, a trackpad swipe gesture, and a visual ALT+Tab switcher. `hyprpm` is Hyprland's bundled plugin manager. If you run a git build of Hyprland, add the `new-release` branch instead: `hyprpm add https://github.com/yayuuu/hyprland-scroll-overview.git origin/new-release`.

### 5.1 Basic configuration

```lua
-- ~/.config/hypr/hyprland.lua
hl.config({
  plugin = {
    scrolloverview = {
      gesture_distance = 300,  -- how far is the "max" for the gesture
      scale = 0.5,             -- overview scale [0.1-0.9]
      workspace_gap = 100,     -- gap between workspace cards, px
      layout = "vertical",     -- vertical or horizontal
      wallpaper = 2,           -- 0: global only, 1: per-workspace only, 2: both
      blur = true,             -- blur the main overview wallpaper only
      shadow = {
        enabled = true,
        range = 50,
      },
    },
  },
})

-- Toggle overview on all monitors with SUPER+Tab
hl.bind("SUPER + Tab", function()
  hl.plugin.scrolloverview.overview("toggle all")
end)
```

### 5.2 Keybind submap (custom overview navigation)

Defining a `scrolloverview` submap replaces the built-in keyboard navigation while the overview is open. The submap activates automatically when the overview opens:

```lua
hl.define_submap("scrolloverview", function()
  hl.bind("left",   hl.plugin.scrolloverview.navigate("left"))
  hl.bind("right",  hl.plugin.scrolloverview.navigate("right"))
  hl.bind("up",     hl.plugin.scrolloverview.navigate("up"))
  hl.bind("down",   hl.plugin.scrolloverview.navigate("down"))
  hl.bind("return", hl.plugin.scrolloverview.overview("select"))
  hl.bind("escape", hl.plugin.scrolloverview.overview("off"))
end)
```

> **Note:** while the submap is active, regular Hyprland binds are not handled by default — add `{ submap_universal = true }` to any bind that must keep working (e.g. `ALT + 1..0` workspace switching).

### 5.3 Trackpad gestures

```lua
-- 3-finger vertical swipe opens/closes the overview
hl.plugin.scrolloverview.gesture({ fingers = 3, direction = "vertical" })
-- 4-finger swipe with SUPER held, stronger scale
hl.plugin.scrolloverview.gesture({ fingers = 4, direction = "vertical", mod = "SUPER", scale = 1.5 })
```

### 5.4 Dispatchers (IPC)

All actions work from Lua or via `hyprctl dispatch` — useful for scripts, bars, launchers:

```bash
hyprctl dispatch 'hl.plugin.scrolloverview.overview("toggle")'
hyprctl dispatch 'hl.plugin.scrolloverview.navigate("left")'
hyprctl dispatch 'hl.plugin.scrolloverview.window("close")'
```

Available dispatchers: `overview` (`toggle/select/open/close/off`, with optional `all` or monitor name), `navigate` (`left/right/up/down`), `window` (`select`/`close`).

### 5.5 ALT+Tab visual switcher

ScrollOverview can act as a visual ALT+Tab — opens a compact horizontal overview and advances to the next column. The full recipe lives in the plugin's [`ALT-Tab-overview.md`](https://github.com/yayuuu/hyprland-scroll-overview/blob/new-release/docs/wiki/ALT-Tab-overview.md) — it's a Lua module (~60 lines) that tracks selection state and wraps to the first column. Summary: create `~/.config/hypr/scripts/alttab.lua` with `M.next()`, then bind:

```lua
hl.bind("ALT + Tab", function()
  hl.plugin.scrolloverview.overview("open")
  require("scripts.alttab").next()
end)
```

> **Why this plugin and not `hyprscroller`:** the scrolling **layout** is already native in 0.55+ — ScrollOverview only fills the *overview* gap (zoom-out, swipe, ALT+Tab). It's the missing piece that makes Hyprland feel like Niri.

#### Optional: snappy-switcher (richer thumbnails)

The built-in ALT+Tab shows the workspace tape. If you want **big per-window thumbnails with context grouping**, add [snappy-switcher](https://github.com/OpalAayan/snappy-switcher) — pure C, Wayland layer shell, zero Electron/GTK deps:

```bash
yay -S snappy-switcher
```

Autostart the daemon and bind ALT+Tab:

```lua
hl.exec_cmd("snappy-switcher --daemon")
hl.bind("ALT + Tab", hl.dsp.exec_cmd("snappy-switcher next --mod alt"))
```

Features: context grouping, 15 themes, dismiss-on-release, MRU ordering, `--workspace` mode.

> **Default choice:** ScrollOverview ALT+Tab (§5.5) — no extra package, same visual language as the overview. Install snappy-switcher only if you want richer thumbnails; it **replaces** the ALT+Tab bind, so remove the ScrollOverview alttab module (or rebind it) to avoid conflicts. Also avoid snappy's `--workspace` mode on `SUPER+Tab` — that collides with the overview toggle.

---

## HyprMod — GUI Settings

[HyprMod](https://github.com/BlueManCZ/hyprmod) is a native GTK4/libadwaita settings app for Hyprland. It edits your running compositor **live** — tweak any option, see it change instantly, undo with Ctrl+Z, and save/share complete configurations as `.conf` profiles.

### What it manages

- **General / decoration / animation** options with live preview
- **Bezier curve editor** — control points + live animation preview
- **Monitor layout editor** — multi-monitor preview, VRR, 10-bit, HDR controls with safe defaults
- **Keybind editor** — interactive key capture, incl. mouse-drag (`bindm`) binds
- **Window / layer / workspace rules** editors with live preview
- **Autostart** (`exec` / `exec-once`) and environment variables
- **Lua config support** — migrate and edit `hyprland.lua` (0.55+) directly
- **Pending Changes page** — review every unsaved edit before saving
- **Config DNA** — a unique visual fingerprint per profile

> **Why it's safe:** HyprMod writes only to its own managed file — `hyprland-gui.lua` in Lua mode (Hyprland 0.55+), `hyprland-gui.conf` in hyprlang mode — never touching your main `hyprland.lua`. Profiles are plain `.conf` files you can save, name, and share.

> **First-run wiring:** on first launch HyprMod auto-generates `~/.config/hypr/hyprland-gui.lua` and appends `require("hyprland-gui")` to the end of `hyprland.lua` (or `source = ~/.config/hypr/hyprland-gui.conf` in hyprlang mode). Do **not** hand-edit that line — HyprMod owns it. If you wiped `hyprland.lua` after installing HyprMod, just relaunch HyprMod once and it will re-inject the `require`.

### CLI — switch profiles from a keybind

```bash
hyprmod profile list            # show saved profiles (active marked with *)
hyprmod profile apply Gaming    # switch to a profile by name (case-insensitive)
hyprmod profile next            # cycle to the next profile (alphabetical, wraps)
hyprmod profile previous        # cycle to the previous one
```

Bind it to a key:

```lua
-- ~/.config/hypr/keybinds.lua
hl.bind(mainMod .. " + M", hl.dsp.exec_cmd("hyprmod"))   -- open settings GUI
```

> **Why the GUI only:** HyprMod is a settings tool — tweak options with live preview, save/share profiles. It is **not** used for runtime layout switching (layout stays fixed per workspace via `hl.workspace_rule`).

---

## Noctalia Shell Setup

[Noctalia](https://github.com/noctalia-dev/noctalia) v5 is a **native C++** desktop shell (bar, launcher, control center, notifications, lock screen, idle, wallpaper, OSD, clipboard, night light) — no Quickshell/QML dependency. Config is TOML under `[shell]`, with a **GUI settings editor** as the primary way to tweak it. After installation:

1. **Start it once from the config** — the `hl.on("hyprland.start")` hook above (`noctalia.lua`) autostarts the daemon on session start.
2. **Manual start / debug:** run `noctalia` in a terminal — it starts the daemon in the foreground; errors print to stdout.
3. **IPC via CLI** — all shell functions are scriptable with `noctalia msg`:

```bash
noctalia msg panel-toggle launcher         # app search / calculator / emoji
noctalia msg panel-toggle control-center
noctalia msg settings-toggle               # GUI settings editor
noctalia msg session lock                   # lock screen
noctalia msg volume-up / -down / -mute     # audio OSD
noctalia msg brightness-up / -down         # brightness OSD
noctalia msg                               # list all IPC commands
```

> **What IPC is:** IPC = *Inter-Process Communication*. `noctalia msg <command>` sends commands over a socket to the **already-running daemon process** — it does not start a new instance. This is how keybinds drive the shell: `hl.dsp.exec_cmd("noctalia msg session lock")` tells the running daemon to lock the screen.

4. **Keybinds** — the launcher/lock binds in keybinds.lua (§4.2) already use the `noctalia msg` forms above. No DBus GlobalShortcuts wiring is needed (unlike the Quickshell-based Caelestia path — see the next section).

> **Customization:** the primary interface is the **GUI settings editor** (`noctalia msg settings-toggle`). Manual overrides live in `~/.config/noctalia/config.toml`. Do **not** edit files installed by the AUR package — override via the config file or GUI only.

### Live wallpapers (optional)

Noctalia ships a **built-in wallpaper engine** (static images, set via the GUI settings editor or the config file). For **animated** wallpapers, use **mpvpaper** — a video wallpaper daemon for wlroots compositors:

```bash
# Install
yay -S mpvpaper

# Download a live wallpaper (e.g. from motionbgs.com — pages expose the .mp4 directly)
curl -L -o ~/Videos/twilight-at-mount-fuji.mp4 \
  https://motionbgs.com/media/9962/twilight-at-mount-fuji.960x540.mp4

# Play it fullscreen, looping (HDMI-A-1 = your monitor)
mpvpaper -o "loop" HDMI-A-1 ~/Videos/twilight-at-mount-fuji.mp4

# Stop
pkill mpvpaper
```

**Autostart with Hyprland:**

```lua
-- ~/.config/hypr/hyprland.lua
hl.exec_cmd("mpvpaper -o 'loop' HDMI-A-1 ~/Videos/twilight-at-mount-fuji.mp4")
```

> **⚠️ Conflict with Noctalia:** both Noctalia's wallpaper engine and mpvpaper draw on the same layer-shell background layer — running both at once stacks/overlaps them. To use live wallpapers, **clear Noctalia's wallpaper first** via the settings editor (`noctalia msg settings-toggle` → set no static wallpaper) so mpvpaper owns the background. Re-enable Noctalia's wallpaper when you stop mpvpaper.
>
> **Performance note:** video wallpapers use a hardware-accelerated mpv context but still cost GPU/VRAM — expect a few percent GPU load while running. The `960x540` MotionBGs preview is lighter than the full-res version.

---

## Caelestia Shell Setup (secondary)

<details>
<summary>Caelestia Shell Setup (secondary, Quickshell) — click to expand</summary>

> **Alternative path — only if you chose Caelestia over Noctalia.** Skip this entire section otherwise.

[Caelestia](https://github.com/caelestia-dots/shell) is a **Quickshell/QML** desktop shell — the fluid-morphing, Material-3-styled alternative to Noctalia's native C++ rewrite. Config lives at `~/.config/caelestia/shell.json` (create it if absent; omitted options fall back to defaults).

> **Hyprland 0.57 compat:** Caelestia **v2.6.0+** supports Hyprland 0.57 (released 2026-12-13). The Caelestia dots are now **Lua** — `~/.config/caelestia/hypr-vars.lua` + `hypr-user.lua`; old `.conf` dot files must be converted, and you never edit `~/.config/hypr/` directly. Install/update via `caelestia-cli` (`caelestia install` / `caelestia update`) — the legacy `install.fish` is gone. The AUR `caelestia-shell` package depends on **`quickshell-git`** (the tagged quickshell release won't load Caelestia).

### First start

```bash
caelestia shell -d        # run in the foreground (debugging)
qs -c caelestia           # or: launch via quickshell directly
```

Autostart it from the Hyprland config the same way Noctalia is (§4.5): an `hl.exec_cmd("caelestia shell -d")` in the `hyprland.start` hook.

### Launcher — Walker

Caelestia ships its own simple app-grid launcher, but this setup uses [Walker](https://github.com/abenz1267/walker) (with the `elephant` backend daemon) on `SUPER+Space` for a richer fuzzy-search box — calculator (`=`), file browser (`/`), command runner (`>`), clipboard history (`:`), symbol picker (`.`), Arch package search, and more.

```bash
# ~/.config/hypr/keybinds.lua
hl.bind(mainMod .. " + Space", hl.dsp.exec_cmd("walker"))
```

### Shortcuts

Caelestia registers its actions through the **GlobalShortcuts portal** (XDPH). Bind Hyprland keys to them with `hl.dsp.global`:

```lua
hl.bind(mainMod .. " + ALT + L", hl.dsp.global("caelestia:lock"))
hl.bind(mainMod .. " + ALT + P", hl.dsp.global("caelestia:picker"))
```

> **Verify the action names first:** run `hyprctl globalshortcuts` after launching the shell once — the exact `app:action` strings differ between versions. The examples above are from the upstream repo, not verified on a live install.

### Troubleshooting (Caelestia)

- **Shell won't start** — run `caelestia shell -d` and read the error. Quickshell must be the **git** version (`quickshell-git`); the tagged release fails to load Caelestia.
- **Missing fonts** — Caelestia needs `material-symbols` icons plus a Nerd Font (e.g. `ttf-caskaydia-cove-nerd`).
- **Customizing** — do **not** edit files installed by the AUR package; clone the repo into `~/.config/quickshell/caelestia` for local tweaks (see the [manual installation](https://github.com/caelestia-dots/shell#manual-installation) section upstream).

</details>

---

## KDE Apps on Hyprland

KDE apps (Dolphin, Kate, Okular) run fine standalone, but they need background services for full functionality — file dialogs, theme consistency, trash support, network transparency.

### Required Services

```bash
sudo pacman -S plasma-integration kded
```

| Package | Provides | What breaks without it |
|---------|----------|----------------------|
| `plasma-integration` | Qt Platform Theme | KDE apps use ugly fallback theme, wrong fonts & colors |
| `kded` | KDE Daemon (`kded6`) | KDE file dialogs fail, mime types wrong, no trash support, `kioclient` broken |

### Autostart KDE Daemon

Add to `~/.config/hypr/keybinds.lua` (or your autostart file):

```lua
hl.exec_cmd("kded6")   -- KDE daemon (file dialogs, trash, KIO)
```

> **Plasma 5 → 6:** Use `kded6` for Plasma 6 (Arch default). For older Plasma 5 systems: `kded5`.

### What KDE Apps Gain

| Feature | Without Services | With `plasma-integration` + `kded6` |
|---------|-----------------|--------------------------------------|
| **Theme** | Qt fallback (ugly) | Breeze theme, colors, fonts |
| **File Dialogs** | GTK fallback or broken | Native KDE file picker |
| **Trash** | Delete only (no restore) | Trash support with restore |
| **Network** | Some KIO fails | Full KIO (sftp, fish, smb) |
| **Mime types** | Generic icons | Proper file type icons |
| **KWallet** | May prompt endlessly | Integrated password storage |

### Secret Storage

KDE apps (Dolphin network passwords, KDE Connect) need KWallet. GTK apps (VS Code, Chromium, Firefox) use `libsecret` → the Secret Service DBus API. **KWallet alone covers both** — it ships a Secret Service interface, so GTK apps can use it as their provider. No GNOME Keyring needed (lean):

```bash
sudo pacman -S kwallet kwalletmanager kwallet-pam libsecret
```

> **Enable the Secret Service interface:** open KWallet settings (System Settings → KDE Wallet) and check **"Enable the KWallet Secret Service interface"** — otherwise GTK apps can't see the wallet. (GNOME Keyring is only needed for `gnome-online-accounts` or if you want a separate secret store.)

> **SDDM PAM stack — build it complete, not just the hooks.** On Arch the `sddm` package does **not** ship a ready-made `/etc/pam.d/sddm` with the kwallet/keyring hooks — you must write the **full** stack. Writing only the two `optional` hook lines yields a broken file missing `auth include system-auth`, so **every login fails** with "Authentication failure" / "gkr-pam: no password is available". If `/etc/pam.d/sddm` already exists (from a prior plasma/sddm install), append the optional hook lines instead. Note: Arch's `kwallet-pam` (even on Plasma 6) ships `pam_kwallet5.so` — there is no `pam_kwallet6.so`.
>
> ```bash
> if [ -f /etc/pam.d/sddm ] && ! grep -q 'system-auth' /etc/pam.d/sddm; then
>   echo "NOTE: existing /etc/pam.d/sddm lacks system-auth include — check it"
> fi
> sudo tee /etc/pam.d/sddm <<'EOF'
> auth        include     system-auth
> auth        optional    pam_gnome_keyring.so
>
> account     include     system-auth
>
> password    include     system-auth
>
> session     include     system-auth
> session     optional    pam_gnome_keyring.so auto_start
> session     optional    pam_kwallet5.so auto_start kwalletd=/usr/bin/ksecretd
> EOF
> ```
>
> KWallet auto-unlock: wallet password = login password, blowfish encryption, wallet name = `kdewallet`. (`ksecretd` is the correct kwalletd path on Plasma 6 — do not use `kwalletd5`.)

### Dolphin "Open With" Blank Popup Fix

The most common issue: Dolphin shows an empty "Choose Application" dialog when opening files. This happens because KDE 6 renamed `applications.menu` to `plasma-applications.menu`, and `kbuildsycoca6` can't find it without `XDG_MENU_PREFIX=plasma-`.

**Root cause:** `kbuildsycoca6` — the KDE system configuration cache — is what populates Dolphin's "Open With" list. Without the menu file, it builds an empty database. The `plasma-applications.menu` file ships with `plasma-workspace` and lives at `/etc/xdg/menus/`.

**The fix requires three things:**

1. Set `XDG_MENU_PREFIX=plasma-` in your environment (so KDE looks for `plasma-applications.menu` instead of `applications.menu`)

2. Rebuild the KDE cache:

```bash
XDG_MENU_PREFIX=plasma- kbuildsycoca6 --noincremental
```

3. Auto-start `kded6` (already done above).

**Environment variables must go in TWO places** — `~/.config/environment.d/` (so systemd/portals see them) AND Hyprland's Lua config via `hl.env()` (so compositor-spawned apps see them). Systemd user services and portals can't read the compositor's env.

Create `~/.config/environment.d/10-kde-on-hyprland.conf`:

> **Important:** environment.d files use `KEY=VALUE` syntax and require **absolute paths**. `$HOME`, `%h`, **and `$USER` do NOT expand here** — replace `USERNAME` below with your actual username (e.g. `/home/pop/`).

```ini
QT_QPA_PLATFORM=wayland
QT_QPA_PLATFORMTHEME=kde
QT_QPA_PLATFORMTHEME_QT6=kde
QT_STYLE_OVERRIDE=breeze
XDG_MENU_PREFIX=plasma-
XDG_DATA_DIRS=/home/USERNAME/.local/share/flatpak/exports/share:/var/lib/flatpak/exports/share:/usr/local/share:/usr/share
QT_AUTO_SCREEN_SCALE_FACTOR=1
QT_ENABLE_HIGHDPI_SCALING=1
QT_SCALE_FACTOR_ROUNDING_POLICY=RoundPreferFloor
GTK_USE_PORTAL=1
```

Mirror the same in Hyprland's Lua config (`~/.config/hypr/environment.lua` or top of `hyprland.lua`):

```lua
hl.env("QT_QPA_PLATFORM", "wayland")
hl.env("QT_QPA_PLATFORMTHEME", "kde")
hl.env("QT_QPA_PLATFORMTHEME_QT6", "kde")
hl.env("QT_STYLE_OVERRIDE", "breeze")
hl.env("XDG_MENU_PREFIX", "plasma-")
hl.env("QT_AUTO_SCREEN_SCALE_FACTOR", "1")
hl.env("QT_ENABLE_HIGHDPI_SCALING", "1")
hl.env("QT_SCALE_FACTOR_ROUNDING_POLICY", "RoundPreferFloor")
hl.env("GTK_USE_PORTAL", "1")
```

| Variable | Why |
|----------|-----|
| `QT_QPA_PLATFORMTHEME=kde` | Use KDE's `plasma-integration` for theming (NOT `gtk3`/`qt6ct`) — lets `systemsettings` control Qt themes |
| `QT_STYLE_OVERRIDE=breeze` | Forces Breeze widget style even when Plasma isn't running |
| `XDG_MENU_PREFIX=plasma-` | **Critical:** tells `kbuildsycoca6` to use `/etc/xdg/menus/plasma-applications.menu` — without this, Dolphin's "Open With" is empty |
| `GTK_USE_PORTAL=1` | Forces GTK apps to use the portal file picker (so they respect your KDE picker preference) |
| `XDG_DATA_DIRS` | Exposes Flatpak apps to KDE the same way Plasma does |

---

## SDDM Login Manager

SDDM is the login manager — it lists Hyprland as a session automatically once `hyprland.desktop` exists (installed by the `hyprland` package into `/usr/share/wayland-sessions/`).

### Choosing a theme

This guide uses **[pixie-sddm](https://github.com/xCaptaiN09/pixie-sddm)** — a Material Design 3 / Google Pixel-inspired theme (two-tone stacked clock, dynamic color extraction from your wallpaper, blur, circular avatar, Qt6 + Qt5 support).

```bash
# Prereqs for the Qt6 engine (SDDM on Arch is Qt6)
sudo pacman -S qt6-declarative qt6-svg

# Install the theme (AUR, maintained by the theme author)
yay -S pixie-sddm-git

# Point SDDM at it
sudo sh -c 'echo "[Theme]
Current=pixie" > /etc/sddm.conf.d/theme.conf'
```

> **Why drop-in dir:** `/etc/sddm.conf.d/` overrides the packaged defaults without touching `/etc/sddm.conf` — survives package updates.
>
> **AUR policy — review the PKGBUILD first:** `pixie-sddm-git` is maintained by the theme author (xCaptaiN09); it installs only to `/usr/share/sddm/themes/pixie`. Verify with `yay -G pixie-sddm-git` if desired.
>
> **Other themes:** any SDDM theme from the [KDE Store](https://store.kde.org/browse/cat/106/order/latest/) or AUR (`sddm-theme-*`) works — just change `Current=` accordingly.

### Use the Wayland greeter (drop the stuck Xorg process — save ~135MB)

SDDM defaults to an **X11 greeter** (`/usr/lib/Xorg` on VT1). On a Hyprland machine that Xorg exists only for the login screen; after login it can be left running on VT1 (wasting ~135MB) if the session switches VT. Switch SDDM to a **Wayland greeter** so the greeter is torn down with the session. Requires `kwin` (for `kwin_wayland` — present if Plasma is installed, else `sudo pacman -S kwin`) and `layer-shell-qt` (lets the QML theme render as a `wlr_layer_shell` surface):

```bash
sudo pacman -S --needed kwin layer-shell-qt

sudo tee /etc/sddm.conf.d/01-wayland.conf > /dev/null <<'EOF'
[General]
DisplayServer=wayland
GreeterEnvironment=QT_WAYLAND_SHELL_INTEGRATION=layer-shell,XCURSOR_THEME=phinger-cursors-dark

[Wayland]
CompositorCommand=kwin_wayland --drm --no-lockscreen --no-global-shortcuts --locale1
EOF
sudo systemctl restart sddm
```

> **Config is from [Arch Wiki — SDDM §Wayland → KDE Plasma/KWin](https://wiki.archlinux.org/title/SDDM#KDE_Plasma_/_KWin).** `CompositorCommand` needs the full flag set (`--drm` selects KMS/DRM rendering, `--no-global-shortcuts` drops the KWin shortcuts layer that has no meaning on a login screen, `--locale1` reads the keyboard layout from `localectl`); `--no-lockscreen` alone is not enough. `GreeterEnvironment=QT_WAYLAND_SHELL_INTEGRATION=layer-shell` is what makes a QML theme (pixie, breeze) composite as an actual layer-shell surface — without it the greeter window may not render.
>
> **`XCURSOR_THEME` is required, not optional:** sddm injects `GreeterEnvironment` verbatim into the greeter, and its packaged default leaves `XCURSOR_THEME` empty — which makes the Wayland greeter show **no cursor at all**. Set it to your active cursor theme here (e.g. `phinger-cursors-dark`); do **not** try to force it via `~/.config` X resources or PAM `pam_env` inside the greeter, which are ignored on the Wayland greeter path.
>
> **Prereq — `XDG_RUNTIME_DIR`:** sddm 0.21 does **not** always export `XDG_RUNTIME_DIR` into the Wayland session it launches. If Hyprland (or anything spawned by the session) panics with `RuntimeDirNotSet` / spurious `DRM atomic commit Permission denied`, set it explicitly in the session's launch wrapper (`export XDG_RUNTIME_DIR=/run/user/$(id -u)`) *before* exec'ing the compositor. This is what makes a Wayland-greeter boot reliable.
>
> **`uwsm` is NOT needed here.** [Hyprland wiki — Systemd startup](https://wiki.hypr.land/configuring/extra/systemd/) describes `uwsm` only for launching a compositor **from a tty/console** (it generates a `hyprland-uwsm.desktop`). When SDDM is the display manager it lists the session and starts it with its own PAM-integrated session handling — no `uwsm` involved.
>
> **Verify:** after restart, `pgrep -x Xorg` returns nothing; `pgrep -f kwin_wayland` shows the greeter. Revert with `rm /etc/sddm.conf.d/01-wayland.conf && sudo systemctl restart sddm`.

### Verifying the session entry

```bash
ls /usr/share/wayland-sessions/
# expect: hyprland.desktop
```

If missing (e.g. custom build), install manually:
```bash
sudo cp /usr/share/wayland-sessions/hyprland.desktop /usr/share/wayland-sessions/  # or from the repo: example/hyprland.desktop
```

---

## XWayland

**Keep XWayland enabled (default).** Hyprland pulls `xorg-xwayland` as a dependency and enables it by default — legacy X11 apps (older Electron, some GTK, games) need it.

> **On-demand:** Hyprland starts XWayland **on demand** — it is not resident until the first X11 client appears, so an idle session doesn't pay the ~217MB resident footprint. (Contrast: niri 26.04 via `xwayland-satellite` spawns it at startup unconditionally — no lazy option.) If you see XWayland in `ps` on an idle Hyprland, something (a tray icon, a KDE daemon) is holding an X11 client open.

### HiDPI XWayland (only if you have a HiDPI screen)

XWayland looks pixelated on HiDPI because Xorg can't scale. Mitigation (if you see blurry X11 apps):

```lua
-- ~/.config/hypr/hyprland.lua
hl.config({
  xwayland = {
    force_zero_scaling = true,   -- force XWayland windows unscaled (kills pixelation)
  },
})
```

> **Trade-off:** `force_zero_scaling` removes the pixelation but does **not** scale apps properly — each toolkit needs its own scaling (e.g. `hl.env("GDK_SCALE", "2")` for GTK). Only set this if pixelation actually bothers you.

### Disabling XWayland entirely (NOT recommended)

```lua
hl.config({ xwayland = { enabled = false } })
```
Only do this if you hit a specific problem (memory footprint, security) and can live without X11 apps.

---

## Cursor Themes

Two cursor themes — install both, pick one as active:

| Theme | Style | AUR | Formats |
|-------|-------|-----|---------|
| **Phinger** | Windows 11-ish, "most likely the most over-engineered cursor theme" | `phinger-cursors` | XCursor |
| **Bibata Classic** | Material-based, bold classic outline | `bibata-cursor-git` | **Hyprcursor + XCursor** |

```bash
yay -S phinger-cursors bibata-cursor-git
```

**Hyprland native cursor (hyprcursor):** Bibata is the hyprcursor-capable one (Hyprland ≥0.37 uses hyprcursor for its own cursor):

```bash
hyprctl setcursor Bibata-Modern-Classic 24
```

> Find the exact installed theme names with `ls /usr/share/icons/` (Bibata ships `Bibata-Modern-*` / `Bibata-Original-*` variants; Hyprcursor themes also live in `/usr/share/icons/hyprcursor/`) — Bibata ships `Bibata-Modern-*` / `Bibata-Original-*` variants (Classic/Ice/Amber).

**XWayland + GTK apps** use XCursor via env vars (Hyprland also syncs the theme to gsettings when `sync_gsettings_theme` is enabled):

```lua
-- ~/.config/hypr/hyprland.lua
hl.env("XCURSOR_THEME", "phinger-cursors")   -- or "Bibata-Modern-Classic"
hl.env("XCURSOR_SIZE", "24")
```

> **Switching themes:** keep native (`hyprctl setcursor`) and `XCURSOR_THEME` pointing at the same theme so Wayland and XWayland cursors match. XWayland apps keep the xcursor lookup path — that's why `phinger-cursors` (XCursor-only) still works there.

---

## PCoIP Keyboard Passthrough

> **Status: expected to work — not yet validated on real hardware.** Much simpler than the Niri case: Hyprland ships **integrated XWayland** (pulled by the `hyprland` package) — there is no `xwayland-satellite` involved, so the config-swap hack Niri needs should **not** be required here.

The HP PCoIP client runs through the [pcoip-client](https://github.com/poppatchara/pcoip-client) fork (Arch package), which ships a **vendored Qt 6.9 Wayland client**. Two paths:

1. **Native Wayland (primary):** the wrapper (`~/.local/bin/pcoip`) prefers native Wayland when `WAYLAND_DISPLAY` is set — the client runs as a plain Wayland window. No XWayland, no config swap.
2. **XWayland fallback:** if the client falls back to X11/XCB, Hyprland's built-in XWayland handles it as a normal X11 window — **no `xwayland-satellite` daemon** (unlike Niri), so no focus-based config swapping is needed.

**Keyboard shortcuts:** Hyprland supports the keyboard-shortcuts-inhibit protocol. The HP client still never requests `zwp_keyboard_shortcuts_inhibit_v1` (same as Niri), but if a specific `SUPER+` bind interferes while the client is focused, two levers exist:

- bind option `dont_inhibit = true` — bypasses the app's inhibit requests for that bind
- window rule `no_shortcuts_inhibit = true` — disallows the app from inhibiting your shortcuts

> **Test checklist on the real HP Anyware session:** ① client launches under native Wayland (`WAYLAND_DISPLAY` set in the wrapper); ② typing reaches the remote desktop (no local bind swallows keys); ③ if a bind interferes, add a `hl.window_rule({ match = { class = "..." }, no_shortcuts_inhibit = true })` for the client class rather than swapping the whole config.

---

## Troubleshooting

### `hyprctl version` shows git build / `.so` errors

You installed `hyprland-git` or built manually. The wiki's answer: *entirely your fault* — install the official `hyprland` package instead. ABI-breaking dependency updates require recompiling everything.

### SDDM takes ~90s to shut down

Bug [#1476](https://github.com/sddm/sddm/issues/1476) — fixed in SDDM ≥ 0.20.0. Update `sddm` (`sudo pacman -Syu`) or install `sddm-git`.

### Config error on reload

- **Syntax errors** → Hyprland refuses to reload and pops an error. Fix the file, save again (hot-reload).
- **Runtime type errors** → execution continues, error is shown.
- **One file kills everything** → a `require("nonexistent")` throws in the calling file. Wrap in `pcall()` if you need resilience:
  ```lua
  local ok, err = pcall(require, "maybe-nonexistent")
  ```

### Noctalia doesn't start / no bar

- Run `noctalia` in a terminal — read the error (it runs in the foreground; errors print to stdout).
- Check the autostart hook fired: `hyprctl -j events` and look for startup errors.
- Confirm the daemon is running: `pgrep noctalia`.
- Noctalia v5 is **native C++** — there is no Quickshell dependency to fight with (the Caelestia path is the one that uses Quickshell; see [Caelestia Shell Setup](#caelestia-shell-setup-secondary)).

### ScrollOverview won't load / `.so` mismatch after Hyprland update

`hyprpm` plugins are built against your exact Hyprland version. After a Hyprland update, rebuild the plugin (again, from a terminal **inside** Hyprland — not SSH):

```bash
hyprpm update      # rebuild + fetch dependencies
hyprpm enable scrolloverview
```

If you run a git build of Hyprland, the plugin must come from the `new-release` branch (see the [install steps](#install--enable-inside-a-running-hyprland-session) above) — and expect to recompile on every compositor update.

### `HYPRLAND_INSTANCE_SIGNATURE was not set` / `failed to get the current hyprland version`

`hyprpm` can only talk to a **running** Hyprland. If you see these errors, you're either on a bare TTY or SSH'd in — open a terminal *inside* the graphical session (e.g. the kitty you get with `SUPER+Return`) and run `hyprpm` from there. It's not a bug and not fixable by setting the variable by hand; the value is per-session and only Hyprland can issue it.

### Missing dependency: cmake / cpio / pkg-config

`hyprpm` needs `cmake`, `cpio`, `pkg-config`, `git`, `g++`, and `gcc` to build plugins. The first three are installed in [§3](#3-scrolloverview-plugin-install-deps-now-enable-after-login); the rest come from `base-devel` (pulled in with `yay`). If you skipped §3, install them now: `sudo pacman -S --noconfirm --needed cmake cpio pkg-config`.

### XWayland apps blurry on HiDPI

See §XWayland — set `force_zero_scaling = true` and per-toolkit scaling.

### Emergency keybinds after a config error

If a major error kills your binds, Hyprland provides emergency binds: <kbd>SUPER</kbd>+<kbd>Q</kbd> (terminal), <kbd>SUPER</kbd>+<kbd>R</kbd> (run), <kbd>SUPER</kbd>+<kbd>M</kbd> (exit).

---

## Uninstalling

```bash
# Stop SDDM first
sudo systemctl disable sddm --now

# Remove Hyprland + ecosystem
sudo pacman -Rns hyprland xdg-desktop-portal-hyprland hyprpolkitagent sddm

# Remove Noctalia shell (extra) — or Caelestia if you used the secondary path
sudo pacman -Rns noctalia
yay -Rns caelestia-shell caelestia-cli        # Caelestia path only (plus walker elephant)

# Remove configs
rm -rf ~/.config/hypr ~/.config/noctalia ~/.config/caelestia ~/.config/quickshell
```

> **Why `-Rns`:** removes the packages, their now-unneeded dependencies (`-s`), and their config files (`-n`).

---

*Sources: [Hyprland wiki](https://wiki.hypr.land/) (crawled 2026-08-11 — Lua config, scrolling layout, SDDM compat, XWayland), [Noctalia](https://github.com/noctalia-dev/noctalia), [Caelestia shell](https://github.com/caelestia-dots/shell), [AUR `caelestia-shell`](https://aur.archlinux.org/packages/caelestia-shell), [SDDM bug #1476](https://github.com/sddm/sddm/issues/1476).*
