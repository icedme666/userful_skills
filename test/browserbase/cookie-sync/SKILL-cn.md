---
name: cookie-sync
description: 将本地 Chrome 的 cookie 同步到 Browserbase 持久化上下文，以便 browse CLI 访问已登录站点。适用于用户希望「以自己身份」浏览、同步 cookie，或通过 Browserbase 登录网站。
---

# Cookie Sync — 本地 Chrome → Browserbase 上下文

从本地 Chrome 导出 cookie，写入 Browserbase **持久化上下文**。同步后使用 `browse` CLI 与该上下文打开已认证会话。

支持**按域名过滤**（只同步需要的 cookie）与**上下文复用**（刷新 cookie 而无需新建上下文）。

## 前置条件

- Chrome（或 Chromium、Brave、Edge）开启远程调试
- 若浏览器提供 `chrome://flags/#allow-remote-debugging`，启用并重启
- 否则用 `--remote-debugging-port=9222 --user-data-dir=/tmp/chrome-debug` 启动，并设置 `CDP_URL=ws://127.0.0.1:9222`
- Chrome 中至少打开一个标签页
- Node.js 22+
- 环境变量：`BROWSERBASE_API_KEY`

## 安装

首次使用前安装依赖：

```bash
cd .claude/skills/cookie-sync && npm install
```

## 用法

### 基础 — 同步全部 cookie

```bash
node .claude/skills/cookie-sync/scripts/cookie-sync.mjs
```

创建包含全部 Chrome cookie 的持久化上下文，并输出上下文 ID。

### 按域名过滤 — 只同步指定站点

```bash
node .claude/skills/cookie-sync/scripts/cookie-sync.mjs --domains google.com,github.com
```

匹配该域名及所有子域（如 `google.com` 匹配 `accounts.google.com`、`mail.google.com` 等）。

### 在已有上下文中刷新 cookie

```bash
node .claude/skills/cookie-sync/scripts/cookie-sync.mjs --context ctx_abc123
```

向先前创建的上下文重新注入最新 cookie。cookie 过期时使用。

### 高级隐身模式

```bash
node .claude/skills/cookie-sync/scripts/cookie-sync.mjs --stealth
```

启用 Browserbase 高级隐身以降低 bot 检测。推荐用于会指纹浏览器的站点（如 Google）。

### 住宅代理与地理位置

```bash
node .claude/skills/cookie-sync/scripts/cookie-sync.mjs --proxy "San Francisco,CA,US"
```

经指定地区的住宅代理路由。格式：`"City,ST,Country"`（州为两位字母）。有助于与本地 IP 地理位置一致，减少认证 cookie 被拒。

### 组合标志

```bash
node .claude/skills/cookie-sync/scripts/cookie-sync.mjs --domains github.com,google.com --stealth --proxy "San Francisco,CA,US"
```

## 浏览已认证站点

同步后使用 `browse` CLI 并带上上下文 ID：

```bash
browse open https://mail.google.com --context-id <ctx-id> --persist
```

`--persist` 会将新 cookie 或状态变更写回上下文，便于下次会话仍有效。

**完整流程示例：**

```bash
# 步骤 1：为 Twitter 同步 cookie
node .claude/skills/cookie-sync/scripts/cookie-sync.mjs --domains x.com,twitter.com
# 输出：Context ID: ctx_abc123

# 步骤 2：以已登录身份浏览 Twitter
browse open https://x.com/messages --context-id ctx_abc123 --persist
browse snapshot
browse screenshot
browse stop
```

## 定时任务复用上下文

上下文跨会话持久，适合定时/重复任务：

1. **一次性（笔记本开着）：** 运行 cookie-sync → 拿到上下文 ID  
2. **定时任务：** 使用 `browse open <url> --context-id <ctx-id> --persist` — 无需本地 Chrome  
3. **需要时再同步：** cookie 过期后用 `--context <ctx-id>` 再跑 cookie-sync

## 故障排除

- **"No DevToolsActivePort found"** → 若浏览器支持则启用 `chrome://flags/#allow-remote-debugging`，或用 `--remote-debugging-port=9222` 启动并设置 `CDP_URL=ws://127.0.0.1:9222`
- **"No open page targets found"** → 在 Chrome 中至少打开一个标签
- **"WebSocket error"** → Chrome 可能卡死；强制退出后重开
- **上下文中 cookie 过期** → 使用 `--context <id>` 重新运行 cookie-sync
- **站点拒绝认证** → 尝试加 `--stealth` 和/或离你较近的 `--proxy`
