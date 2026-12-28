# Arch Linux Install Memo 🐧

Personal notes for rebuilding my daily Arch install: UEFI, single NVMe, Btrfs root.
Not the best way. Just the way I like.

---

## 📖 The Guide

| Guide | Description |
|-------|-------------|
| [**Arch Linux Installation Guide**](Arch%20Linux_Installation_Guide.md) ⭐ | **Unified guide** — all decisions in one file; §7 links to each desktop guide |
| [KDE Plasma](KDE_Plasma.md) 🖥️ | Companion — KDE install (PAM auto-provided since 6.7), apps, KWallet (+ [theming](KDE_Theming.md)) |
| [Niri + Noctalia v5](Niri_Noctalia_v5.md) 🏔️ | Companion — detailed Niri config, keybinds, greeter reference (Noctalia default, DMS secondary) |
| [Hyprland + Caelestia](Hyprland-Scrolling.md) 🪟 | Companion — Hyprland scrolling layout, Lua config, Caelestia shell, SDDM |
| [Hyprland + Caelestia — Native Tiling](Hyprland-Tiling.md) 🪟 | Companion — Hyprland dwindle/master tiling, Lua config, Caelestia shell, SDDM |
| [Hyprland + DMS](Hyprland_DMS.md) 🎨 | Companion — Hyprland 0.57 Lua + Dux Shell (DMS) (Material 3, matugen theming) |
| [Umbriel + Noctalia](Umbriel_Noctalia.md) 🪽 | Companion — **full Noctalia environment**: Umbriel compositor + Noctalia shell + Noctalia Greeter + Luciole file manager |
| [AGENT_INSTALL](AGENT_INSTALL.md) 🤖 | Agent runbook — AI-agent-driven install over SSH (kickoff prompt → question intake → phases → verify) |

## 🧱 Decision Matrix

| Decision | A | B | C | D | E |
|----------|---|---|---|----|---|
| **Kernel** | linux-zen | linux-cachyos | linux / linux-lts | | |
| **Repos** | Vanilla Arch | CachyOS | | | |
| **Desktop** | KDE Plasma | Niri + Noctalia | Hyprland + Caelestia *(scrolling or tiling)* | Hyprland + DMS 🎨 | Umbriel + Noctalia 🪽 *(full Noctalia)* |
| **Bootloader** | GRUB | Limine | | | |

All 4 decisions are independent. See the unified guide for detailed walkthrough.

## 🧭 Interactive helpers

- **`./guide`** — a tiny wizard at the repo root:
  - `./guide` — first run asks the 4 Decision-Matrix questions (saved to `.guide-profile`, gitignored); afterwards shows your profile + next step
  - `./guide steps` — list the main-guide §-sections with ✓ progress
  - `./guide show 3` — print §3 **filtered to your profile** (GRUB/Limine sections and CachyOS blocks for other choices are hidden)
  - `./guide next` / `./guide done 3` / `./guide reset` — progress tracking
  - `./guide check` — quick state doctor (UEFI, /mnt, chroot, bootloader, services, desktops)
- **✅ Progress Checklist** — the main guide has one after the Contents (tick as you go; links jump to the section)
- **<details> collapsibles** — secondary paths fold away on GitHub/editors (DMS shell, Caelestia shell, SDDM+pixie login, CachyOS repos, troubleshooting)
- **🧭 Nav bar** — every guide has a Prev/Index/Next line under its title
- **✅ Verify callouts** — short check commands after key steps (pacstrap, bootloader, services…)
- **🤖 AI-agent support** — [`AGENT_INSTALL.md`](AGENT_INSTALL.md): kickoff prompt, 14-question intake, sshpass protocol, phase map + verify criteria — an agent can drive the whole install over SSH while asking the human step by step

---

## 📝 Changelog

### 2026-12-29

- **AI-agent support — `AGENT_INSTALL.md`:** an agent-facing runbook for driving a full install over SSH — kickoff prompt (paste into any agent with the IP + SSH password), 14-question intake (kernel/repos/desktop/bootloader + disk, hostname, user, passwords, timezone, layout, swap), `sshpass`/`SSHPASS` connection protocol (no password in argv/logs), phase map §0–§9 with guide references + exit criteria, destructive-step confirmation + 3-failure rules, handoff. AGENTS.md layout table refreshed (all companions, `guide`, `AGENT_INSTALL.md`).
- **Interactive guides (L1):** main guide gains a **✅ Progress Checklist** (tickable task list, links to each §); **Prev/Index/Next nav bar** under every guide title (reading order: guide → KDE → KDE Theming → Niri → Hyprland Scrolling → Tiling → DMS → Umbriel → PCoIP); **`<details>` collapsibles** for secondary paths (Niri troubleshooting + DMS Shell Setup excluded — has inbound anchors; folded: Niri Troubleshooting, Hyprland Caelestia Shell Setup ×2, KDE SDDM+pixie, CachyOS repos); **✅ Verify callouts** added after pacstrap (§3.3), GRUB (§5.2), Limine (§5.3), services (§6.2).
- **`./guide` wizard (L2):** bash helper at the repo root — `init` (ask the 4 Decision-Matrix questions → `.guide-profile`), `steps`, `show <n>` (section filtered by profile: hides the other bootloader's §1/§5 blocks + CachyOS bits), `next`/`done <n>`/`reset` (progress in `.guide-progress`), `check` (state doctor: UEFI, root fs, /mnt, pacstrap, chroot, bootloader files, services, desktops). Both files gitignored (new `.gitignore`).
- **New guide — Umbriel + Noctalia (full Noctalia environment):** `Umbriel_Noctalia.md` — the all-Noctalia desktop path: **Umbriel** compositor (Noctalia's own Wayland compositor, `extra/umbriel` 1.1.0 — scrolling/dwindle/master/stacking layouts, blur, HDR/VRR, built-in Xwayland) + Noctalia shell + Noctalia Greeter + **Luciole** file manager (`extra/luciole` 1.2.0). Covers install, first start/config (`~/.config/umbriel/config.toml`, `umbriel config validate`), the official Noctalia-on-Umbriel settings (autostart, appearance/blur, window rules, layer rules, IPC keybinds), Luciole as portal FileChooser (auto-preferred by `xdg-desktop-portal-umbriel`), greeter, keybinds/CLI, uninstall. Main guide: Decision Matrix Desktop gains option D + §9 table row + Recommended Combos row; README guide table + matrix column E.
- **Dead links fixed:** `plugin-registry` 404 → official/community plugin sources + docs link; Hyprland wiki `Useful-Utilities/Systemd-start` → `configuring/extra/systemd` (3 files); `pop/pcoip-client` → `poppatchara/pcoip-client`; removed the dead `docs.noctalia.dev/v4/` row (v4 docs no longer hosted); removed the dead NotoSansMThaiNerdFont repo link.

### 2026-12-27

- **Noctalia v5 is stable and in `extra` — guide-wide update:** Noctalia graduated from beta at **5.0.1 (2026-09-03)** and is now **5.8.0** in the official `extra` repo (`noctalia`, `noctalia-greeter` 1.7.3 — no AUR needed anymore). `Niri_Noctalia_v5.md`: banner/overview/install step → `sudo pacman -S noctalia` (migration note: remove AUR `noctalia-git` first — it `provides`/`conflicts` `noctalia`), uninstall/footer/resources → pacman, docs URLs `docs.noctalia.dev/v5/…` → `docs.noctalia.dev/noctalia/…` (old paths 404). Greeter: extra 1.7.3 + new setup step `sudo noctalia-greeter-apply-appearance --setup-system`; seat-access note marked verify-on-install.
- **Niri guide — built-in screenshot editor replaces grim/slurp/satty (Noctalia path):** v5.1+ ships a screenshot region editor with annotations — bind is now `noctalia msg screenshot-region --annotate`; `grim slurp satty` moved to a "DMS path only" line (DMS still uses them); satty window-rule marked DMS-path-only. `xdg-desktop-portal-gnome` added to the core list (niri wiki: required for screencasting).
- **Niri guide — xwayland-satellite auto-DISPLAY:** niri ≥ 25.08 sets `$DISPLAY` itself and spawns xwayland-satellite on demand — the manual `environment.d/display.conf` + `export DISPLAY=:0` instructions replaced by a "do NOT set DISPLAY manually" note (root-X11/pkexec subsection kept).
- **Niri guide — DMS path → Dux Shell rename:** DankMaterialShell 2.0 is **Dux Shell** — `dux-shell` (one package, all compositors; `dms-shell-niri`/`-hyprland` gone, `pacman -Syu` swaps), `dux-qt-runtime` replaces quickshell, config `~/.config/dms/`, app id `dev.duxlabs.shell`, Dux Greeter (`dux-greeter-bin` + `dms-greeter install`), `night setTargetTemp`, `dash toggle wallpaper`, `processlist focusOrToggle`, `dms setup binds` replaces the dead AvengeMedia URL, 8 fragments incl. outputs/windowrules, docs → duxlabs.dev.
- **Niri guide — misc doc updates:** settings bind → `Mod+Shift+Comma` (docs), `noctalia-window-switcher` blur layer rule, `[niri/backdrop]` wallpaper note, `[shell] polkit_agent`, `niri_overview_close_on_launch_enabled`, settings.toml override layer + `noctalia config validate`, notification `layer` default note (5.8 → overlay), niri 26.04 default binds note + Mod+Tab collision note; `niri-qol-git` (gone from AUR) → `biri-git`; nirimod lag/wrapper note.
- **Hyprland guides — 0.57 Lua-only fixes:** `.conf` support removed in 0.57; `bezier`/`animation` string arrays in `hl.config` → `hl.curve()` + `hl.animation()` (old arrays were silently ignored); `hl.exec` (never existed) → `hl.exec_cmd`; logout bind → `hl.dsp.exit()`; scrolling `follow_focus` bool → int 0–2; DMS guide: rules → table syntax (`hl.window_rule({ match = … })`), `render_power 5 → 4`, media-key binds without `", "` prefix, `hyprctl log` → `hyprctl rollinglog`; 0.57 ships `hyprland-session.target` itself (manual unit now 0.55/0.56-only); Caelestia 2.6.0+ 0.57 note (Lua dots, quickshell-git dep); "Celestia" → "Caelestia" typos.
- **Hyprland_DMS.md — Dux rename + 0.57:** dux-shell / dux-qt-runtime, Dux Greeter, config paths, `dev.duxlabs.shell`, `dash` target, dux-gop, duxlabs.dev docs.
- **Main guide — base fixes:** §5.1 re-enables the fallback initramfs for every kernel (mkinitcpio ≥ 40 ships `PRESETS=('default')` only → the Limine `-fallback.img` entry pointed at a missing file); §8.4 Snapper — `grub-btrfs` + `snap-pac` are in `[extra]` now (pacman, not yay); §4.5 HOOKS drops the unused `encrypt` hook; §3.0a CachyOS sed adds the core/extra tier sections (`cachyos-core-v3`, `cachyos-extra-v3`, …); NVIDIA `620.x` (current 620.85.02); `arch-chroot -S` mention.
- **KDE_Plasma.md — Plasma 6.8 notes:** X11 session removed (Wayland-only), PLM remembers last session per user, kscreenctl + hdrcalibrator, NVIDIA triple buffering — PAM story re-verified against 6.8.4 (unchanged).
- **Sources:** Noctalia GitHub releases (5.0.1→5.8.0), Hyprland 0.57 release notes, Dux Labs v2-0/v2-1/v2-2 blog, archlinux.org package pages, Arch news Sep–Dec 2026 (no guide-breaking items), niri wiki.

### 2026-09-08

- **KDE guide gains SDDM + pixie as an alternative login:** `KDE_Plasma.md` — new **Alternative login: SDDM + pixie (optional)** section (after PAM config). `plasma-login-manager` remains the default (native, ships its own PAM), but users who want the pixie Pixel/Material-3 login screen (same theme as Niri/Hyprland paths) can swap to SDDM. Key verification baked in: **PLM does not support custom QML themes** (appearance = Plasma color scheme + wallpaper via *Apply Plasma Settings* — confirmed by Fedora F44 proposal + KDE issue tracker), so pixie requires the SDDM path; **on KDE nothing extra is needed** (`kwin`, `layer-shell-qt`, Qt6 engine already come with `plasma-desktop` — unlike the Niri path), Arch's `sddm` package ships `/etc/pam.d/sddm` with KWallet hooks (no manual PAM write — confirmed via PKGBUILD `backup=` + package file listing; the manual PAM rewrite in the Niri guide is Niri-path-only). Includes theme.conf, Wayland greeter drop-in (01-wayland.conf), test-on-spare-VT workflow, rollback. Main guide §9 table + login-manager note + Secret Storage note updated to reflect the KDE alternative.

### 2026-09-05

- **Niri guide — RAR extraction needs `unrar`:** `ark` alone can't extract `.rar` — bsdtar/libarchive handles only a subset of RARs, so Ark's GUI extract fails while zip/7z work. Added `unrar` to the KDE-preferred additions package list + table (`unrar x file.rar`, Ark auto-detects the backend). Verified on pop_arch 2026-09-05 (Ark failed → installed `unrar 1:7.2.7-1` → extract works).

### 2026-08-31

- **Niri guide — Root X11 apps (pkexec) need `xorg-xhost`:** new **Root X11 Apps (pkexec) — "cannot open display: :0"** subsection under `### DISPLAY=:0 for X11 Apps` — GParted/grub-customizer etc. re-exec as root via `pkexec`, and the root process fails with `Authorization required, but no authorization protocol specified` / `cannot open display: :0` because xwayland-satellite's access control only allows the session user. GParted's launcher auto-runs `xhost +SI:localuser:root` before `pkexec`, but that silently fails when `xhost` isn't installed. Fix: `sudo pacman -S xorg-xhost` (grant happens automatically per launch). Verified on pop_arch 2026-08-31 (GParted 1.8.1 window opened after install).
- **Niri guide — polkit agent is graphical-session-only:** `### polkit Authentication Agent` gains a warning that `pkexec` must run from the graphical session — over SSH it fails with `No authentication agent found` even though the agent is running (it registers with the graphical session bus only). Verified on pop_arch 2026-08-31.
- **Niri guide — sudo TERMINFO env_keep fix:** `/etc/sudoers.d/terminfo` (`Defaults env_keep += "TERMINFO"`) + fixed wrong mode on `/etc/sudoers.d/pacman` (0640 → 0440) — resolves `sudo: sorry, you are not allowed to set the following environment variables: TERMINFO` from the kitty `alias sudo='sudo TERMINFO="$TERMINFO" TERM="$TERM"'` in `~/.bashrc`. Verified `visudo -c` parsed OK.

### 2026-08-27

- **Niri guide — screenshot stack switched to native grim/slurp/satty:** Spectacle does **not** work under Niri — it depends on KWin's private screenshot interface, which doesn't exist in the Noctalia path (KWin removed). Verified on pop_arch 2026-08-28: `spectacle -r` silently no-ops (no window opens); native `grim` (wlr-screencopy) captures fine and `satty` annotates. Replaced Spectacle with the same native stack as the Hyprland guide: package list (`grim slurp satty wl-clipboard`), full config sample, Keybind Additions, DMS keybinds block, and Quick Reference — `Mod+Shift+S { spawn-sh "grim -g \"$(slurp)\" - | satty -f -"; }`. Live pop_arch config updated + reloaded (niri validate passed).
- **Niri guide — Keybind Additions missing `Mod+Shift+S`:** the copy-paste block in `Niri_Noctalia_v5.md` omitted the rectangle-screenshot bind (present in the full config sample at line 450 and in Quick Reference, but absent from the DE Applications block users actually copy). Added `Mod+Shift+S` — grim/slurp/satty pipeline (see the grim/slurp/satty bullet above; the earlier `spectacle -r` version was superseded the same day when Spectacle proved non-functional on Niri).
- **Niri guide — Satty floating window rule:** new **Satty Floating Window** subsection under KDE file picker/dialog floating rules — `window-rule { match app-id="com.gabm.satty"; open-floating true; ... }` (app ID is `com.gabm.satty`, not `satty`). Verified on pop_arch 2026-08-28: satty opens floating 934×600 centered. Live config updated + reloaded. Also added the rule to the full config sample (after the Noctalia floating rule).
- **Niri guide — Kitty CJK/Thai tofu fix:** new **Kitty CJK / Thai Tofu (Missing Glyphs)** troubleshooting subsection — multiple `font_family` lines are last-wins (not a fallback chain); use `symbol_map` per Unicode range (Thai U+0E00-U+0E7F, CJK ideographs, Kana/fullwidth). Verified on pop_arch 2026-08-28 via `kitty --debug-font-fallback`.

### 2026-08-24

- **Niri guide — audit fixes (Sol/gpt-5.6-sol):** `Niri_Noctalia_v5.md` — Kitty troubleshooting no longer recommends the dead `toggle_opacity` action (removed in kitty ≥0.36; use `set_background_opacity` with `+`/`-` deltas — verified against installed kitty 0.48.2 on pop_arch), adds a second `-0.1` bind for bidirectional live opacity. KDE Integration env note corrected: `systemctl --user set-environment` only updates the systemd user manager env, NOT niri — so `niri msg action spawn` children still get the old env; the reliable live-session path is `niri msg action spawn -- env VAR=value command` (or re-login). Fixed 3 pre-existing broken TOC anchors (`--keybinds--usage`, `--tweaks`, `--layer-rules` → single-dash slugs; anchor scan now 0 missing).

### 2026-08-19

- **Niri guide — desktop monitor brightness via DDC/CI + centering overrides + Brave/kitty troubleshooting:** `Niri_Noctalia_v5.md` — keybind example now binds `XF86MonBrightness*` to a `~/.local/bin/brightness.sh` DDC/CI wrapper instead of `noctalia msg brightness-*` (which only controls the sysfs backlight on **laptops** — desktop monitors silently ignore it). New **Desktop Monitor Brightness (DDC/CI)** subsection: `ddcutil` + i2c udev rule (0660), wrapper script, and the MSI MAG341CQ note that DDC/CI writes are rejected until enabled in the monitor OSD (`DDCRC_VERIFY` — reads work, writes fail). New **Centering Behavior** subsection: `center-focused-column` (`never`/`always`/`on-overflow`) + `always-center-single-column` via a `user-override.kdl` included **after** `noctalia.kdl` (later include wins the merge; verified on pop_arch 2026-08-24, user picked `on-overflow` + `always-center-single-column`). KDE Integration TWO-places note extended: **IPC-spawned processes don't inherit niri's `environment {}` block mid-session** — re-login or `systemctl --user set-environment`. Troubleshooting gains **Brave "Set as Default Browser" won't persist** (diagnosis: `First Run` marker lingering, `xdg-settings get default-web-browser`, remove marker) and **Kitty opacity looks solid** (check `background_opacity`/`dynamic_background_opacity`/`toggle_opacity` + what's behind the terminal; match another machine by copying theme files byte-for-byte — md5 identical on pop_arch vs Chuwi).

- **New guide — Hyprland + DMS:** `Hyprland_DMS.md` — Hyprland 0.55+ **Lua** config + **DankMaterialShell 1.5** (official `dms-shell-hyprland`, Material 3). Follows official docs: DMS installation (systemd user session — `hyprland-session.target` + `hl.on("hyprland.start")` hook + `systemctl --user add-wants hyprland-session.target dms`), Hyprland Lua config (`hl.config`/`hl.bind`/`hl.env`/`hl.window_rule`), DMS-generated Lua fragments, keybinds & IPC reference, matugen application theming (+dank16), Qt/KDE theming via `qt6ct-kde`, SDDM/DankGreeter choice, faillock pitfall. README companion table + Decision Matrix gain the new desktop option (column D).
- **Niri guide — Plasma/KWin no longer required (path-aware cleanup):** `Niri_Noctalia_v5.md` — intro no longer assumes an "existing KDE Plasma" install; package list, KDE Integration (Required Services), env blocks/tables, Plasma Integration (Optional), Migration Notes, and troubleshooting rows now mark `plasma-integration` / `polkit-kde-agent` / `xdg-desktop-portal-kde` / `plasma-workspace` as **Noctalia-path-only**, with the DMS path using `qt6ct-kde` + `polkit-gnome` + `xdg-desktop-portal-wlr` (verified on pop_arch — 19 Plasma/KWin packages removed, Dolphin/Kate still themed). Migration Notes updated: keep only `kded`, both `plasma-workspace` + `plasma-integration` removable on DMS path. "Session File for Plasma Login Manager" renamed → **Session File for SDDM** (TOC + links). Fixed 2 pre-existing broken anchors (`#cursor-theme`, `#default-applications`).
- **Niri guide — DMS Qt/KDE app theming via `qt6ct-kde` + faillock lock-loop pitfall:** `Niri_Noctalia_v5.md` DMS path — new **Qt/KDE App Theming** subsection (AUR `qt6ct-kde` is a patched `qt6ct` that reads KDE `.colors`; point `~/.config/qt6ct/qt6ct.conf` at the matugen-generated `DankMatugenDark.colors`, set `QT_QPA_PLATFORMTHEME=qt6ct` in environment.d + niri env block, enable DMS `qtThemingEnabled`). The DMS env note's per-app `QT_QPA_PLATFORMTHEME_QT6=kde` override is replaced (the `kde` plugin needs `plasma-integration` → krunner/libplasma). Troubleshooting gains the **faillock lock loop** (verified on pop_arch): `sudo -A`/askpass broken over SSH (`pam_unix(sudo:auth): conversation failed` — fails even with the correct password) + a background `yay --sudoloop --sudoflags "-A"` compounding → `pam_faillock` locks the shared system-auth → greeter login bounces too. Fixes: `echo "<pw>" | sudo -S <cmd>` instead of `-A`, never `yay --sudoloop -A`, reset via `su -c "faillock --reset --user <user>"` (su has no faillock chain).

### 2026-08-18

- **§6.3 now offers paru as an alternative AUR helper:** `Arch Linux_Installation_Guide.md` — **pick ONE**: `yay-bin` (default, battle-tested, guide examples use `yay` throughout) or `paru-bin` (Rust, CachyOS's default AUR helper — recommended on the CachyOS repos path). Both install via `-bin` prebuilt in the same block (pick by uncommenting). Paru is drop-in: every `yay -S ...` later in the guide works unchanged as `paru -S ...` (incl. `yay -G <pkg>` → `paru -G <pkg>`). TOC anchor updated for the renamed header.
- **Main guide gains automatic time sync + closes 3 install gaps:** `Arch Linux_Installation_Guide.md` now enables `systemd-timesyncd` (NTP) in §6.2 (was missing entirely — clock would drift after every reboot), fixes the AMD GPU path in §8.3 (detection set `gpu_vendor="amd"` but had no install block — now `mesa vulkan-radeon radeontop` + tools), makes mDNS actually work (§6.1/§6.2: `avahi nss-mdns` was installed but never wired into `/etc/nsswitch.conf` nor had `avahi-daemon` enabled — added the `mdns_minimal [NOTFOUND=return]` hosts line + service), and adds **`paccache.timer`** (auto pacman-cache cleanup via `pacman-contrib`, §6.1/§6.2 + §8.11 manual fallback). Bonus: added `fwupd` + `fwupd-refresh.timer` (firmware updates) and `power-profiles-daemon` (KDE power profiles, `powerprofilesctl`), and fixed a pre-existing **unclosed code fence at §8.8** that was swallowing §8.9+ as one giant code block.
- **Niri guide gains DMS (DankMaterialShell) as a secondary shell path:** `Niri_Noctalia_v5.md` now offers **Noctalia v5 (default) or DMS (secondary)** — a Quickshell+Go desktop shell (official `dms-shell-niri` from extra, Material 3 design) that replaces bar/launcher/notifications/control-center/lock+idle/clipboard. Added: "Pick one shell" note in Overview, DMS IPC keybind table in Quick Reference, install step **3b** (alternative to step 3, official package — no AUR needed), a full **DMS Shell Setup (secondary)** section (niri config fragments `dms/*.kdl`, startup/env, wallpaper layer rules, keybinds, lock/idle, night-light gap note, troubleshooting), conditional "NOT needed" table note, and DMS removal in Uninstalling. DMS does **not** bundle a night light (unlike Noctalia) — `wslunset` noted as the gap.

### 2026-08-16

- **§3.0a CachyOS repos now inserted ABOVE `[core]` (fix for vanilla-pacman order bug):** `Arch Linux_Installation_Guide.md`'s live-ISO repo setup previously did `tee -a` (append at the end of `pacman.conf`), which put `[cachyos*]` *last* — so `[core]` won and pacstrap pulled vanilla Arch pacman. That vanilla libalpm doesn't know CachyOS's `%INSTALLED_DB%` package metadata field, producing an "unknown key '%INSTALLED_DB%'" warning flood on every `yay`/`pacman -Qi`. Replaced with a `sed -i '/^\[core\]/i ...'` that inserts the three CachyOS repos *before* `[core]`, so the forked pacman + optimization win (matching how Orizon ended up with the fork). Also added a verify `grep` and a note in the chroot [CachyOS Repos] section telling vanilla-first users to place repos above `[core]` too.
- **Swap is now a file on a `@swap` subvolume (no swap partition):** `Arch Linux_Installation_Guide.md` drops the swap partition entirely for both GRUB and Limine — every layout is just the ESP plus one Btrfs partition. Swap moves to a dedicated `@swap` subvolume (required because Btrfs forbids snapshots of a subvolume holding an active swap file). §1 removes `mkswap`/swap UUID detection; §2.1 adds `@swap`; §2.2 mounts it and creates the file with `btrfs filesystem mkswapfile`; §2.4 fstab gains the `/swap/swapfile` line (genfstab doesn't write swap files); §5.1 re-detects `resume_uuid` + `resume_offset` (via `btrfs inspect-internal map-swapfile`, not `filefrag`) and both bootloaders pass `resume=UUID=... resume_offset=...` instead of `resume=UUID=<swap partition>`.
- **`/boot` moved into `@` (no separate `@boot`):** `Arch Linux_Installation_Guide.md` no longer creates a `@boot` subvolume. `/boot` now lives inside `@`, so a single `@` snapshot covers kernel + initramfs + system — rollback is all-or-nothing and simpler. This cascaded through §2.2 (drop `@boot` create, mount `@` covering `/boot`), §2.3 (GRUB only mounts the ESP at `/boot/EFI` inside Btrfs `/boot`; Limine mounts the ESP over `/boot`), and §9.4 Snapper (removed the separate `boot` snapper config — `root` covers it). §1 decision text updated to match.
- **Refactor §5 — merged GRUB/Limine bootloader prep:** `Arch Linux_Installation_Guide.md` now has **▸ 5.1 Shared Bootloader Prep** (microcode + swap/root UUID detection, the shared kernel-parameter core, and the identical zswap `MODULES` + `mkinitcpio -P` block) followed by **▸ 5.2 GRUB** and **▸ 5.3 Limine** that only keep what differs — install/deploy mechanics, kernel-command-line application (GRUB omits `root=` since its search hook finds `/`; Limine inlines `root=UUID=... rootflags=subvol=@`), config generation, and post-update hooks. Removes the ~20-line duplicated zswap/mkinitcpio + microcode/UUID-detection blocks.
- **§3.1 kernel options expanded:** `Arch Linux_Installation_Guide.md`'s `KERNELS` block + kernel reference now cover the full set of popular kernels — vanilla `linux-hardened` (security) and `linux-rt` (real-time, PREEMPT_RT) added alongside `linux-zen`/`linux`/`linux-lts`; CachyOS side now lists `linux-cachyos` (default), `-bore`, `-eevdf`, `-bmq`, `-lts`, `-deckify`, `-hardened`. Scheduler explainer gained a **BMQ** entry. Table split into vanilla vs CachyOS groups with repo/scheduler columns verified against the live repos.
- **Removed post-chroot CachyOS kernel swap:** the `Optional: swap to a CachyOS kernel` section in CachyOS Repos is gone, and every "swap kernel post-chroot" reference (Decision Matrix rows 1/2 + note, §3 intro bullets + Repos decision, §3.0a intro, §3.1 note/table) now states the only way to get a `linux-cachyos*` kernel is up front enable §3.0a on the live ISO. CachyOS repos post-chroot still provide optimized binaries for non-kernel packages.
- **§3.0a mirrorlist install is now version-dynamic:** the hardcoded `pacman -U https://mirror.cachyos.org/.../cachyos-keyring-20240331-1-...` pins are replaced with a small loop that resolves the latest package from the live repo directory index (`curl … | sort -V | tail -1`) — no hardcoded version to go stale when CachyOS bumps a mirrorlist package. CachyOS has no `-latest` symlink, so dirindex resolution is the reliable path.
- **CachyOS-first route — enable CachyOS repos on the live ISO:** `Arch Linux_Installation_Guide.md` gains **▸ 3.0a Optional: Enable CachyOS Repos (Live ISO)** — a manual keyring + mirrorlist + `pacman.conf` setup that lets §3.1 select a `linux-cachyos*` kernel and §3.3 pacstrap it directly (no double-install). The `cachyos-repo.sh` fork/reinstall stays in the chroot [CachyOS Repos] section as before. Decision Matrix rows 1/2 updated with both routes; §3.3 gains the critical `cp` of the separate `cachyos-*-mirrorlist` files into `/mnt` (pacstrap only copies the Arch mirrorlist + pacman.conf). TOC + all internal links updated. Known pitfall preserved: on the live ISO, touch only the repos — the shell script is a chroot operation.
- **Refactor §2.2/§2.3 — merged GRUB & Limine mounts:** `Arch Linux_Installation_Guide.md` now has **▸ 2.2 Common Mounts** (shared block: creates both `@boot` + `@srv`, mounts every subvolume except boot/ESP, swap) plus **▸ 2.3 Boot & ESP Mount (per-bootloader)** splitting only where they diverge — GRUB (`@boot` Btrfs mount + ESP at `/boot/EFI`) vs Limine (ESP directly at `/boot`). Removes the ~10-line duplicate mount sequence, keeps the boot/ESP-only difference explicit, and fixes a stale `§5.2` cross-reference.

### 2026-08-15

- **Niri now uses SDDM + pixie (replaces greetd/noctalia-greeter):** per user decision — Niri should use the same login manager as Hyprland. `Niri_Noctalia_v5.md`'s `Switch to Noctalia Greeter` section replaced with an **SDDM Login Manager** section (`sddm` + `pixie-sddm-git`, Qt6 prereqs, `/etc/sddm.conf.d/theme.conf` `Current=pixie`), PAM hooks moved to `/etc/pam.d/sddm`, cursor theme switched `capitaine-cursors` → **Phinger** (`phinger-cursors`) + **Bibata Classic** alternative (matches the Hyprland guide). Decision matrix updated in `Arch Linux_Installation_Guide.md`: Niri + Hyprland → `sddm`, KDE → `plasmalogin`. Historical `greetd` notes kept in the changelog/archive.
- **`niri-qol-git` optional option:** Added to `Niri_Noctalia_v5.md` Installation — soft-fork of Niri that fast-tracks 3 upstream QoL PRs (sticky floating windows #3302, hidden workspaces #2997, `float-above-fullscreen` #4062). Replaces base `niri`; safety-checked (clean PKGBUILD, `--locked`/`--frozen` build, no network hooks) but 0-vote brand-new package → marked experimental. Step 1 install cross-referenced to point to the alternative.

### 2026-08-13

- **Main guide §7 now covers Hyprland:** `Arch Linux_Installation_Guide.md` gains a **▸ Hyprland + Celestia** section — package matrix (which packages each route installs/drops), shared base install, Route A (scrolling + ScrollOverview) vs Route B (native tiling, no plugin), SDDM + pixie theme setup, and pointers to the two companion guides. Decision Matrix + Recommended Combos updated; Secret Storage promoted to shared (all paths) with a SDDM/KWallet note. No conflicts: KDE→plasmalogin, Niri+Hyprland→sddm.
- **Native Tiling companion added:** New `Hyprland-Tiling.md` — same stack as `Hyprland-Scrolling.md` but classic tiling: **dwindle** default (+ tweaks), **master** as optional per-workspace layout, `hjkl`/arrow keybinds (focus/move/resize), `SUPER+Tab` cycle windows, no ScrollOverview/plugin. Cursor themes (Phinger/Bibata), pixie-sddm, and live wallpapers (mpvpaper) included.
- **pixie-sddm theme:** SDDM section now recommends pixie-sddm (Material Design 3 / Pixel UI, AUR `pixie-sddm-git`) with Qt6 prereqs + theme.conf setup.
- **Cursor themes:** New "Cursor Themes" section — Phinger (XCursor) + Bibata Classic (`bibata-cursor-git`, hyprcursor + XCursor), `hyprctl setcursor` for native, `XCURSOR_THEME`/`XCURSOR_SIZE` env for XWayland/GTK.
- **Live wallpapers (optional):** Celestia section gains mpvpaper how-to — MotionBGs `.mp4` download, `mpvpaper -o loop`, autostart in Lua, layer-shell conflict note with Celestia's static-only wallpaper.

### 2026-08-12

- **Hyprland + Celestia companion added:** New `Hyprland-Scrolling.md` — native scrolling layout (0.55+), Lua config (`hyprland.lua`), Celestia shell (Quickshell-based: bar/launcher/notif/lock/idle/paper/picker in one), SDDM login manager, XWayland notes. Third Desktop option in the decision matrix.
- **ScrollOverview plugin:** Added §5 to `Hyprland-Scrolling.md` — Niri-style overview (zoom-out all workspaces, trackpad swipe, ALT+Tab visual switcher) via `hyprpm`, with Lua config, submap, gestures, and dispatchers.
- **Native screenshot stack:** Added `grim` + `slurp` + `satty` + `wl-clipboard` to `Hyprland-Scrolling.md` — Print/SUPER+Print/CTRL+Print binds for region-annotate, fullscreen-annotate, and clipboard copy. No portal needed.
- **HyprMod GUI settings:** Added §6 to `Hyprland-Scrolling.md` — live-preview settings app, `SUPER+M` opens the GUI. Settings-only (no layout-switch profile cycling).
- **Dolphin file manager:** Added to `Hyprland-Scrolling.md` — `SUPER+E` opens Dolphin (Hyprland convention; "next empty workspace" moved to `SUPER+N`), full KDE Apps on Hyprland section (plasma-integration + kded6, KWallet-only secret storage via Secret Service interface — no GNOME Keyring, "Open With" fix, dual env via `environment.d` + `hl.env()`).
- **snappy-switcher (optional):** Added §5.6 to `Hyprland-Scrolling.md` — big per-window thumbnail ALT+Tab alternative to ScrollOverview's built-in switcher, marked optional (default stays ScrollOverview ALT+Tab).
- **Walker launcher:** Added §8 to `Hyprland-Scrolling.md` — Wayland-native launcher (GTK4/Rust) with elephant backend, `SUPER+Space` now opens Walker (replaces Celestia's built-in launch), providers table (calc/files/runner/clipboard/symbols), TOML config example.
- **Niri-style keybinds:** Rewrote §4.2 `keybinds.lua` to mirror Niri muscle memory — `SUPER+T` terminal, HJKL+arrows focus, `SUPER+Home/End` first/last column, `SUPER+Ctrl+H/L` move column, `SUPER+F` maximize / `SUPER+Shift+F` fullscreen, `SUPER+C` center, `SUPER+Shift+S` region screenshot, `Super+Alt+L` lock, `SUPER+Shift+E` logout.
- **Niri-style wheel + workspace binds:** Added to §4.2 — `SUPER+scroll` column focus, `SUPER+Shift+scroll` workspace switch, `SUPER+U/I` prev/next workspace, `SUPER+Shift+U/I` move window to prev/next workspace.
- **Niri → Hyprland shortcut map:** Added table to §4.2 — full Niri-vs-Hyprland keybind comparison (verified against real Niri config), plus a "not mapped" list (monitor nav, width ±10%, tabbed, etc.).
- **IPC explainer:** Added "What IPC is" + verification note to the Celestia section.
- **PCoIP section rewritten:** §9 now reflects Hyprland's integrated XWayland (no xwayland-satellite) — native Wayland path via pcoip-client fork + XWayland fallback, no config-swap hack; keyboard-inhibit levers (`dont_inhibit`, `no_shortcuts_inhibit`) + test checklist.
- **pixie-sddm theme:** SDDM section now recommends pixie-sddm (Material Design 3 / Pixel UI, AUR `pixie-sddm-git`) with Qt6 prereqs + theme.conf setup.
- **Cursor themes:** New "Cursor Themes" section — Phinger (XCursor) + Bibata Classic (`bibata-cursor-git`, hyprcursor + XCursor), `hyprctl setcursor` for native, `XCURSOR_THEME`/`XCURSOR_SIZE` env for XWayland/GTK.
- **Live wallpapers (optional):** Celestia section gains mpvpaper how-to — MotionBGs `.mp4` download, `mpvpaper -o loop`, autostart in Lua, layer-shell conflict note with Celestia's static-only wallpaper.

### 2026-07-19

- **Unified rewrite:** Merged all individual guides into one unified guide with decision matrix.
- **Niri + Noctalia split:** Compositor (§7.2) and shell (§7.3) are now separate sections — ready for future compositors (Hyprland, MangoWC, DMS).
- **Kernel independence:** Kernel choice is a free variable — `linux-zen`, `linux`, `linux-lts` work on Vanilla Arch; **any `linux-cachyos*` kernel requires the CachyOS repos** (added post-chroot, then the kernel is swapped in the CachyOS Repos section).
- **UUID auto-detection:** All partition UUIDs now detected by type (ESP GUID / swap / btrfs), no hardcoded `/dev/nvme0n1pN` paths.
- **Explanations:** Added context, rationale, and "why" throughout every section.
- **Archived:** Old individual guides moved to `archive/`. Fedora guide removed.

### 2026-07-13

- **GRUB + CachyOS:** Switched from Limine to GRUB for CachyOS combo — `/boot` on Btrfs `@boot` subvolume for snapshots. *(Zen_Grub_CachyOS)*
- **Niri + Noctalia (fresh):** Initial version — forked from Zen_Grub_Brtfs. Replaced KDE Plasma with Niri + Noctalia v5. Uses `greetd` + `noctalia-greeter` instead of `plasma-login-manager`. *(Zen_Niri_Noctalia)*

### 2026-06-16

- **AUR security hardening:** Following the [June 2026 AUR malware incident](https://archlinux.org/news/active-aur-malicious-packages-incident/), added PKGBUILD review checklist. Moved all official-repo packages from `yay` to `pacman`. AUR-only packages marked 🔒. *(Zen_Grub_Brtfs)*
- **Cleanup:** Removed unreferenced packages (`inotify-tools`, `openbsd-netcat`, `vim`, `wget`, `snapper-tools`, `acpi_call`). Consolidated 8 separate `pacman -S` calls into one. *(Zen_Grub_Brtfs)*
- **SSH fixes:** Removed deprecated `Protocol 2`, replaced `ChallengeResponseAuthentication` with `KbdInteractiveAuthentication`, removed insecure `ForwardAgent yes`. *(Zen_Grub_Brtfs)*

### 2026-06-07

- **Plasma Login Manager PAM:** Fixed critical login failure — PLM doesn't ship a default PAM config. Added mandatory `/etc/pam.d/plasmalogin` creation step. *(Zen_Grub_Brtfs, Zen_Grub_CachyOS)*
- **GPU auto-detection:** `lspci`-based GPU vendor detection. NVIDIA driver only installed if dGPU present. *(all guides)*
- **NVIDIA open driver:** Replaced proprietary option with single `nvidia-open-dkms` (610.x). *(all guides)*
- **pyenv:** Bumped Python install from 3.12 → 3.13.2. *(all guides)*

### 2026-05-16

- **SDDM → Plasma Login Manager:** Replaced SDDM with `plasma-login-manager` (Plasma 6.6+ native login manager). *(Zen_Grub_Brtfs)*
- **NVIDIA 590xx:** Updated AUR driver reference (580xx no longer exists). *(Zen_Grub_Brtfs)*

### 2026-03-21

- **GRUB variant created:** Forked from Limine guide because Limine cannot boot from Btrfs `/boot`. Wanted `/boot` in snapshots. *(Zen_Grub_Brtfs, Zen_Grub_CachyOS)*

### 2025-12-26

- **KDE theme stutter:** Narrowed down to specific themes — Whitesur, Orchis, Colloid cause stutter. Qogir, Darkly, Vinyl are safe. *(Zen_Grub_CachyOS)*

### 2025-12-22

- **linux-zen over CachyOS:** Switched back to `linux-zen` due to minor KDE Plasma window resize stutter with CachyOS kernels. *(Zen_Grub_CachyOS)*

---

## 📁 Archive

Old individual guides (merged into unified guide above):

- [`archive/Arch Linux_Zen_Grub_Brtfs.md`](archive/Arch%20Linux_Zen_Grub_Brtfs.md) — GRUB + linux-zen + KDE
- [`archive/Arch Linux_Zen_Grub_CachyOS.md`](archive/Arch%20Linux_Zen_Grub_CachyOS.md) — GRUB + CachyOS + KDE
- [`archive/Arch Linux_Zen_Niri_Noctalia.md`](archive/Arch%20Linux_Zen_Niri_Noctalia.md) — GRUB + linux-zen + Niri+Noctalia

---

## 🙏 Credits & Thanks

Huge thanks to the authors/maintainers of these guides and notes that helped shape parts of this memo:

- `fstab` notes: <https://gist.github.com/mjkstra/96ce7a5689d753e7a6bdd92cdc169bae#fstab>
- Arch install walkthrough/reference: <https://github.com/silentz/arch-linux-install-guide>
- Chroot exit + reboot checklist: <https://gist.github.com/yovko/512326b904d120f3280c163abfbcb787#exit-from-chroot-and-reboot>
- NVIDIA driver guide: <https://github.com/korvahannu/arch-nvidia-drivers-installation-guide>
- Noctalia v5 docs: <https://docs.noctalia.dev/noctalia/>
- Niri Arch Wiki: <https://wiki.archlinux.org/title/Niri>
- CachyOS Niri config patterns: <https://github.com/CachyOS/cachyos-niri-noctalia>
- [Arch Wiki](https://wiki.archlinux.org/)
- [Limine](https://github.com/limine-bootloader/limine)
- [CachyOS](https://cachyos.org/)

---

*Last updated: December 2026*
