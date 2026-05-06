---
name: event-prospecting
description: |
  活动拓客技能。输入会议/活动讲者 URL，提取人员，按用户 ICP 过滤其公司，
  仅对 ICP 匹配公司的讲者做深度研究。输出以人为中心的 HTML 报告，每张卡片回答
  「AE 为什么要找这个人谈？」并附公开链接与一键 DM 开场。
  适用于：(1) 在某会议找线索 (2) 会前准备 (3) 研究活动讲者 (4) 从赞助/展商页构建目标列表
  (5) 抓取会议讲者并按 ICP 排序。触发词："find leads at {event}"、"research speakers at"、
  "prospect this conference"、"stripe sessions leads"、"event prospecting"、
  "scrape conference speakers"、"who should I meet at"。
license: MIT
compatibility: 需要 bb CLI（@browserbasehq/cli）与 BROWSERBASE_API_KEY；JS 较重的讲者页另需 browse CLI（@browserbasehq/browse-cli）。
allowed-tools: Bash Agent AskUserQuestion
metadata:
  author: browserbase
  version: "0.1.0"
---

# Event Prospecting（活动拓客）

会议 URL → 得到 AE 应联系的**人**的排序列表，每人附带「为何触达」理由。

**必需**：`BROWSERBASE_API_KEY`、已安装 `bb`（`@browserbasehq/cli`），以及讲者页多为 JS 时的 `browse`（`@browserbasehq/browse-cli`）。

**路径规则**：所有 Bash 使用**完整字面路径** — 不要用 `~` 或 `$HOME`。构造子智能体提示时将 `{SKILL_DIR}` 换为完整字面路径（例如 `/Users/jay/skills/skills/event-prospecting`）。

**输出目录**：`~/Desktop/{event_slug}_prospects_{YYYY-MM-DD-HHMM}/`。交付物为 `index.html`（按公司分组、按公司 ICP 排序），另有 `companies.html` 与可筛选的 `people.html`，以及冷外呼用的 `results.csv`。

**关键 — 工具限制（主智能体与所有子智能体）**：

- 所有搜索：`bb search`。**禁止** WebSearch。
- 所有页面提取：`node {SKILL_DIR}/scripts/extract_page.mjs "<url>"`（经 `bb fetch`，必要时回退 `bb browse`）。**禁止** 手搓 `bb fetch | sed`。**禁止** WebFetch。
- 研究输出：子智能体用 bash heredoc 写入 `{OUTPUT_DIR}/companies/{slug}.md` 或 `{OUTPUT_DIR}/people/{slug}.md`。**禁止** Write / `python3 -c`。格式见 `references/example-research.md`。
- 报告编译：`node {SKILL_DIR}/scripts/compile_report.mjs {OUTPUT_DIR} --open`。
- **子智能体仅允许 Bash。**
- **硬性调用上限**：ICP 初筛 = 每公司 1 次；深度研究 = 每公司 5 次；人员丰富 = 每人 4 次。详见 `references/workflow.md`。

**关键 — 反幻觉**：

- **禁止** 从字体/框架/设计推断 `product_description`、`industry` 或个人的 `role_reason`。
- **禁止** 让用户 ICP 泄漏进目标描述；不知则写 `Unknown`。
- `product_description` 必须来自 `extract_page.mjs`；否则 `Unknown — homepage content not accessible` 且 `icp_fit_score` 上限 3。
- 个人 `hook` 必须引用 `bb search` 的具体发现；近 6 个月无公开信号则回退到活动语境（如本场演讲标题）。

**关键 — 减少权限弹窗**：链式 heredoc **单次** Bash 批量写文件；搜索与 fetch 用 `&&` 链式批量执行。

## 流水线概览

严格按 0→9 步执行，勿跳过或重排。

0. **设置** — 输出目录 + 清理  
1. **加载画像** — 读 `profiles/{user_slug}.json`  
2. **侦察** — 识别活动平台  
3. **提取人员** — `people.jsonl`  
4. **按公司分组** — `seed_companies.txt`  
5. **ICP 初筛** — 公司级快评（每公司 1 次调用）  
6. **过滤** — `icp_fit_score >= --icp-threshold`  
7. **深度研究** — 仅对 ICP 匹配公司完整 Plan→Research→Synthesize  
8. **丰富讲者** — 询问用户：默认仅 ICP 匹配，或全部讲者  
9. **编译报告** — HTML + CSV，浏览器打开  

用户以 `/event-prospecting <URL>` 调用。从消息解析 `EVENT_URL`。默认：`DEPTH=deep`，`ICP_THRESHOLD=6`。`USER_SLUG` 在步骤 1 从本地 profile 自动解析 — 无内置默认画像。**不要**再请用户确认 URL。

---

## 步骤 0：输出目录

由用户给出的 URL 推导目录，勿硬编码活动名。

```bash
EVENT_SLUG=$(node -e 'const h = new URL(process.argv[1]).hostname.replace(/^www\./,""); console.log(h.split(".")[0])' "$EVENT_URL")
TIMESTAMP=$(date +%Y-%m-%d-%H%M)
OUTPUT_DIR=/Users/jay/Desktop/${EVENT_SLUG}_prospects_${TIMESTAMP}
mkdir -p "$OUTPUT_DIR/companies" "$OUTPUT_DIR/people"
```

使用完整字面 home 路径 — 勿用 `~`/`$HOME`。向所有子智能体传字面 `{OUTPUT_DIR}`。

## 步骤 1：加载用户画像

画像定义 ICP，供初筛与深度研究打分。从 `{SKILL_DIR}/profiles/{user_slug}.json` 加载（与 company-research 可互换）。`example.json` 仅为模板 — **勿使用**。

**勿在 `{SKILL_DIR}/profiles/` 外查找画像**。若需跨技能使用，由用户显式复制。

**解析顺序**：

1. 若调用含 `--user-company <slug>`，使用该 slug。  
2. 否则列出 `profiles/*.json` 排除 `example.json`；若仅一个，使用并告知用户；若多个，请用户（普通对话）选择。  
3. 若无画像，**明确失败**并指导复制 `profiles/example.json` 为 `profiles/<your_slug>.json` 并填写，或先跑 company-research 自动生成。

（英文 skill 中的 bash 块用于计数与 `cat` profile — 将 `{SKILL_DIR}` 换为字面路径后保持不变。）

画像提供：`company`、`product`、`icp_description`、`existing_customers`，需**原样**嵌入后续所有子智能体提示。

## 步骤 2：侦察

检测活动平台与提取策略，一条命令：

```bash
node {SKILL_DIR}/scripts/recon.mjs {EVENT_URL} {OUTPUT_DIR}
```

写入 `{OUTPUT_DIR}/recon.json`（`platform`、`strategy`、Next.js 时 `nextDataPaths`）。平台目录见 `references/event-platforms.md`。

## 步骤 3：提取人员

```bash
node {SKILL_DIR}/scripts/extract_event.mjs {OUTPUT_DIR} --user-company {USER_SLUG}
```

读 `recon.json`，调用平台提取器，写 `people.jsonl` 与 `seed_companies.txt`。`--user-company` 会剔除主办方自家员工与用户公司员工 — 非潜客。

检查行数；若 `people.jsonl` 空或远少于约 10 行，平台识别可能错误 — 见 `references/event-platforms.md` 调整。

## 步骤 4：按公司分组

`extract_event.mjs` 已输出 `seed_companies.txt`。本步为核对：`wc -l`；讲者数 × 0.4–0.6 为公司数的大致预期。

## 步骤 5：ICP 初筛

**快路径 — 每公司仅 1 次工具调用，无深度研究。** 对 `seed_companies.txt` 中所有公司按 ICP 打分，写薄 triage 桩到 `companies/{slug}.md`。`icp_fit_score >= --icp-threshold`（默认 6）进入步骤 7；其余保留为 triage 桩。

将 `seed_companies.txt` 拆成约每批 10 家公司，**单条消息**内并行 dispatch 多 Agent（每批一个，每消息最多 6 个）。提示来自 `references/workflow.md` →「ICP Triage」。**硬上限：每公司 1 次调用**（仅首页 `extract_page.mjs`），通过 `# bb call N/1` 注释模式强制执行。

（英文 skill 中 `node -e` 构建 `_seed_with_urls.txt` 与 `split -l 10` 生成 `_batch_triage_*` 的脚本保持不变 — 将占位路径换为字面 `OUTPUT_DIR`。）

批次完成后校验 `companies/*.md` 数量等于 `seed_companies.txt` 行数，删除 `_batch_triage_*`。

## 步骤 6：按 ICP 阈值过滤

读各 `companies/*.md` frontmatter，保留 `icp_fit_score >= 6`（或 `--icp-threshold`），slug 写入 `icp_fits.txt`（英文 skill 中 `for f in ... awk` 循环保持不变）。

若存活率 < 10%，阈值可能过高或 ICP 过窄 — 向用户警告。

## 步骤 7：深度研究

仅对 ICP 匹配公司做完整 Plan→Research→Synthesize。**硬上限：每公司 5 次调用**。子智能体**覆盖**已有 triage 桩为深度版（`triage_only: false`）。

将 `icp_fits.txt` 转为 `slug|website` 列表（从 frontmatter 读 `website`），`split -l 5` 得 `_batch_deep_*`。单条消息内每批 dispatch 一 Agent，提示来自 `references/workflow.md` →「Deep Research」，占位符替换同英文。

完成后 `grep -l "triage_only: false"` 数量应等于 `icp_fits.txt` 行数。

## 步骤 8：丰富讲者

每人：LinkedIn、近期动态（播客/博客/演讲/GitHub/X），写 `people/{slug}.md`。**硬上限：每人 4 次**，车道：

1. `bb search "{name} {company} linkedin"`（始终）  
2. `bb search "{name} podcast OR talk OR blog 2026"`（deep+）  
3. `bb search "{name} github"`（deeper）  
4. `bb search "{name} site:x.com OR site:twitter.com"`（deeper）  

Quick：跳过步骤 8。Deep：车道 1–2。Deeper：1–4。

### 8a — 询问丰富范围

计算 `ICP_FITS` 与 `TOTAL` 讲者数及 `LANES`（deep=2，deeper=4），用 `AskUserQuestion` 二选一：**默认「仅 ICP 匹配」**（推荐）或「全部讲者」。保存 `ENRICH_SCOPE=icp_fits|all`。若选全部且 `TOTAL × LANES > 600`，警告并再确认一次。

### 8b — 过滤与分批

按 `ENRICH_SCOPE` 构建 `_people_to_enrich.jsonl`（英文 skill 中 `if/else` + `node -e` 块保持不变）。`split -l 5` → `_batch_people_*`。单条消息每批 dispatch Agent，提示来自 `references/workflow.md` →「Person Enrichment」。

完成后 `people/*.md` 数量应等于 `_people_to_enrich.jsonl` 行数。

## 步骤 9：编译报告

```bash
node {SKILL_DIR}/scripts/compile_report.mjs {OUTPUT_DIR} --open
```

生成 `index.html`、`people.html`、`companies.html`、`results.csv`。在对话中给出摘要（总讲者、公司数、ICP 匹配数、丰富人数、公司分数分布、报告路径），并展示按公司 ICP 排序的**前 5 人** markdown 表。可提议调整 `--icp-threshold` 并重跑步骤 6–9，或将 CSV 导入 CRM。
