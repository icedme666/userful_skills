---
name: browserbase-cli
description: 使用 Browserbase CLI（`bb`）处理 Browserbase Functions 与平台 API 工作流。适用于用户要运行 `bb`、部署或调用函数、管理会话/项目/上下文/扩展、通过 Browserbase Fetch API 抓取页面、通过 Search API 搜索网页，或脚手架入门模板。交互式浏览优先用 browser 技能；仅当用户明确要求 Browserbase CLI 路径时使用 `bb browse`。
compatibility: "需要 Browserbase CLI（`npm install -g @browserbasehq/cli`）。API 命令需要 `BROWSERBASE_API_KEY`。`bb functions dev` 与 `bb functions publish` 还需要 `BROWSERBASE_PROJECT_ID`。`bb browse` 另需 `npm install -g @browserbasehq/browse-cli`。"
license: MIT
allowed-tools: Bash
---

# Browserbase CLI

使用官方 `bb` CLI 进行 Browserbase 平台操作、Functions 工作流与 Fetch API 调用。

## 安装检查

使用前确认 CLI 已安装：

```bash
which bb || npm install -g @browserbasehq/cli
bb --help
```

认证命令需设置 API key：

```bash
export BROWSERBASE_API_KEY="your_api_key"
```

使用 `bb functions dev` 或 `bb functions publish` 时还需：

```bash
export BROWSERBASE_PROJECT_ID="your_project_id"
```

## 何时使用本技能

用户在以下场景时使用：

- 通过 `bb` 运行 Browserbase 命令
- 脚手架、开发、发布或调用 Browserbase Functions
- 查看或管理 Browserbase 会话、项目、上下文或扩展
- 通过 Browserbase 抓取页面（不打开浏览器会话）
- 通过 Browserbase 搜索网页（不打开浏览器会话）
- 用 `bb templates` 浏览或克隆入门模板

## 何时不用本技能

- 交互式浏览、页面检查、截图、点击、输入或登录流：优先 `browser` 技能。
- 用户不关心是否用 CLI 的简单 HTTP 抓取：专用 `fetch` 技能通常更合适。
- 仅当用户明确要求 CLI 封装或已在 `bb` 工作流中时使用 `bb browse ...`。

## 命令选择

- `bb functions`：本地开发、打包、发布与调用
- `bb sessions`、`bb projects`、`bb contexts`、`bb extensions`：平台资源
- `bb fetch <url>`：Fetch API 请求
- `bb search "<query>"`：Search API 请求
- `bb templates`：浏览与脚手架模板
- `bb browse ...`：转发给独立 `browse` 二进制（需 `@browserbasehq/browse-cli`）
- `bb skills install`：为 Claude Code 安装 Browserbase agent skills

对 `bb browse`，独立 `browse` CLI 行为为准：`bb browse env local` 默认干净隔离本地浏览器，`bb browse env local --auto-connect` 选择复用已有本地 Chrome 会话。

## 常见工作流

### Functions

```bash
bb functions init my-function
cd my-function
bb functions dev index.ts
bb functions publish index.ts
bb functions invoke <function_id> --params '{"url":"https://example.com"}'
```

用 `bb functions invoke --check-status <invocation_id>` 轮询已有调用而非新建。

### 平台 API

```bash
bb projects list
bb sessions create --proxies --advanced-stealth --region us-east-1
bb sessions create --solve-captchas --context-id ctx_abc --persist
bb sessions get <session_id>
bb sessions downloads get <session_id> --output session-artifacts.zip
bb contexts create --body '{"region":"us-west-2"}'
bb extensions upload ./my-extension.zip
```

### Fetch API

```bash
bb fetch https://example.com
bb fetch https://example.com --allow-redirects --output page.html
```

### Search API

```bash
bb search "browser automation"
bb search "web scraping" --num-results 5
bb search "AI agents" --output results.json
```

### 模板

```bash
bb templates list
bb templates list --language python
bb templates clone form-filling --language typescript
bb templates clone amazon-product-scraping --language python ./my-scraper
```

## 最佳实践

1. 猜测标志前先 `bb --help` 与子命令 `--help`。
2. 标志与 CLI 帮助中 dash-case 写法完全一致。
3. `bb fetch` 与 `bb search` 使用 `--output <file>` 将结果写入文件。
4. 除非用户要求一次性覆盖，否则用环境变量做认证。
5. 结构化请求体用 `--body` 或 `--params` 的 JSON 字符串。
6. `bb functions ...` 使用 `--api-url`，平台 API 命令使用 `--base-url`。
7. 若 `bb browse` 因缺少 `browse` 失败：安装 `@browserbasehq/browse-cli` 或改用 `browser` 技能。

## 故障排除

- 缺少 API key：设置 `BROWSERBASE_API_KEY` 或传 `--api-key`
- `bb functions dev` / `publish` 缺少 project ID：设置 `BROWSERBASE_PROJECT_ID` 或传 `--project-id`
- 未知标志：对相应命令加 `--help`，使用帮助中的精确 dash-case
- `bb browse` 安装错误：运行 `npm install -g @browserbasehq/browse-cli`

逐命令参考与更多示例见 [REFERENCE.md](REFERENCE.md)。
