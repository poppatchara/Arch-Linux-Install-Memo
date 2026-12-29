# AGENT_INSTALL — AI-agent-driven install over SSH 🤖🪽

How an AI agent (Hermes, Claude Code, Codex, …) drives a complete Arch install from this repo on a **remote machine booted into the Arch live ISO**, while the human answers the questions step by step.

- **Human:** boot the target into the live ISO → on the live machine run `passwd` (set a root password) and note the IP (`ip a`) → paste the [kickoff prompt](#-kickoff-prompt) into your agent, filling in the IP and password.
- **Agent:** read this file fully before running anything. The actual commands live in `Arch Linux_Installation_Guide.md` — this file only adds the remote/agent protocol on top. Use the guide's `✅ Verify` lines as the exit criterion for each phase.

> The repo root also has **`./guide`** — `./guide init` saves the 4 Decision-Matrix answers, `./guide show <n>` prints a section filtered to those answers, `./guide steps` / `next` / `done <n>` track progress, `./guide check` is a state doctor. Optional for the agent; it can copy `guide` + the main guide to the target (`scp`) and run `./guide check` there for a quick state read.

---

## 🔑 Kickoff prompt

Paste this into the agent (fill in the placeholders):

```text
You are installing Arch Linux on a remote machine over SSH, following the repo at <repo path>.
Read AGENT_INSTALL.md and follow it exactly.

Target: root@<IP> · SSH password: <PASSWORD>

Ask me the questions from AGENT_INSTALL.md §2 one at a time (suggest the default), then run the
install phases §4 over SSH, verifying each phase and asking for confirmation before every
destructive command. Never write the password to a file or log.
```

---

## 1. What the agent does (summary)

1. Collect the connection details + answers to the questions in §2.
2. Connect over SSH (`sshpass` + `SSHPASS` env — see §3).
3. Run the preflight checks (§4, Phase 0).
4. Walk the phases in §4 in order: run the guide's commands over SSH, check the guide's `✅ Verify` line, report progress, ask before destructive steps.
5. After `§7 Reboot` the connection drops — reconnect when the installed system is up and continue §8 → §9.
6. §10 has to be done by the human in the graphical session (not over SSH).

---

## 2. Questions to ask the human (one at a time)

Ask these in order. For each: **suggest the default**, accept empty = default, re-ask if the answer looks invalid. Keep the answers in the agent's own state — not in git, not in repo files.

| # | Key | Question | Default | Notes |
|---|-----|----------|---------|-------|
| 1 | `ssh_host` | What's the target machine's IP? | — | on the live ISO: `ip a` |
| 2 | `ssh_password` | The root SSH password you set on the live ISO? | — | set on the live machine with `passwd` before the agent connects; keep in `SSHPASS` env only |
| 3 | `kernel` | Kernel: zen, cachyos, linux or lts? | `zen` | `cachyos` works only together with `repos=cachyos` (live-ISO step §3.0a) |
| 4 | `repos` | Repos: vanilla or cachyos? | `vanilla` | |
| 5 | `desktop` | Desktop path: kde, niri, hyprland-scrolling, hyprland-tiling, hyprland-dms or umbriel? | `niri` | maps to the companion guide in §9 |
| 6 | `bootloader` | Bootloader: grub or limine? | `grub` | |
| 7 | `disk` | Target disk block device (everything on it gets wiped)? | — | confirm with `lsblk` over SSH first; show model/size and get an explicit "yes" |
| 8 | `host_name` | Hostname? | `arch` | → guide §4.3 |
| 9 | `user` | Daily username? | `pop` | → guide §4.4 |
| 10 | `user_password` | Password for that user? | — | set via stdin `chpasswd` (never in argv) |
| 11 | `root_password` | Root password for the installed system? | — | may equal the live-ISO one |
| 12 | `timezone` | Timezone? | `Asia/Bangkok` | → §4.2 |
| 13 | `kbd_layout` | Keyboard layout? | `us,th` | → the XKB block in the companion guide |
| 14 | `swap_size` | Swap file size? | `32G` | ≥ RAM for hibernation; smaller for overflow-only → §2.2 |

> The defaults assume a Thailand-based, single-NVMe UEFI machine — the guide is written for that. If the human doesn't care, use the default.

---

## 3. Connecting over SSH

Use `sshpass` with the password in an environment variable — **never** in the command line, a file, or a log:

```bash
export SSHPASS='<password>'          # agent process env only
sshpass -e ssh -o StrictHostKeyChecking=accept-new -o ServerAliveInterval=30 root@<IP>
```

For one-shot command batches (preferred for an agent):

```bash
sshpass -e ssh root@<IP> 'bash -s' <<'EOF'
# commands from the guide
EOF
```

- `-o ServerAliveInterval=30` keeps the connection alive during long operations (pacstrap can take 10–30 min).
- The first connection prints the host-key prompt → `StrictHostKeyChecking=accept-new` accepts it once.
- After `§7 Reboot` reconnect the same way — root is now the **installed** system's root (password from §4.4).
- `unset SSHPASS` when finished.
- Setting the user's password without leaking it into argv: `sshpass -e ssh root@<IP> 'chpasswd' <<EOF` with `user:password` as stdin (see guide §4.4).

---

## 4. Phases — what to run, what to ask, what to verify

The [unified guide](Arch%20Linux_Installation_Guide.md) sections are the source of truth; run their commands via SSH. After each phase run the guide's `✅ Verify` line **and** the check below.

| Phase | Guide | Ask / note | Verify (exit criterion) |
|-------|-------|-----------|--------|
| 0. Live ISO prep | §0.0–0.2 | — | `test -d /run/archiso && echo live` · `test -d /sys/firmware/efi && echo uefi` |
| 1. Partition & format | §1 `▸ GRUB` **or** `▸ Limine` (by `bootloader`) | **confirm `disk` crisply** before `cfdisk` / `mkfs` | `lsblk` shows p1 EFI 2–4G + p2 btrfs |
| 2. Subvolumes & mounts | §2.1–2.4 | — | `findmnt /mnt` → btrfs; `/mnt/boot` mounted per bootloader (§2.3) |
| 3. Base install | §3.0 → 3.4 | `kernel` + `repos` decide whether §3.0a and `linux-cachyos*` apply | `ls /mnt` → `etc/ usr/ boot/ home/` |
| 4. Chroot config | §4.1–4.5 | `timezone`, `host_name`, `user` + passwords | in chroot: `cat /etc/hostname`, `grep LANG /etc/locale.conf` |
| 5. Bootloader | §5.1–5.3 | by `bootloader` | GRUB: `grep -c menuentry /boot/grub/grub.cfg`; Limine: `ls /boot/limine/` |
| 6. Services | §6.1–6.3 | — | the guide's `systemctl is-enabled …` line |
| 7. Reboot | §7 | **ask before rebooting** — the SSH link drops | after reconnect: `cat /etc/os-release` |
| 8. Post-install | §8 (GPU driver, snapper, ssh hardening, …) | — | the guide's `✅ Verify` lines |
| 9. Desktop | §9 → companion for `desktop` | companion has its own choices | its verify steps |
| 10. Flatpak | §10 | **not over SSH** — hand back to the human in the graphical session | — |

Mapping `desktop` → companion guide:

| desktop | file |
|---------|------|
| `kde` | `KDE_Plasma.md` |
| `niri` | `Niri_Noctalia_v5.md` |
| `hyprland-scrolling` | `Hyprland-Scrolling.md` |
| `hyprland-tiling` | `Hyprland-Tiling.md` |
| `hyprland-dms` | `Hyprland_DMS.md` |
| `umbriel` | `Umbriel_Noctalia.md` |

---

## 5. Agent rules

1. **Ask one question at a time** (not a 14-question wall). Offer the default first.
2. **Confirm before anything destructive**: `cfdisk`, `mkfs.*`, btrfs subvolume deletes, `pacstrap`, `grub-install`, limine writes, `reboot`. Repeat the exact device (`/dev/nvme0n1` …) and get an explicit "yes".
3. **Verify every phase** with the guide's `✅ Verify` line — don't proceed if it fails.
4. **3-failure rule**: after three failures on the same step, stop and ask the human (paste the exact error).
5. **Long commands are fine over SSH** — keep `ServerAliveInterval`, tell the human it's running, don't abort at 30 s.
6. **Connection lost?** Reconnect, then re-run that phase's verify before continuing — don't blindly re-run destructive steps.
7. **Secrets**: password only in the `SSHPASS` env; never in argv, files, commit messages or the final report (mask as `***`).
8. **Don't run guide commands on the operator machine** — only `ssh`/`sshpass` there. Everything else runs on the target via SSH.
9. **Report progress** after each phase: phase name, OK/failed, what's next.

---

## 6. Handoff

When the install reaches §9 done:

- Summarise: hostname, user, bootloader, kernel, desktop path, swap size.
- Remind the human: **§10 (Flatpak) runs in the graphical session**, not over SSH.
- List any skipped optional steps (§8 extras, §9 companion options) so nothing gets improvised later.
- `unset SSHPASS`.
