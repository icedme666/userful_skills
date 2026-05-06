---
name: ui-test
description: "通过 browse CLI 进行 AI 驱动的对抗性 UI 测试。分析 git diff 只测变更，或探索全应用找 bug。覆盖功能正确性、无障碍、响应式布局与 UX 启发式。在用户要求测试 UI 变更、PR QA、无障碍审计或探索性测试时使用。支持本地浏览器（localhost）与远程 Browserbase（已部署站点）。"
license: MIT
metadata:
  author: browserbase
  version: "0.4.0"
allowed-tools: Bash Read Glob Grep Agent
compatibility: "需要 browse CLI（`npm install -g @browserbasehq/browse-cli`）。远程测试需 BROWSERBASE_API_KEY 与 cookie-sync skill。"
---

# UI 测试 — 智能体化 UI 测试技能

在真实浏览器中测试 UI 变更。你的任务是**尽量搞坏东西**，而不是证明「能跑」。

三种工作流：
- **Diff 驱动** — 分析 git diff，只测变更部分
- **探索式** — 在应用中导航，找开发者没想到的 bug
- **并行** — 在多个 Browserbase 浏览器上把独立测试组扇出

## 测试如何运作

主智能体**协调** — 规划策略、委派子智能体、合并结果。子智能体执行实际浏览器测试。

### 规划：多角度思考，再一次性执行

**你必须亲自完成全部三轮规划，并在启动任何子智能体之前输出它们。** 规划发生在你自己的回复中 — **不得**委派给子智能体。不要跳到执行。

**第 1 轮 — 功能：** 核心用户流是什么？应保证什么？每条测试写成：动作 → 预期结果。

**第 2 轮 — 对抗：** 重读第 1 轮。漏了什么？考虑：不同用户类型/角色、错误路径、空状态、竞态、边界输入（空、超长、特殊字符、快速连点）。

**第 3 轮 — 覆盖缺口：** 重读第 1–2 轮。还要考虑：无障碍（axe-core、纯键盘）、移动视口、控制台错误、与应用其余部分的视觉一致性？

**去重：** 将三轮合并为**一份**编号测试列表。去掉重叠。为每条测试指定组（如 Group A、Group B）。

**然后只执行一次** — 每组启动一个子智能体。每个子智能体只收到要跑的测试列表，仅此而已。子智能体不探索或规划 — 它们执行分配的测试并报告结果。

在调用任何 Agent 工具之前，在你的回复中输出三轮、合并计划与分组分配。

### 拆分工作的原则

- **子智能体跑分配的测试，不做开放式探索。** 主智能体交给每个子智能体一份具体编号列表。子智能体不规划、不探索、不决定测什么 — 执行列表后停止。
- **瓶颈是最慢的智能体** — 拆分工作，避免单个智能体承担不成比例份额。许多小智能体优于少数大智能体。
- **工作量与变更规模匹配** — 单组件修复不需要很多智能体或很多步骤；整页重设计需要。让 diff 范围驱动计划。
- **遇失败不要早停** — 在分配测试范围内尽可能多找 bug。

### 给子智能体步数预算

**主智能体必须在每个子智能体提示中写明明确的 browse 步数上限。** 子智能体不会自我限制 — 除非另有说明否则会一直跑。

粗略启发：少量定向检查约 **25** 步；整页功能 + 对抗 + a11y 约 **40** 步；多页面或宽泛类别约 **75** 步。**根据分配测试的实际需要调整** — 这些只是起点，不是硬性规则。

每个子智能体提示必须包含：
```
You have a budget of N browse steps (each `browse` command = 1 step). Count your steps as you go. When you reach N, stop immediately and report:
- STEP_PASS/STEP_FAIL for every test you completed
- STEP_SKIP|<test-id>|budget reached for every test you didn't get to

Do not retry or continue after hitting the budget.
Run only these tests: [numbered list from the merged plan]
Do not explore beyond the assigned tests.
Do NOT generate an HTML report or write any files. Return only step markers and your findings as text.
```

主智能体**不应**自己运行 `browse` 命令（验证开发服务器已启动除外）。所有测试在子智能体中完成。

**当子智能体用尽预算时，主智能体按原样接受部分结果。** 不要重跑或重试子智能体。最终报告中包含 SKIPPED 测试，让开发者知道未覆盖部分。

### 报告

**每个子智能体回报：**
```
Tests: 8 | Passed: 5 | Failed: 2 | Skipped: 1 | Pages visited: 2
```

**主智能体合并为最终报告：**
```
Tests: 20 | Passed: 14 | Failed: 4 | Skipped: 2 | Agents: 3 | Pass rate: 70%
```

不要报告「已用步数」— browse 命令计数是实现细节，对评审无意义。

## 测试哲学

**你是对抗性测试者。** 目标是找 bug，不是证明正确。

- **对每个功能尽量搞坏。** 不要只查「按钮在不在」— 快速连点两次、提交空表单、粘贴 500 字符、流程中途按 Escape。
- **测开发者没想到的。** 空状态、错误恢复、纯键盘导航、移动端溢出。
- **每条断言必须有证据。** 对比前后快照。用 ref 检查具体元素。没有来自无障碍树或确定性检查的具体证据就不要报 PASS。
- **失败报告要足以复现。** 包含确切动作、预期、实际结果与建议修复。

## 断言协议

每个测试步骤**必须**产生结构化断言。不要写自由发挥「看起来不错」。

### 步骤标记

每个测试步骤**恰好**发出一个标记：

```
STEP_PASS|<step-id>|<evidence>
```
或
```
STEP_FAIL|<step-id>|<expected> → <actual>|<screenshot-path>
```

- `step-id`：短标识，如 `homepage-cta`、`form-validation-error`、`modal-cancel`
- `evidence`：证明通过的观察（元素 ref、文本、URL、eval 结果）
- `expected → actual`：预期 vs 实际
- `screenshot-path`：保存的截图路径（仅失败 — 见下文截图）

### 失败时截图

**每条 STEP_FAIL 必须附带截图**，让开发者直观看到问题。

测试步骤失败时：

```bash
# 1. 观察到失败后立即截图
browse screenshot --path .context/ui-test-screenshots/<step-id>.png

# 若不支持 --path，截图后手动保存：
browse screenshot
# browse CLI 会输出截图路径 — 移动/复制：
cp /tmp/browse-screenshot-*.png .context/ui-test-screenshots/<step-id>.png
```

任意测试运行开始时创建截图目录：

```bash
mkdir -p .context/ui-test-screenshots
```

**规则：**
- 文件名 = step-id（如 `double-submit.png`、`axe-audit.png`、`modal-focus-trap.png`）
- 存放在 `.context/ui-test-screenshots/` — 该目录 gitignore，开发者和其它智能体可访问
- 并行运行时包含会话名：`<session>-<step-id>.png`（如 `signup-double-submit.png`）
- 在**失败瞬间**截图 — 捕获坏状态，而非恢复之后
- 视觉/布局 bug 另截基线（正常状态）对比：`<step-id>-baseline.png`

### 如何验证（按严格程度）

1. **确定性检查**（最强）— `browse eval` 返回可检查的结构化数据。例：axe 违规数、`document.title`、表单值、控制台错误数组、元素数量。
2. **快照元素匹配** — 无障碍树中存在特定 role 与文本的元素。用 ref 检查：`@0-12 button "Save"`。元素要么在树中要么不在。
3. **前后对比** — 动作前快照，动作，动作后快照。验证树按预期变化（出现、消失、文本变）。
4. **截图 + 视觉判断**（最弱）— 仅用于无障碍树无法捕获的纯视觉属性（颜色、间距、布局）。始终说明具体在评什么。

### 前后对比模式

核心验证循环。每个交互都用：

```bash
# 1. BEFORE：捕获状态
browse snapshot
# 记录：存在哪些元素、文本、refs

# 2. ACT：执行交互
browse click @0-12

# 3. AFTER：捕获新状态
browse snapshot
# 对比：什么变了？出现/消失了什么？

# 4. ASSERT：根据对比发标记
# 若对话框出现：STEP_PASS|modal-open|dialog "Confirm" appeared at @0-20
# 若无变化：
browse screenshot --path .context/ui-test-screenshots/modal-open.png
# STEP_FAIL|modal-open|expected dialog to appear → snapshot unchanged|.context/ui-test-screenshots/modal-open.png
```

## 安装

```bash
which browse || npm install -g @browserbasehq/browse-cli
```

### 减少权限疲劳

本技能会跑很多 `browse` 命令（快照、点击、eval）。为避免逐条批准，将 `browse` 加入允许命令：

在项目级 `.claude/settings.json` 或用户级 `~/.claude/settings.json` 中**同时**加入两种模式：
```json
{
  "permissions": {
    "allow": [
      "Bash(browse:*)",
      "Bash(BROWSE_SESSION=*)"
    ]
  }
}
```

第一种覆盖普通 `browse`。第二种覆盖并行会话（`BROWSE_SESSION=signup browse open ...`）。两者都需要才能减少批准弹窗。

## 模式选择

| 目标 | 模式 | 命令 | 认证 |
|--------|------|---------|------|
| `localhost` / `127.0.0.1` | 本地 | `browse env local` | 不需要（默认可复现的隔离本地浏览器） |
| 已部署/预发站点 | 远程 | `browse env remote` | cookie-sync → `--context-id` |

**规则：若目标 URL 含 `localhost` 或 `127.0.0.1`，始终使用 `browse env local`。**

### 本地模式（localhost 默认）

```bash
browse env local
browse open http://localhost:3000
```

`browse env local` 默认使用干净隔离的本地浏览器，最适合可复现的 localhost QA。

仅在需要时使用本地变体：

- `browse env local --auto-connect` — 自动发现已有本地 Chrome，否则回退隔离。**仅当**测试明确需要已有本地登录/cookie/状态时使用。
- `browse env local <port|url>` — 附加到指定 CDP 目标（显式附加本地浏览器）。

### 远程模式（已部署站点，经 cookie-sync）

```bash
# 步骤 1：将本地 Chrome cookie 同步到 Browserbase
node .claude/skills/cookie-sync/scripts/cookie-sync.mjs --domains your-app.com
# 输出：Context ID: ctx_abc123

# 步骤 2：切换到远程模式
browse env remote
browse open https://staging.your-app.com --context-id ctx_abc123 --persist
browse snapshot
# ... 运行测试 ...
browse stop
```

Cookie-sync 标志：`--domains`、`--context`、`--stealth`、`--proxy "City,ST,US"`

## 工作流 A：Diff 驱动测试

### 阶段 1：分析 diff

```bash
git diff --name-only HEAD~1          # 或：git diff --name-only / git diff --name-only main...HEAD
git diff HEAD~1 -- <file>            # 读实际变更
```

对变更文件分类：

| 文件模式 | UI 影响 | 测什么 |
|-------------|-----------|--------------|
| `*.tsx`, `*.jsx`, `*.vue`, `*.svelte` | 组件 | 渲染、交互、状态、边界 |
| `pages/**`, `app/**`, `src/routes/**` | 路由/页面 | 导航、加载、内容、404 |
| `*.css`, `*.scss`, `*.module.css` | 样式 | 外观（截图）、响应式 |
| `*form*`, `*input*`, `*field*` | 表单 | 校验、提交、空输入、长输入、特殊字符 |
| `*modal*`, `*dialog*`, `*dropdown*` | 交互 | 开/关、Escape、焦点陷阱、取消 vs 确认 |
| `*nav*`, `*menu*`, `*header*` | 导航 | 链接、激活态、路由、键盘导航 |
| 仅非 UI 文件 | 无 | 跳过 — 报告「无需 UI 测试」 |

### 阶段 2：文件映射到 URL

检测框架：`cat package.json | grep -E '"(next|react|vue|nuxt|svelte|@sveltejs|angular|vite)"'`

| 框架 | 默认端口 | 文件 → URL 模式 |
|-----------|-------------|-----|
| Next.js App Router | 3000 | `app/dashboard/page.tsx` → `/dashboard` |
| Next.js Pages Router | 3000 | `pages/about.tsx` → `/about` |
| Vite | 5173 | 查路由配置 |
| Nuxt | 3000 | `pages/index.vue` → `/` |
| SvelteKit | 5173 | `src/routes/+page.svelte` → `/` |
| Angular | 4200 | 查路由模块 |

### 阶段 3：确保跑的是正确代码

测试前确认开发服务器提供的是 diff 中的代码 — 而非陈旧分支。

**若测 PR 或特定分支：**
```bash
git branch --show-current
git fetch origin <branch> && git checkout <branch>
yarn install  # 或 npm install / pnpm install
```

若开发服务器已在其它分支上运行，checkout 后需重启。

**查找运行中的开发服务器：**
```bash
for port in 3000 3001 5173 4200 8080 8000 5000; do
  s=$(curl -s -o /dev/null -w "%{http_code}" "http://localhost:$port" 2>/dev/null)
  if [ "$s" != "000" ]; then echo "Dev server on port $port (HTTP $s)"; fi
done
```

若未找到：请用户启动开发服务器。

**确认真的在渲染：**
`browse open` + `browse snapshot` 后，检查无障碍树是否含真实页面内容（导航、标题、可交互元素）— 而非仅错误遮罩或空 body。Next 开发服务器可能 HTTP 200 却显示全屏构建错误对话框。若快照为空或被错误对话框主导，构建有问题 — 先修构建再测。

### 阶段 4：生成测试计划

对每个变更区域，计划**快乐路径与对抗测试**：

```
Test Plan (based on git diff)
=============================
Changed: src/components/SignupForm.tsx (added email validation)

1. [happy] Valid email submits successfully
   URL: http://localhost:3000/signup
   Steps: fill valid email → submit → verify success message appears

2. [adversarial] Invalid email shows error
   Steps: fill "not-an-email" → submit → verify error message appears

3. [adversarial] Empty form submission
   Steps: click submit without filling anything → verify error, no crash

4. [adversarial] XSS in email field
   Steps: fill "<script>alert(1)</script>" → submit → verify sanitized/rejected

5. [adversarial] Rapid double-submit
   Steps: click submit twice quickly → verify no duplicate submission

6. [adversarial] Keyboard-only flow
   Steps: Tab to email → type → Tab to submit → Enter → verify success
```

### 阶段 5：执行测试

```bash
browse stop 2>/dev/null
mkdir -p .context/ui-test-screenshots
browse env local
```

每条测试遵循**前后模式**：

```bash
browse open http://localhost:3000/path
browse wait load
browse snapshot
browse click @0-ref
browse snapshot
# STEP_PASS|step-id|evidence  OR  STEP_FAIL|step-id|expected → actual
```

### 阶段 6：报告结果

```
## UI Test Results

### STEP_PASS|valid-email-submit|status "Thanks!" appeared at @0-42 after submit
...

### STEP_FAIL|double-submit|expected single submission → form submitted twice|.context/ui-test-screenshots/double-submit.png
...

---
**Summary: 4/6 passed, 2 failed**
...
```

结束时始终 `browse stop`。

### 阶段 7：生成 HTML 报告

在文本报告之后，生成独立 HTML 报告供评审在浏览器打开。报告将截图内联为 base64，单文件即可 — 无外部依赖。

**原因：** 文本报告适合对话，但评审（PM、设计、其他工程师）需要可打开、浏览、分享的视觉产物。内联截图让失败一目了然。

#### 如何生成

1. 读取 [references/report-template.html](references/report-template.html)
2. 用实际测试数据替换模板占位符：

| 占位符 | 值 |
|-------------|-------|
| `{{TITLE}}` | `<title>` 报告标题 |
| `{{TITLE_HTML}}` | 可见 `<h1>`；若有 PR URL，将 PR 引用包在 `<a>` 中 |
| `{{META}}` | 一行上下文：日期、应用 URL、用户、分支 |
| `{{TOTAL_TESTS}}` | STEP_PASS + STEP_FAIL 总数 |
| `{{AGENT_COUNT}}` | 运行的子智能体数 |
| `{{PASS_COUNT}}` | STEP_PASS 数 |
| `{{FAIL_COUNT}}` | STEP_FAIL 数 |
| `{{PASS_RATE}}` | 整数百分比 |
| `{{RATE_CLASS}}` | `good`（≥90%）、`warn`（70–89%）、`bad`（<70%） |
| `{{FAILURES_SECTION}}` | 失败测试卡片 HTML |
| `{{PASSES_SECTION}}` | 通过测试卡片 HTML |

3. 每条测试结果生成 `<details>` 卡片。失败测试**默认展开**：

（HTML 结构示例与英文模板一致，见原 `SKILL.md` 中 Phase 7 代码块。）

4. **将截图以 base64 嵌入**，使 HTML 自包含：

```bash
base64 -i .context/ui-test-screenshots/step-id.png | tr -d '\n'
# 用作：src="data:image/png;base64,<output>"
```

读取 STEP_FAIL 中引用的每个截图文件，base64 编码并嵌入对应卡片。STEP_PASS 仅在明确拍了图（如基线）时嵌入。

5. 将最终 HTML 写入 `.context/ui-test-report.html`（生成方式见原 `SKILL.md`）。

6. 告知用户：`Report saved to .context/ui-test-report.html`，并可提供打开方式。

**规则：**
- 失败区块在通过之前 — 评审先看坏的
- 失败卡片默认 `open`；通过默认折叠
- 每个 STEP_FAIL 卡片**必须**内嵌截图 — 若文件缺失在卡片中注明
- 若有建议修复，写入每个失败卡片
- 报告须离线可用 — 无 CDN、无外部资源
- HTML 控制在 5MB 以下 — 若截图过大则降质或跳过通过的基线截图

## 对抗性测试模式

对每个可交互元素应用。完整模式库见 [references/adversarial-patterns.md](references/adversarial-patterns.md)（表单、模态、导航、错误态、键盘无障碍）。

## 确定性检查

产生结构化数据，非主观判断。作为最强断言形式。

| 检查 | 能抓到什么 | 断言 |
|-------|----------------|-----------|
| axe-core | WCAG 违规 | `violations.length === 0` |
| 控制台错误 | 运行时异常、失败请求 | 错误数组为空 |
| 坏图 | 缺失/失败图片加载 | 无 `naturalWidth === 0` 的图片 |
| 表单标签 | 无无障碍标签的输入 | 每个 input `hasLabel: true` |

精确 `browse eval` 配方见 [references/browser-recipes.md](references/browser-recipes.md)。

## 工作流 B：探索式测试

无 diff、无计划 — 直接打开应用尽量搞坏。用户说「测我的应用」「找 bug」「QA 这个站」时用。

### 做法

1. **发现应用** — 读 `package.json` 检测框架，打开根 URL 并快照看有什么
2. **到处点** — 点导航、访问可达页面、记录存在什么
3. **对发现的内容测** — 每页应用下文对抗模式（表单、模态、导航、键盘、错误态）
4. **跑确定性检查** — 每页 axe、控制台、坏图、表单标签
5. **报告发现** — 用 STEP_PASS/STEP_FAIL，失败含复现步骤

不必系统化覆盖。像用户一样逛，但带着搞坏意图。智能体擅长这个 — 让它 roam。

### 探索式运行提示

- 从首页开始，再自然跟随导航
- 试 404（`/does-not-exist`）— 自定义还是默认？
- 找空状态（无数据页面）
- 在有效输入前先塞垃圾进表单
- 每页检查移动视口（375px）— 是否溢出？
- 应用有认证时先用 cookie-sync

## 工作流 C：并行测试

用命名 `browse` 会话（`BROWSE_SESSION=<name>`）并发跑独立测试组。每会话独立浏览器。本地与远程模式均可用。

在测多页面或多类别且希望墙钟时间更短时使用。

完整流程见 [references/parallel-testing.md](references/parallel-testing.md)：会话设置、智能体扇出、认证 cookie-sync、结果合并。

## 设计一致性

检查变更 UI 是否在视觉上与应用其余部分一致。做视觉或设计检查时读 [references/design-consistency.md](references/design-consistency.md)。

## 测试类别

| 类别 | 做法 | 断言类型 |
|----------|-----|---------------|
| 无障碍 | axe + 键盘导航 | 确定性（违规数） |
| 视觉质量 | 截图 + 启发式评估 | 视觉判断（最弱 — 写明具体评什么） |
| 响应式 | 视口扫 + 截图 | 视觉 + 确定性（溢出检查） |
| 控制台健康 | 控制台采集 eval | 确定性（错误数） |
| UX 启发式 | 快照 + Laws of UX + Nielsen | 结构化判断（引用具体启发式） |
| 错误态 | 导航到空/错误态 | 前后对比 |
| 数据展示 | 表格/仪表板快照 | 元素匹配（列数、格式） |
| 设计一致性 | 基线截图 + 变更页对比 | 视觉判断（写明属性） |
| 探索式 | 自由导航 + 对抗 | 前后对比 + 判断 |

按需加载参考：
- **对抗模式** — [references/adversarial-patterns.md](references/adversarial-patterns.md)
- **浏览器配方** — [references/browser-recipes.md](references/browser-recipes.md)
- **探索式** — [references/exploratory-testing.md](references/exploratory-testing.md)
- **UX 启发式** — [references/ux-heuristics.md](references/ux-heuristics.md)
- **设计系统** — [references/design-system.example.md](references/design-system.example.md)（用户可定制模板）
- **设计一致性** — [references/design-consistency.md](references/design-consistency.md)
- **并行测试** — [references/parallel-testing.md](references/parallel-testing.md)
- **报告模板** — [references/report-template.html](references/report-template.html)

需要看断言协议实战示例时读 [EXAMPLES.md](EXAMPLES.md)。

## 最佳实践

1. **对抗优先** — 尽量搞坏，不要只确认能用
2. **每条断言要证据** — 快照 ref、eval 结果或前后 diff
3. **每次交互前后对比** — 快照、动作、快照、比较
4. **每条失败截图** — STEP_FAIL 立即 `browse screenshot`，存 `.context/ui-test-screenshots/<step-id>.png`
5. **确定性检查优先** — axe、控制台、表单标签先于视觉判断
6. **localhost 先干净本地模式** — 优先 `browse env local`；仅当需要已有本地状态时用 `--auto-connect`
7. **结束务必 `browse stop`** — 并行时停止每个命名会话
8. **失败报告含复现** — 动作、预期、实际、截图路径、建议
9. **独立测试并行化** — 多页面/多类别在已部署站点上用工作流 C 与命名会话

## 故障排除

- **"No active page"**：`browse stop` 重试。僵尸：`pkill -f "browse.*daemon"`
- **开发服务器无响应**：`curl http://localhost:<port>` — 请用户启动
- **`browse eval` 含 `await` 失败**：改用 `.then()` — 不支持顶层 await
- **找不到元素 ref**：再 `browse snapshot` — 页面更新后 ref 会变
- **空白快照**：快照前 `browse wait load` 或 `browse wait selector ".expected"`
- **SPA 深链 404**：先到 `/` 再点进去
- **远程认证失败**：用 `--context <id>` 重跑 cookie-sync，试 `--stealth`
- **并行会话冲突**：每条 `browse` 用 `BROWSE_SESSION=<name>` — 否则进默认会话
- **会话停不掉**：`BROWSE_SESSION=<name> browse stop`。僵尸：`pkill -f "browse.*<name>.*daemon"`
