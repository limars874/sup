# `sup` 脚本使用说明

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 语言: 中文 | [English](README.en.md)

统一脚本位于各项目根目录（例如 `thrift-demo/sup`），用于替代 PM2 式的进程管理，给 AI IDE 或本地开发者提供一致的“启动/调试/停止”入口。灵感来自 [Claude Code 社区](https://www.reddit.com/r/ClaudeCode/comments/1oivs81/claude_code_is_a_beast_tips_from_6_months_of/) 的经验贴：作者的 JS 全栈项目后端可以用 PM2 轻松托管，但 Go/Rust/Python 等非 Node.js 后端缺乏类似体验，于是我们基于 Supervisor 编写了 `sup`：日志与配置随项目存储，启动命令完全自定义；若仍是前端/Node.js 场景，也可以继续用 PM2 或直接复用本脚本。脚本依赖 `supervisord`、`supervisorctl` 以及系统自带的 `ps`/`awk`，无需额外安装包。

## 安装与初始化
1. 将本仓库 `sup/sup` 复制到目标项目根目录并执行 `chmod +x sup`。
2. 首次使用运行 `./sup init`（`--force` 可重置），会在 `~/.supervisor` 下生成 `supervisord.conf` 并启动守护进程。
3. 之后在每个项目目录：
   ```bash
   ./sup new <program>     # 生成supervisor.conf模板, 以及logs目录
   # 编辑 supervisor.conf -> 填写真实 command. 如 command=go run main.go
   ./sup start             # 自动注册并启动
   ```
   如需在 PATH 中全局使用，可把 `sup` 链接到 `~/bin` 或把项目脚本放入 `PATH`。


## 原理概览
- `supervisord` 运行在用户目录 (`~/.supervisor`)，统一加载 `conf.d/*.conf` 并暴露 `supervisorctl` 控制接口。
- 每个项目保留一份真实的 `supervisor.conf`，`sup start/register` 会为它创建软链接 `~/.supervisor/conf.d/<program>.conf`；删除时移除该软链，真正的配置永远留在项目内。
- 命令执行时：默认按照当前目录 conf 的绝对路径注册日志/环境；若显式 `--name` 则直接操作已注册的 program，不触碰配置。

## 前置准备
1. 首次使用需运行 `./sup init`（`--force` 可重置），在 `~/.supervisor` 下生成主配置并启动 `supervisord`。
2. 在项目目录执行 `./sup new <program>`，生成 `supervisor.conf` 模板（默认写入绝对路径、`logs/stdout.log` / `logs/stderr.log`、`startsecs=3`、`autorestart=false`）。
3. 修改 `command`、`environment` 等字段后，使用 `./sup register` 或 `./sup start` 自动注册软链。

## 快速开始
```bash
cd my-service
cp ../sup/sup ./sup && chmod +x sup
./sup init                # 仅首次需要
./sup new api             # 生成 supervisor.conf 模板
# 编辑 supervisor.conf -> 填写真实 command / env
./sup start               # 注册并启动
./sup status              # 查看运行状态和 CPU/MEM
```

## 常用命令
| 命令 | 说明 |
|------|------|
| `./sup init [--force]` | 初始化 `~/.supervisor` 主配置，若已存在需 `--force` 才覆盖。|
| `./sup new <program>` | 在当前目录生成 `supervisor.conf` 模板，目录/日志路径自动展开为绝对路径。|
| `./sup register [--config <file>] [--name <program>]` | 将配置软链到 `~/.supervisor/conf.d`，但不启动；`--config` 可指向其它文件（需与 `--name` 一致），默认使用当前目录 `supervisor.conf`。|
| `./sup start [--config <file>] [--name <program>]` | 启动指定 program：若在本目录有匹配配置会自动注册并启动；若显式传入 `--name foo` 且找不到本地配置，则直接调用 `supervisorctl start foo`，实现 PM2 式全局控制。|
| `./sup restart ...` | 同 `start`，但先 stop 再启动。|
| `./sup stop ...` | 停止指定 program；默认使用当前配置，或通过 `--name foo` 控制任意已注册 program。|
| `./sup delete ...` | 停止并移除软链（若存在），相当于“卸载本目录的 program”；即便使用 `--name foo`，也会尝试清理 `~/.supervisor/conf.d/foo.conf`。|
| `./sup status [--config <file>] [--name <program>]` | 查看状态（附带 `CPU/MEM` 指标），默认读取当前配置，亦可针对任意 program。|
| `./sup logs ...` | 跟随日志（调用 `supervisorctl tail -f`）。|
| `./sup list` | 列出全部 program 状态和 `CPU/MEM`。|
| `./sup reload` | 全局 `supervisorctl reread && update`。|

## 参数模式
- **默认模式（无 `--config/--name`）**：使用当前目录的 `supervisor.conf`。`start/restart` 会自动创建软链、`delete` 会清理软链，日志/环境始终与项目一致。
- **`--config <path>`**：显式指定配置文件，适用于一个仓库里有多份 conf（如 `worker.conf`）。若同时传 `--name foo`，脚本会校验 `[program:foo]`；否则自动取 conf 中的 program 名。
- **`--name <program>`（无 `--config`）**：当本地没有匹配的 conf 时，脚本跳过软链步骤，直接调用 `supervisorctl <cmd> <program>`。这允许你在任何目录像 PM2 那样控制全局 program。此模式不会修改 `~/.supervisor/conf.d`，也不会更新日志路径，需自行管理。

## 示例
```bash
cd thrift-demo
./sup new hertz-thrift-demo        # 生成模板
./sup start                        # 注册 + 启动本项目服务
./sup status                       # 查看状态 + CPU/MEM
./sup logs                         # 跟随日志
./sup stop                         # 停止本项目服务
./sup delete                       # 停止并移除软链

# 控制任意已注册 program（不需要本地配置）
./sup start --name worker-api
./sup restart foo-worker
./sup status --name foo-worker
./sup stop worker-api
```

### 多配置场景
```bash
./sup register --config worker.conf        # 注册其它配置
./sup start --config worker.conf           # 启动 worker（保持日志写在 worker 项目目录）
./sup restart --config worker.conf --name worker
```

## 备注
- `list`/`status` 输出格式统一为 `名称 状态 PID=... CPU/MEM=... uptime...`；未运行时 PID 会显示 `-`。
- 所有命令在执行前会调用 `ensure_supervisord`，若 `supervisord` 未启动会自动拉起。
- `register` 专用于本地或 `--config` 指定的配置，不能单独注册全局 program；若你只想让 `sup start --name foo` 控制已存在的 program，只需确保 `foo` 已经在 `~/.supervisor/conf.d/` 中。
- 全局模式（仅 `--name`）不会修改日志路径或软链，请确认对应 program 已正确配置日志，否则 `status/logs` 可能无法定位到期望的文件。