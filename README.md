# xclone

`xclone` is a lightweight wrapper that runs a single `rclone` action across one or more remotes at once.

---

## Features

* **Multi-remote fan-out**: run one action across comma-separated remotes (`mega,gdrive,dropbox`) in a single command.
* **Root-folder shortcuts**: omit the path on read-only single-path actions (`ls`, `lsf`, `size`, `mkdir`) to target the remote's root automatically.
* **Destructive-action safeguards**: `purge` and `deletefile` require an explicit path (never silently fall back to a remote's root) and ask for confirmation before running, listing exactly which remotes are affected.
* **Config passthrough**: `config` and `listremotes` drop straight into rclone's own tools from the same command.

---

## Installation

### Prerequisites
Make sure `rclone` is installed and on your `$PATH`:
```bash
# Ubuntu / Debian
sudo apt install rclone

# macOS
brew install rclone
```
If it's missing, `xclone` will also offer to install it via `apt` the first time you run it.

### Setup
```bash
chmod +x xclone
mv xclone ~/.local/bin/        # or anywhere else on your $PATH
```

---

## Usage Reference

```text
======================================================================
 xclone v2.6.0 - Multi-Remote Rclone Wrapper
======================================================================
Usage: xclone [OPTIONS] ACTION REMOTES [PATH1] [PATH2]
       xclone listremotes | config

Options:
  -n, --dry-run     Simulate command execution without changing files
  -v, --verbose     Print underlying live rclone system calls
  -h, --help        Show this reference screen

Actions:
  Dual-Path         sync, copy, move, check
  Single-Path       lsf, ls, size, mkdir, purge, deletefile
======================================================================
```

---

## Examples

### Config & remotes
```bash
xclone config          # Open rclone's interactive config manager
xclone listremotes      # List configured remotes
```

### Single-path actions
A missing path means "the root" for these -- safe, since none of them can destroy anything:
```bash
xclone lsf mega                          # Top-level listing
xclone ls gdrive Backups/Documents       # Recursive listing of a subfolder
xclone size dropbox Media/Archive        # Total size of a subfolder
```

### Dual-path actions
```bash
xclone copy mega,dropbox ~/Projects SourceArchive   # Copy to two remotes at once
xclone sync gdrive ~/Documents PersonalVault         # Sync (makes destination match source exactly)
```

### Destructive actions
`purge` (deletes a whole folder tree) and `deletefile` (deletes one file) always require an explicit path, and always ask for confirmation -- listing every remote that will be affected -- before running:
```bash
xclone purge gdrive Old/Backups
# [!] WARNING: this will permanently purge 'Old/Backups' on: gdrive
# Confirm? [y/N]
```
`xclone purge gdrive` with no path is rejected outright, rather than defaulting to the remote's root.

### Dry run / verbose
See exactly what would run, with nothing actually changed, and no confirmation prompt (since `--dry-run` can't delete anything):
```bash
xclone -nv purge mega,gdrive Old/Backups
```
