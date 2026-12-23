# My Laptop Problem Fix

My personal documentation of Linux configuration solutions and fixes.

## Contents

### [Mister Download Manager Browser Preview Fix](./MisterDownloadManager_Browser_Preview_Fix.md)
Stop Mister Download Manager from auto-capturing PDFs and browser-playable audio/video files in Chromium-based and Firefox-based browsers so they open in built-in viewers instead.

**Topics covered:**
- Where MDM stores auto-capture rules (`downloads.json` `settings.auto_types`)
- Safely stopping MDM before editing `downloads.json` so changes are not overwritten
- Removing PDF and browser-playable audio/video types (`PDF`, `MP3`, `MP4`, `WEBM`, etc.)
- Restarting MDM and verifying IPC/extension pickup

### [Snapper Btrfs Snapshot Guide](./Snapper_Btrfs_Snapshot_Guide.md)
How this laptop's Btrfs Snapper setup actually works after the 2026-09-27 fix: pacman pre/post snapshots of `@` only, retention 20/5, swap on `@swap` so snapshots are allowed.

**Topics covered:**
- Subvolume layout (what is and is not snapshotted)
- Why `/swapfile` on `@` blocked all snapshots from May–Sep 2026
- snap-pac vs timeline (clock snapshots are off)
- Retention limits and Limine restore (`replace`)
- Commands to list, create, and check swap is off `@`

### [Hibernation Configuration Guide](./Hibernation_Configuration_Guide.md)
Configure Btrfs swapfile for hibernation on an encrypted Arch-based Linux system (CachyOS/LUKS).

**Topics covered:**
- Creating Btrfs-compatible swapfile
- Calculating resume offset for Btrfs
- Adding resume hooks to mkinitcpio
- Configuring bootloader parameters
- Setting up passwordless hibernate via polkit
- Integration with Dank Material Shell

### [HUAWEI FreeBuds Bluetooth Codec Configuration](./HUAWEI_FreeBuds_Bluetooth_Codec_Configuration.md)
Configure SBC-XQ audio codec for HUAWEI FreeBuds SE 4 ANC on Linux with PipeWire/WirePlumber.

**Topics covered:**
- WirePlumber Bluetooth configuration
- Forcing specific Bluetooth audio codec
- Manual codec switching commands
- Troubleshooting audio issues

### [DNS Configuration Guide](./DNS_Configuration_Guide.md)
Configure system-wide DNS with Cloudflare/Google and DNS over TLS for encrypted queries.

**Topics covered:**
- systemd-resolved configuration
- NetworkManager global DNS defaults
- DNS over TLS for encrypted queries
- Applying DNS to all network connections

### [BedrockOnLinux Flatpak Menu Crash Workaround](./BedrockOnLinux_Flatpak_Crash_Fix.md)
Work around the Minecraft menu crash at `0x140427AB5` by rolling BedrockOnLinux back from `2.1.1`/`native12` to the verified `2.1.0`/`native6` combination.

**Topics covered:**
- Identifying the repeatable Wine page-fault signature
- Installing and verifying the `2.1.0` Flatpak at user scope
- Correcting the rollback package's read-only data mount
- Activating the `native6` managed engine without resetting game data
- Verifying clean launch and reverting after an upstream fix

### [Forge ZSH `:` Commands Not Working in Tmux](./Forge_ZSH_Tmux_Completion_Fix.md)
Fix Forge `:` command completion showing zsh history modifiers instead of Forge's command picker inside tmux.

**Topics covered:**
- `.zprofile` double-sourcing `.zshrc` causing fzf to override forge Tab binding in tmux login shells
- Difference between login shells (tmux) and non-login shells (direct terminal)

### [Forge ZSH P10k Prompt Segments Not Refreshing After `:model`](./Forge_ZSH_P10k_Prompt_Refresh_Fix.md)
Fix Powerlevel10k prompt segments (model name, token count) not refreshing after Forge `:` commands, with screen artifacts when forcing a refresh.

**Topics covered:**
- p10k prompt segments only re-evaluated during `precmd` (not `zle reset-prompt`)
- Scheduling prompt rebuild via p10k's own `_p9k_restore_prompt` deferred mechanism (`zle -F` on `/dev/null`)
- Avoiding screen artifacts (blank lines, `%` markers) from inline prompt rebuilds

### [LazyGit Clipboard Copy Through SSH and Tmux](./LazyGit_SSH_Tmux_Clipboard_Fix.md)
Fix LazyGit commit-copy actions failing on a headless remote system by forwarding copied text to the local clipboard with OSC 52.

**Topics covered:**
- Why Neovim yanks can work while LazyGit copying fails
- Configuring LazyGit's `os.copyToClipboardCmd` for OSC 52
- Wrapping OSC 52 sequences for tmux passthrough
- Required tmux and terminal clipboard settings

### [Thunar GTK Theme Configuration Guide](./Thunar_GTK_Theme_Configuration_Guide.md)
Inspect the active GTK theme and icon settings used by Thunar file manager and replicate the identical configuration across other systems.

**Topics covered:**
- Identifying active GTK theme (`catppuccin-mocha-rosewater-standard+default`), icon theme (`Adwaita`), and color preference (`prefer-dark`)
- Commands for querying GTK/XFCE/dconf settings (`gsettings`, `xfconf-query`, `settings.ini`)
- Installing Catppuccin GTK theme via AUR package or manual download
- Configuring GTK 3.0/4.0 `settings.ini`, `gsettings`, `xfconf-query`, and shell environment variables

