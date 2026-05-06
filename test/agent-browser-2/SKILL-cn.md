---
name: agent-browser-2
description: 面向 AI 智能体优化的无头浏览器自动化 CLI，支持无障碍树快照与基于 ref 的元素选择。
metadata: {"clawdbot":{"emoji":"🌐","requires":{"commands":["agent-browser"]},"homepage":"https://github.com/vercel-labs/agent-browser"}}
---

# Agent Browser 技能

通过无障碍树快照与 ref 实现快速、可复现的浏览器自动化。

## 何时相对「内置浏览器工具」优先用 agent-browser

**适合用 agent-browser：**
- 多步骤工作流自动化
- 需要确定性元素选择
- 对性能敏感
- 复杂 SPA
- 需要会话隔离

**适合用内置浏览器工具：**
- 需要截图/PDF 做分析
- 需要视觉检查
- 需要浏览器扩展集成

## 核心工作流

```bash
# 1. 导航并快照
agent-browser open https://example.com
agent-browser snapshot -i --json

# 2. 从 JSON 解析 ref 再交互
agent-browser click @e2
agent-browser fill @e3 "text"

# 3. 页面变化后重新快照
agent-browser snapshot -i --json
```

## 主要命令

### 导航
```bash
agent-browser open <url>
agent-browser back | forward | reload | close
```

### 快照（务必使用 -i --json）
```bash
agent-browser snapshot -i --json          # 可交互元素，JSON 输出
agent-browser snapshot -i -c -d 5 --json  # 紧凑 + 深度限制
agent-browser snapshot -s "#main" -i      # 限定选择器范围
```

### 交互（基于 ref）
```bash
agent-browser click @e2
agent-browser fill @e3 "text"
agent-browser type @e3 "text"
agent-browser hover @e4
agent-browser check @e5 | uncheck @e5
agent-browser select @e6 "value"
agent-browser press "Enter"
agent-browser scroll down 500
agent-browser drag @e7 @e8
```

### 获取信息
```bash
agent-browser get text @e1 --json
agent-browser get html @e2 --json
agent-browser get value @e3 --json
agent-browser get attr @e4 "href" --json
agent-browser get title --json
agent-browser get url --json
agent-browser get count ".item" --json
```

### 状态检查
```bash
agent-browser is visible @e2 --json
agent-browser is enabled @e3 --json
agent-browser is checked @e4 --json
```

### 等待
```bash
agent-browser wait @e2
agent-browser wait 1000
agent-browser wait --text "Welcome"
agent-browser wait --url "**/dashboard"
agent-browser wait --load networkidle
agent-browser wait --fn "window.ready === true"
```

### 会话（隔离浏览器）
```bash
agent-browser --session admin open site.com
agent-browser --session user open site.com
agent-browser session list
# 或环境变量：AGENT_BROWSER_SESSION=admin agent-browser ...
```

### 状态持久化
```bash
agent-browser state save auth.json
agent-browser state load auth.json
```

### 截图与 PDF
```bash
agent-browser screenshot page.png
agent-browser screenshot --full page.png
agent-browser pdf page.pdf
```

### 网络控制
```bash
agent-browser network route "**/ads/*" --abort
agent-browser network route "**/api/*" --body '{"x":1}'
agent-browser network requests --filter api
```

### Cookie 与存储
```bash
agent-browser cookies
agent-browser cookies set name value
agent-browser storage local key
agent-browser storage local set key val
```

### 标签与框架
```bash
agent-browser tab new https://example.com
agent-browser tab 2
agent-browser frame @e5
agent-browser frame main
```

## 快照输出格式

```json
{
  "success": true,
  "data": {
    "snapshot": "...",
    "refs": {
      "e1": {"role": "heading", "name": "Example Domain"},
      "e2": {"role": "button", "name": "Submit"},
      "e3": {"role": "textbox", "name": "Email"}
    }
  }
}
```

## 最佳实践

1. **始终使用 `-i`** — 聚焦可交互元素
2. **始终使用 `--json`** — 便于解析
3. **等待稳定** — `agent-browser wait --load networkidle`
4. **保存登录态** — 用 `state save/load` 跳过重复登录
5. **使用会话** — 隔离不同浏览器上下文
6. **调试时用 `--headed`** — 可见浏览器窗口

## 示例：搜索与提取

```bash
agent-browser open https://www.google.com
agent-browser snapshot -i --json
agent-browser fill @e1 "AI agents"
agent-browser press Enter
agent-browser wait --load networkidle
agent-browser snapshot -i --json
agent-browser get text @e3 --json
agent-browser get attr @e4 "href" --json
```

## 示例：多会话测试

```bash
agent-browser --session admin open app.com
agent-browser --session admin state load admin-auth.json
agent-browser --session admin snapshot -i --json

agent-browser --session user open app.com
agent-browser --session user state load user-auth.json
agent-browser --session user snapshot -i --json
```

## 安装

```bash
npm install -g agent-browser
agent-browser install
agent-browser install --with-deps
```

## 致谢

技能作者：Yossi Elkrief ([@MaTriXy](https://github.com/MaTriXy))

agent-browser CLI：[Vercel Labs](https://github.com/vercel-labs/agent-browser)
