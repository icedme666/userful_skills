---
name: browser-trace
description: 捕获任意浏览器自动化的完整 DevTools 协议轨迹 — CDP 全量流、截图与 DOM 转储 — 再按页切成可检索分桶。适用于调试失败运行、审计网络/控制台/DOM、向进行中会话附加轨迹，或将结构化按页摘要反馈给智能体循环以供下一轮学习。
compatibility: "需要 Node 18+、browse CLI（`npm install -g @browserbasehq/browse-cli@alpha` 或 0.5.1+ 正式版 — `browse cdp` 带 alpha 标签），可选 `jq` 用于临时查询切分后的 JSONL。远程 Browserbase 会话另需 `bb` CLI（`npm install -g @browserbasehq/cli`）与 `BROWSERBASE_API_KEY`。技能脚本仅用 Node 标准库 — 无需 `npm install`。"
license: MIT
allowed-tools: Bash, Read, Grep
---

# Browser Trace

向**已被主自动化驱动**的浏览器会话附加**第二个只读 CDP 客户端**。轨迹将完整 DevTools 流记录为 NDJSON，并行轮询截图与 DOM 转储，并切片为 bash 工具可检索的目录树。

本技能**不驱动页面** — 仅监听。可与 `browser` 技能、`bb`、Stagehand、Playwright 等任何 CDP 客户端配合。

## 何时使用

- 调试浏览器自动化运行（表单失败、元素缺失、导航卡住、JS 异常）。
- 在**不重启**的情况下向运行中的自动化中途附加轨迹。
- 将 CDP 全量流按网络/控制台/DOM/页面分桶。
- 需要按时间戳关联的截图 + DOM 快照与 CDP 事件。

若用户只想**操作**浏览器，请用 `browser` 技能。

## 安装检查

```bash
node --version                                  # 需 Node 18+
which browse || npm install -g @browserbasehq/browse-cli@alpha
which bb     || npm install -g @browserbasehq/cli   # 仅远程 Browserbase 需要
which jq     || true                                # 可选
```

确认存在 `browse cdp`（0.5.0-alpha-a4ca430+）：

```bash
browse --help | grep -q "^\s*cdp " || echo "browse cdp 不在此版本 — 安装 @alpha"
```

## 工作原理

每个 Chrome DevTools target 可接受**多个并发 CDP 客户端**。主自动化是一个客户端；本技能增加第二个，仅启用观测域（Network、Console、Runtime、Log、Page），从不发送动作命令。

追踪器三部分：

1. **Firehose**：`browse cdp <target>` 将每条 CDP 事件作为一行 JSON 写入 `cdp/raw.ndjson`。
2. **Sampler**：轮询循环按间隔（默认 2s）调用 `browse --ws <target> screenshot` 与 `browse --ws <target> get html body`。`--ws` 为一次性且绕过守护进程，不与主自动化冲突。
3. **Bisector**：运行结束后 `bisect-cdp.mjs` 遍历 `raw.ndjson` 一次，按 CDP 方法键切到各分桶 JSONL，并以顶层 `Page.frameNavigated` 为界再按页切片。

## 快速开始

### 本地 Chrome

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chrome-o11y \
  about:blank &

node scripts/start-capture.mjs 9222 my-run

browse env local 9222
browse open https://example.com

node scripts/stop-capture.mjs my-run
node scripts/bisect-cdp.mjs my-run
```

### Browserbase 远程

两个辅助脚本处理平台侧：`bb-capture.mjs` 创建或附加会话并启动追踪；`bb-finalize.mjs` 在结束时将平台产物拉入运行目录。

> Browserbase 在**最后一个** CDP 客户端断开时即结束会话。**务必使用 `--keep-alive` 创建，并在追踪器之前（或同时）附加自动化客户端。** `bb-capture.mjs --new` 已替你处理。

```bash
export BROWSERBASE_API_KEY=...

node scripts/bb-capture.mjs --new my-run

SID=$(jq -r .browserbase.session_id .o11y/my-run/manifest.json)
browse --connect "$SID" open https://example.com
browse --connect "$SID" open https://news.ycombinator.com

node scripts/stop-capture.mjs my-run
node scripts/bisect-cdp.mjs my-run
node scripts/bb-finalize.mjs my-run --release
```

向**已在运行**的会话附加（例如生产 worker 创建）— 将 session id 传给 `bb-capture.mjs` 而非 `--new`：

```bash
bb sessions list | jq -r '.[] | select(.status == "RUNNING") | .id'

node scripts/bb-capture.mjs <session-id> mid-flight-debug
node scripts/stop-capture.mjs mid-flight-debug
node scripts/bisect-cdp.mjs mid-flight-debug
node scripts/bb-finalize.mjs mid-flight-debug   # 无 --release：保持会话运行
```

#### Browserbase 平台产物

`bb-capture.mjs` 在 `manifest.json` 增加 `browserbase` 块（session id、project、region、debugger URL 等）。`bb-finalize.mjs` 写入：

- `<run>/browserbase/session.json` — `bb sessions get` 最终快照  
- `<run>/browserbase/logs.json` — `bb sessions logs`（**常为空**）；真相源是 `cdp/raw.ndjson`  
- `<run>/browserbase/downloads.zip` — 会话下载文件（无下载时可能为空 zip）

`bb sessions recording`（rrweb）已**弃用**，本技能不拉取。视觉以 `screenshots/` 与 `dom/` 为准。

manifest 中的实时 `debugger_url` 可在长运行中**观看**自动化，同时追踪器将全量流落盘。

## 文件系统布局

（与英文 `SKILL.md` 中目录树一致：`/.o11y/<run-id>/` 下 `manifest.json`、`index.jsonl`、`cdp/` 各分桶、`screenshots/`、`dom/`、`browserbase/` 等。）

通过 `bb-capture.mjs` 启动时，`manifest.json` 另含顶层 `browserbase`：`session_id`、`project_id`、`region`、`started_at`、`expires_at`、`keep_alive`、`debugger_url`。

### summary 形状

`cdp/summary.json` 为分析入口：含会话级总计与按顶层 `Page.frameNavigated` 索引的 `pages[]`。

`startMs` / `endMs` / `durationMs` 为墙钟毫秒。`domains[*]` 仅在非零时含 `errors`/`warnings`。

### 用 `query.mjs` 钻取

```bash
node scripts/query.mjs my-run list
node scripts/query.mjs my-run page 1
node scripts/query.mjs my-run page 1 network/failed
node scripts/query.mjs my-run errors
node scripts/query.mjs my-run hosts
node scripts/query.mjs my-run summary
```

底层即读 `cdp/summary.json` 与 `cdp/pages/<pid>/`，熟悉结构后可直接 `jq`/`rg`。

## 常用遍历配方

（`jq` 示例与英文 `SKILL.md` 相同：失败请求、按 host 过滤、4xx/5xx、控制台 error、导航 URL 序列等。）

完整 jq 库与方法映射见 **REFERENCE.md**；端到端场景见 **EXAMPLES.md**。

## 最佳实践

1. **Browserbase 上用 `bb-capture.mjs`**：强制 `--keep-alive`、取 connectUrl、debugger URL 并写入 manifest，手动易错。
2. **不要对你不拥有的会话 `--release`**：`bb-finalize.mjs --release` 仅适用于你用 `--new` 创建的会话；附加生产会话时不要 `--release`。
3. **远程顺序重要**：先（或同时）附加主自动化客户端，会话需 `--keep-alive`，否则追踪器 WS 关闭会结束会话。
4. **采样勿快于约 1s**：每次采样会开一次性 CDP 并截图，默认 2s 较稳妥。
5. **按需选域**：默认 `Network Console Runtime Log Page`；极噪 DOM 树突变可加 `O11Y_DOMAINS="$O11Y_DOMAINS DOM"`。
6. **远程自动化客户端用 `--connect <session-id>`**，不要用每次新建会话的 `browse env remote`。
7. **崩溃后也要 `stop-capture.mjs`**，避免后台进程与 manifest 缺少 `stopped_at`。
8. **每运行 bisect 一次**：`bisect-cdp.mjs` 幂等，每次从 `raw.ndjson` 覆盖分桶文件。

## 故障排除

（与英文一致：`browse cdp` 立即退出、`raw.ndjson` 空、截图不变、会话中途结束、`not RUNNING`、`logs.json` 空、rrweb 已弃用等。）

完整参考见 [REFERENCE.md](REFERENCE.md)。  
示例运行见 [EXAMPLES.md](EXAMPLES.md)。
