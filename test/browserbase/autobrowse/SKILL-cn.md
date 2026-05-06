---
name: autobrowse
description: 通过自动研究循环实现自改进浏览器自动化。迭代执行浏览任务、阅读轨迹并改进导航技能（strategy.md）直至稳定通过。支持用子智能体跨多任务并行运行。适用于为特定网站任务构建或改进浏览器自动化技能。
license: See LICENSE.txt
compatibility: "需要 Node.js 18+、browse CLI 与 ANTHROPIC_API_KEY。在 autobrowse 应用目录下运行。"
allowed-tools: Bash Read Write Edit Glob Grep Agent
metadata:
  author: browserbase
  homepage: https://github.com/browserbase/skills
---

# AutoBrowse — 自改进浏览器技能

通过迭代实验构建可靠的浏览器自动化技能。内层智能体浏览站点（`evaluate.ts`）；你作为外层智能体阅读过程并改进说明（`strategy.md`）。重复直至稳定通过。

## 入口

调用灵活 — 显式标志与自然语言均可：

```
/autobrowse --task google-flights
/autobrowse --task google-flights --iterations 10 --env remote
/autobrowse --tasks google-flights,amazon-add-to-cart
/autobrowse --all

# 也可自由解析：
/autobrowse https://flights.google.com/
/autobrowse book a flight on delta.com
/autobrowse fix the existing google-flights skill
```

当用户给出 URL 或自由指令而非 `--task <name>` 时：

- 若 `${WORKSPACE}/tasks/` 中有明显匹配的已有任务，使用它。
- 否则选短 kebab-case 名，从 `${CLAUDE_SKILL_DIR}/references/example-task.md` 创建 `${WORKSPACE}/tasks/<name>/task.md`，按用户描述填写 URL/目标，并一行告知所选名称。

---

## 如何运行

### 步骤 1 — 解析参数并定位

检查传入内容：

- `--task <name>` → 单任务
- `--tasks a,b,c` 或 `--all` → 多任务（spawn 子智能体）
- `--iterations N` → evaluate→改进 循环次数（默认 5）
- `--env local|remote` → 浏览器环境（默认 local；受 bot 保护站点用 remote）

若用户传的是自由文本，先映射到上述模式再继续。

### 步骤 2 — 设置工作区

所有训练产物（任务定义、strategy 迭代、轨迹、报告）放在**当前工作目录**下的工作区 — **不要**放在 `~/.claude/skills/`。避免内层智能体写入 Claude 主目录与权限问题。

默认工作区：`${CWD}/autobrowse/`

```bash
mkdir -p ./autobrowse/tasks ./autobrowse/traces ./autobrowse/reports
```

若 `./autobrowse/tasks/<task>/task.md` 尚不存在，则脚手架：

```bash
mkdir -p ./autobrowse/tasks/<task>
cp ${CLAUDE_SKILL_DIR}/references/example-task.md ./autobrowse/tasks/<task>/task.md
# 编辑 task.md：URL、输入、步骤、期望 JSON 输出
```

`${CLAUDE_SKILL_DIR}` 下技能源码只读 — 训练期间仅写入 CWD 的 `./autobrowse/`。毕业（最后一步）将单个文件写入 `~/.claude/skills/<task>/SKILL.md`。

列出任务：

```bash
ls ./autobrowse/tasks/
```

### 步骤 3 — 多任务：并行 spawn 子智能体

多任务时用 Agent 工具**同时**为每个任务 spawn 一个子智能体。每个子智能体收到自包含提示，为其任务跑完整 autobrowse 循环：

> 「你在为任务 `<name>` 运行 autobrowse 技能。工作区：`<workspace 绝对路径>`。跑 `<N>` 次迭代：evaluate → 读轨迹 → 改进 strategy.md → 重复。使用 `--env <env>`。每次调用 evaluate.mjs 都传 `--workspace <workspace>`。严格遵循 autobrowse 循环说明。
>
> 毕业时，将技能安装到 `~/.claude/skills/<task-name>/SKILL.md`，带正确 agentskills frontmatter（name + description）。不要只复制 strategy.md — 写自包含技能。
>
> 最后输出结构化摘要：任务名、最终运行通过/失败、累计总成本、完成迭代数、每迭代表（迭代号、轮次、成本、状态、检验假设）、2–3 条关键学习。」

并行 spawn 所有子智能体，全部完成后收集摘要并写会话报告。

**单任务**跳过本步，直接跑下方循环。

---

## 循环（每个任务执行）

### 迭代开始

确认 `./autobrowse/tasks/<task>/task.md` 存在（否则从模板脚手架 — 见步骤 2）。首次运行时 harness 会自动创建空 `strategy.md`。

### 要求

- 环境中需有 `ANTHROPIC_API_KEY`（或 CWD 的 `.env` — `evaluate.mjs` 会自动加载）。缺失则 harness 明确报错退出。

### 运行内层智能体

```bash
node ${CLAUDE_SKILL_DIR}/scripts/evaluate.mjs --task <task-name> --workspace ./autobrowse
# 受 bot 保护站点：
node ${CLAUDE_SKILL_DIR}/scripts/evaluate.mjs --task <task-name> --workspace ./autobrowse --env remote
```

会运行浏览器会话并将完整轨迹写入 `./autobrowse/traces/<task>/latest/`。

### 阅读轨迹

```bash
cat ./autobrowse/traces/<task-name>/latest/summary.md
```

摘要含时长、成本、轮次、决策日志与最终 JSON 输出。

若失败或卡住，深入：

- 读 `./autobrowse/traces/<task-name>/latest/trace.json` — 搜索失败轮次  
- 用 Read 工具读失败点附近截图  

### 形成一个假设

定位确切出错轮次。哪条**单一**启发式能避免？

示例：

- 「点击下拉后等 1s — 选项动画结束才可点」
- 「直接导航到 `/pay-invoice/` — 完全跳过落地页」
- 「用 `browse fill #field_3 value` 而非 `browse type` — 该字段聚焦会清空」
- 「第 8 轮出现 spinner — snapshot 前加 `browse wait timeout 2000`」

### 更新 strategy.md

编辑 `./autobrowse/tasks/<task-name>/strategy.md`。保留有效部分；修复具体失败；增加可执行启发式。

好的 strategy 含：

- **快路径**：直接 URL 或跳过探索的捷径  
- **分步工作流**：精确顺序与时机说明  
- **站点知识**：选择器 ID、字段名、成功标志  
- **失败恢复**：X 出错时怎么办  

### 评判结果

读新摘要。是否通过？是否有清晰进展？

- **通过或有进展** → 保留，进入下一轮  
- **无进展或回退** → 将 strategy.md 恢复上一版，换假设  

### 全部迭代后 — 就绪则发布

若任务在**最近 3 次中 ≥2 次通过**，或**已达最大迭代**，则安装为 Claude Code 技能。**不要只复制 strategy.md** — 技能须自包含，对从未见过本仓库的人有用。若在最大迭代时仍未干净通过，注明已知失败点但仍记录所学。

写入 `~/.claude/skills/<task-name>/SKILL.md`：

```bash
mkdir -p ~/.claude/skills/<task-name>
```

`SKILL.md` 结构（与英文 skill 模板一致）：frontmatter、`# 标题`、`## 目的`、`## 何时使用`、`## Browse CLI 参考`（含 `browse stop`、`browse env remote`、`browse newpage` 等远程注意）、`## 工作流` 分步、`## 站点坑`、`## 失败恢复`、`## 期望输出` JSON schema。

**切勿在 SKILL.md 中使用 `--session <name>`。** 命名会话是并行跑变通，会污染技能；技能须在默认会话下独立工作。

写入后确认：

```bash
ls ~/.claude/skills/<task-name>/SKILL.md
```

技能在 Claude Code 中可作为 `/<task-name>` 使用。

---

## 最终报告（多任务模式）

所有子智能体完成后，打印 markdown 表：

| Task | Iterations | Final Status | Graduated | Cost |
|------|-----------|--------------|-----------|------|
| google-flights | 5 | ✅ pass | yes | $0.42 |

并将持久会话报告写入 `./autobrowse/reports/YYYY-MM-DD-HH-MM-<tasks>.md`（格式与英文 `SKILL.md` 中「AutoBrowse Session Report」模板一致：日期、任务、环境、总成本、结果表、每任务学习、迭代日志表）。

---

## 规则

- **只编辑 `strategy.md`** — 勿动 `task.md`（除非从模板创建）或 `evaluate.mjs`  
- **留在工作区** — 训练写入仅 `./autobrowse/`，勿写 `~/.claude/skills/autobrowse/`。技能源码只读。  
- **每迭代一个假设** — 一次只测一项变更  
- **在成功之上构建** — 保留有效部分并扩展  
- **相信轨迹** — 内层智能体展示其所见所为  
- **毕业写入 `~/.claude/skills/`** — 那里仅写最终 `SKILL.md`  
