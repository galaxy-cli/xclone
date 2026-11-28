# xclone

A multi-remote Bash wrapper for [`rclone`](https://rclone.org/) that runs file transfers, checks, and queries across multiple cloud remotes in a single command.

## Features

- **Multi-remote fan-out:** Target comma-separated remotes (`gdrive,dropbox,s3`) in one invocation.
- **Built-in safety guards:**
  - Prompts before destructive operations (`sync`, `move`, `purge`, `deletefile`).
  - Requires explicit paths for `mkdir`, `purge`, and `deletefile` to prevent accidental root deletion.
  - Prevents multi-remote `move` execution so local source files are not deleted after the first upload.
  - Validates source paths and configured remotes before executing.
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
xclone [OPTIONS] <sync|copy|move|check> REMOTE[,REMOTE...] SRC DST [-- RCLONE_ARGS...]
xclone [OPTIONS] <mkdir|purge|deletefile> REMOTE[,REMOTE...] PATH [-- RCLONE_ARGS...]
xclone [OPTIONS] <ls|lsf|size> REMOTE[,REMOTE...] [PATH] [-- RCLONE_ARGS...]
xclone <config|listremotes>
```

### Options

| Flag | Description |
| :--- | :--- |
| `-n`, `--dry-run` | Simulate command execution without modifying files |
| `-v`, `--verbose` | Print underlying `rclone` commands before execution |
| `-y`, `--yes` | Skip confirmation prompts for destructive actions |
| `-h`, `--help` | Display help text and exit |

### Actions

| Category | Actions | Notes |
| :--- | :--- | :--- |
| **Dual-Path** | `sync`, `copy`, `move`, `check` | Requires `SRC` and `DST`. `move` accepts only a single remote. |
| **Single-Path (Explicit)** | `mkdir`, `purge`, `deletefile` | Requires an explicit `PATH`. |
| **Single-Path (Optional)** | `ls`, `lsf`, `size` | Defaults to the remote's root if `PATH` is omitted. |
| **Utilities** | `config`, `listremotes` | Launches `rclone config` or lists configured remotes. |

## Examples

Configure or list remotes:

```bash
xclone config
xclone listremotes
```

List files at a remote's root or subdirectory:

```bash
xclone lsf mega
xclone size gdrive,dropbox Backups/2026
```

Copy a local directory to multiple remotes:

```bash
xclone copy gdrive,dropbox ~/Documents Backups/Documents
```

Preview a multi-remote sync with native `rclone` filter flags:

```bash
xclone -nv sync gdrive,s3 ./site public/ -- --exclude "*.tmp" --fast-list
```

Run an unattended sync in a cron job or script:

```bash
xclone -y sync gdrive,b2 /var/backups server-backups
```

## Exit Codes

| Code | Meaning |
| :--- | :--- |
| `0` | All operations completed successfully |
| `1` | Runtime failure (one or more remotes failed, missing dependency, or user aborted) |
| `2` | Invalid CLI usage, unrecognized option, or missing/invalid arguments |

## License

MIT — see [LICENSE](LICENSE) for details.