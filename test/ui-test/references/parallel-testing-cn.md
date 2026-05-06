# 并行测试

用命名的 `browse` **会话**并发跑多组测试。每个命名会话有**独立浏览器**。当你有多组彼此独立的测试（不同页面、不同类别）且希望更快完成时使用。

本地与远程模式均可。命名会话彼此完全隔离 —— 各自独立浏览器进程。

### 会话如何工作

`--session` 标志（或环境变量 `BROWSE_SESSION`）让每条 `browse` 命令使用隔离浏览器：

```bash
# 会话 "signup" 独占一个浏览器
# localhost / 默认 QA 先走干净本地模式
BROWSE_SESSION=signup browse env local
BROWSE_SESSION=signup browse open http://localhost:3000/signup

# 会话 "dashboard" 是完全另一个浏览器
BROWSE_SESSION=dashboard browse env local
BROWSE_SESSION=dashboard browse open http://localhost:3000/dashboard

# 不共享状态 —— 各自页面、cookie、ref
```

本地模式变体遵循 CLI 约定：

- `browse env local` — 干净隔离的本地浏览器（默认；localhost 可复现测试首选）
- `browse env local --auto-connect` — 自动发现本机 Chrome，失败则回退隔离（仅当测试需要已有本地登录/cookie/状态）
- `browse env local <port|url>` — 显式 CDP 附加到指定本地目标

### 何时并行 vs 串行

| 场景 | 用法 |
|----------|-----|
| 不同页面/路由上的测试 | **并行** — 无共享状态 |
| 同一页内（填表 → 提交 → 看结果） | **串行** — 步骤相互依赖 |
| 同一页的无障碍审计 + 视觉审计 | **并行** — 检查彼此独立 |
| 同一元素的前后对比 | **串行** — 顺序重要 |

### 阶段 1：按独立性分组

在生成测试计划（工作流 A）或确定要测页面（工作流 B）后，把可并行的测试分组：

```
Parallel Groups（来自 diff 驱动计划）
=============================================
Group 1 (session: signup)     → /signup 表单校验（快乐 + 对抗）
Group 2 (session: dashboard)  → /dashboard 空状态 + 数据展示
Group 3 (session: a11y)       → /settings 无障碍审计（axe + 键盘）
```

规则：**组内**串行；**组间**并行。

### 阶段 2：启动并行智能体

用 Agent 工具扇出。每个智能体一个唯一会话名，独立跑自己的测试组：

```
并行启动智能体（同一条消息里多次调用 Agent）：

Agent 1 — 提示：「用 BROWSE_SESSION=signup 跑注册表单测试。
  先 `browse env local`（localhost URL）。跑这些测试：[列表]。
  遵循前后断言协议。
  任一步 STEP_FAIL 立即截图：
    BROWSE_SESSION=signup browse screenshot --path .context/ui-test-screenshots/signup-<step-id>.png
  返回结构化 STEP_PASS/STEP_FAIL（失败含截图路径）。
  结束执行 `BROWSE_SESSION=signup browse stop`。」

Agent 2 — 提示：「用 BROWSE_SESSION=dashboard 跑仪表盘测试。
  …（同上，dashboard 会话与路径）…」

Agent 3 — 提示：「用 BROWSE_SESSION=a11y 跑无障碍审计。
  …（同上，a11y 会话与路径）…」
```

**并行智能体关键规则：**

- 智能体内**每条** `browse` 必须带前缀 `BROWSE_SESSION=<name>`
- 目标 URL 为 localhost/127.0.0.1 时，每个智能体应先 `browse env local` 以保证干净可复现
- 仅当测试**明确需要**本机 Chrome 已有状态时用 `browse env local --auto-connect`
- 每个智能体结束必须 `browse stop`（带会话名）
- 把完整步骤与断言协议传给各智能体 — 它们没有完整 skill 上下文
- 每个提示里包含前后快照模式
- 让各智能体执行 `mkdir -p .context/ui-test-screenshots`，失败截图命名为 `<session>-<step-id>.png`

### 阶段 3：汇总结果

智能体完成后收集 STEP_PASS/STEP_FAIL，合并为一份报告：

```
## UI Test Results（并行运行）

### Group: signup (session: signup)
STEP_PASS|valid-email|heading "Welcome!" appeared after submit
STEP_PASS|empty-submit|validation error shown for empty form
STEP_FAIL|double-submit|expected single submission → two success toasts appeared|.context/ui-test-screenshots/signup-double-submit.png

### Group: dashboard (session: dashboard)
STEP_PASS|empty-state|"No items yet" message with CTA displayed
STEP_PASS|data-display|table rendered 5 rows with correct columns

### Group: a11y (session: a11y)
STEP_FAIL|axe-audit|expected 0 violations → 2 critical: color-contrast, missing-label|.context/ui-test-screenshots/a11y-axe-audit.png
STEP_PASS|keyboard-nav|all 12 elements reachable via Tab

---
**Summary: 5/7 passed, 2 failed（跨 3 个并行会话）**
Failed: double-submit (signup), axe-audit (a11y)

Screenshots: `.context/ui-test-screenshots/`
- signup-double-submit.png — 快速连点后重复 toast
- a11y-axe-audit.png — 对比度与缺失标签违规
```

### 与 cookie-sync 并行（已登录页面）

测需登录页面时，cookie 只同步一次，**context ID 在会话间共享**：

```bash
# 只同步一次
node .claude/skills/cookie-sync/scripts/cookie-sync.mjs --domains staging.app.com
# 输出：Context ID: ctx_abc123

# 各会话使用同一 context ID
BROWSE_SESSION=settings browse env remote
BROWSE_SESSION=settings browse open https://staging.app.com/settings --context-id ctx_abc123

BROWSE_SESSION=profile browse env remote
BROWSE_SESSION=profile browse open https://staging.app.com/profile --context-id ctx_abc123
```

### 清理

结束时**务必**停止所有会话，即使测试失败：

```bash
BROWSE_SESSION=signup browse stop 2>/dev/null
BROWSE_SESSION=dashboard browse stop 2>/dev/null
BROWSE_SESSION=a11y browse stop 2>/dev/null
```
