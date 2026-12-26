# xclone

A multi-remote Bash wrapper for [`rclone`](https://rclone.org/) that runs file transfers, checks, and queries across multiple cloud remotes in a single command.

## Features

- **Multi-remote fan-out:** Target comma-separated remotes (`gdrive,dropbox,s3`) in one invocation.
- **Built-in safety guards:**
  - Prompts before destructive operations (`sync`, `move`, `purge`, `deletefile`), expanding all target destinations in `sync` warnings and clarifying that `move` deletes source files (whether local or remote).
  - Requires explicit paths for `mkdir`, `purge`, and `deletefile`, and blocks `/` and `.` for `purge` and `deletefile` to prevent accidental root or current-directory deletion.
  - Prevents multi-remote `move` execution so source files are not deleted after the first upload.
  - Validates configured remotes and distinguishes missing local paths from unconfigured remote prefixes when `SRC` contains a colon (`:`).
- **Native `rclone` pass-through:** Forward any extra `rclone` flags after `--`.
- **POSIX-style CLI:** Supports bundled short flags (`-nv`, `-vy`) and standard exit codes (`0` success, `1` runtime error, `2` usage/syntax error).

## Prerequisites

- **Bash** 4.0+ (uses associative arrays)
- **[rclone](https://rclone.org/install/)** (on Debian/Ubuntu systems, `xclone` will offer to install it via `apt` if missing)

## Installation

```bash
git clone [https://github.com/galaxy-cli/xclone.git](https://github.com/galaxy-cli/xclone.git)
cd xclone
chmod +x xclone
sudo mv xclone /usr/local/bin/
```

## Usage

```text
xclone [OPTIONS] <ACTION> REMOTES SRC DST [-- RCLONE_ARGS...]
xclone [OPTIONS] <ACTION> REMOTES PATH [-- RCLONE_ARGS...]
xclone <config|listremotes>
```

### Options

| Flag | Description |
| :--- | :--- |
| `-n`, `--dry-run` | Simulate changes without modifying files |
| `-v`, `--verbose` | Print each underlying `rclone` command before running it |
| `-y`, `--yes` | Skip confirmation prompts for destructive actions |
| `-h`, `--help` | Display help text and exit |

### Actions

| Category | Actions | Notes |
| :--- | :--- | :--- |
| **Dual-Path (`SRC`, `DST`)** | `copy`, `sync`, `move`, `check` | `copy` keeps existing destination files; `sync` may delete destination files to match `SRC`; `move` deletes source files and accepts only a single remote; `check` compares `SRC` and `DST`. |
| **Single-Path (`PATH`)** | `ls`, `lsf`, `size`, `mkdir`, `deletefile`, `purge` | `mkdir`, `deletefile`, and `purge` require an explicit `PATH` (`purge` and `deletefile` reject `/` and `.`). `ls`, `lsf`, and `size` default to the remote root if `PATH` is omitted. |
| **Setup (`REMOTES` omitted)** | `config`, `listremotes` | Launches interactive `rclone config` or lists configured remotes (`remotes` is accepted as an alias for `listremotes`). |

## Examples

Configure or list remotes:

```bash
xclone config
xclone listremotes
```

List files or check size at a remote root or subpath:

```bash
xclone lsf gdrive:
xclone size gdrive,s3 Archives/2026
```

Copy a local directory to multiple remotes:

```bash
xclone copy gdrive,dropbox ~/Documents Backups/Documents
```

Preview a multi-remote sync with native `rclone` filter flags:

```bash
xclone -nv sync gdrive,s3 ./site public/ -- --exclude "*.tmp"
```

Run an unattended purge or sync in scripts or cron jobs:

```bash
xclone -y purge gdrive OldTemp
xclone -y sync gdrive,b2 /var/backups server-backups
```

## Exit Codes

| Code | Meaning |
| :--- | :--- |
| `0` | All operations completed successfully |
| `1` | Runtime failure (one or more remotes failed, missing dependency, or user aborted) |
| `2` | Invalid CLI usage, unrecognized option, or missing/invalid arguments |