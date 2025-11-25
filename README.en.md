# `sup` Script Usage Guide

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Language: [中文](README.md) | English

A unified script located in each project's root directory (e.g., `thrift-demo/sup`) to replace PM2-style process management, providing AI IDEs and local developers with a consistent "start/debug/stop" interface. Inspired by a post from the [Claude Code community](https://www.reddit.com/r/ClaudeCode/comments/1oivs81/claude_code_is_a_beast_tips_from_6_months_of/): the author's JS full-stack project backend could easily be managed with PM2, but Go/Rust/Python and other non-Node.js backends lacked a similar experience. Therefore, we built `sup` based on Supervisor: logs and configurations are stored with the project, with fully customizable startup commands. If you're still in a frontend/Node.js scenario, you can continue to use PM2 or directly reuse this script. The script depends on `supervisord`, `supervisorctl`, and system built-in tools like `ps`/`awk`, with no additional packages required.

## Installation and Initialization
1. Copy `sup/sup` from this repository to your target project's root directory and execute `chmod +x sup`.
2. Run `./sup init` on first use (`--force` to reset), which will generate `supervisord.conf` in `~/.supervisor` and start the daemon.
3. Then in each project directory:
   ```bash
   ./sup new <program>     # Generate supervisor.conf template and logs directory
   # Edit supervisor.conf -> Fill in actual command, e.g., command=go run main.go
   ./sup start             # Auto-register and start
   ```
   For global use in PATH, link `sup` to `~/bin` or add the project script to PATH.


## How It Works
- `supervisord` runs in the user directory (`~/.supervisor`), uniformly loading `conf.d/*.conf` and exposing the `supervisorctl` control interface.
- Each project keeps its own `supervisor.conf`. `sup start/register` creates a symbolic link at `~/.supervisor/conf.d/<program>.conf`; when deleted, the symlink is removed while the actual configuration always remains in the project.
- During command execution: by default, logs/environment are registered according to the absolute path of the current directory's conf; if explicit `--name` is provided, the registered program is operated directly without touching the configuration.

## Prerequisites
1. Run `./sup init` on first use (`--force` to reset), which generates the main configuration in `~/.supervisor` and starts `supervisord`.
2. Execute `./sup new <program>` in the project directory to generate a `supervisor.conf` template (defaults include absolute paths, `logs/stdout.log` / `logs/stderr.log`, `startsecs=3`, `autorestart=false`).
3. After modifying the `command`, `environment`, and other fields, use `./sup register` or `./sup start` to auto-register the symlink.

## Quick Start
```bash
cd my-service
cp ../sup/sup ./sup && chmod +x sup
./sup init                # Only needed on first use
./sup new api             # Generate supervisor.conf template
# Edit supervisor.conf -> Fill in actual command / env
./sup start               # Register and start
./sup status              # View running status and CPU/MEM
```

## Common Commands
| Command | Description |
|---------|-------------|
| `./sup init [--force]` | Initialize `~/.supervisor` main configuration; requires `--force` to overwrite if it already exists. |
| `./sup new <program>` | Generate `supervisor.conf` template in the current directory; directory/log paths are automatically expanded to absolute paths. |
| `./sup register [--config <file>] [--name <program>]` | Symlink the configuration to `~/.supervisor/conf.d` but don't start it; `--config` can point to another file (must match `--name`); defaults to using `supervisor.conf` in the current directory. |
| `./sup start [--config <file>] [--name <program>]` | Start the specified program: if a matching config exists in the current directory, it will auto-register and start; if explicitly passing `--name foo` and no local config is found, directly calls `supervisorctl start foo` for PM2-style global control. |
| `./sup restart ...` | Same as `start`, but stops first then starts. |
| `./sup stop ...` | Stop the specified program; defaults to using the current config, or controls any registered program via `--name foo`. |
| `./sup delete ...` | Stop and remove the symlink (if it exists), equivalent to "uninstalling the program from this directory"; even when using `--name foo`, it will attempt to clean up `~/.supervisor/conf.d/foo.conf`. |
| `./sup status [--config <file>] [--name <program>]` | View status (with `CPU/MEM` metrics); defaults to reading the current config, or can target any program. |
| `./sup logs ...` | Follow logs (calls `supervisorctl tail -f`). |
| `./sup list` | List all program statuses and `CPU/MEM`. |
| `./sup reload` | Global `supervisorctl reread && update`. |

## Parameter Modes
- **Default mode (no `--config/--name`)**: Uses the current directory's `supervisor.conf`. `start/restart` automatically creates the symlink, `delete` cleans up the symlink, and logs/environment always stay consistent with the project.
- **`--config <path>`**: Explicitly specify a configuration file, suitable for repositories with multiple confs (e.g., `worker.conf`). If `--name foo` is also passed, the script validates `[program:foo]`; otherwise, it auto-extracts the program name from the conf.
- **`--name <program>` (without `--config`)**: When no matching local conf exists, the script skips the symlink step and directly calls `supervisorctl <cmd> <program>`. This allows you to control global programs from any directory PM2-style. This mode doesn't modify `~/.supervisor/conf.d` or update log paths; you must manage them manually.

## Examples
```bash
cd thrift-demo
./sup new hertz-thrift-demo        # Generate template
./sup start                        # Register + start this project's service
./sup status                       # View status + CPU/MEM
./sup logs                         # Follow logs
./sup stop                         # Stop this project's service
./sup delete                       # Stop and remove symlink

# Control any registered program (no local config needed)
./sup start --name worker-api
./sup restart foo-worker
./sup status --name foo-worker
./sup stop worker-api
```

### Multiple Configuration Scenario
```bash
./sup register --config worker.conf        # Register other config
./sup start --config worker.conf           # Start worker (keeping logs in worker project directory)
./sup restart --config worker.conf --name worker
```

## Notes
- `list`/`status` output format is unified as `name status PID=... CPU/MEM=... uptime...`; when not running, PID displays as `-`.
- All commands call `ensure_supervisord` before execution; if `supervisord` is not running, it will be automatically started.
- `register` is dedicated to local or `--config` specified configurations and cannot independently register global programs; if you only want `sup start --name foo` to control an existing program, just ensure `foo` is already in `~/.supervisor/conf.d/`.
- Global mode (only `--name`) does not modify log paths or symlinks; please confirm that the corresponding program has logs properly configured, otherwise `status/logs` may not be able to locate the expected files.