---
name: company-research
description: |
  公司发现与深度研究技能。研究用户公司产品与 ICP，用 Browserbase Search API 发现可销售目标公司，
  以 Plan→Research→Synthesize 模式深度研究每家并打分 ICP 匹配度 — 汇总为打分研究报告与 CSV。
  支持 quick/deep/deeper 深度模式以平衡规模与情报密度。
  适用于：(1) 找可销售公司 (2) 研究潜在客户 (3) 发现符合 ICP 的公司 (4) 构建目标公司列表
  (5) 对线索做市场研究。触发词："find companies to sell to"、"company research"、"find prospects"、
  "ICP research"、"target companies"、"who should we sell to"、"market research"、"lead research"、"prospect list"。
license: MIT
compatibility: 需要 bb CLI（@browserbasehq/cli）与环境变量 BROWSERBASE_API_KEY
allowed-tools: Bash Agent
metadata:
  author: browserbase
  version: "1.1.0"
---

# Company Research

发现并向深度研究「可销售对象」公司。使用 Browserbase Search API 做发现，Plan→Research→Synthesize 做丰富 — 输出打分研究报告与 CSV。

**必需**：环境变量 `BROWSERBASE_API_KEY` 与已安装 `bb` CLI。

**首次运行**：会提示批准 `bb fetch`、`bb search`、`cat`、`mkdir`、`sed` 等。请选择 **"Yes, and don't ask again for: bb fetch:\*"**（或等价项）以便本会话自动批准。若要永久批准，在 `~/.claude/settings.json` 的 `permissions.allow` 中加入：

```json
"Bash(bb:*)", "Bash(bunx:*)", "Bash(bun:*)", "Bash(node:*)",
"Bash(cat:*)", "Bash(mkdir:*)", "Bash(sed:*)", "Bash(head:*)", "Bash(tr:*)", "Bash(rm:*)"
```

**路径规则**：所有 Bash 命令使用**完整字面路径** — 不要用 `~` 或 `$HOME`（会触发「shell expansion」批准）。解析一次主目录后在各处使用字面路径。构造子智能体提示时，将 `{SKILL_DIR}` 替换为完整字面路径。

**输出目录**：所有研究输出到 `~/Desktop/{company_slug}_research_{YYYY-MM-DD}/`。内含每家受研公司一个 `.md` 文件及最终 `.csv`。用户可在桌面同时获得打分表格与完整研究文件。

**关键 — 工具限制（主智能体与所有子智能体）**：

- 所有网页搜索：用 `bb search`。**禁止** WebSearch。
- 所有页面内容提取：`node {SKILL_DIR}/scripts/extract_page.mjs "<url>"`。该脚本经 `bb fetch` 抓取，解析标题 + meta + 可见正文，JS 渲染或超过 1MB 时自动回退 `bb browse`。**禁止** 手搓 `bb fetch | sed` 管道 — 会静默丢掉 meta 且无法处理 JSON 封装。**禁止** WebFetch。
- 所有研究输出：子智能体用 bash heredoc 向 `{OUTPUT_DIR}/{company-slug}.md` **每公司写一个 markdown**。**禁止** Write 工具或 `python3 -c`。格式见 `references/example-research.md`。
- 报告 + CSV 编译：`node {SKILL_DIR}/scripts/compile_report.mjs {OUTPUT_DIR} --open` — 一步生成 HTML 与 CSV 并浏览器打开总览。
- URL 去重：发现后用 `node {SKILL_DIR}/scripts/list_urls.mjs /tmp`。
- **子智能体只能使用 Bash 工具。不允许其它工具。**
- **主智能体禁止读取原始发现 JSON 批量文件。** 去重用 `list_urls.mjs`。

**关键 — 反幻觉规则（主智能体与所有子智能体）**：

- **禁止** 从字体、框架（Framer/Next.js/React）、设计系统或排版推断 `product_description`、`industry` 或 `target_audience`。这些与卖什么无关。
- **禁止** 让用户自身 ICP 泄漏进目标描述。若不知道目标做什么，写 `Unknown` — 不要把目标硬套进 ICP。
- `product_description` **必须**引用或转述 `extract_page.mjs` 输出中的具体短语（TITLE、META_DESCRIPTION、OG_DESCRIPTION、HEADINGS 或 BODY）。若这些字段都没有可识别产品陈述，写 `Unknown — homepage content not accessible`。
- 若 `product_description` 为 `Unknown`，将 `icp_fit_score` 上限设为 3，且 `icp_fit_reasoning` 为 `Insufficient evidence — homepage returned no readable content`。

**关键 — 尽量减少权限弹窗**：

- 子智能体**必须**用**链式 heredoc 的单次 Bash 调用**批量写入所有文件。一次 Bash = 一次权限提示。
- 用 `&&` 链式批量所有搜索与所有 fetch。

## 流水线概览

严格按以下 5 步顺序执行，勿跳过或重排。

1. **公司研究** — 深入理解用户公司、产品及销售对象  
2. **深度模式选择** — 按目标数量选研究深度  
3. **发现** — 用多样化查询找目标公司  
4. **深度研究与打分** — 研究各公司并打 ICP 分  
5. **报告与 CSV** — 展示结果并编译打分 CSV  

---

## 步骤 0：设置输出目录

开始前在用户桌面创建输出目录：

```bash
OUTPUT_DIR=~/Desktop/{company_slug}_research_{YYYY-MM-DD}
mkdir -p "$OUTPUT_DIR"
```

将 `{company_slug}` 换为用户公司名（小写、连字符），`{YYYY-MM-DD}` 为当天日期。向所有子智能体提示传入 `{OUTPUT_DIR}` 的**完整字面路径**（不要用 `~`）。

清理先前运行的发现批量文件：

```bash
rm -f /tmp/company_discovery_batch_*.json
```

## 步骤 1：深度公司研究

这是最关键一步；下游质量取决于对用户公司的理解。

1. 询问用户公司名称或 URL  

2. **检查是否已有画像**：  
   - 列出 `{SKILL_DIR}/profiles/`（忽略 `example.json`）  
   - 若有匹配画像 → 加载并向用户展示：「我有你在 {researched_at} 的画像，仍准确吗？」若 yes → 跳到步骤 2。  
   - 若无 → 继续下方深度研究。  

3. **对用户公司做完整深度研究**（Plan→Research→Synthesize）。子问题模板与方法论见 `references/research-patterns.md`。  

   **关键研究步骤**：  
   - 搜索：`bb search "{company name}" --num-results 10`  
   - 抓取首页：`node {SKILL_DIR}/scripts/extract_page.mjs "{company website}"`  
   - **通过 sitemap 发现站内页**（不要硬编码 `/about` 等路径）：  
     1. `bb fetch --allow-redirects "{company website}/sitemap.xml"` — sitemap 小，原始 fetch 可接受  
     2. 扫描 URL 关键词：`customer`、`case-stud`、`pricing`、`about`、`use-case`、`industry`、`solution`  
     3. 可选：抓取 `/llms.txt`  
     4. 选 3–5 个最相关 URL，用 `extract_page.mjs` 提取（**不要**原始 `bb fetch`）  
   - 搜索外部上下文与竞品  
   - 按置信度积累发现  

   **综合为画像**：公司、产品、现有客户、竞品、用例。**不要**包含 ICP 或子垂直 — 那些按次决策。  

4. 向用户展示画像待确认。确认前勿继续。  

5. **保存已确认画像** 到 `{SKILL_DIR}/profiles/{company-slug}.json`  

6. **用 `AskUserQuestion` 勾选澄清**：  
   - 「 targeting 哪些细分？」选项来自公司研究  
   - 「公司阶段？」— 初创、中端市场、企业、全部  
   - 「多少家公司 / 深度？」— Quick（约 100）、Deep（约 50）、Deeper（约 25）  
   - **仅此一次**用户交互。之后静默执行直至结果就绪。  

## 步骤 2：深度模式

| 模式 | 每公司研究量 | 适合 |
|------|---------------------|----------|
| `quick` | 首页 + 1–2 次搜索 | 约 100 家，广扫 |
| `deep` | 2–3 子问题，5–8 次工具调用 | 约 50 家 |
| `deeper` | 4–5 子问题，10–15 次工具调用 | 约 25 家，完整情报 |

## 步骤 3：发现

**公式**：`ceil(请求公司数 / 35)` 个搜索查询。多发现约 2–3 倍，因过滤常掉 50–70%。

查询模式示例：

- 行业 + 阶段 + 地理（「fintech startups series A Bay Area」）  
- 技术栈 + 用例（「companies using Selenium for web scraping」）  
- 竞品邻近（「alternatives to {ICP 中已知公司}」）  
- 采购人 + 痛点（「engineering teams struggling with browser automation」）  

**流程**：

1. **一次**启动所有发现子智能体（每条消息最多约 6 个）。每个在**单次** Bash 中跑查询：  
   ```bash
   bb search "{query}" --num-results 25 --output /tmp/company_discovery_batch_{N}.json
   ```  
2. 全部波次完成后去重：`node {SKILL_DIR}/scripts/list_urls.mjs /tmp`  
3. **过滤 URL 列表** — 移除：博客/新闻（globenewswire、techcrunch 等）、目录/聚合（tracxn、crunchbase、g2）、用户画像中的竞品与现有客户。仅保留公司首页。  

子智能体提示与波次管理见 `references/workflow.md`。

## 步骤 4：深度研究与打分

并行启动子智能体研究公司。丰富子智能体提示模板见 `references/workflow.md`；完整方法论见 `references/research-patterns.md`。

**流程**：

1. 将过滤后 URL 按子智能体分组（quick 约 10、deep 约 5、deeper 约 2–3）  
2. **一次**启动所有丰富子智能体（每条消息最多约 6 个）  
3. 每个子智能体**仅用 Bash** — 每家公司：  
   - **Phase A — Plan**（quick 跳过）：按 ICP 与丰富字段拆 2–5 子问题  
   - **Phase B — Research Loop**：搜索与抓取，遵守步数预算（quick 2–3、deep 5–8、deeper 10–15）  
   - **Phase C — Synthesize**：ICP 匹配 1–10 分附证据；从发现填丰富字段  
4. 子智能体用**单次**链式 heredoc Bash 将所有 markdown 写入 `{OUTPUT_DIR}/`  
5. 全部子智能体完成后进入步骤 5  

**关键**：每个子智能体提示中**逐字包含**已确认 ICP 描述。向每个子智能体传入完整字面 `{OUTPUT_DIR}`。

## 步骤 5：报告与 CSV

1. **生成 HTML + CSV**（自动浏览器打开总览）：  
   ```bash
   node {SKILL_DIR}/scripts/compile_report.mjs {OUTPUT_DIR} --open
   ```  
   生成：`index.html`、各公司 `companies/*.html`、`results.csv`。  

2. **在对话中给摘要**（英文 skill 中的 markdown 模板：总数、深度模式、分数分布、报告路径）。  

3. 展示按 ICP 分排序的**头部公司**表格。  

4. 对前 3–5 家给简短研究摘要 — 关键发现、匹配原因、切入角度。  

可提议对特定公司深挖、调整打分标准或用不同查询重跑发现。
