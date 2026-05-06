---
name: openclaw-qa-testing
description: 运行、观察、调试、扩展或说明 OpenClaw 的 qa-lab 与 qa-channel 场景、产物与在线 lane。
---

# OpenClaw QA 测试

本技能用于 `qa-lab` / `qa-channel` 工作。仅限仓库内 QA。

## 先读这些

- `docs/concepts/qa-e2e-automation.md`
- `docs/help/testing.md`
- `docs/channels/qa-channel.md`
- `qa/README.md`
- `qa/scenarios/index.md`
- `extensions/qa-lab/src/suite.ts`
- `extensions/qa-lab/src/character-eval.ts`

## 模型策略

- 在线 OpenAI lane：`openai/gpt-5.4`
- Fast 模式：开启
- 不要使用：
  - `openai/gpt-5.4-pro`
  - `openai/gpt-5.4-mini`
- 仅当用户明确要求时才改模型策略。

## 默认工作流

1. 阅读场景包与当前套件实现。
2. 选择 lane：
   - mock/dev：`mock-openai`
   - 真实校验：`live-frontier`
3. 在线 OpenAI 使用：

```bash
OPENCLAW_LIVE_OPENAI_KEY="${OPENAI_API_KEY}" \
pnpm openclaw qa suite \
  --provider-mode live-frontier \
  --model openai/gpt-5.4 \
  --alt-model openai/gpt-5.4 \
  --output-dir .artifacts/qa-e2e/run-all-live-frontier-<tag>
```

4. 观察输出：
   - 摘要：`.artifacts/qa-e2e/run-all-live-frontier-<tag>/qa-suite-summary.json`
   - 报告：`.artifacts/qa-e2e/run-all-live-frontier-<tag>/qa-suite-report.md`
5. 若用户要看在线 UI，查找当前 `openclaw-qa` 监听端口并告知 `http://127.0.0.1:<port>`。
6. 若某场景失败，修复产品或 harness 根因后重跑完整 lane。

## OTEL 冒烟

本地 QA-lab OpenTelemetry 校验：

```bash
pnpm qa:otel:smoke
```

会启动本地 OTLP/HTTP trace 接收端，通过 qa-channel 跑 `otel-trace-smoke` 场景，解码发出的 protobuf span，并校验导出 trace 名称与隐私契约。不需要 Opik、Langfuse 或外部 collector 凭证。

## Matrix 在线 profile

`pnpm openclaw qa matrix` 默认完整 `all` profile。为更快 CI/发布证明可显式指定 profile：

```bash
OPENCLAW_QA_MATRIX_NO_REPLY_WINDOW_MS=3000 \
pnpm openclaw qa matrix --profile fast --fail-fast
```

- `fast`：发布关键传输契约，不含生成图像与深度 E2EE 恢复清单。
- `transport`、`media`、`e2ee-smoke`、`e2ee-deep`、`e2ee-cli`：分片的完整 Matrix 覆盖。
- `QA-Lab - All Lanes` 在定时跑上使用显式 `fast` Matrix。手动 dispatch 默认仍为 `matrix_profile=all`，并始终对该完整 Matrix 选择分片。

## QA 凭证与 1Password

- 本仓库中通过 `op` 查 QA 密钥时仅在 `tmux` 内使用。
- `tmux` 内快速鉴权检查：

```bash
op account list
```

- 直接 Telegram npm 在线测试密钥当前在 1Password 条目：
  - vault：`OpenClaw`
  - item：`Telegram E2E`
- 该条目优先查找：
  - `OPENCLAW_QA_TELEGRAM_DRIVER_BOT_TOKEN`
  - `OPENCLAW_QA_TELEGRAM_SUT_BOT_TOKEN`
  - `OPENCLAW_QA_PROVIDER_MODE`
  - `OPENCLAW_NPM_TELEGRAM_PACKAGE_SPEC`
- Convex QA 密钥当前在 1Password 条目：
  - vault：`OpenClaw`
  - item：`OPENCLAW_QA_CONVEX_SITE_URL`
  - item：`OPENCLAW_QA_CONVEX_SECRET_MAINTAINER`
  - item：`OPENCLAW_QA_CONVEX_SECRET_CI`
- QA 凭证工作中见过的其他相关笔记/登录项：
  - vault：`Private`
  - items：`OPENCLAW QA`、`Convex`、`Telegram`
- 若所需值不在上述笔记中：
  - 不要猜测
  - 向维护者/运营索要当前值或当前 1Password item 名
  - 直接跑 Telegram 时，`OPENCLAW_QA_TELEGRAM_GROUP_ID` 可能与 `Telegram E2E` 分开存放
  - Convex 跑时，租用的 Telegram 凭证应同时提供 Telegram 群组 id 与 bot token；不要单独要求 `OPENCLAW_QA_TELEGRAM_GROUP_ID`
  - Convex 跑时优先 `OpenClaw/OPENCLAW_QA_CONVEX_SITE_URL`；若过期或不清，跑之前先问清活跃 pool URL
- 有直接 Telegram 环境变量时，npm Telegram Docker lane 优先：

```bash
OPENCLAW_QA_TELEGRAM_GROUP_ID="..." \
OPENCLAW_QA_TELEGRAM_DRIVER_BOT_TOKEN="..." \
OPENCLAW_QA_TELEGRAM_SUT_BOT_TOKEN="..." \
OPENCLAW_QA_PROVIDER_MODE="mock-openai" \
OPENCLAW_NPM_TELEGRAM_PACKAGE_SPEC="openclaw@beta" \
pnpm test:docker:npm-telegram-live
```

- 目标是稳定共享 QA 基础设施时优先 Convex 模式：
  - 凭证轮询租用
  - 更薄的通道专用 setup wrapper
  - 围绕池化凭证的 CLI/管理流程
- 在线 npm Telegram Docker lane 注意：
  - `scripts/e2e/npm-telegram-live-runner.ts` 读取 `OPENCLAW_NPM_TELEGRAM_PROVIDER_MODE`
  - 不要假定 wrapper 会消费 `OPENCLAW_QA_PROVIDER_MODE`
  - 若 1Password 笔记只给 `OPENCLAW_QA_PROVIDER_MODE`，跑 Docker lane 前要显式映射到 `OPENCLAW_NPM_TELEGRAM_PROVIDER_MODE`
- 已验证形态：
  - Convex 模式可在无直接 Telegram 环境变量时通过真实 Docker lane
  - 租用的 Telegram 载荷将群组 id 与 driver/SUT token 绑定
  - 真实跑通 `pnpm test:docker:npm-telegram-live` 曾使用：
    - `OPENCLAW_QA_CREDENTIAL_SOURCE=convex`
    - `OPENCLAW_QA_CREDENTIAL_ROLE=maintainer`
    - `OPENCLAW_QA_CONVEX_SITE_URL`
    - `OPENCLAW_QA_CONVEX_SECRET_MAINTAINER`
    - `OPENCLAW_NPM_TELEGRAM_PROVIDER_MODE=mock-openai`
- 若本地缺直接 Telegram 环境且 `op signin` 受阻，优先 dispatch 手动 GitHub lane，因 `qa-live-shared` 环境已有 Convex CI 凭证：

```bash
gh workflow run "NPM Telegram Beta E2E" --repo openclaw/openclaw --ref main \
  -f package_spec=openclaw@YYYY.M.D-beta.N \
  -f package_label=openclaw@YYYY.M.D-beta.N \
  -f provider_mode=mock-openai
```

- 从 dispatch URL 轮询精确 run id。`gh run view --json artifacts` 不支持；用下列方式列 artifacts：

```bash
gh api repos/openclaw/openclaw/actions/runs/<run-id>/artifacts
```

## WhatsApp 在线凭证

在设置或替换 Convex `kind=whatsapp` 凭证时使用。

- 将 WhatsApp QA 凭证视为运营持有的在线账号，非生成 fixture。
- 使用两个专用、支持 WhatsApp 的测试号：一个 driver、一个 SUT。共享池中勿用个人号或个人 OpenClaw WhatsApp 账号。
- 每个账号在 WhatsApp 或 WhatsApp Business 中手动注册与关联，Web 认证仅存放在仓库外的隔离本地 auth 目录。
- 群组覆盖：创建专用测试群，包含两个 QA 账号，并将其 JID 存为 `groupJid`；否则默认应跳过提及门控场景，仅在显式请求时失败。
- 将两个 Baileys auth 目录打包为 base64 `.tgz` 载荷字段，并新增活跃 Convex 凭证行。优先新增行并禁用陈旧/坏行，而非原地覆盖凭证。
- 预期载荷字段：`driverPhoneE164`、`sutPhoneE164`、`driverAuthArchiveBase64`、`sutAuthArchiveBase64`，以及可选 `groupJid`。
- 凭证材料勿进仓库、日志、PR 或截图。除非运营明确要求本地调试，否则脱敏手机号。
- 用 `pnpm openclaw qa whatsapp --credential-source convex --credential-role maintainer --provider-mode mock-openai` 验证，并保留产物路径与脱敏的通过/失败摘要。
- 若 WhatsApp 过期或使已关联 Web 会话失效，在本地重新关联、打包新 auth 存档、新增 Convex 行，再禁用旧行。

## Character evals

用 `qa character-eval` 在多个在线模型间做风格/人设/气质检查。

```bash
pnpm openclaw qa character-eval \
  --model openai/gpt-5.4,thinking=xhigh \
  --model openai/gpt-5.2,thinking=xhigh \
  --model openai/gpt-5,thinking=xhigh \
  --model anthropic/claude-opus-4-6,thinking=high \
  --model anthropic/claude-sonnet-4-6,thinking=high \
  --model zai/glm-5.1,thinking=high \
  --model moonshot/kimi-k2.5,thinking=high \
  --model google/gemini-3.1-pro-preview,thinking=high \
  --judge-model openai/gpt-5.4,thinking=xhigh,fast \
  --judge-model anthropic/claude-opus-4-6,thinking=high \
  --concurrency 16 \
  --judge-concurrency 16 \
  --output-dir .artifacts/qa-e2e/character-eval-<tag>
```

- 跑本地 QA gateway 子进程，非 Docker。
- `--model` 与 `--judge-model` 首选语法：`provider/model,thinking=<level>[,fast|,no-fast|,fast=<bool>]`。
- 勿用单独的 `--model-thinking` 加新示例；该 flag 仅作遗留兼容。
- 未传 `--model` 时默认候选：`openai/gpt-5.4`、`openai/gpt-5.2`、`openai/gpt-5`、`anthropic/claude-opus-4-6`、`anthropic/claude-sonnet-4-6`、`zai/glm-5.1`、`moonshot/kimi-k2.5`、`google/gemini-3.1-pro-preview`。
- 候选 thinking 默认 `high`，支持时 OpenAI 为 `xhigh`。优先行内 `--model provider/model,thinking=<level>`；`--thinking <level>` 与 `--model-thinking <provider/model=level>` 仍为兼容垫片。
- OpenAI 候选 ref 默认 fast 模式以在支持处使用优先处理。单模型用行内 `,fast`、`,no-fast` 或 `,fast=false`；`--fast` 仅用于强制所有候选 fast。
- Judge 默认 `openai/gpt-5.4,thinking=xhigh,fast` 与 `anthropic/claude-opus-4-6,thinking=high`。
- 报告含 judge 排序、运行统计、耗时与完整 transcript；勿含原始 judge 回复。耗时为基准上下文，非评分信号。
- 候选与 judge 并发默认 16。本地 gateway 或 provider 限制更紧时用 `--concurrency <n>` 与 `--judge-concurrency <n>` 覆盖。
- 场景源应保持在 `qa/scenarios/` 下由 markdown 驱动。
- 独立人设 eval：在场景流里把人设写进 `SOUL.md` 并清空 `IDENTITY.md`。仅当有意测试 OpenClaw 常规身份如何与人设叠加时用 `SOUL.md + IDENTITY.md`。
- 提示保持自然、任务形态。候选模型应通过 `SOUL.md` 接收人设，再接收正常用户轮次（聊天、工作区帮助、小文件任务等）；勿问「你会如何反应？」或告知模型在 eval 中。
- 至少包含一项真实任务（如创建或编辑微小工作区产物），使 transcript 在正常工具使用下体现人设，而非纯角色扮演。

## Codex CLI 模型 lane

当 QA 需要把 Codex 作为模型后端时，使用形如 `codex-cli/<codex-model>` 的模型引用。

示例：

```bash
pnpm openclaw qa suite \
  --provider-mode live-frontier \
  --model codex-cli/<codex-model> \
  --alt-model codex-cli/<codex-model> \
  --scenario <scenario-id> \
  --output-dir .artifacts/qa-e2e/codex-<tag>
```

```bash
pnpm openclaw qa manual \
  --model codex-cli/<codex-model> \
  --message "Reply exactly: CODEX_OK"
```

- 具体 Codex 模型名视为用户/配置输入；勿在源码、文档示例或场景中硬编码。
- 在线 QA 保留 `CODEX_HOME` 以使 Codex CLI 认证/配置可用，同时沙箱化 `HOME` 与 `OPENCLAW_HOME`。
- Mock QA 应清除 `CODEX_HOME`。
- 若 Codex 每轮都返回回退/认证文案，先查 `CODEX_HOME`、`~/.profile` 与 gateway 子日志，再改场景断言。
- 模型对比时把 `codex-cli/<codex-model>` 作为 `qa character-eval` 的另一候选；报告应将其标为不透明模型名。

## 仓库事实

- 种子场景在 `qa/`。
- 主在线 runner：`extensions/qa-lab/src/suite.ts`
- QA lab 服务端：`extensions/qa-lab/src/lab-server.ts`
- 子 gateway harness：`extensions/qa-lab/src/gateway-child.ts`
- 合成通道：`extensions/qa-channel/`

## 「完成」的标准

- 所请求 lane 下完整套件全绿。
- 用户得到：
  - 适用时的观察 URL
  - 通过/失败计数
  - 产物路径
  - 修复内容的简明说明

## 常见失败形态

- 在线超时过短：在 `extensions/qa-lab/src/suite.ts` 放宽在线等待。
- 发现找不到仓库文件：在种子工作区内将提示指向 `repo/...`。
- 子智能体证明过脆：优先用稳定最终回复证据，而非瞬态子会话列表。
- Harness「重建」延迟：脏树可能触发预跑构建；端口出现前要预期这一点。

## 新增场景时

- 在 `qa/scenarios/` 下新增或更新场景 markdown。
- 保持 `qa/scenarios/index.md` 中的 kickoff 预期一致。
- 在 `extensions/qa-lab/src/suite.ts` 增加可执行覆盖。
- 优先端到端断言，而非仅 mock 检查。
- 输出保存在 `.artifacts/qa-e2e/`。
