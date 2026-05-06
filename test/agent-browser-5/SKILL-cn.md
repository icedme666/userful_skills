---
name: agent-browser-5
description: 基于 Rust 的高速无头浏览器自动化 CLI，带 Node 回退方案；支持 AI 智能体通过结构化命令导航、点击、输入与页面快照。
read_when:
  - 自动化网页交互
  - 从页面提取结构化数据
  - 程序化填写表单
  - 测试 Web UI
metadata: {"clawdbot":{"emoji":"🌐","requires":{"bins":["node","npm"]}}}
allowed-tools: Bash(agent-browser:*)
---

# 使用 agent-browser 做浏览器自动化

## 安装

### 推荐 npm

```bash
npm install -g agent-browser
agent-browser install
agent-browser install --with-deps
```

### 从源码

```bash
git clone https://github.com/vercel-labs/agent-browser
cd agent-browser
pnpm install
pnpm build
agent-browser install
```

## 快速开始

```bash
agent-browser open <url>        # 打开页面
agent-browser snapshot -i       # 获取可交互元素及 ref
agent-browser click @e1         # 按 ref 点击
agent-browser fill @e2 "text"   # 按 ref 填写输入框
agent-browser close             # 关闭浏览器
```

## 核心工作流

1. 导航：`agent-browser open <url>`
2. 快照：`agent-browser snapshot -i`（返回带 `@e1`、`@e2` 等 ref 的元素）
3. 根据快照中的 ref 进行交互
4. 导航后或 DOM 重大变化后重新快照

## 命令

### 导航

```bash
agent-browser open <url>
agent-browser back
agent-browser forward
agent-browser reload
agent-browser close
```

### 快照（页面分析）

```bash
agent-browser snapshot            # 完整无障碍树
agent-browser snapshot -i         # 仅可交互元素（推荐）
agent-browser snapshot -c         # 紧凑输出
agent-browser snapshot -d 3       # 限制深度为 3
agent-browser snapshot -s "#main" # 限定 CSS 选择器范围
```

### 交互（使用快照中的 @ref）

```bash
agent-browser click @e1
agent-browser dblclick @e1
agent-browser focus @e1
agent-browser fill @e2 "text"
agent-browser type @e2 "text"
agent-browser press Enter
agent-browser press Control+a
agent-browser keydown Shift
agent-browser keyup Shift
agent-browser hover @e1
agent-browser check @e1
agent-browser uncheck @e1
agent-browser select @e1 "value"
agent-browser scroll down 500
agent-browser scrollintoview @e1
agent-browser drag @e1 @e2
agent-browser upload @e1 file.pdf
```

### 获取信息

```bash
agent-browser get text @e1
agent-browser get html @e1
agent-browser get value @e1
agent-browser get attr @e1 href
agent-browser get title
agent-browser get url
agent-browser get count ".item"
agent-browser get box @e1
```

### 检查状态

```bash
agent-browser is visible @e1
agent-browser is enabled @e1
agent-browser is checked @e1
```

### 截图与 PDF

```bash
agent-browser screenshot          # 输出到 stdout
agent-browser screenshot path.png # 保存到文件
agent-browser screenshot --full   # 整页
agent-browser pdf output.pdf
```

### 录屏

```bash
agent-browser record start ./demo.webm
agent-browser click @e1
agent-browser record stop
agent-browser record restart ./take2.webm
```

录屏会新建上下文但保留当前会话的 cookie/存储。未提供 URL 时会自动回到当前页面。演示建议先探索再开始录制。

### 等待

```bash
agent-browser wait @e1
agent-browser wait 2000
agent-browser wait --text "Success"
agent-browser wait --url "/dashboard"
agent-browser wait --load networkidle
agent-browser wait --fn "window.ready"
```

### 鼠标

```bash
agent-browser mouse move 100 200
agent-browser mouse down left
agent-browser mouse up left
agent-browser mouse wheel 100
```

### 语义定位（ref 的替代方案）

```bash
agent-browser find role button click --name "Submit"
agent-browser find text "Sign In" click
agent-browser find label "Email" fill "user@test.com"
agent-browser find first ".item" click
agent-browser find nth 2 "a" text
```

### 浏览器设置

```bash
agent-browser set viewport 1920 1080
agent-browser set device "iPhone 14"
agent-browser set geo 37.7749 -122.4194
agent-browser set offline on
agent-browser set headers '{"X-Key":"v"}'
agent-browser set credentials user pass
agent-browser set media dark
```

### Cookie 与存储

```bash
agent-browser cookies
agent-browser cookies set name value
agent-browser cookies clear
agent-browser storage local
agent-browser storage local key
agent-browser storage local set k v
agent-browser storage local clear
```

### 网络

```bash
agent-browser network route <url>
agent-browser network route <url> --abort
agent-browser network route <url> --body '{}'
agent-browser network unroute [url]
agent-browser network requests
agent-browser network requests --filter api
```

### 标签与窗口

```bash
agent-browser tab
agent-browser tab new [url]
agent-browser tab 2
agent-browser tab close
agent-browser window new
```

### 框架

```bash
agent-browser frame "#iframe"
agent-browser frame main
```

### 对话框

```bash
agent-browser dialog accept [text]
agent-browser dialog dismiss
```

### JavaScript

```bash
agent-browser eval "document.title"
```

### 状态管理

```bash
agent-browser state save auth.json
agent-browser state load auth.json
```

## 示例：表单提交

```bash
agent-browser open https://example.com/form
agent-browser snapshot -i
agent-browser fill @e1 "user@example.com"
agent-browser fill @e2 "password123"
agent-browser click @e3
agent-browser wait --load networkidle
agent-browser snapshot -i
```

## 示例：保存登录态后复用

```bash
agent-browser open https://app.example.com/login
agent-browser snapshot -i
agent-browser fill @e1 "username"
agent-browser fill @e2 "password"
agent-browser click @e3
agent-browser wait --url "/dashboard"
agent-browser state save auth.json

agent-browser state load auth.json
agent-browser open https://app.example.com/dashboard
```

## 会话（并行浏览器）

```bash
agent-browser --session test1 open site-a.com
agent-browser --session test2 open site-b.com
agent-browser session list
```

## JSON 输出（便于解析）

```bash
agent-browser snapshot -i --json
agent-browser get text @e1 --json
```

## 调试

```bash
agent-browser open example.com --headed
agent-browser console
agent-browser console --clear
agent-browser errors
agent-browser errors --clear
agent-browser highlight @e1
agent-browser trace start
agent-browser trace stop trace.zip
agent-browser record start ./debug.webm
agent-browser record stop
agent-browser --cdp 9222 snapshot
```

## 故障排除

- Linux ARM64 若找不到命令，使用 bin 目录下完整路径。
- 找不到元素时用 snapshot 确认 ref。
- 页面未加载时在导航后加 wait。
- 调试时使用 `--headed` 显示浏览器窗口。

## 选项说明

- `--session <name>`：隔离会话
- `--json`：JSON 输出
- `--full`：整页截图
- `--headed`：显示浏览器窗口
- `--timeout`：命令超时（毫秒）
- `--cdp <port>`：通过 Chrome DevTools Protocol 连接

## 注意

- ref 在同一页面加载周期内稳定，导航后会变。
- 导航后务必重新 snapshot 获取新 ref。
- 输入框优先用 `fill` 而非 `type`，以清空已有内容。

## 问题反馈

- 技能问题：https://github.com/TheSethRose/Agent-Browser-CLI
- CLI 本体：https://github.com/vercel-labs/agent-browser
