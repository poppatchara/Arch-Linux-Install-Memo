# Arch Linux Installation Guide 🐧

> 🧭 **Nav:** [← README](README.md) · [Index](README.md) · [KDE Plasma →](KDE_Plasma.md)

Personal notes for rebuilding my daily Arch install: UEFI, single NVMe, Btrfs root.
Written for SSH remote install — every code block is copy-paste ready.
Not the best way. Just the way I like.

---

## Contents

- [Decision Matrix](#decision-matrix)
- [§0 — Live ISO Prep](#0--live-iso-prep)
  - [0.0 SSH Setup](#00-ssh-setup)
  - [0.1 Pacman Config](#01-pacman-config)
  - [0.2 Mirror List](#02-mirror-list)
- [§1 — Partition & Format](#1--partition--format)
  - [▸ GRUB](#-grub)
  - [▸ Limine](#-limine)
- [§2 — Btrfs Subvolumes & Mounts](#2--btrfs-subvolumes--mounts)
  - [2.1 Common Subvolumes](#21-common-subvolumes)
  - [▸ 2.2 Common Mounts](#-22-common-mounts)
  - [▸ 2.3 Boot & ESP Mount (per-bootloader)](#-23-boot--esp-mount-per-bootloader)
  - [2.4 fstab](#24-fstab)
- [§3 — Base Install](#3--base-install)
  - [3.0 CPU Detection](#30-cpu-detection)
  - [3.0a Optional: Enable CachyOS Repos](#30a-optional-enable-cachyos-repos-live-iso)
  - [3.1 Select Kernels](#31-select-kernels)
  - [3.2 vconsole](#32-vconsole)
  - [3.3 pacstrap](#33-pacstrap)
  - [3.4 Enter chroot](#34-enter-chroot)
- [CachyOS Repos](#cachyos-repos-optional)
- [§4 — Chroot Configuration](#4--chroot-configuration)
  - [4.1 Safety Check](#41-safety-check)
  - [4.2 Locale & Timezone](#42-locale--timezone)
  - [4.3 Hostname](#43-hostname)
  - [4.4 Users & Sudo](#44-users--sudo)
  - [4.5 mkinitcpio](#45-mkinitcpio)
- [§5 — Bootloader](#5--bootloader)
  - [▸ GRUB](#-52-grub)
  - [▸ Limine](#-53-limine)
- [§6 — Services & QoL](#6--services--qol)
  - [6.1 Extra Packages](#61-extra-packages)
  - [6.2 Enable Services](#62-enable-services)
  - [6.3 AUR Helper (yay or paru)](#63-aur-helper-yay-or-paru)
- [§7 — Reboot](#7--reboot)
- [§8 — Post-Install](#8--post-install)
  - [8.1 XDG User Dirs](#81-xdg-user-dirs)
  - [8.2 CachyOS Extras](#82-cachyos-extras-optional)
  - [8.3 GPU Driver](#83-gpu-driver)
  - [8.4 Snapper](#84-snapper)
  - [8.5 SSH Hardening](#85-ssh-hardening)
  - [8.6 Firewall](#86-firewall)
  - [8.7 AppArmor](#87-apparmor-optional)
  - [8.8 Extra Packages & Fonts](#88-extra-packages--fonts)
  - [8.9 pyenv](#89-pyenv)
  - [8.10 SPDIF Audio Fix](#810-spdif-audio-fix-optional)
  - [8.11 Cache Cleanup](#811-cache-cleanup)
- [§9 — Desktop Stack](#9--desktop-stack)
  - [▸ Secret Storage (all paths)](#-secret-storage-all-paths)
- [§10 — Flatpak & GUI Apps](#10--flatpak--gui-apps)
- [Credits](#credits)

---

## ✅ Progress Checklist

Tick these off as you go — GitHub and most Markdown editors render them as checkboxes (VS Code preview lets you click them; links jump to the section):

- [ ] [§0 — Live ISO Prep](#0--live-iso-prep)
- [ ] [§1 — Partition & Format](#1--partition--format)
- [ ] [§2 — Btrfs Subvolumes & Mounts](#2--btrfs-subvolumes--mounts)
- [ ] [§3 — Base Install](#3--base-install)
- [ ] [§4 — Chroot Configuration](#4--chroot-configuration)
- [ ] [§5 — Bootloader](#5--bootloader)
- [ ] [§6 — Services & QoL](#6--services--qol)
- [ ] [§7 — Reboot](#7--reboot)
- [ ] [§8 — Post-Install](#8--post-install)
- [ ] [§9 — Desktop Stack](#9--desktop-stack)
- [ ] [§10 — Flatpak & GUI Apps](#10--flatpak--gui-apps)

---

## Decision Matrix

Choose ONE per row (multiple kernels OK). Each choice maps to the section where it takes effect.

| # | Decision | A | B | C | D | E | § |
|---|----------|------|---|---|---|---|---|
| 1 | **Kernel** | `linux-zen` | `linux-cachyos` *(only via §3.0a, up front — no post-chroot swap)* | `linux` / `linux-lts` | | | §3 |
| 2 | **Repos** | Vanilla Arch | CachyOS repos *(packages only — kernels must be chosen up front)* | | | | §3.0a (live ISO) or CachyOS Repos (post-chroot) |
| 3 | **Desktop** | KDE Plasma | Niri + Noctalia | Hyprland + Noctalia *(scrolling or tiling — see §9)* | Hyprland + DMS 🎨 | Umbriel + Noctalia *(full Noctalia environment — see §9)* | §9 |
| 4 | **Bootloader** | GRUB | Limine | | | | §1,§2,§5 |

> **Kernel & repos — mostly independent.** `linux-zen`, `linux`, `linux-lts` work on Vanilla Arch. **Any `linux-cachyos*` kernel requires the CachyOS repos** — none are in the official `[extra]` repo, and a kernel can only be picked up front: enable the repos on the live ISO ([§3.0a](#30a-optional-enable-cachyos-repos-live-iso)) and pacstrap a `linux-cachyos*` kernel directly in §3.1. **CachyOS repos post-chroot** ([CachyOS Repos](#cachyos-repos-optional)) still give you CachyOS-optimized binaries for other packages — there is just no kernel swap.

### Recommended Combos

These are the configurations this guide has been battle-tested with:

| Combo | Kernel | Repos | Desktop | Bootloader |
|-------|--------|-------|---------|------------|
| ⭐ **KDE Daily** | linux-zen | Vanilla | KDE Plasma | GRUB |
| 🏔️ **Niri Lean** | linux-zen | Vanilla | Niri+Noctalia | GRUB |
| 🪟 **Hyprland Scrolling** | linux-zen | Vanilla | Hyprland + Noctalia (Scrolling) | GRUB |
| 🪟 **Hyprland Tiling** | linux-zen | Vanilla | Hyprland + Noctalia (Tiling) | GRUB |
| 🎨 **Hyprland DMS** | linux-zen | Vanilla | Hyprland + DMS | GRUB |
| 🪽 **Umbriel Full Noctalia** | linux-zen | Vanilla | Umbriel + Noctalia | GRUB |
| 🚀 **CachyOS KDE** | linux-cachyos | CachyOS | KDE Plasma | Limine |

---

## §0 — Live ISO Prep

The Arch ISO boots you into a minimal live environment. We'll configure it for fast package downloads, then SSH in from a client machine so we can copy-paste commands comfortably.

### 0.0 SSH Setup

The live ISO runs an SSH server — you just need to set a root password and find the IP:

```bash
passwd
ip a | grep 'inet '  # note the IP address
```

Now from your client machine (the one with a real keyboard and a browser for reading this guide):

```bash
ssh root@<IP>
```

Every command from here on runs over SSH. Type carefully — there's no GUI to fall back on.

### 0.1 Pacman Config

Speed up downloads and enable the `[multilib]` repo (needed for 32-bit libraries like Steam):

```bash
conf=/etc/pacman.conf
perl -pi -e '
  s/^(ParallelDownloads\s*=\s*)5/${1}15/;
  s/^#Color/Color/;
' "$conf"
perl -0777 -pi -e '
s/^#\[(multilib)\]\n#(Include\s*=\s*\/etc\/pacman\.d\/mirrorlist)(\n)/[\1]\n\2\3/mg
' "$conf"
pacman -Syy
```

### 0.2 Mirror List

Arch ships with a global mirror list. Filter to nearby mirrors (Thailand + Singapore) ranked by speed — `-f 10` keeps the 10 fastest, `-l 10` only considers mirrors synced in the last 10 hours. `reflector` ships in the live ISO:

```bash
reflector -c Thailand,Singapore -f 10 -l 10 > /etc/pacman.d/mirrorlist
pacman -Syy
```

---

## §1 — Partition & Format

> ⚠️ **Pick ONE bootloader below.** These are alternatives — do not install both.

The bootloader determines the partition layout. The key difference:

- **GRUB** can read Btrfs natively. `/boot` lives inside `@`, so kernel + initramfs are covered by root snapshots and rollbacks (no separate `@boot` to manage).
- **Limine** only reads FAT. Kernels and initramfs must be copied to the EFI System Partition (FAT32), which is outside snapshot coverage.

Neither uses a swap partition — swap is a **file on a dedicated `@swap` subvolume** (set up in §2.2), so every layout is just the ESP plus one Btrfs partition:

---

### ▸ GRUB

ESP mounted at `/boot/EFI`, with Btrfs taking the rest. Swap is a **file on a `@swap` subvolume** (set up in §2.2), not a partition:

| Partition | Size | Type | Mount |
|-----------|------|------|-------|
| p1 | 2–4G | EFI System | `/boot/EFI` |
| p2 | Remainder | Btrfs root | `/` |

#### Step 1 — Create Partitions with cfdisk

`cfdisk` is a terminal-based partition editor. Use arrow keys, Enter, and Tab to navigate:

```bash
cfdisk /dev/nvme0n1
```

1. If prompted, select **GPT** label type
2. **Create p1:** `[New]` → `2G` (or `4G`) → `[Type]` → `EFI System`
3. **Create p2:** `↓` to free space → `[New]` → (accept default = remainder) → `[Type]` → `Linux filesystem`
4. `[Write]` → type `yes` → `[Quit]`

#### Step 2 — Format

Each partition gets its filesystem. `mkfs.fat` for the ESP (UEFI firmware requirement) and `mkfs.btrfs` for the root. The `-L` label is cosmetic — helps identify the disk in file managers:

```bash
mkfs.fat -F32 -n EFI /dev/nvme0n1p1
mkfs.btrfs -f -L Arch /dev/nvme0n1p2
```

#### Step 3 — Capture UUIDs

UUIDs are stable identifiers — unlike `/dev/nvme0n1pN` which can change if disk topology shifts. We detect by filesystem label (`EFI`) and type (`btrfs`) so the guide works on any disk:

```bash
esp_part="$(blkid -L EFI -o device)"
esp_uuid="$(blkid -s UUID -o value "$esp_part")"
root_part="$(blkid -t TYPE=btrfs -o device | head -1)"
root_uuid="$(blkid -s UUID -o value "$root_part")"
```

---

### ▸ Limine

ESP mounted at `/boot` directly (because Limine reads kernels from FAT), with Btrfs taking the rest. Swap is a **file on a `@swap` subvolume** (set up in §2.2), not a partition:

| Partition | Size | Type | Mount |
|-----------|------|------|-------|
| p1 | 2–4G | EFI System | `/boot` |
| p2 | Remainder | Btrfs root | `/` |

#### Step 1 — Create Partitions with cfdisk

```bash
cfdisk /dev/nvme0n1
```

1. If prompted, select **GPT** label type
2. **Create p1:** `[New]` → `2G` (or `4G`) → `[Type]` → `EFI System`
3. **Create p2:** `↓` to free space → `[New]` → (accept default = remainder) → `[Type]` → `Linux filesystem`
4. `[Write]` → type `yes` → `[Quit]`

#### Step 2 — Format

```bash
mkfs.fat -F32 -n EFI /dev/nvme0n1p1
mkfs.btrfs -f -L Arch /dev/nvme0n1p2
```

#### Step 3 — Capture UUIDs

Same label-based detection as GRUB:

```bash
esp_part="$(blkid -L EFI -o device)"
esp_uuid="$(blkid -s UUID -o value "$esp_part")"
root_part="$(blkid -t TYPE=btrfs -o device | head -1)"
root_uuid="$(blkid -s UUID -o value "$root_part")"
```

---

## §2 — Btrfs Subvolumes & Mounts

> **Decision:** Subvolume layout depends on bootloader.

Btrfs subvolumes are like lightweight partitions inside a single filesystem. They share the same space but can be snapshotted independently. This matters because:

- `@` (root) gets snapshot coverage via Snapper
- `@var_log` and `@var_cache` are isolated — they change constantly but we don't need to snapshot them
- `@var_tmp` for `/var/tmp` — temporary files, excluded from snapshots
- `@home` gets light snapshot coverage (optional)
- `@root` keeps `/root` (the root user's home) separate
- `@swap` holds the swap **file** on its own subvolume — required because Btrfs forbids snapshots of a subvolume containing an active swap file (so it can't live inside `@`)

The `@` naming convention came from openSUSE's Snapper layout. It's not required, but most tooling expects it.

Mount options:
- `compress=zstd:1` — transparent compression at level 1 (fast). Btrfs compresses data before writing to disk. Level 1 is near-zero CPU overhead.
- `noatime` — don't update file access timestamps. Significantly reduces metadata writes, especially on SSDs.

### 2.1 Common Subvolumes

First, mount the Btrfs root so we can create subvolumes inside it:

```bash
mount UUID="${root_uuid}" /mnt

btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@var_log
btrfs subvolume create /mnt/@var_cache
btrfs subvolume create /mnt/@var_tmp
btrfs subvolume create /mnt/@root
btrfs subvolume create /mnt/@swap
```

> Optional: add `@home_cache`, `@home_downloads`, `@home_git` subvolumes if you want to exclude those directories from snapshots (they tend to be large and change frequently).

#### About the `@swap` subvolume

Swap on Btrfs is a **file**, not a partition — but it can't just live inside `@`. Btrfs has hard constraints on swap files that force a dedicated subvolume:

- **No snapshots of a live swap subvolume.** Btrfs *refuses* to snapshot a subvolume that contains an active swap file (`btrfs subvolume snapshot` errors out). If the swap file sat inside `@`, you'd be unable to take any `@` snapshot — killing the whole Snapper/snap-pac rollback story. So the swap file gets its own `@swap` subvolume (snapshotting it is neither needed nor wanted).
- **Data profile must be `single`.** A swap file can't live on a multi-device / RAID data profile. On a single-disk install (the normal case) this is a non-issue.
- **Must be pre-allocated and NOCOW.** Swap files can't be copy-on-write and can't have holes. `btrfs filesystem mkswapfile` handles both automatically (it preallocates the blocks and sets the NOCOW attribute) — don't hand-roll this with `dd` + `chattr +C` + `mkswap`, the `btrfs` helper is the supported, correct path and also stamps an explicit UUID.

**Layout result:** the ESP + one Btrfs partition holds `@`, `@home`, `@var_*`, `@root`, `@srv`, and now `@swap`. The swap file lives at `/swap/swapfile` on its own subvolume. Its size is yours to pick — equal to RAM if you want hibernation to have room for the full suspend image, smaller if you just want overflow swap (see §2.2's `swap_size`).

**Hibernation is the one trickier bit.** With a swap *file* (vs a partition), the kernel needs both the block device holding the file **and** its physical offset:

- `resume=UUID=<btrfs root device UUID>` — the device `@swap` sits on
- `resume_offset=<physical offset>` — obtained with `btrfs inspect-internal map-swapfile -r /swap/swapfile` (never `filefrag` on Btrfs — it reports a virtual address, not the real disk offset)

Both are captured as `resume_uuid` / `resume_offset` in §2.2 and wired into the bootloader command line in §5.1. The `resume` mkinitcpio hook (§4) already handles the initramfs side.

### ▸ 2.2 Common Mounts

The GRUB and Limine paths share almost everything — only the boot/ESP handling differs. So we do the shared part once here, then the bootloader-specific part in §2.3.

We create `@srv` (server data separation for Limine) and `@swap` (swap-file home) up front. `/boot` is **not** a separate `@boot` subvolume — for GRUB it lives inside `@`, so a single rollback of `@` covers kernel + initramfs + system together; Limine's `/boot` is the ESP (handled in §2.3):

```bash
btrfs subvolume create /mnt/@srv

umount -R /mnt
mount -o compress=zstd:1,noatime,subvol=@ UUID="${root_uuid}" /mnt
mount --mkdir -o compress=zstd:1,noatime,subvol=@home     UUID="${root_uuid}" /mnt/home
mount --mkdir -o compress=zstd:1,noatime,subvol=@var_log  UUID="${root_uuid}" /mnt/var/log
mount --mkdir -o compress=zstd:1,noatime,subvol=@var_cache UUID="${root_uuid}" /mnt/var/cache
mount --mkdir -o compress=zstd:1,noatime,subvol=@var_tmp   UUID="${root_uuid}" /mnt/var/tmp
mount --mkdir -o compress=zstd:1,noatime,subvol=@root     UUID="${root_uuid}" /mnt/root
mount --mkdir -o compress=zstd:1,noatime,subvol=@swap     UUID="${root_uuid}" /mnt/swap
```

**Create the swap file** on `@swap`. `btrfs filesystem mkswapfile` handles the preallocation and NOCOW attribute automatically (Btrfs swap files need both), plus sets an explicit `--uuid` so the swap file is stable across boots:

```bash
swap_size="32G"   # set to your RAM size (for hibernation) or less if you only want overflow swap
btrfs filesystem mkswapfile --size "${swap_size}" --uuid clear /mnt/swap/swapfile
swapon /mnt/swap/swapfile
```

**Capture the hibernation resume values.** With a swap file (unlike a swap partition), `resume=` names the **block device holding the file** and `resume_offset=` the physical offset within it. On Btrfs you must get the offset with `btrfs inspect-internal map-swapfile` (not `filefrag`, which lies about physical offsets on Btrfs):

```bash
resume_uuid="${root_uuid}"                                    # swap file lives on the root Btrfs device
resume_offset="$(btrfs inspect-internal map-swapfile -r /mnt/swap/swapfile)"
echo "resume_uuid=${resume_uuid} resume_offset=${resume_offset}"   # verify before proceeding
```

> `/boot` is a path inside `@` (for GRUB), not a separate `@boot` subvolume. This matters **only for GRUB**: its kernel + initramfs live at `@/boot`, so they're captured by every `@` snapshot and roll back with the system. Limine ignores `@/boot` entirely — it reads kernels from the FAT32 ESP (see §2.3), so its boot files are never snapshotted. `@srv` is created here because it costs nothing on a fresh install and keeps server data out of snapshots; it's only mounted if you actually use it. `@swap` houses the swap file — it must stay out of `@` because Btrfs refuses to snapshot a subvolume that holds an active swap file.

### ▸ 2.3 Boot & ESP Mount (per-bootloader)

Everything above is identical — here is where GRUB and Limine diverge. Pick the block for your bootloader from the [Decision Matrix](#decision-matrix).

With `/boot` now a path inside `@` (per §2.2), the bootloaders differ only in how the FAT32 ESP relates to it: **GRUB** keeps `/boot` as the Btrfs `@/boot` and tucks the ESP *inside* it; **Limine** can't read Btrfs, so the ESP shadows `/boot` entirely.

**GRUB** — reads Btrfs natively, so it reads the kernel from `@/boot` directly. The ESP is mounted *inside* it at `/boot/EFI` (chain-load target):

```bash
mount --mkdir UUID="${esp_uuid}" /mnt/boot/EFI
```

> The ESP is mounted at `/boot/EFI` — inside the Btrfs `/boot` (which is `@/boot`). GRUB reads the kernel from Btrfs `@/boot`, then chain-loads from the FAT32 ESP at `/boot/EFI`. Because `/boot` is inside `@`, kernel + initramfs are part of every `@` snapshot, so a rollback restores the whole system including boot files.

**Limine** — can't read Btrfs, so the ESP is mounted directly *over* `/boot`. Kernel/initramfs artifacts get copied to FAT32 in the [Bootloader section](#5--bootloader):

```bash
mount --mkdir UUID="${esp_uuid}" /mnt/boot
```

> This shadows the `@/boot` directory with the ESP — only the FAT32 contents are visible at `/boot`, so Limine's kernel/initramfs live **on the ESP, outside `@`**, and are **never captured by snapshots**. A rollback of `@` won't touch the boot files. If you want bootable snapshots with Limine, you need `limine-snapper-sync` (copies each snapshot's kernel + initramfs into the ESP and boots via an overlayfs hook) — see §8.4. The empty `@/boot` path still exists but is unused on Limine installs.

### 2.4 fstab

`genfstab` generates `/etc/fstab` from the current mount state. Using `-U` writes UUIDs (not device paths). Always glance at the output before moving on — a misconfigured fstab means an unbootable system. Swap files are **not** emitted by `genfstab`, so we add that entry by hand:

```bash
mkdir -p /mnt/etc
genfstab -U /mnt > /mnt/etc/fstab
cat /mnt/etc/fstab  # sanity check — should include the @swap mount line at /swap

# Add the swap file entry (genfstab doesn't write swap files)
echo "/swap/swapfile none swap defaults 0 0" >> /mnt/etc/fstab
```

> The `subvol=@swap` mount at `/swap` (from genfstab) and the `/swap/swapfile` swap line are **both** needed — the subvolume must be mounted before `swapon` can activate the file inside it.

---

## §3 — Base Install

> **Decision: Kernel.**

- `linux-zen` — kernel tuned for desktop/laptop responsiveness (lower latency, different scheduler defaults). My daily driver.
- `linux` — vanilla stable kernel. Conservative, well-tested.
- `linux-lts` — long-term support. Older but extremely stable. Good fallback.
- `linux-cachyos*` (cachyos / bore / eevdf / bmq / lts / deckify / hardened) — needs the CachyOS repos, which can only be resolved from the live ISO ([§3.0a](#30a-optional-enable-cachyos-repos-live-iso)). If you want a CachyOS kernel, decide now — there is no post-chroot kernel swap.

> **Decision: Repos.** Vanilla Arch (`[core]`, `[extra]`, `[multilib]`) vs adding CachyOS repos. Two entry points:
> - **CachyOS-first** — enable the repos on the live ISO ([§3.0a](#30a-optional-enable-cachyos-repos-live-iso)) before §3.1, then pacstrap installs a `linux-cachyos*` kernel directly. The only way to get a CachyOS kernel.
> - **Post-chroot (default)** — start vanilla (any kernel from §3.1), then install the repos after chroot in the [CachyOS Repos](#cachyos-repos-optional) section for CachyOS-optimized binaries of other packages. Note: this does **not** change your kernel — pick a `linux-cachyos*` kernel up front if you want one.

### 3.0a Optional: Enable CachyOS Repos (Live ISO)

Do this **only** if you want a `linux-cachyos*` kernel installed from the start (pure CachyOS route) — it's the only way to get a CachyOS kernel. This adds the repos to the **live ISO's** pacman so §3.1/§3.3 can resolve them. Skipping it means you get a vanilla kernel and CachyOS repos later ([CachyOS Repos](#cachyos-repos-optional)) only for non-kernel packages.

> **Don't run `cachyos-repo.sh` here.** That script (a) installs CachyOS's forked pacman and (b) does a full package reinstall — both are **chroot operations** for the [CachyOS Repos](#cachyos-repos-optional) section. On the live ISO we only add the repos themselves (keyring + mirrorlists + pacman.conf), which is all pacstrap needs.

```bash
# Only if you want a linux-cachyos* kernel from pacstrap.
# 1. Trust the CachyOS signing key
sudo pacman-key --recv-keys F3B607488DB35A47 --keyserver keyserver.ubuntu.com
sudo pacman-key --lsign-key F3B607488DB35A47

# 2. Install keyring + mirrorlists (ALL THREE needed — v3/v4 tiers + base)
#    Resolves the latest version from the live repo — no hardcoded pins to go stale
PKG_BASE="https://mirror.cachyos.org/repo/x86_64/cachyos"
for p in cachyos-keyring cachyos-mirrorlist cachyos-v3-mirrorlist cachyos-v4-mirrorlist; do
  url="$PKG_BASE/$(curl -s "$PKG_BASE/" | grep -oE "${p}-[0-9][^\"<]*\.pkg\.tar\.zst" | sort -V | tail -1)"
  sudo pacman -U --noconfirm "$url"
done

# 3. Enable the repos in the live ISO's pacman.conf.
#    MUST be inserted BEFORE [core] (not appended at the end) so that
#    (a) CachyOS's forked pacman / optimized binaries win over vanilla Arch
#    (b) a linux-cachyos* kernel is actually selectable at pacstrap time.
#    Appending puts them last → [core] (first) wins → you get vanilla Arch
#    pacman, which warns "unknown key '%INSTALLED_DB%'" on every yay/pacman -Qi
#    (the %INSTALLED_DB% field is CachyOS-only package metadata the vanilla
#    libalpm doesn't recognize).
#    Official per-tier layout: each tier = 3 sections (e.g. cachyos-v3,
#    cachyos-core-v3, cachyos-extra-v3) all including the SAME tier mirrorlist
#    + the base [cachyos] section. All tiers are listed here; pacman's
#    "Architecture = auto" picks the best tier your CPU supports.
sudo sed -i '/^\[core\]/i \
[cachyos-v3]\nInclude = /etc/pacman.d/cachyos-v3-mirrorlist\n[cachyos-core-v3]\nInclude = /etc/pacman.d/cachyos-v3-mirrorlist\n[cachyos-extra-v3]\nInclude = /etc/pacman.d/cachyos-v3-mirrorlist\n[cachyos-v4]\nInclude = /etc/pacman.d/cachyos-v4-mirrorlist\n[cachyos-core-v4]\nInclude = /etc/pacman.d/cachyos-v4-mirrorlist\n[cachyos-extra-v4]\nInclude = /etc/pacman.d/cachyos-v4-mirrorlist\n[cachyos]\nInclude = /etc/pacman.d/cachyos-mirrorlist\n' /etc/pacman.conf

# Verify the repos landed ABOVE [core]:
grep -nE '^\[(core|cachyos)' /etc/pacman.conf

# 4. Refresh the live ISO's package DB with the new repos
sudo pacman -Syy
```

> **After §3.3 pacstrap, copy the CachyOS mirrorlists into the chroot yourself.** pacstrap only copies `/etc/pacman.d/mirrorlist` (the Arch default) and `/etc/pacman.conf` into `/mnt` — it does **not** copy the separate `cachyos-*-mirrorlist` files. Without them, the copied `pacman.conf` references `Include = /etc/pacman.d/cachyos-*-mirrorlist` that don't exist inside the chroot, and pacman there can't reach the repos. See §3.3 for the exact `cp`.

### 3.0 CPU Detection

The `*-ucode` package loads CPU microcode updates at boot — critical for security and stability:

```bash
cpu=intel
lscpu | grep -qi amd && cpu=amd
```

### 3.1 Select Kernels

Install at least one. You can install multiple — common combos: `linux-zen` (daily) + `linux-lts` (fallback).

> `linux-cachyos*` kernels need the CachyOS repos. If you enabled them on the live ISO ([§3.0a](#30a-optional-enable-cachyos-repos-live-iso)), you can pick a CachyOS kernel here and pacstrap installs it directly. Otherwise stay with one of the vanilla kernels above — the CachyOS repos (and their kernels) are only available from the live ISO, so a `linux-cachyos*` kernel must be chosen here if you want one.

```bash
# Uncomment the kernels you want. You can install several - GRUB picks the first.
# Vanilla (all in Arch repos, always available):
#   linux-zen (interactivity), linux (stable), linux-lts (long-term),
#   linux-hardened (security), linux-rt (real-time)
# CachyOS variants (linux-cachyos*) only resolve if you enabled §3.0a on the live ISO:
#   linux-cachyos, linux-cachyos-bore, linux-cachyos-eevdf, linux-cachyos-bmq,
#   linux-cachyos-lts, linux-cachyos-deckify, linux-cachyos-hardened
KERNELS=(
  linux-zen
  # linux
  # linux-lts
  # linux-hardened
  # linux-rt
  # linux-cachyos
  # linux-cachyos-bore
  # linux-cachyos-hardened
)

# Build kernel package list for pacstrap
KERNEL_PKGS=()
for k in "${KERNELS[@]}"; do
  KERNEL_PKGS+=("$k" "$k-headers")
done
```

<details>
<summary>📋 Kernel reference — what each one is best at</summary>

| Kernel | Repo | Scheduler | Best for |
|--------|------|-----------|----------|
| `linux-zen` | `[extra]` | EEVDF | Desktop/laptop daily use — lower latency, tuned for interactivity |
| `linux` | `[core]` | EEVDF | Maximum stability — vanilla kernel, least patches, slowest to adopt new features |
| `linux-lts` | `[core]` | EEVDF | Fallback kernel — older version, ultra-stable, ideal rescue boot option |
| `linux-hardened` | `[extra]` | EEVDF | Security — hardened malloc/stack & other hardening patches (slightly slower) |
| `linux-rt` | `[extra]` | EEVDF (PREEMPT_RT) | Real-time (PREEMPT_RT) — pro audio / MIDI / latency-critical, clock source accuracy |
| `linux-cachyos` | CachyOS repos | EEVDF | CachyOS defaults — balanced optimization with extra patches (best all-round) |
| `linux-cachyos-bore` | CachyOS repos | BORE | Gaming/audio — Burst-Oriented Response Enhancer prioritizes foreground tasks |
| `linux-cachyos-eevdf` | CachyOS repos | EEVDF | General desktop — explicit EEVDF build (in case default scheduler changes) |
| `linux-cachyos-bmq` | CachyOS repos | BMQ | Niche — BitMap Queue scheduler, heavy multi-thread workloads (no sched-ext) |
| `linux-cachyos-lts` | CachyOS repos | EEVDF | CachyOS long-term support — stable fallback / second kernel |
| `linux-cachyos-deckify` | CachyOS repos | BORE | Steam Deck & handheld tuning — gaming hardware patches (BORE) |
| `linux-cachyos-hardened` | CachyOS repos | BORE | Hardened + BORE — very aggressive security (large performance hit) |

**Scheduler explainer:**
- **EEVDF** (Earliest Eligible Virtual Deadline First) — the default Linux scheduler since 6.6. Fair, predictable, good all-rounder.
- **BORE** (Burst-Oriented Response Enhancer) — prioritizes the currently-focused task. Noticeably snappier for single-app workloads (gaming, DAWs, video editing). Can slightly penalize heavy background tasks.
- **BMQ** (BitMap Queue) — simple bitmap-based scheduler. Great raw throughput on heavy multi-thread workloads, but niche and **no `sched-ext`** support. Pick only if a specific workload prefers it.

**CachyOS vs vanilla kernels:**
CachyOS kernels add patches for: x86-64-v3/v4 optimized code paths, BBRv3 TCP congestion control, AMD P-State EPP, LZ4 compression in the kernel, and various scheduler/MM tweaks. They live in the **CachyOS repos**, not `[extra]` — so for a CachyOS kernel you must enable the repos on the live ISO ([§3.0a](#30a-optional-enable-cachyos-repos-live-iso)) and select it here in §3.1. There is no post-chroot swap; CachyOS repos are only set up from the live ISO.

**Recommended approach:**
Install `linux-zen` as your daily driver and `linux-lts` as fallback. If you game or do real-time audio, add `linux-cachyos-bore` — picked up front via [§3.0a](#30a-optional-enable-cachyos-repos-live-iso) (CachyOS kernels can't be added later). GRUB picks the first kernel by default; hold Shift during boot to choose another.

</details>

### 3.2 vconsole

Sets the default TTY keymap and font. `ter-124n` is a high-DPI-friendly Terminus variant. This only affects the text-mode console (TTY), not your Wayland/X11 sessions:

```bash
cat <<'EOF' > /mnt/etc/vconsole.conf
KEYMAP=us
FONT=ter-124n
EOF
```

### 3.3 pacstrap

`pacstrap` bootstraps a new Arch system onto `/mnt`. It installs the package group `base`, your chosen kernel, firmware, essential tools, networking, SSH, and PipeWire for audio:

```bash
# KERNEL_PKGS may include a linux-cachyos* variant if you enabled §3.0a on the live ISO.
# pacstrap resolves them from the live ISO's pacman.conf (already carrying the [cachyos-*] repos).
pacstrap -K /mnt \
  base base-devel \
  "${KERNEL_PKGS[@]}" linux-firmware "${cpu}-ucode" \
  efibootmgr btrfs-progs dosfstools e2fsprogs exfatprogs \
  networkmanager openssh \
  nvim vim git sudo man curl \
  zsh zsh-completions zsh-autosuggestions bash-completion tmux \
  pipewire pipewire-alsa pipewire-pulse pipewire-jack wireplumber reflector

cp /etc/pacman.conf /mnt/etc/pacman.conf
cp /etc/pacman.d/mirrorlist /mnt/etc/pacman.d/mirrorlist

# If you enabled CachyOS repos on the live ISO (§3.0a), pacstrap copied pacman.conf
# (it already has the [cachyos-*] sections) but NOT the separate cachyos-*-mirrorlist
# files. Copy them too or pacman in the chroot can't reach the repos:
for m in cachyos-mirrorlist cachyos-v3-mirrorlist cachyos-v4-mirrorlist; do
  [ -f /etc/pacman.d/$m ] && cp /etc/pacman.d/$m /mnt/etc/pacman.d/$m
done
```

> **What we're installing:**
> - `base base-devel` — core Arch system + build toolchain
> - `${KERNEL_PKGS[*]}` — your chosen kernel(s) + headers (needed for DKMS modules like NVIDIA)
> - `linux-firmware` + microcode — hardware firmware + CPU patches
> - `efibootmgr btrfs-progs dosfstools` — UEFI boot management + filesystem tools
> - `networkmanager openssh` — networking + remote access
> - Editors, git, shell tools — daily driver CLI
> - `pipewire wireplumber` — modern audio stack (replaces PulseAudio/JACK)
> - `reflector` — auto-updates pacman mirror list
>
> ✅ **Verify:** `ls /mnt` — should show `etc/`, `usr/`, `boot/`, `home/` … (the new root). Empty means pacstrap didn't finish — check for errors above.

### 3.4 Enter chroot

`arch-chroot` switches into the new system — `/mnt` becomes `/`. From here on, we're configuring the installed system, not the live ISO:

```bash
arch-chroot /mnt
```

> **Newer option:** `arch-chroot -S /mnt` (arch-install-scripts ≥ 32, now the Arch wiki default) runs the chroot as a transient systemd unit — cleaner session handling. Plain `arch-chroot /mnt` still works exactly the same for everything in this guide.

### CachyOS Repos (optional)

<details>
<summary>CachyOS repos (optional, post-chroot) — click to expand</summary>

> Skip if using Vanilla Arch repos. If you enabled the repos on the live ISO ([§3.0a](#30a-optional-enable-cachyos-repos-live-iso)) you've already done the keyring/mirrorlist/pacman.conf steps — **jump straight to the `cachyos-repo.sh` part below** (it also installs the forked pacman + reinstall). For the vanilla-first route, this whole block adds the repos from scratch.
>
> **Note — the script also installs CachyOS's forked pacman** (`INSTALLED_FROM` tracking + auto arch detection). It's optional: vanilla Arch pacman works fine with the repos. To skip the fork, don't use the script — install just the keyring + mirrorlists by hand and add the tier sections (e.g. `cachyos-v3`, `cachyos-core-v3`, `cachyos-extra-v3` … plus base `[cachyos]`) to `/etc/pacman.conf` **above `[core]`** (the old §3.1 block in git history is exactly this, but it appends at the end — that ordering gives you vanilla Arch pacman, which warns on the CachyOS-only `%INSTALLED_DB%` field; placing the repos above `[core]` is what gets you the forked pacman instead).

```bash
# Trust the CachyOS signing key FIRST — without --lsign-key, pacman rejects the
# repo with "signature ... is unknown trust" (the official script usually does this,
# but if the keyserver hiccups you're stuck — doing it manually is idempotent)
sudo pacman-key --recv-keys F3B607488DB35A47 --keyserver keyserver.ubuntu.com
sudo pacman-key --lsign-key F3B607488DB35A47
sudo pacman -Syu

cd ~
curl https://mirror.cachyos.org/cachyos-repo.tar.xz -o cachyos-repo.tar.xz
tar xf cachyos-repo.tar.xz && cd cachyos-repo
sudo ./cachyos-repo.sh
cd ~ && rm -rf cachyos-repo cachyos-repo.tar.xz

# Reinstall everything from CachyOS repos
# All packages installed so far (§3) were from vanilla Arch.
# CachyOS packages have bumped pkgrel (1.2.3-1 → 1.2.3-1.1),
# so pacman sees them as newer and upgrades automatically.
sudo pacman -Qqn | sudo pacman -S --noconfirm -

# Replace zlib with CachyOS's zlib-ng-compat (same ABI, faster — avoids
# "Remove zlib?" conflict prompts on every later pacman command).
# --ask=4 answers YES to the conflict/remove prompt (--noconfirm alone answers N).
sudo pacman -S --noconfirm --ask=4 zlib-ng-compat lib32-zlib-ng-compat

# Rank CachyOS mirrors by speed
sudo pacman -S --noconfirm --needed cachyos-rate-mirrors
sudo cachyos-rate-mirrors
```

> After this, every package on the system is the CachyOS-optimized version.

</details>

---

## §4 — Chroot Configuration

We're now "inside" the new system. Everything from here through §7 runs in this chroot; the first reboot (§7) leaves it.

### 4.1 Safety Check

Verify we're actually in chroot (the root filesystem should be Btrfs, not the live ISO's overlay/squashfs):

```bash
[ "$(findmnt -n -o FSTYPE /)" = "btrfs" ] || { echo "ERROR: Not in chroot"; exit 1; }
```

### 4.2 Locale & Timezone

Locale determines language, date/number formatting, and character encoding. We generate four: US English (primary), British English, Japanese, and Thai:

```bash
ln -sf /usr/share/zoneinfo/Asia/Bangkok /etc/localtime
hwclock --systohc

sed -i 's/^#ja_JP.UTF-8 UTF-8/ja_JP.UTF-8 UTF-8/' /etc/locale.gen
sed -i 's/^#th_TH.UTF-8 UTF-8/th_TH.UTF-8 UTF-8/' /etc/locale.gen
sed -i 's/^#en_GB.UTF-8 UTF-8/en_GB.UTF-8 UTF-8/' /etc/locale.gen
sed -i 's/^#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
locale-gen
echo 'LANG=en_US.UTF-8' > /etc/locale.conf
```

> `hwclock --systohc` writes the current system time to the hardware clock — this is a **one-time** baseline. For the clock to stay correct after reboots, enable **automatic NTP sync** in [§6.2 Enable Services](#62-enable-services) (`systemd-timesyncd`).

### 4.3 Hostname

The system's network name. Change `host_name` to whatever identifies this machine:

```bash
host_name="arch"
echo "${host_name}" > /etc/hostname
cat <<EOF > /etc/hosts
127.0.0.1   localhost
::1         localhost
127.0.1.1   ${host_name}.localdomain ${host_name}
EOF
```

### 4.4 Users & Sudo

Create the root password, then your daily user. The `docker` group is pre-created so you can install Docker later without re-adding yourself to groups:

```bash
echo "Set root password:"
passwd

user=pop
groupadd -f docker
useradd -m -G wheel,storage,power,audio,video,docker -s /bin/bash $user
echo "Set password for ${user}:"
passwd $user

# Uncomment %wheel ALL=(ALL) ALL
EDITOR=vim visudo
```

> The group memberships: `wheel` (sudo access), `storage` (disk management), `power` (shutdown/reboot), `audio` (sound), `video` (GPU/backlight), `docker` (container management).

### 4.5 mkinitcpio

`mkinitcpio` builds the initramfs — the minimal Linux system that loads at boot before your root filesystem is mounted. We configure it to include Btrfs support and handle resume from swap (hibernation):

```bash
perl -pi -e '
  s/^MODULES=\(\)/MODULES=(btrfs)/;
  s/^BINARIES=\(\)/BINARIES=(\/usr\/bin\/btrfs)/;
  s/^HOOKS=\(.*\)$/HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block filesystems resume fsck)/;
' /etc/mkinitcpio.conf

mkinitcpio -P
```

> **HOOKS explained:**
> - `base` — core initramfs infrastructure
> - `udev` — device detection
> - `autodetect` — shrinks initramfs by including only currently-used modules
> - `microcode` — applies CPU microcode before kernel init
> - `modconf` — loads modules from modprobe.d config
> - `kms` — early KMS (kernel mode setting) for flicker-free boot
> - `keyboard keymap consolefont` — early keyboard + font support (keyboard input at the pre-mount stage)
> - `block` — block device support
> - `filesystems` — mounts root (includes Btrfs detection)
> - `resume` — hibernation resume from swap
> - `fsck` — filesystem check

---

## §5 — Bootloader

> ⚠️ **Pick ONE bootloader below.** These are alternatives — do not install both.

### Clean Old EFI Entries (optional)

UEFI motherboards accumulate stale boot entries from old installs. List them, then delete any you don't need:

```bash
efibootmgr -v                         # list all entries
# efibootmgr -b XXXX -B               # delete entry by boot number (e.g. 0001, 0002)
```

> Keep the entry for your current bootloader. If you see old "Linux Boot Manager", "Windows Boot Manager" from a wiped disk, or duplicates — remove them. The boot order (`BootOrder`) auto-updates.

### ▸ 5.1 Shared Bootloader Prep

These steps are identical for GRUB and Limine — do them once, pick a bootloader in 5.2/5.3.

First, detect CPU microcode and the root/swap UUIDs (used by both the kernel command line and config generation). These are re-detected here because §5 runs inside the chroot — a fresh shell that doesn't see the §2 variables:

```bash
ucode_img="intel"
lscpu | grep -qi amd && ucode_img="amd"

# root UUID (GRUB discovers / via search at mkconfig time; Limine uses it in kernel cmdline)
root_part="$(blkid -t TYPE=btrfs -o device | head -1)"
root_uuid="$(blkid -s UUID -o value "$root_part")"

# hibernation resume: swap file lives on the root device; offset from btrfs (not filefrag)
resume_uuid="${root_uuid}"
resume_offset="$(btrfs inspect-internal map-swapfile -r /swap/swapfile)"
```

> **Kernel parameters (shared core):** both bootloaders pass the same base tuning on the command line — `loglevel=3` (quiet boot), `resume=UUID=${resume_uuid} resume_offset=${resume_offset}` (hibernation from the swap **file**), `zswap.enabled=1 zswap.compressor=lz4 zswap.max_pool_percent=50 zswap.zpool=zsmalloc` (compressed RAM swap cache), `${ucode_img}_iommu=on iommu=pt` (GPU passthrough / IOMMU). GRUB gets these via `GRUB_CMDLINE_LINUX_DEFAULT`; Limine inlines them in each `limine.conf` entry. The one real difference — **root specification** — is handled per-bootloader below: GRUB omits `root=` (its `search` hook finds `/` automatically), while Limine must declare `root=UUID=${root_uuid} rootflags=subvol=@ rootfstype=btrfs rw`.

Re-enable the fallback initramfs for every installed kernel. mkinitcpio ≥40 ships `PRESETS=('default')` only — the fallback image is no longer built by default, which would leave the Limine `-fallback.img` entry in §5.3 pointing at a file that never gets created (GRUB picks the extra image up automatically):

```bash
for p in /etc/mkinitcpio.d/*.preset; do
  sed -i "s/^PRESETS=('default')$/PRESETS=('default' 'fallback')/" "$p"
  sed -i 's/^#\(fallback_image=\)/\1/; s/^#\(fallback_options=\)/\1/' "$p"
done

# Verify:
grep -H "PRESETS\|fallback_image" /etc/mkinitcpio.d/*.preset
```

Add the zswap compression modules to the initramfs so they're available immediately at boot (identical for both):

```bash
perl -0777 -i.bak -pe '
  s{^(?!\s*#)\s*MODULES=\(([^)]*)\)\s*$}{
    my @mods = grep { length } split " ", $1;
    my %seen; @mods = grep { !$seen{$_}++ } @mods;
    for my $add (qw(lz4 lz4_compress zsmalloc)) {
      push @mods, $add unless $seen{$add}++;
    }
    "MODULES=(" . join(" ", @mods) . ")"
  }mge;
' /etc/mkinitcpio.conf
mkinitcpio -P
```

### ▸ 5.2 GRUB

GRUB is the most widely-used Linux bootloader. It reads Btrfs directly, chain-loads from the ESP, and supports snapshot boot entries via `grub-btrfs`.

Install and deploy to the ESP:

```bash
pacman -S --noconfirm --needed grub
grub-install --target=x86_64-efi --efi-directory=/boot/EFI --bootloader-id=GRUB
```

Now apply the shared kernel parameters from §5.1 to GRUB's config. Note GRUB deliberately omits `root=` — its `search` hook finds `/` automatically at `grub-mkconfig` time:

```bash
sed -i '/^GRUB_CMDLINE_LINUX_DEFAULT=/d' /etc/default/grub
sed -i "/^GRUB_CMDLINE_LINUX=/a GRUB_CMDLINE_LINUX_DEFAULT=\"loglevel=3 resume=UUID=${resume_uuid} resume_offset=${resume_offset} zswap.enabled=1 zswap.compressor=lz4 zswap.max_pool_percent=50 zswap.zpool=zsmalloc ${ucode_img}_iommu=on iommu=pt\"" /etc/default/grub
```

Generate the GRUB configuration file and we're done:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

> **Dual-boot (optional):** If you have Windows or another OS on the same disk, install `os-prober` and regenerate: `pacman -S --needed os-prober && echo 'GRUB_DISABLE_OS_PROBER=false' >> /etc/default/grub && grub-mkconfig -o /boot/grub/grub.cfg`
>
> ✅ **Verify:** `grep -c menuentry /boot/grub/grub.cfg` — should list a menuentry per kernel (usually ≥ 2: main + fallback); the file exists at `/boot/grub/grub.cfg`.

### ▸ 5.3 Limine

Limine is a simpler, modern bootloader that works via the Limine boot protocol. It reads kernel + initramfs directly from the ESP (FAT32), so we copy artifacts there and generate a `limine.conf`. It reuses the `$root_uuid`, `$resume_uuid`, `$resume_offset`, and `$ucode_img` variables set in §5.1.

Install and register with the UEFI firmware:

```bash
pacman -S --noconfirm --needed limine
mkdir -p /boot/EFI/limine /boot/limine
cp -v /usr/share/limine/*.EFI /boot/EFI/limine/

efibootmgr --create --disk /dev/nvme0n1 --part 1 \
  --label "Limine Bootloader" \
  --loader '\EFI\limine\BOOTX64.EFI' \
  --unicode
```

> `efibootmgr --create` adds a boot entry to your motherboard's NVRAM. The `--unicode` flag enables UTF-8 support in the boot menu.

Now copy kernel, initramfs, and microcode to the ESP, then generate a `limine.conf` entry for each kernel. The first kernel in your list becomes the default:

```bash
# Copy artifacts
cp -v "/boot/${ucode_img}-ucode.img" /boot/limine/

# Generate limine.conf — one entry per kernel
cat > /boot/limine/limine.conf <<LIMINE_HEADER
TIMEOUT=3
DEFAULT_ENTRY=Arch Linux (${KERNELS[0]})

LIMINE_HEADER

for k in "${KERNELS[@]}"; do
  # Main entry
  cat >> /boot/limine/limine.conf <<BLOCK
/Arch Linux (${k})
    PROTOCOL: linux
    KERNEL_PATH: boot():/limine/vmlinuz-${k}
    MODULE_PATH: boot():/limine/${ucode_img}-ucode.img
    MODULE_PATH: boot():/limine/initramfs-${k}.img
    CMDLINE: loglevel=3 root=UUID=${root_uuid} rootflags=subvol=@ rootfstype=btrfs rw resume=UUID=${resume_uuid} resume_offset=${resume_offset} zswap.enabled=1 zswap.compressor=lz4 zswap.max_pool_percent=50 zswap.zpool=zsmalloc ${ucode_img}_iommu=on iommu=pt

/Arch Linux (${k} fallback)
    PROTOCOL: linux
    KERNEL_PATH: boot():/limine/vmlinuz-${k}
    MODULE_PATH: boot():/limine/initramfs-${k}-fallback.img
    CMDLINE: loglevel=3 root=UUID=${root_uuid} rootflags=subvol=@ rootfstype=btrfs rw
BLOCK
done

cat /boot/limine/limine.conf  # sanity check
```

> The `boot():` prefix means "the partition containing this config file" (the ESP). Each kernel gets two entries — main (with microcode, zswap, IOMMU) and fallback (stripped down, using the larger `-fallback.img` for rescue).

Pacman hook to keep Limine EFI files in sync after updates:

```bash
mkdir -p /etc/pacman.d/hooks
tee /etc/pacman.d/hooks/99-limine.hook >/dev/null <<'EOF'
[Trigger]
Operation = Install
Operation = Upgrade
Type      = Package
Target    = limine

[Action]
Description = Copy Limine EFI files to the ESP
When = PostTransaction
Exec = /usr/bin/cp /usr/share/limine/BOOTX64.EFI /boot/EFI/limine/
EOF
```

The zswap initramfs modules were already added and rebuilt in §5.1 (`mkinitcpio -P`), so the fresh initramfs files are ready. Copy them to the ESP alongside the already-copied kernel + microcode:

```bash
cp -v /boot/initramfs-*.img /boot/limine/
```

> ⚠️ **Remember:** After any kernel update, you must re-run the §5.1 prep (which rebuilds initramfs) then re-copy the new initramfs to `/boot/limine/`. The Limine hook above only copies its own EFI binary, not kernel artifacts. Consider `limine-mkinitcpio-hook` (AUR) for automation.
>
> ✅ **Verify:** `ls /boot/limine/` — expect `vmlinuz-*`, `initramfs-*.img`, `initramfs-*-fallback.img` and `limine.conf`; `grep -c '^/' /boot/limine/limine.conf` counts the boot entries (main + fallback).

---

## §6 — Services & QoL

These are the background services that keep your system running. NetworkManager handles all networking (Wi-Fi, Ethernet, VPN), bluetoothd handles Bluetooth, reflector updates your mirror list weekly, sshd lets you SSH in, and fstrim keeps your SSD healthy:

### 6.1 Extra Packages

```bash
pacman -Syu --noconfirm --needed \
  util-linux inetutils usbutils rsync htop bat zip unzip 7zip \
  avahi nss-mdns \
  alsa-utils sof-firmware easyeffects \
  bluez bluez-utils \
  iwd \
  pacman-contrib \
  fwupd \
  power-profiles-daemon \
  xdg-user-dirs
```

> - `sof-firmware` — audio DSP firmware for modern Intel/AMD laptops
> - `easyeffects` — PipeWire audio effects (EQ, compression, etc.)
> - `avahi nss-mdns` — mDNS (`.local` hostname resolution, printer discovery). Needs an `/etc/nsswitch.conf` edit + the `avahi-daemon` service to actually work — done in §6.2.
> - `pacman-contrib` — `paccache` (pacman cache cleaner) + the automatic `paccache.timer`
> - `fwupd` — firmware update service (UEFI/BIOS, SSD, peripherals) via `fwupdmgr`
> - `power-profiles-daemon` — power/performance profiles (see `powerprofilesctl`; KDE has a UI in System Settings). Conflicts with TLP — don't install both.
> - `xdg-user-dirs` — creates standard folders (Desktop, Documents, Downloads, etc.)

### 6.2 Enable Services

```bash
systemctl enable NetworkManager
systemctl enable bluetooth
systemctl enable iwd
systemctl enable reflector.timer
systemctl enable sshd
systemctl enable fstrim.timer
systemctl enable systemd-timesyncd   # automatic time sync (NTP)
systemctl enable paccache.timer      # auto-clean pacman cache (keeps last 3 versions)
systemctl enable fwupd-refresh.timer # auto-refresh firmware metadata (weekly)
systemctl enable --now power-profiles-daemon
systemctl enable avahi-daemon        # mDNS/.local resolution (needed for nss-mdns)

# mDNS actually works only with this /etc/nsswitch.conf edit — nss-mdns needs
# mdns_minimal [NOTFOUND=return] in the hosts line, otherwise .local lookups
# never reach Avahi. (Idempotent — safe to re-run.)
grep -q 'mdns_minimal' /etc/nsswitch.conf || \
  sed -i 's/^hosts:.*/hosts: mymachines mdns_minimal [NOTFOUND=return] resolve [!UNAVAIL=return] files myhostname dns/' /etc/nsswitch.conf
grep '^hosts:' /etc/nsswitch.conf   # verify mdns_minimal is present

# Optional (uncomment if needed):
# systemctl enable cups
# systemctl enable avahi-daemon
# pacman -S --needed acpi  # battery status CLI (systemd-logind handles ACPI events now)
```

> - `systemd-timesyncd` — **automatic time sync over NTP** (comes with systemd, no extra package). Without it the clock drifts after every reboot — HTTPS/TLS, `pacman -Syu`, and cron timers all misbehave on a wrong clock. Verify after boot: `timedatectl status` should show `System clock synchronized: yes`; toggle manually with `timedatectl set-ntp true` / `false`.
> - `paccache.timer` — weekly auto-clean of the pacman cache, keeping the last 3 versions of each package (from `pacman-contrib`). Manual fallback: `sudo paccache -rk3` or the nuke-everything `sudo pacman -Scc` in §8.11.
> - `fwupd-refresh.timer` — weekly refresh of firmware metadata. Check/apply firmware with `fwupdmgr get-updates` / `fwupdmgr update`.
> - `power-profiles-daemon` — power/performance profiles; KDE shows a UI in System Settings → Power, CLI is `powerprofilesctl` (`powerprofilesctl get` / `set balanced`). Conflicts with TLP.
> - `reflector.timer` — weekly mirror list refresh (keeps downloads fast)
> - `fstrim.timer` — weekly SSD TRIM (maintains performance)
> - `sshd` — SSH server (we enabled password auth during install; harden in §8.5)
>
> ✅ **Verify:** `systemctl is-enabled NetworkManager bluetooth iwd reflector.timer sshd fstrim.timer systemd-timesyncd paccache.timer fwupd-refresh.timer power-profiles-daemon avahi-daemon` — every line should say `enabled` (runs fine inside the chroot).

### 6.3 AUR Helper (yay or paru)

AUR helpers are needed for AUR packages in §8–§9 (DXVK, grub-btrfs, Noctalia, sddm theme, HyprMod, etc.). **Pick ONE** — both work identically for the `yay -S ...` commands in this guide (paru is drop-in compatible with the same syntax). Install it now inside chroot so it's ready when you reach §8 (post-reboot TTY):

| Helper | Why pick it |
|--------|-------------|
| `yay-bin` (default) | Prebuilt binary, the most battle-tested AUR helper. The guide's examples use `yay` throughout. |
| `paru-bin` | Rust, faster + cleaner output, **CachyOS's default AUR helper** (recommended if you chose the CachyOS repos path). Drop-in: just run `paru` wherever the guide says `yay`. |

```bash
sudo pacman -S --noconfirm --needed git base-devel

# Pick ONE: uncomment your choice
# yay-bin (default):
cd /tmp
sudo -u pop git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin && sudo -u pop makepkg -si --noconfirm
cd ~ && rm -rf /tmp/yay-bin

# paru-bin (alternative — CachyOS default):
# cd /tmp
# sudo -u pop git clone https://aur.archlinux.org/paru-bin.git
# cd paru-bin && sudo -u pop makepkg -si --noconfirm
# cd ~ && rm -rf /tmp/paru-bin
```

> We use the `-bin` variants (prebuilt) to avoid compiling from source. `sudo -u pop` runs the build as your user since `makepkg` refuses to run as root.
>
> **If you picked paru:** every `yay -S ...` block later in this guide works unchanged by swapping the command to `paru -S ...` — same flags, same behavior. The `yay -G <pkg>` review hint in §8.3 is `paru -G <pkg>` for paru.

---

## §7 — Reboot

Time to leave the installer and boot into the real system:

```bash
exit          # exit chroot
umount -R /mnt
swapoff -a
reboot
```

Remove the USB drive when prompted. Log in as your user.

---

## §8 — Post-Install

Everything below runs on the new system, logged in as your user.

### 8.1 XDG User Dirs

Creates `~/Desktop`, `~/Documents`, `~/Downloads`, etc.:

```bash
xdg-user-dirs-update
```

### 8.2 CachyOS Extras (optional)

> Skip if using Vanilla Arch repos. The CachyOS repos were added [after §5](#cachyos-repos-optional).

```bash
# Core CachyOS optimizations (always recommended if using CachyOS repos)
sudo pacman -Syu
sudo pacman -S cachyos-settings
sudo systemctl enable --now ananicy-cpp

# Optional: gaming meta-package (gamemode, steam, lutris, mangohud, proton-ge...)
# sudo pacman -S cachyos-gaming-meta

# Optional: welcome app (system info, quick links, post-install tips)
# sudo pacman -S cachyos-hello

# Optional: userspace OOM killer — kills bloated apps before system freezes,
# more responsive than kernel OOM. Already included in systemd — just enable:
# (no package needed — built into systemd)
# sudo systemctl enable --now systemd-oomd
```

> `cachyos-settings` pulls in `ananicy-cpp` (auto process priority — games/media get higher priority, background tasks lower), `zram-generator` (compressed RAM swap), and CachyOS-specific defaults. `cachyos-gaming-meta` is a convenience bundle — you can also install gaming packages individually in §8.8.

### 8.3 GPU Driver

Auto-detect your GPU and install the right driver:

```bash
# Detect GPU
gpu_vendor=""
if lspci | grep -qi nvidia; then gpu_vendor="nvidia"
elif lspci | grep -qiE "intel.*(graphic|display|UHD|Iris|Arc)"; then gpu_vendor="intel"
elif lspci | grep -qiE "amd.*(graphic|radeon|advanced)"; then gpu_vendor="amd"
fi
echo "Detected GPU: ${gpu_vendor:-unknown}"
```

**NVIDIA (if detected):**

`nvidia-open-dkms` is the open-source kernel module (620.x, current 620.85.02). It works with all kernels including linux-zen and linux-cachyos because it builds against your running kernel via DKMS. This whole block runs only when NVIDIA was detected:

```bash
if [ "$gpu_vendor" = "nvidia" ]; then
  # --- 1. Driver + compute ---
  sudo pacman -S --noconfirm --needed \
    nvidia-open-dkms nvidia-utils lib32-nvidia-utils \
    nvidia-settings libxnvctrl \
    ocl-icd opencl-nvidia lib32-opencl-nvidia clinfo cuda

  # --- 2. Gaming extras — VA-API, Vulkan, DXVK ---
  sudo pacman -S --noconfirm --needed \
    libva-utils vdpauinfo vulkan-tools \
    libva-nvidia-driver vkd3d shaderc spirv-tools

  # DXVK is AUR (not in official repos) — needs yay
  # 🔒 AUR — review `yay -G dxvk-bin` before installing
  yay -S --noconfirm --needed dxvk-bin

  # --- 3. Wayland DRM modesetting (kernel cmdline, GRUB) ---
  # For Limine: add nvidia-drm.modeset=1 nvidia-drm.fbdev=1 to the CMDLINE: line instead.
  if grep -q 'GRUB_CMDLINE_LINUX_DEFAULT' /etc/default/grub 2>/dev/null; then
    sudo sed -i '/^GRUB_CMDLINE_LINUX_DEFAULT=/s/"$/ nvidia-drm.modeset=1 nvidia-drm.fbdev=1"/' /etc/default/grub
    sudo grub-mkconfig -o /boot/grub/grub.cfg
  fi

  # --- 4. mkinitcpio: add NVIDIA modules, remove the generic kms hook (NVIDIA provides its own) ---
  sudo perl -0777 -i.bak -pe '
    s{^(?!\s*#)\s*MODULES=\(([^)]*)\)\s*$}{
      my @mods = grep { length } split " ", $1;
      my %seen; @mods = grep { !$seen{$_}++ } @mods;
      for my $add (qw(nvidia nvidia_modeset nvidia_uvm nvidia_drm)) {
        push @mods, $add unless $seen{$add}++;
      }
      "MODULES=(" . join(" ", @mods) . ")"
    }mge;
    s{^(?!\s*#)\s*HOOKS=\(([^)]*)\)\s*$}{
      my @hooks = grep { length && $_ ne "kms" } split " ", $1;
      "HOOKS=(" . join(" ", @hooks) . ")"
    }mge;
  ' /etc/mkinitcpio.conf
  sudo mkinitcpio -P

  # --- 5. Pacman hook: auto-rebuild initramfs on driver/kernel updates ---
  sudo mkdir -p /etc/pacman.d/hooks
  sudo tee /etc/pacman.d/hooks/nvidia.hook >/dev/null <<'HOOK'
[Trigger]
Operation = Install
Operation = Upgrade
Operation = Remove
Type = Package
Target = nvidia-open-dkms
Target = linux
Target = linux-zen
Target = linux-cachyos

[Action]
Description = Update Nvidia module in initramfs
Depends = mkinitcpio
When = PostTransaction
NeedsTargets
Exec = /bin/sh -c 'while read -r trg; do case $trg in linux*) exit 0; esac; done; /usr/bin/mkinitcpio -P'
HOOK
fi
```

**Intel iGPU / Arc dGPU (if detected):**

Intel graphics drivers are built into the kernel — no kernel module to install. But you'll want Vulkan, hardware video decode, and verification tools:

```bash
if [ "$gpu_vendor" = "intel" ]; then
  sudo pacman -S --noconfirm --needed \
    vulkan-intel intel-media-driver \
    mesa-utils libva-utils vulkan-tools
fi
```

> - `vulkan-intel` — Intel ANV Vulkan driver (games, GPU compute)
> - `intel-media-driver` — hardware video encode/decode (VA-API — YouTube, OBS, video players)
> - `mesa-utils` — `glxinfo` for OpenGL verification
> - `libva-utils` — `vainfo` to verify hardware video support
> - `vulkan-tools` — `vkcube`, `vulkaninfo` for Vulkan verification

**AMD Radeon / APU (if detected):**

AMD drivers are built into the kernel (amdgpu) — no kernel module to install. The `mesa` package provides the OpenGL driver AND the VA-API driver (`libva-mesa-driver` is a virtual package provided by `mesa`). Add the Vulkan driver (RADV) plus verification tools:

```bash
if [ "$gpu_vendor" = "amd" ]; then
  sudo pacman -S --noconfirm --needed \
    mesa vulkan-radeon \
    mesa-utils libva-utils vulkan-tools radeontop
fi
```

> - `mesa` — OpenGL driver + VA-API hardware video decode (provides `libva-mesa-driver`)
> - `vulkan-radeon` — RADV, the AMD Vulkan driver (games, GPU compute)
> - `radeontop` — GPU usage monitor (like `nvtop` for NVIDIA)
> - `mesa-utils` — `glxinfo` for OpenGL verification
> - `libva-utils` — `vainfo` to verify hardware video support
> - `vulkan-tools` — `vkcube`, `vulkaninfo` for Vulkan verification

### 8.4 Snapper

Snapper manages Btrfs snapshots — point-in-time copies of your subvolumes. Combined with `snap-pac` (automatic pre/post snapshots on every `pacman` transaction) and `grub-btrfs` (boot into snapshots from GRUB), you get a safety net for system updates:

```bash
# Install — grub-btrfs + snap-pac ship in [extra] now (no AUR needed)
sudo pacman -S --noconfirm --needed snapper btrfs-assistant grub-btrfs snap-pac

# 🔒 AUR — review PKGBUILD before installing
yay -S --noconfirm --needed snap-pac-grub snapper-gui-git
```

Create configs — one per subvolume you want to snapshot:

```bash
sudo snapper -c root create-config /
sudo snapper -c home create-config /home   # skip if you don't want /home snapshots

sudo systemctl enable --now grub-btrfsd
```

> No separate `boot` snapper config — for **GRUB**, `/boot` lives inside `@` (per §2.2), so `root` already covers kernel + initramfs and they roll back with the system. For **Limine**, `/boot` is the FAT32 ESP (outside `@`), so `root` snapshots do *not* include boot files — if you want bootable Limine snapshots, add `limine-snapper-sync` (it copies each snapshot's kernel + initramfs into the ESP and boots via a `btrfs-overlayfs`/`sd-btrfs-overlayfs` mkinitcpio hook), then enable `limine-snapper-sync.service`:

**Retention settings.** `snap-pac` hooks already create pre/post snapshots on every `pacman` transaction — that covers `/` (and, for GRUB, the `/boot` inside it) for all package updates (kernel, drivers, system tools). Timeline snapshots on top of that are redundant. Just set number limits as a hard cap:

```bash
# root — no timeline, snap-pac handles package updates (incl. /boot, since it's part of @)
sudo snapper -c root set-config TIMELINE_CREATE=no
sudo snapper -c root set-config NUMBER_LIMIT=15 NUMBER_LIMIT_IMPORTANT=5

# home — optional light timeline (user files aren't covered by snap-pac)
sudo snapper -c home set-config TIMELINE_CREATE=yes
sudo snapper -c home set-config TIMELINE_LIMIT_HOURLY=0 TIMELINE_LIMIT_DAILY=3 TIMELINE_LIMIT_WEEKLY=2
sudo snapper -c home set-config NUMBER_LIMIT=10 NUMBER_LIMIT_IMPORTANT=3
```

> `IMPORTANT` snapshots are pre/post pairs from `snap-pac`. Number limits keep them from eating your disk.

Enable the timers that create and clean up snapshots:

```bash
sudo systemctl enable --now snapper-timeline.timer snapper-cleanup.timer
```

### 8.5 SSH Hardening

> ⚠️ **Do this after setting up SSH keys** (generate a keypair with `ssh-keygen`, then `ssh-copy-id` it to this host). Otherwise you'll lock yourself out.

```bash
sudo tee -a /etc/ssh/sshd_config <<'EOF'

# ── Authentication ──
PermitRootLogin no              # never allow root SSH
PasswordAuthentication no       # keys only
KbdInteractiveAuthentication no # disable keyboard-interactive
PermitEmptyPasswords no         # just in case

# ── Brute-force protection ──
MaxAuthTries 3                  # default: 6
LoginGraceTime 60               # seconds to authenticate (default: 120)

# ── Idle timeout ──
ClientAliveInterval 300         # send keepalive every 5 min
ClientAliveCountMax 2           # disconnect after 2 missed (10 min)

# ── Optional: change port (security through obscurity) ──
# Port 2222
EOF

# If you changed the port, uncomment and restart:
# sudo sed -i 's/^#Port 22/Port 2222/' /etc/ssh/sshd_config

sudo systemctl restart sshd
```

> After changing the port: `ssh -p 2222 user@host`. Update `~/.ssh/config` on your client with `Port 2222` under the host entry.

### 8.6 Firewall

`ufw` is a simple frontend for `iptables`/`nftables`. Default deny incoming, allow SSH:

```bash
sudo pacman -S --noconfirm --needed ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
# If you changed the SSH port:
# sudo ufw allow 2222/tcp
sudo ufw enable
sudo systemctl enable ufw
```

> For KDE Connect, gaming (Steam), or local dev servers, add specific rules as needed. Desktop firewalls are mostly defense-in-depth — your router already blocks inbound traffic.

### 8.7 AppArmor (optional)

AppArmor restricts what each application can do — it's Mandatory Access Control (MAC) like SELinux but simpler. Enable it with a kernel parameter, then install profiles:

```bash
# 1. Install
sudo pacman -S --noconfirm --needed apparmor

# 2. Kernel parameter (GRUB)
sudo sed -i '/^GRUB_CMDLINE_LINUX_DEFAULT=/s/"$/ lsm=landlock,lockdown,yama,apparmor,bpf"/' /etc/default/grub
sudo grub-mkconfig -o /boot/grub/grub.cfg

# 3. Enable and reboot
sudo systemctl enable apparmor
```

> After reboot, check: `sudo aa-status`. AppArmor needs profile packages for each app — start with `apparmor-profiles` from AUR. This is advanced; skip if you just want a working desktop.

### 8.8 Extra Packages & Fonts

Personal pick list — install what you need:

```bash
# Core CLI + media
sudo pacman -S --noconfirm --needed imagemagick gimp obs-studio \
  vlc vlc-plugin-ffmpeg vlc-plugin-mpeg2 vlc-plugin-x264 vlc-plugin-x265 \
  vlc-plugin-ass vlc-plugin-matroska vlc-plugin-dvd vlc-plugin-bluray \
  vlc-plugin-srt vlc-plugin-soxr libdvdcss libbluray

# Filesystem / network
sudo pacman -S --noconfirm --needed gvfs gvfs-smb brightnessctl

# Node.js
sudo pacman -S --noconfirm --needed nodejs npm bun

# Browsers + office
sudo pacman -S --noconfirm --needed firefox chromium libreoffice-fresh filezilla
yay -S --noconfirm --needed brave-bin visual-studio-code-bin  # 🔒

# Gaming
sudo pacman -S --noconfirm --needed gamemode lib32-gamemode steam lutris mangohud lib32-mangohud goverlay
yay -S --noconfirm --needed proton-ge-custom-bin  # 🔒
sudo usermod -aG gamemode $USER

# Fonts
# noto-fonts-emoji already installed if you chose Niri (see the Niri guide — Secret Storage)

# Custom Nerd Font — Thai + Nerd Icons (Ghostty terminal)
# Build one with nerd-fonts patcher, or drop any Thai Nerd Font TTF into:
#   cp <font>.ttf ~/.local/share/fonts/ && fc-cache -f
sudo pacman -S --noconfirm --needed \
  noto-fonts noto-fonts-emoji \
  ttf-dejavu ttf-ubuntu-font-family \
  terminus-font ttf-nerd-fonts-symbols

# Microsoft fonts (AUR)
yay -S --noconfirm --needed ttf-ms-fonts

# Spell check
sudo pacman -S --noconfirm --needed hunspell hunspell-en_us hunspell-en_gb
yay -S --noconfirm --needed hunspell-th  # Thai dictionary
```

### 8.9 pyenv

`pyenv` manages multiple Python versions per-user without conflicting with the system Python:

```bash
# zlib vs zlib-ng-compat: CachyOS replaces zlib upstream. Install whichever
# this system already uses, so the two never conflict (requesting `zlib`
# while zlib-ng-compat is installed would make pacman ask to remove it).
zlib_pkg="zlib"
pacman -Q zlib-ng-compat >/dev/null 2>&1 && zlib_pkg="zlib-ng-compat"
lib32_zlib_pkg="lib32-zlib"
pacman -Q lib32-zlib-ng-compat >/dev/null 2>&1 && lib32_zlib_pkg="lib32-zlib-ng-compat"
sudo pacman -S --noconfirm --needed openssl "$zlib_pkg" "$lib32_zlib_pkg" xz tk readline sqlite libffi bzip2
git clone https://github.com/pyenv/pyenv.git ~/.pyenv

shell_name="$(basename "${SHELL:-bash}")"
conf="$HOME/.bashrc"
[ "$shell_name" = "zsh" ] && conf="$HOME/.zshrc"
touch "$conf"

if ! grep -qF 'PYENV_ROOT' "$conf"; then
  cat <<'EOF' >> "$conf"
# pyenv
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
EOF
fi

exec "$SHELL"
pyenv install 3.13.2
pyenv global 3.13.2
```

> **Why the zlib guard?** CachyOS replaces `zlib` with `zlib-ng-compat` (same ABI, faster, done in the CachyOS Repos section). The lines above detect which one this system uses and install it — so the command works on **both** vanilla Arch and CachyOS paths without pacman asking to remove `zlib-ng-compat`. pyenv compiles fine against either. `--needed` skips anything already installed.

### 8.10 SPDIF Audio Fix (optional)

Some SPDIF DACs sleep after idle → first 1–3 seconds of audio get cut off. Two fixes:

```bash
# 1. Disable codec autosuspend (system-wide)
sudo tee /etc/modprobe.d/alsa-no-powersave.conf >/dev/null <<'EOF'
options snd_hda_intel power_save=0 power_save_controller=N
EOF

# 2. Stop WirePlumber from suspending sinks (per-user)
mkdir -p ~/.config/wireplumber/main.lua.d
cat <<'EOF' > ~/.config/wireplumber/main.lua.d/51-spdif-nosuspend.lua
alsa_monitor.rules = alsa_monitor.rules or {}
table.insert(alsa_monitor.rules, {
  matches = { { { "node.name", "matches", "alsa_output.*" } } },
  apply_properties = { ["session.suspend-timeout-seconds"] = 0 }
})
EOF
systemctl --user restart wireplumber
```

### 8.11 Cache Cleanup

`paccache.timer` (enabled in §6.2) already keeps the cache at the last 3 versions automatically — this is the manual nuke when you want the disk space back immediately:

```bash
# Keep only the latest version of every package:
sudo paccache -rk1

# Or delete the entire cache (aggressive — frees the most space):
sudo pacman -Scc
```

---

## §9 — Desktop Stack

> 📌 **Moved after the first reboot.** You're at a bare TTY after §7 — install your desktop here (no GUI yet). When done, reboot again to reach the graphical login screen, then continue to [§10](#10--flatpak--gui-apps).

> ⚠️ **Pick ONE path.** KDE is all-in-one — install it and stop. Niri needs a shell — install Niri then Noctalia (DMS is the secondary shell alternative, see the Niri guide). Hyprland needs a shell — install Hyprland then Noctalia (choose Scrolling or Tiling, not both — or use Dux Shell (DMS) instead of Noctalia: `Hyprland_DMS.md`). **Umbriel** is the full Noctalia environment — its own compositor + Noctalia shell + Luciole file manager (see `Umbriel_Noctalia.md`). Do not mix KDE, Niri, Hyprland, and Umbriel.

Each path has a dedicated companion guide with the full install + config. Open the one you picked:

| Path | Guide | What you get | Login screen |
|------|-------|-------------|--------------|
| 🖥️ **KDE Plasma** | [`KDE_Plasma.md`](KDE_Plasma.md) (+ [theming](KDE_Theming.md)) | Full desktop — compositor, shell, apps, all integrated | `plasma-login-manager` *(or SDDM + pixie — see the guide)* |
| 🏔️ **Niri + Noctalia** | [`Niri_Noctalia_v5.md`](Niri_Noctalia_v5.md) | Scrollable-tiling compositor + native shell (bar, launcher, dock, notifications, wallpaper) — DMS as secondary shell option | `sddm` + `pixie-sddm-git` |
| 🪟 **Hyprland + Noctalia (Scrolling)** | [`Hyprland-Scrolling.md`](Hyprland-Scrolling.md) | Tiling compositor with Niri-style scrolling tape + Noctalia shell | `sddm` |
| 🪟 **Hyprland + Noctalia (Tiling)** | [`Hyprland-Tiling.md`](Hyprland-Tiling.md) | Tiling compositor with classic dwindle/master layout + Noctalia shell | `sddm` |
| 🎨 **Hyprland + DMS** | [`Hyprland_DMS.md`](Hyprland_DMS.md) | Tiling compositor (dwindle/master) + Dux Shell (DMS) — Material 3 shell, matugen theming | `sddm` *(or Dux Greeter)* |
| 🪽 **Umbriel + Noctalia** | [`Umbriel_Noctalia.md`](Umbriel_Noctalia.md) | **Full Noctalia environment** — Umbriel compositor (scrolling/dwindle/master/stacking) + Noctalia shell + Luciole file manager | `greetd` + Noctalia Greeter *(or `sddm`)* |
| 💀 **Niri alone** | N/A — hand-pick every component (waybar, fuzzel, swaybg…) | Bare compositor — no bar, no launcher, no wallpaper | none (start from TTY) |

KDE Plasma is the mainstream choice: everything works out of the box, familiar desktop metaphor, KDE apps integrate perfectly. Niri + Noctalia is leaner: scrollable-tiling workflow, lower resource usage, keyboard-driven, but still has a full shell. Hyprland + Noctalia is the tinkerer's pick: Lua config with hot-reload, two layout philosophies, and the same native C++ Noctalia shell. Umbriel + Noctalia is the full-Noctalia stack: Noctalia's own compositor + shell + greeter + Luciole file manager — one project, TOML config, no KDE/Qt dependencies.

**No conflict between paths:** each uses its own login manager — KDE → `plasmalogin` (default) or SDDM + pixie (optional, see `KDE_Plasma.md`), Niri + Hyprland → `sddm` (with the `pixie` theme; the Hyprland + DMS path may use `sddm` or Dux Greeter — see `Hyprland_DMS.md`), Umbriel → `greetd` + Noctalia Greeter (or SDDM — see `Umbriel_Noctalia.md`). Enable exactly one. The KDE packages referenced in the guides (`plasma-integration`, `kded`, `dolphin`) are libraries/apps for KDE apps *on* a compositor — they don't pull the Plasma desktop.

### ▸ Secret Storage (all paths)

Apps need a secrets backend to safely store passwords. GTK apps (VS Code, Chromium, Firefox, Git) use `libsecret`. KDE apps (Dolphin network passwords, KDE Connect) use KWallet. Install both — they coexist fine:

```bash
sudo pacman -S --noconfirm --needed gnome-keyring libsecret kwallet kwalletmanager kwallet-pam
```

> **KDE path (Plasma Login Manager):** `plasmalogin` ships its own `pam_kwallet`/`pam_gnome_keyring` hooks in the vendor PAM file — verify with `grep -i kwallet /usr/lib/pam.d/plasmalogin` (no `/etc/pam.d/plasmalogin` needed unless you want to override; Arch `libpam` reads the vendor dir as fallback). If you chose **SDDM + pixie on the KDE path**, Arch's `sddm` package ships `/etc/pam.d/sddm` with the same hooks — no manual PAM file needed (see the SDDM + pixie section in `KDE_Plasma.md`). The manual PAM rewrite in `Niri_Noctalia_v5.md` is for the **Niri path only** (older sddm installs there may lack the shipped file).
>
> KWallet auto-unlock: wallet password = login password, blowfish encryption, wallet name = `kdewallet`.

After the desktop is installed and its display manager enabled, **reboot to reach the graphical session**:

```bash
systemctl reboot
```

---

## §10 — Flatpak & GUI Apps

> 📦 **Needs a graphical session.** Flatpak apps install through the desktop portal — run this after your desktop is up (post-§9 reboot), not over SSH.

```bash
sudo pacman -S --noconfirm --needed flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Run this from the logged-in graphical session (not SSH):

```bash
flatpak install -y flathub \
  io.github.jonmagon.kdiskmark \
  io.github.flattool.Warehouse \
  io.missioncenter.MissionCenter \
  xyz.z3ntu.razergenie \
  io.github.arunsivaramanneo.GPUViewer \
  com.kgurgul.cpuinfo \
  org.raspberrypi.rpi-imager \
  io.github.shonubot.Spruce \
  org.localsend.localsend_app
```

---

## Credits

Huge thanks to the authors/maintainers of these resources:

- `fstab` notes: <https://gist.github.com/mjkstra/96ce7a5689d753e7a6bdd92cdc169bae#fstab>
- Arch install walkthrough/reference: <https://github.com/silentz/arch-linux-install-guide>
- Chroot exit + reboot checklist: <https://gist.github.com/yovko/512326b904d120f3280c163abfbcb787#exit-from-chroot-and-reboot>
- NVIDIA driver guide: <https://github.com/korvahannu/arch-nvidia-drivers-installation-guide>
- Noctalia v5 docs: <https://docs.noctalia.dev/noctalia/>
- Umbriel docs: <https://docs.noctalia.dev/umbriel/>
- Luciole docs: <https://docs.noctalia.dev/luciole/>
- Niri Arch Wiki: <https://wiki.archlinux.org/title/Niri>
- CachyOS Niri config patterns: <https://github.com/CachyOS/cachyos-niri-noctalia>
- [Arch Wiki](https://wiki.archlinux.org/)
- [Limine](https://github.com/limine-bootloader/limine)
- [CachyOS](https://cachyos.org/)

*Last updated: December 2026*