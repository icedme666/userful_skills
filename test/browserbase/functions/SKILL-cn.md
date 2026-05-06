---
name: functions
description: "使用 Browserbase 将无服务器浏览器自动化部署为云函数。适用于用户希望按计划或 cron 运行浏览器自动化、为浏览器任务创建 webhook 端点、在云端而非本地运行自动化，或询问 Browserbase Functions。"
license: MIT
---

# Browserbase Functions

使用官方 `bb` CLI 部署无服务器浏览器自动化。

## 前置条件

在 https://browserbase.com/settings 获取 API key 与 Project ID：

```bash
export BROWSERBASE_API_KEY="your_api_key"
export BROWSERBASE_PROJECT_ID="your_project_id"
```

## 创建函数项目

### 1. 初始化

```bash
pnpm dlx @browserbasehq/sdk-functions init my-function
cd my-function
```

将创建：

```
my-function/
├── package.json
├── index.ts        # 函数代码
└── .env            # 在此添加凭证
```

### 2. 写入 .env 凭证

```bash
echo "BROWSERBASE_API_KEY=$BROWSERBASE_API_KEY" >> .env
echo "BROWSERBASE_PROJECT_ID=$BROWSERBASE_PROJECT_ID" >> .env
```

### 3. 安装依赖

```bash
pnpm install
```

## 函数结构

```typescript
import { defineFn } from "@browserbasehq/sdk-functions";
import { chromium } from "playwright-core";

defineFn("my-function", async (context) => {
  const { session, params } = context;

  // 连接浏览器
  const browser = await chromium.connectOverCDP(session.connectUrl);
  const page = browser.contexts()[0]!.pages()[0]!;

  // 你的自动化
  await page.goto(params.url || "https://example.com");
  const title = await page.title();

  // 返回可 JSON 序列化的结果
  return { success: true, title };
});
```

**关键对象：**

- `context.session.connectUrl` — 连接 Playwright 的 CDP 端点
- `context.params` — 调用传入的参数

## 开发流程

### 1. 启动开发服务器

```bash
pnpm bb dev index.ts
```

服务运行在 `http://127.0.0.1:14113`

### 2. 本地测试

```bash
curl -X POST http://127.0.0.1:14113/v1/functions/my-function/invoke \
  -H "Content-Type: application/json" \
  -d '{"params": {"url": "https://news.ycombinator.com"}}'
```

### 3. 迭代

开发服务器会在文件变更时自动重载。调试可用 `console.log()` — 输出出现在终端。

## 部署

```bash
pnpm bb publish index.ts
```

输出示例：

```
Function published successfully
Build ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
Function ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

**保存 Function ID** — 调用时需要。

## 速查

| 命令 | 说明 |
|---------|-------------|
| `pnpm dlx @browserbasehq/sdk-functions init <name>` | 新建项目 |
| `pnpm bb dev <file>` | 启动本地开发服务器 |
| `pnpm bb publish <file>` | 部署到 Browserbase |

调用示例、常见模式与故障排除见 [REFERENCE.md](REFERENCE.md)。
