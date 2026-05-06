# Web QA Bot — 项目计划

## 概览

两个相关项目：

1. **web-qa-bot** — 通用 Web 应用 QA 自动化（npm + skill）
2. **strykr-qa-bot** — Strykr 专用 QA 扩展（仅 skill）

---

## 1. web-qa-bot（通用）

### 分发

- **npm：** `web-qa-bot`
- **GitHub：** `NextFrontierBuilds/web-qa-bot`
- **ClawdHub：** `NextFrontierBuilds/web-qa-bot`

### 核心功能

#### 浏览器自动化

- 基于 agent-browser CLI（快速、无障碍树驱动）
- 复杂场景回退到 Playwright
- 支持 CDP 连接已有浏览器会话
- 支持 headless 与 headed

#### 智能元素检测

- 基于角色的定位（无障碍树 ref）
- 元素自动等待与重试
- 陈旧 ref 检测与重新快照
- 控制台日志监控以发现隐藏交互

#### 测试原语

```typescript
// 导航
await qa.goto(url)
await qa.waitForLoad()
await qa.waitForSelector(selector, { timeout: 5000 })

// 交互
await qa.click(ref)
await qa.type(ref, text)
await qa.select(ref, value)
await qa.hover(ref)

// 断言
await qa.expectVisible(ref)
await qa.expectText(ref, text)
await qa.expectCount(selector, count)
await qa.expectConsoleEvent(pattern)
await qa.expectNoErrors()

// 快照
await qa.snapshot()
await qa.screenshot(name)
await qa.getConsole()
```

#### 测试套件

```typescript
const suite = qa.suite('Homepage', {
  url: 'https://example.com',
  tests: [
    {
      name: 'Navigation links work',
      steps: [
        { action: 'click', ref: 'nav-about' },
        { expect: 'url', contains: '/about' }
      ]
    }
  ]
})
```

#### 报告

- 生成 Markdown 报告
- 通过 ai-pdf-builder 导出 PDF
- 报告中嵌入截图
- 通过/失败/警告状态
- 捕获控制台错误
- 计时指标

### 已融入的经验

1. **异步数据处理**
   - 自动识别加载状态
   - 可配置等待策略
   - 陈旧 ref 时重试

2. **模态检测**
   - 监控 DOM 中的 dialog 元素
   - 控制台事件检测（分析、警告）
   - 交互前后截图

3. **路由测试**
   - 直接 URL 导航测试
   - 应用内导航测试
   - 对比行为差异

4. **音频/媒体校验**
   - UI 状态变化检测（播放 → 暂停）
   - 媒体元素状态检查

5. **错误捕获**
   - 控制台 error/warning
   - 网络失败
   - 未处理异常

### 内置最佳实践

1. **用户可见测试** — 测用户所见，不测实现细节
2. **基于角色的定位** — 无障碍 ref，非 CSS class
3. **自动等待断言** — 无需手写超时
4. **测试隔离** — 每条测试全新开始
5. **无第三方依赖** — Mock 外部服务

### CLI 用法

```bash
# 运行测试套件
npx web-qa-bot run ./tests/suite.yaml --url https://example.com

# 快速冒烟
npx web-qa-bot smoke https://example.com

# 生成报告
npx web-qa-bot report ./results --output report.pdf

# 交互模式（编写测试用）
npx web-qa-bot interactive https://example.com
```

### 编程式 API

```typescript
import { QABot } from 'web-qa-bot'

const qa = new QABot({
  baseUrl: 'https://example.com',
  browser: 'chromium',
  headless: true,
  screenshotDir: './screenshots'
})

await qa.run([
  { goto: '/' },
  { click: 'button[name="Login"]' },
  { expectVisible: 'form[name="login"]' }
])

await qa.generateReport('./report.pdf')
```

---

## 2. strykr-qa-bot（Strykr 专用）

### 分发

- **GitHub：** `NextFrontierBuilds/strykr-qa-bot`
- **ClawdHub：** `NextFrontierBuilds/strykr-qa-bot`

### 功能

- 扩展 web-qa-bot
- 预置 Strykr 全站页面测试套件
- PRISM API 端点校验
- Strykr 组件模式

### 预置测试套件

#### 首页套件

- 市场状态指示
- AI 聊天挂件
- 新闻轮播
- 信号预览
- 活动挂件
- 导航链接

#### 加密信号套件

- 带数据的页面加载
- 多/空（Long/Short）筛选
- 链筛选（EVM/Solana）
- 信号排序
- Listen 按钮状态
- Ask Strykr AI 按钮
- 详情模态（含问题检测）
- 迷你走势图

#### 股票信号套件

- 资产类型筛选
- 信号数据展示
- 操作按钮

#### 新闻套件

- 直接 URL 与导航路由对比
- 分类筛选
- 情绪筛选
- Listen/Share/Ask 按钮

#### 活动套件

- 直接 URL 路由
- 活动卡片
- 影响指标

#### AI 聊天套件

- 直接输入
- 预填查询
- 回复质量检查
- 加载状态

### Strykr 专用断言

```typescript
// 检查信号卡片渲染是否正确
await strykr.expectSignalCard({
  symbol: 'JUP',
  hasPrice: true,
  hasChart: true,
  hasActions: true
})

// 检查 AI 回复质量
await strykr.expectAIResponse({
  hasPrice: true,
  hasTechnicals: true,
  minLength: 200
})

// 检查 PRISM API 健康
await strykr.checkPrismEndpoints()
```

### 配置

```yaml
# strykr-qa.yaml
baseUrl: https://app.strykr.ai
suites:
  - homepage
  - crypto-signals
  - stock-signals
  - news
  - events
  - ai-chat

knownIssues:
  - id: details-modal-empty
    description: 详情模态能打开但内容加载失败
    severity: high
    skipTest: false  # 仍执行测试，但标记为已知问题

  - id: direct-url-blank
    description: 直接访问 /news 与 /economic-events 时页面空白
    severity: medium
    affectedRoutes:
      - /news
      - /economic-events
```

---

## 文件结构

### web-qa-bot

```
web-qa-bot/
├── src/
│   ├── index.ts          # 主入口导出
│   ├── bot.ts            # QABot 类
│   ├── browser.ts        # 浏览器自动化
│   ├── assertions.ts     # 测试断言
│   ├── reporter.ts       # 报告生成
│   ├── cli.ts            # CLI 入口
│   └── utils/
│       ├── wait.ts       # 等待策略
│       ├── console.ts    # 控制台监控
│       └── snapshot.ts   # 截图辅助
├── templates/
│   └── report.md         # 报告模板
├── bin/
│   └── web-qa-bot        # CLI 可执行文件
├── package.json
├── tsconfig.json
├── README.md
└── SKILL.md              # ClawdHub skill
```

### strykr-qa-bot

```
strykr-qa-bot/
├── suites/
│   ├── homepage.yaml
│   ├── crypto-signals.yaml
│   ├── stock-signals.yaml
│   ├── news.yaml
│   ├── events.yaml
│   └── ai-chat.yaml
├── src/
│   ├── strykr-bot.ts     # Strykr 扩展
│   └── assertions.ts     # Strykr 专用断言
├── config/
│   └── known-issues.yaml
├── README.md
└── SKILL.md              # ClawdHub skill
```

---

## 实现顺序

1. **阶段 1：web-qa-bot 核心**
   - 浏览器自动化封装
   - 基础断言
   - Markdown 报告
   - CLI 脚手架

2. **阶段 2：高级能力**
   - 控制台监控
   - 模态检测
   - 路由对比
   - PDF 报告

3. **阶段 3：strykr-qa-bot**
   - Strykr 测试套件
   - 已知问题跟踪
   - PRISM API 检查

4. **阶段 4：打磨**
   - ClawdHub skills
   - 文档
   - npm 发布

---

## 成功标准

- [ ] `npx web-qa-bot smoke https://example.com` 可跑基础检查
- [ ] 通过 ai-pdf-builder 生成专业 PDF 报告
- [ ] 能发现常见问题（控制台错误、坏链、缺失元素）
- [ ] strykr-qa-bot 能捕获我们当天发现的问题
- [ ] 二者均发布到 npm/ClawdHub
