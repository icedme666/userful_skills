---
name: web-qa-bot
description: 基于无障碍树的 AI Web 应用 QA 自动化。支持冒烟测试、测试套件与 PDF 报告。
version: 0.1.0
---

# web-qa-bot

基于无障碍树的 AI Web 应用 QA 自动化。

## 概述

本技能提供 Web 应用自动化 QA 工具，使用浏览器无障碍树做可靠元素定位，而非易碎的 CSS 选择器。

## 安装

```bash
npm install -g web-qa-bot agent-browser
agent-browser install
```

## 命令

### 快速冒烟测试

```bash
web-qa-bot smoke https://example.com
```

执行基础健康检查：
- 页面成功加载
- 无控制台错误
- 存在导航相关元素
- 图片具备 alt 文本

### 运行测试套件

```bash
web-qa-bot run ./tests/suite.yaml --output report.md
```

### 生成 PDF 报告

```bash
web-qa-bot report ./results.json -o report.pdf -f pdf
```

## 使用场景

### 1. 快速站点健康检查

```bash
web-qa-bot smoke https://app.example.com --checks pageLoad,consoleErrors,navigation
```

### 2. 部署前 QA

创建测试套件并在每次部署前运行：

```yaml
# tests/critical-paths.yaml
name: Critical Paths
baseUrl: https://staging.example.com

tests:
  - name: Login flow
    steps:
      - goto: /login
      - type: { ref: Email, text: test@example.com }
      - type: { ref: Password, text: testpass }
      - click: Sign In
      - expectVisible: Dashboard
      - expectNoErrors: true
```

```bash
web-qa-bot run ./tests/critical-paths.yaml --output qa-report.pdf -f pdf
```

### 3. 回归监控

```bash
web-qa-bot run ./tests/smoke.yaml || exit 1
```

### 4. 程序化测试

```typescript
import { QABot } from 'web-qa-bot'

const qa = new QABot({
  baseUrl: 'https://example.com',
  headless: true
})

await qa.goto('/')
await qa.click('Get Started')
await qa.snapshot()
qa.expectVisible('Sign Up')
await qa.close()
```

## 与 agent-browser 集成

本工具封装 agent-browser CLI：

```bash
web-qa-bot smoke https://example.com --cdp 18800
web-qa-bot run ./tests/suite.yaml --no-headless
```

## 测试结果格式

结果为结构化 JSON：

```json
{
  "name": "Smoke Test",
  "url": "https://example.com",
  "summary": {
    "total": 4,
    "passed": 3,
    "failed": 0,
    "warnings": 1
  },
  "tests": [
    {
      "name": "Page Load",
      "status": "pass",
      "duration": 1234
    }
  ]
}
```

## 提示

1. **使用基于角色的选择器** — 比 CSS class 更稳
2. **关注控制台错误** — 常能发现隐藏问题
3. **两种导航都测** — 直接 URL 与应用内路由
4. **失败时截图** — 测试套件中会自动截图
5. **注意模态框** — 可能阻挡交互

## 报告格式

- **Markdown** — 默认，人类可读
- **PDF** — 专业报告（经 ai-pdf-builder）
- **JSON** — 供 CI/CD 解析

## 故障排除

### 「找不到 agent-browser」

```bash
npm install -g agent-browser
agent-browser install
```

### 「找不到元素」

先打快照查看可用 ref：

```bash
agent-browser snapshot
```

### 「等待元素超时」

增大超时或确认元素是否在加载态之后：

```yaml
steps:
  - waitMs: 2000
  - waitFor: "Loading"
  - waitFor: "Content"
```

## 链接

- [GitHub](https://github.com/NextFrontierBuilds/web-qa-bot)
- [npm](https://www.npmjs.com/package/web-qa-bot)
