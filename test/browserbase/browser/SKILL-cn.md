---
name: browser
description: 通过 CLI 用自然语言自动化浏览器操作。适用于用户要求浏览网站、导航网页、从网站提取数据、截图、填表、点击按钮或与 Web 应用交互。支持远程 Browserbase 会话（自动 CAPTCHA、反爬隐身、住宅代理）— 适合抓取受保护站点、绕过 bot 检测及与重 JS 页面交互。
compatibility: "需要 browse CLI（`npm install -g @browserbasehq/browse-cli`）。远程 Browserbase 会话需要 `BROWSERBASE_API_KEY`。本地模式使用本机 Chrome/Chromium。"
license: MIT
allowed-tools: Bash
metadata:
  openclaw:
    requires:
      bins:
        - browse
    install:
      - kind: node
        package: "@browserbasehq/browse-cli"
        bins: [browse]
    homepage: https://github.com/browserbase/skills
---

# 浏览器自动化

使用 browse CLI 与 Claude 自动化浏览器操作。

## 安装检查

运行任何浏览器命令前，确认 CLI 可用：

```bash
which browse || npm install -g @browserbasehq/browse-cli
```

## 环境选择（本地 vs 远程）

CLI 支持按会话显式覆盖环境。若不设置，下一会话在已设置 `BROWSERBASE_API_KEY` 时默认 Browserbase，否则默认本地。

### 本地模式

- `browse env local` 启动干净隔离的本地浏览器
- `browse env local --auto-connect` 复用已运行且可调试的 Chrome，否则回退隔离
- `browse env local <port|url>` 附加到指定 CDP 目标
- 适合：开发、localhost、可信站点、可复现运行

### 远程模式（Browserbase）

- `browse env remote` 将当前会话切到 Browserbase
- 无本地覆盖且已设置 `BROWSERBASE_API_KEY` 时，Browserbase 也是默认
- 提供：反爬隐身、自动 CAPTCHA、住宅代理、会话持久化
- **在以下情况用远程：** 目标站有 bot 检测、CAPTCHA、IP 限流、Cloudflare，或需要特定地区访问
- 凭证：https://browserbase.com/settings

### 如何选择

- **可重复的本地测试 / 干净状态**：`browse env local`
- **复用本机登录/cookie**：`browse env local --auto-connect`
- **简单浏览**（文档、wiki、公开 API）：本地即可
- **受保护站点**（登录墙、CAPTCHA、反爬）：用远程
- **本地模式因 bot 或拒绝访问失败**：切换到远程

## 命令

两种模式下命令相同。守护进程在首条命令时自动启动。

### 导航

```bash
browse open <url>                        # 打开 URL（别名：goto）
browse open <url> --context-id <id>      # 加载 Browserbase 上下文（仅远程）
browse open <url> --context-id <id> --persist  # 加载上下文并把变更写回
browse reload                            # 刷新当前页
browse back                              # 历史后退
browse forward                           # 历史前进
```

### 页面状态（优先 snapshot 而非 screenshot）

```bash
browse snapshot                          # 无障碍树 + 元素 ref（快、结构化）
browse screenshot [path]                 # 视觉截图（慢、消耗 vision token）
browse get url                           # 当前 URL
browse get title                         # 页面标题
browse get text <selector>               # 文本内容（可用 "body" 表示全文）
browse get html <selector>               # 元素 HTML
browse get value <selector>              # 表单字段值
```

理解页面状态默认用 `browse snapshot` — 返回带 ref 的无障碍树，便于后续交互。仅在需要视觉上下文（布局、图片、调试）时用 `browse screenshot`。

### 交互

```bash
browse click <ref>                       # 按快照中的 ref 点击（如 @0-5）
browse type <text>                       # 向聚焦元素输入文字
browse fill <selector> <value>           # 填充输入并按 Enter
browse select <selector> <values...>     # 下拉选择
browse press <key>                       # 按键（Enter、Tab、Escape、Cmd+A 等）
browse drag <fromX> <fromY> <toX> <toY>  # 拖拽
browse scroll <x> <y> <deltaX> <deltaY> # 在坐标处滚动
browse highlight <selector>              # 高亮元素
browse is visible <selector>             # 是否可见
browse is checked <selector>             # 是否选中
browse wait <type> [arg]                 # 等待：load、selector、timeout
```

### 会话管理

```bash
browse stop                              # 停止浏览器守护进程（并清除环境覆盖）
browse status                            # 守护进程状态（含环境）
browse env                               # 显示当前环境（本地或远程）
browse env local                         # 使用干净隔离本地浏览器
browse env local --auto-connect          # 复用已有 Chrome，否则隔离
browse env local <port|url>              # 附加到指定 CDP 目标
browse env remote                        # 切换到 Browserbase（需 API key）
browse pages                             # 列出所有标签页
browse tab_switch <index>                # 按索引切换标签
browse tab_close [index]                 # 关闭标签
```

### 典型工作流

若环境重要，先用 `browse env local`、`browse env local --auto-connect` 或 `browse env remote` 设置。

1. `browse open <url>` — 打开页面  
2. `browse snapshot` — 读无障碍树，理解结构并获取 ref  
3. `browse click <ref>` / `browse type` / `browse fill` — 用快照中的 ref 交互  
4. `browse snapshot` — 确认动作生效  
5. 按需重复 3–4  
6. `browse stop` — 结束并关闭浏览器  

## 简短示例

```bash
browse open https://example.com
browse snapshot
browse click @0-5
browse get title
browse stop
```

## 模式对比

| 能力 | 本地 | Browserbase |
|---------|-------|-------------|
| 速度 | 更快 | 略慢 |
| 环境 | 需要 Chrome | 需要 API key |
| 复用本机 cookie | 用 `browse env local --auto-connect` | 不适用 |
| 隐身 | 否 | 是（定制 Chromium、反指纹） |
| CAPTCHA | 否 | 是（自动 reCAPTCHA/hCaptcha） |
| 住宅代理 | 否 | 是（201 国、地理定向） |
| 会话持久 | 否 | 是（通过上下文持久化 cookie/认证） |
| 最适合 | 开发/简单页面 | 受保护站点、bot 检测、生产抓取 |

## 最佳实践

1. **有意选择本地策略**：干净状态用 `browse env local`，本机凭证用 `browse env local --auto-connect`，受保护站点用 `browse env remote`  
2. **交互前先 `browse open`**  
3. **用 `browse snapshot` 看状态** — 快且提供 ref  
4. **仅在需要视觉上下文时截图**  
5. **用快照中的 ref 点击/操作** — 如 `browse click @0-5`  
6. **结束执行 `browse stop`** 以清理会话并清除环境覆盖  

## 故障排除

- **"No active page"**：执行 `browse stop`，再 `browse status`。若仍显示运行中，用 `pkill -f "browse.*daemon"` 杀僵尸进程后重试 `browse open`  
- **找不到 Chrome**：安装 Chrome；或已有可调试 Chrome 时用 `browse env local --auto-connect`；或改用 `browse env remote`  
- **操作失败**：`browse snapshot` 查看可用元素与 ref  
- **Browserbase 失败**：检查 API key 是否设置  

## 切换到远程模式

在出现以下情况时切换远程：CAPTCHA（reCAPTCHA、hCaptcha、Turnstile）、bot 检测页（「正在检查浏览器…」）、HTTP 403/429、应有内容却空白，或用户明确要求。

简单站点（文档、wiki、公开 API、localhost）不必切换。

```bash
browse env local
browse env local --auto-connect
browse env remote
```

覆盖按会话生效，直到再次切换或执行 `browse stop`。`browse stop` 后下次启动回退到基于环境变量的自动检测。守护进程运行中可用 `browse status` 查看解析后的本地策略。

详细示例见 [EXAMPLES.md](EXAMPLES.md)。  
API 参考见 [REFERENCE.md](REFERENCE.md)。
