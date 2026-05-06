---
name: openclaw-testing
description: 选择、运行、重跑或调试 OpenClaw 测试、CI 检查、Docker E2E lane、发布验证，以及最省钱且安全的验证路径。
---

# OpenClaw 测试

在决定测什么、调试失败、重跑 CI 或在不费数小时的前提下验证变更时使用本技能。

## 先读这些

- 本地测试命令：`docs/reference/test.md`。
- CI 范围、发布检查、Docker 分块与 runner 行为：`docs/ci.md`。
- 编辑某子树下代码前先读对应范围的 `AGENTS.md`。

## 默认规则

先证明**触及的表面**。不要条件反射跑整套套件。

1. 检查 diff 并对触及面分类：
   - 源码：`pnpm changed:lanes --json`，再 `pnpm check:changed`
   - 仅测试：`pnpm test:changed`
   - 单个失败文件：`pnpm test <path-or-filter> -- --reporter=verbose`
   - 仅工作流：`git diff --check`，工作流语法/lint（有则 `actionlint`）
   - 仅文档：`pnpm docs:list`，仅当文档工具变更或被要求时才跑格式化/lint
2. 修复前先**窄范围复现**。
3. 修根因。
4. **同一窄证明**重跑。
5. 仅当触及的契约需要时再扩大。

## 护栏

- 不要杀无关进程或测试。若别处有任务在跑，视为用户或其它智能体所有。
- 除非用户要求或变更确实需要，否则不要跑昂贵本地 Docker、完整发布检查、完整 `pnpm test` 或完整 `pnpm check`。
- 工作流已有预制镜像与密钥时，发布/Docker 证明优先用 GitHub Actions。
- 提交用 `scripts/committer "<msg>" <paths...>`；只暂存你的文件。
- 若依赖缺失，跑 `pnpm install`、重试一次，再报告首个可行动错误。
- Blacksmith Testbox 证明仅复用**本会话**内预热并 claim 的 id。`blacksmith testbox list` 仅诊断；列表中的 id 可能有本机密钥却仍带其它 lane 的陈旧 rsync 状态。预热后跑 `pnpm testbox:claim --id <id>`，OpenClaw 门禁优先 `pnpm testbox:run --id <id> -- "<command>"`，使陈旧 org 可见 id 在同步前快速失败。claim 超过 12 小时视为陈旧，除非为长任务显式设置 `OPENCLAW_TESTBOX_CLAIM_TTL_MINUTES`。

## 本地测试捷径

```bash
pnpm changed:lanes --json
pnpm check:changed       # 变更的类型检查/lint/guards；不含 Vitest
pnpm test:changed        # 便宜的智能变更 Vitest 目标
OPENCLAW_TEST_CHANGED_BROAD=1 pnpm test:changed
pnpm test <path-or-filter> -- --reporter=verbose
OPENCLAW_VITEST_MAX_WORKERS=1 pnpm test <path-or-filter>
```

尽量用定向文件路径。避免裸 `vitest`；用仓库的 `pnpm test` wrapper，以保持项目路由、worker 与 setup 正确。

## 命令语义

- `pnpm check` 与 `pnpm check:changed`**不**跑 Vitest。它们用于类型检查、lint 与 guard 证明。
- `pnpm test` 与 `pnpm test:changed` 跑 Vitest。
- `pnpm test:changed` 默认有意便宜：直接编辑的测试、兄弟测试、显式源码映射、import 图依赖方。
- `OPENCLAW_TEST_CHANGED_BROAD=1 pnpm test:changed` 是 harness/config/包编辑确实需要时的**显式**宽泛回退。
- 不要仅因 core 变了就跑扩展扫。若 core 改为修某插件 bug，显式跑该插件测试。若公共 SDK 或契约变更需要消费者证明，先选最小代表性插件/契约测试，仅当风险值得时再扩大。
- 测试 wrapper 会打印简短 `[test] passed|failed|skipped ... in ...`。Vitest 自身耗时仍是每分片细节。

## 路由模型

- `pnpm changed:lanes --json` 回答「此 diff 触及哪些检查 lane？」供 `pnpm check:changed` 选择类型检查/lint/guard。
- `pnpm test:changed` 回答「现在值得跑哪些 Vitest 目标？」使用相同变更路径列表，但用更便宜的测试目标解析器。
- 直接编辑测试会跑自身。源码编辑优先显式映射、兄弟 `*.test.ts`，再 import 图依赖方。共享 harness/config/根编辑默认跳过，除非有精确映射测试。
- 共享群聊投递配置与 source-reply 提示编辑属于**精确映射**：会跑 core 自动回复回归加 Discord 与 Slack 投递测试，使跨通道默认变更在 PR 推送前失败。
- 公共 SDK 或契约编辑**不会**自动跑每个插件测试。`check:changed` 证明扩展类型契约；智能体选择与真实风险匹配的最小插件/契约 Vitest 证明。
- 仅当 harness、config、包或未知根编辑确实需要宽泛 Vitest 回退时使用 `OPENCLAW_TEST_CHANGED_BROAD=1 pnpm test:changed`。

## CI 调试

从当前 run 状态开始，不要一上来拉全部日志：

```bash
gh run list --branch main --limit 10
gh run view <run-id> --json status,conclusion,headSha,url,jobs
gh run view <run-id> --job <job-id> --log
```

- 核对精确 SHA。除非被要求，否则忽略较新的无关 `main`。
- 同分支被取消的 run，确认是否被较新 run 取代。
- 仅为失败或相关 job 拉完整日志。

## GitHub 发布工作流

用**最小**能证明当前风险的工作流。完整大伞可用，但通常是更窄证明之后的最后一步，而非小补丁后的首次重跑。

### 完整发布验证

`Full Release Validation`（`.github/workflows/full-release-validation.yml`）是手动的「发布前一切」大伞。它解析目标 ref，再 dispatch：

- 手动 `CI`：完整常规 CI 图，通过 `include_android=true` 启用 Android
- `Plugin Prerelease`：仅发布用的插件静态检查、扩展分片、仅发布的 `agentic-plugins` 分片、插件产品 Docker lane
- `OpenClaw Release Checks`：安装冒烟、跨 OS 发布检查、在线与 E2E、Docker 发布路径套件、OpenWebUI、QA Lab、fast Matrix、Telegram 发布 lane
- 提供 package spec 时可选发布后 Telegram E2E

仅在验证真实发布候选、广泛共享 CI 或发布编排变更后、或被明确要求时运行：

```bash
gh workflow run full-release-validation.yml \
  --repo openclaw/openclaw \
  --ref main \
  -f ref=<branch-or-sha> \
  -f provider=openai \
  -f mode=both \
  -f release_profile=stable
```

工作流本身从可信当前 ref 运行，通常 `--ref main`；子工作流从同一 ref dispatch，即使 `ref` 指向更旧发布分支或 tag。完整发布验证无单独子工作流 ref 输入；通过选择工作流 run 的 ref 选择可信 harness。用 `release_profile=minimum|stable|full` 控制在线/provider 广度：`minimum` 保留最快 OpenAI/core 发布关键集；`stable` 加稳定 provider/backend 集；`full` 加宽泛建议性 provider/media 矩阵。不要通过悄悄丢套件来让 `full` 更快；应优化 setup、产物复用与分片。父验证 job 会附加子 run 概览与最慢 job 表；子 rerun 变绿后仅重跑该验证即可。

独立手动 `CI` dispatch **不**跑插件预发布套件、扩展 batch 扫或仅发布的 `agentic-plugins` Vitest 分片。这些 lane 有意留给单独 `Plugin Prerelease` 子工作流，以免 PR、main 推送与临时宽泛 CI 在仅发布的产品覆盖上花费 Docker/包时间或全插件运行时。

若 `origin/main` 上已有较新的完整 run 在进行，优先观察该 run，不要重复 dispatch。除非 Peter 明确要求，否则不要取消 release、release-check 或子工作流 run。

子 dispatch job 会记录子 run id。最终 `Verify full validation` job 会重新查询那些子 run，是规范的父门禁。若子工作流曾失败但之后 rerun 成功，仅重跑失败的父验证 job；除非发布证据已陈旧，否则不要 dispatch 新的大伞。

有界恢复（针对性修复后）可传 `-f rerun_group=<group>`。支持的大伞组：`all`、`ci`、`plugin-prerelease`、`release-checks`、`install-smoke`、`cross-os`、`live-e2e`、`package`、`qa`、`qa-parity`、`qa-live`、`npm-telegram`。选覆盖失败框的**最窄**组。针对性修复 release-check 后，不要习惯重启整伞：dispatch 匹配的 `rerun_group`，子变绿后仅重跑父验证/证据步骤，除非发布证据陈旧。单个失败 live/E2E 分片用 `-f rerun_group=live-e2e -f live_suite_filter=<suite_id>`，使 Blacksmith 工作流只在该套件上花 setup 与队列时间。

### 发布证据

发布候选验证后或发布决策前，将重要 run id 记入私有 `openclaw/releases-private` 证据账本。使用手动 `OpenClaw Release Evidence`（`openclaw-release-evidence.yml`）。它在 `evidence/<release-id>/` 下写入持久摘要并提交：`release-evidence.md`、`release-evidence.json`、`index.json`、`runs/<label>.json`。

每行一个 run：

```text
full-release-validation openclaw/openclaw <run-id> blocking
package-acceptance openclaw/openclaw <run-id> blocking
release-checks openclaw/openclaw <run-id> blocking
```

在其中存摘要、run URL、产物元数据、计时、通过/失败状态与简短发布经理笔记。勿在 git 存原始日志、provider 提示/响应、通道 transcript、签名材料或含密钥配置；原始日志留在 Actions 产物。

当 `Full Release Validation` 完成且公共仓库配置了 `OPENCLAW_RELEASES_PRIVATE_DISPATCH_TOKEN`，会请求私有 `OpenClaw Release Evidence From Full Validation` 工作流。该私有工作流读父完整验证 run，从父日志提取子 CI/release-checks/Telegram run id，并自动开证据 PR。若 token 缺失或 run 早于该接线，用手动触发该私有工作流并带上完整验证 run id。

### Release Checks

`OpenClaw Release Checks`（`openclaw-release-checks.yml`）是发布子工作流。比常规 CI 广，但比大伞窄，因为它不 dispatch 完整常规 CI 子图。它跑带 artifact 原生 delta lane 与 `telegram_mode=mock-openai` 的 Package Acceptance，使发布包 tarball 也经过离线插件证明、打包通道兼容与 Telegram 包 QA。Docker 发布路径分块覆盖重叠的 package/update/plugin lane。在需要发布路径验证又不想重跑整伞时使用。

```bash
gh workflow run openclaw-release-checks.yml \
  --repo openclaw/openclaw \
  --ref main \
  -f ref=<branch-or-sha> \
  -f provider=openai \
  -f mode=both \
  -f release_profile=stable \
  -f rerun_group=all
```

Release-check 重跑组：`all`、`install-smoke`、`cross-os`、`live-e2e`、`package`、`qa`、`qa-parity`、`qa-live`。`OpenClaw Release Checks` 用可信工作流 ref 将所选 ref 解析一次为 `release-package-under-test`，并把该产物传入跨 OS 发布检查、发布路径 Docker live/E2E 与 Package Acceptance。`Full Release Validation` dispatch release checks 时会传请求分支/tag 加 `expected_sha`，使分支/tag 经快速 remote-ref 路径解析，而包与 QA job 仍校验精确 SHA。

完整 install-smoke 子图有意拆分：一 job 准备或复用目标 SHA 的 GHCR root Dockerfile 冒烟镜像；QR 包安装在独立 job；root Dockerfile/gateway 冒烟拉取预制镜像；installer/Bun 冒烟拉同一镜像且只构建各自小安装镜像。若 install-smoke 又变慢，先查 root 镜像是复用还是重建，再加/减覆盖。

`full` profile 原生在线 media 分片使用预构建 `ghcr.io/openclaw/openclaw-live-media-runner:ubuntu-24.04`，使 `ffmpeg`/`ffprobe` 已就绪。若这些 job 又在依赖 setup 上花数分钟，先查 `Live Media Runner Image` 工作流与 `Verify preinstalled live media dependencies` 步骤，再假定 media 测试本身变慢。

发布 Docker 路径有意拆分插件/运行时尾部。工作流使用 `plugins-runtime-plugins`、`plugins-runtime-services`、`plugins-runtime-install-a` 至 `d`；`plugins-runtime-core`、`plugins-runtime`、`plugins-integrations` 等聚合别名仍供手动重跑。

发布 QA parity 框内部分为 candidate 与 baseline lane job，再跟 report job 下载双方产物并跑 `pnpm openclaw qa parity-report`。parity 失败先查失败 lane；两 lane 摘要都有但对比失败时查 report job。

### QA Lab Matrix Profile

`pnpm openclaw qa matrix` 默认为 `--profile all`。不要假定 CLI 默认就是快速发布路径。应显式指定 profile：

- `--profile fast`：发布关键 Matrix 传输契约；仅当目标 CLI 支持时加 `--fail-fast`
- `--profile transport|media|e2ee-smoke|e2ee-deep|e2ee-cli`：分片完整 Matrix 证明
- `OPENCLAW_QA_MATRIX_NO_REPLY_WINDOW_MS=3000`：与 fast 或分片门禁配对时的 CI 友好无回复安静窗口

`QA-Lab - All Lanes` 定时跑使用显式 fast Matrix；手动 dispatch 默认仍为 `matrix_profile=all` 并始终分片该完整 Matrix。`OpenClaw Release Checks` 使用显式 fast Matrix；发布调查需要完整 Matrix media/E2EE 清单时跑 all-lanes 工作流。

### 可复用 Live/E2E 检查

`OpenClaw Live And E2E Checks (Reusable)`（`openclaw-live-and-e2e-checks-reusable.yml`）是定向 live、Docker、模型与 E2E 证明的**首选**入口。输入可关闭无关 lane：

```bash
gh workflow run openclaw-live-and-e2e-checks-reusable.yml \
  --repo openclaw/openclaw \
  --ref main \
  -f ref=<sha> \
  -f include_repo_e2e=false \
  -f include_release_path_suites=false \
  -f include_openwebui=false \
  -f include_live_suites=true \
  -f live_models_only=true \
  -f live_model_providers=fireworks
```

常用旋钮：

- `docker_lanes='<lane[,lane]>'`：对预制产物跑所选 Docker 调度 lane，而非发布分块矩阵。多 lane 在一次共享包/镜像准备后扇出为并行定向 Docker job。
- `include_live_suites=false`：仅测 Docker 调度或发布打包时跳过 live/provider 套件。
- `live_models_only=true`：仅跑 Docker live 模型覆盖。
- `live_model_providers=fireworks`（或逗号/空格分隔的多个 provider）：跑单个定向 Docker live 模型 job，而非完整 provider 矩阵。
- 空白 `live_model_providers`：跑完整 live-model provider 矩阵。

发布路径 Docker 分块当前包括：`core`、`package-update-openai`、`package-update-anthropic`、`package-update-core`、`plugins-runtime-plugins`、`plugins-runtime-services`、`plugins-runtime-install-a` 至 `d`、`bundled-channels-core`、`bundled-channels-update-a`、`bundled-channels-update-b`、`bundled-channels-contracts`。聚合 `bundled-channels`、`plugins-runtime-core`、`plugins-runtime`、`plugins-integrations` 仍适用于手动一次性重跑，但 release checks 使用拆分分块。

启用 live 套件时，工作流通过 `scripts/test-live-shard.mjs` 分片宽泛原生 `pnpm test:live` 覆盖，而非单一串行 `live-all` job。分片名称包括（与英文仓库一致）：`native-live-src-agents`、`native-live-src-gateway-core`、`native-live-src-gateway-profiles`（发布 CI 常带如 `OPENCLAW_LIVE_GATEWAY_PROVIDERS=anthropic` 等 provider 过滤器）、`native-live-src-gateway-backends`、`native-live-test`、`native-live-extensions-a-k`、`native-live-extensions-l-n`、`native-live-extensions-openai`、`native-live-extensions-o-z`、`native-live-extensions-o-z-other`、`native-live-extensions-xai`、`native-live-extensions-media` 及多个 media 音频/音乐/视频子分片等。

重跑失败原生 live 分片前用 `node scripts/test-live-shard.mjs <shard> --list` 查看精确文件列表。聚合 `o-z` 与 `media` 分片在本地仍有帮助；发布 CI 使用更小的 provider/media 分片，使单一 live provider 抖动不必触发宽泛原生 live 重跑。

模型列表或 provider 选择修复用 `live_models_only=true` 加具体 `live_model_providers` 白名单。宣布证明前确认日志显示预期 `OPENCLAW_LIVE_PROVIDERS` 与所选 model id。

## Docker

Docker 昂贵。先不跑 Docker 检查调度器：

```bash
OPENCLAW_DOCKER_ALL_DRY_RUN=1 pnpm test:docker:all
OPENCLAW_DOCKER_ALL_DRY_RUN=1 OPENCLAW_DOCKER_ALL_LANES=install-e2e pnpm test:docker:all
OPENCLAW_DOCKER_ALL_LANES=install-e2e node scripts/test-docker-all.mjs --plan-json
```

仅在被明确要求或 GitHub 不可用时本地跑**一条**失败 lane：

```bash
OPENCLAW_DOCKER_ALL_LANES=<lane> \
OPENCLAW_DOCKER_ALL_BUILD=0 \
OPENCLAW_DOCKER_ALL_PREFLIGHT=0 \
OPENCLAW_SKIP_DOCKER_BUILD=1 \
OPENCLAW_DOCKER_E2E_BARE_IMAGE='<prepared-bare-image>' \
OPENCLAW_DOCKER_E2E_FUNCTIONAL_IMAGE='<prepared-functional-image>' \
pnpm test:docker:all
```

发布验证优先用可复用 GitHub 工作流输入：

```yaml
docker_lanes: install-e2e
```

允许多 lane：

```yaml
docker_lanes: install-e2e bundled-channel-update-acpx
```

这会跳过发布分块矩阵，对预制 GHCR 镜像与所选包产物跑一条定向 Docker job。GitHub 产物内生成的重跑命令在可用时会含 `package_artifact_run_id`、`package_artifact_name`、`docker_e2e_bare_image`、`docker_e2e_functional_image`，失败 lane 可复用失败 run 的精确 tarball 与预制镜像。若修复改变了包内容，省略这些复用输入以便工作流打新 tarball。仅 live 定向重跑跳过 E2E 镜像且只构建 live-test 镜像。发布路径常规模式扇出为更小 Docker 分块 job：`core`、`package-update-openai`、`package-update-anthropic`、`package-update-core`、`plugins-runtime-*`、`bundled-channels` 等（与英文 `SKILL.md` 列表一致）。

OpenWebUI 并入 `plugins-runtime-services` 以覆盖完整发布路径；仅 OpenWebUI 的 dispatch 仍保留独立 `openwebui` 分块。旧聚合别名 `package-update`、`plugins-runtime-core`、`plugins-runtime`、`plugins-integrations` 仍可用于手动重跑，但发布工作流使用拆分分块，使 provider 安装检查、插件运行时检查、打包插件安装/卸载分片与打包通道检查可在不同机器运行。`bundled-channels` 内运行时依赖覆盖使用拆分 `bundled-channel-*` 与 `bundled-channel-update-*` lane，而非串行 `bundled-channel-deps`，使失败可廉价定向重跑到确切通道/更新场景。打包插件安装/卸载扫也拆为 `bundled-plugin-install-uninstall-0` 至 `7`；选择旧 `bundled-plugin-install-uninstall` lane 会展开为全部八片。

## Package Acceptance

当问题是「可安装包作为产品是否可用？」而非「源码 diff 是否过 Vitest？」时，用手动 `Package Acceptance` 工作流。

在发布验证中，将 Package Acceptance 视为更大发布伞内的包候选分片，而非 competing 的完整测试路径。完整发布验证与私有发布 gauntlet 应对同一解析的 `package-under-test` 产物调用 Package Acceptance 做 tarball 解析、Docker 产品/包证明与可选 Telegram QA；编排、密钥策略、阻塞/建议状态与证据汇总留在调用方。

常用默认：

```bash
gh workflow run package-acceptance.yml --ref main \
  -f source=npm \
  -f workflow_ref=main \
  -f package_spec=openclaw@beta \
  -f suite_profile=product \
  -f telegram_mode=mock-openai
```

Npm 候选选择：

- dispatch 前立即解析 registry：`npm view openclaw dist-tags --json --prefer-online --cache /tmp/openclaw-npm-cache-verify-$$` 与 `npm view openclaw@beta version dist.tarball dist.integrity --json --prefer-online --cache /tmp/openclaw-npm-cache-verify-$$`。
- 若 Peter 要「最新 beta」，用 `source=npm` 与 `package_spec=openclaw@beta`，并从 `npm view` 或工作流摘要记录解析版本。
- 重跑、发布证明或对比已知包时，优先精确不可变 spec：`package_spec=openclaw@YYYY.M.D-beta.N` 或 `package_spec=openclaw@YYYY.M.D`。
- 稳定包证明仅在问题明确是当前稳定 dist-tag 时用 `package_spec=openclaw@latest`；否则钉死精确版本。
- `source=npm` 仅接受 `openclaw@beta`、`openclaw@latest` 或精确 OpenClaw 发布版本的 registry spec。勿传 semver 范围、git ref、文件路径、tarball URL 或插件包名。
- 候选为 tarball URL 时用 `source=url` 加 `package_sha256`。为 Actions tarball 产物时用 `source=artifact`。为未发布源码候选时用 `source=ref` 加可信 ref 或 SHA。
- Package acceptance **只**测所选包候选。此处勿应用 `openclaw update --channel beta` 回退语义；若 `beta` 缺失、陈旧、老于 `latest` 或指向坏 tarball，应报告该 tag 状态，而非默默测 `latest`。

Profile：`smoke`（ tarball 安装、通道 onboard、智能体一轮、基本 gateway/config）；`package`（发布包契约，加安装/更新、doctor 安装切换、打包插件运行时依赖、插件安装/更新、包修复）；`product`（`package` 加更广产品面：MCP 通道、cron/subagent 清理、OpenAI web search、OpenWebUI）；`full`（拆分 Docker 发布路径分块 + OpenWebUI）；`custom`（精确 `docker_lanes` 列表做定向重跑）。

候选来源：`source=npm`；`source=ref`（用可信 `workflow_ref` harness 打包 `package_ref`，有意分离旧包提交与新工作流/测试代码）；`source=url`（HTTPS `.tgz` + 必需 `package_sha256`）；`source=artifact`（从 `artifact_run_id`/`artifact_name` 下载 `.tgz`）。

Ref 模型：`gh workflow run ... --ref <workflow-ref>` 选择 GitHub 执行的工作流文件修订。`workflow_ref` 是传给可复用 Docker E2E 的可信 harness/script ref。`package_ref` 是 `source=ref` 时要构建的源码 ref；只要可从 OpenClaw 分支或发布 tag 到达，可为更旧分支/tag/SHA。

示例：用最新 package acceptance harness 对更旧可信 commit：

```bash
gh workflow run package-acceptance.yml --ref main \
  -f workflow_ref=main \
  -f source=ref \
  -f package_ref=<branch-or-sha> \
  -f suite_profile=package \
  -f telegram_mode=mock-openai
```

当同一解析的 `package-under-test` tarball 也应跑 Telegram QA 工作流（`qa-live-shared` 环境）时，用 `telegram_mode=mock-openai` 或 `telegram_mode=live-frontier`。独立 Telegram 工作流仍接受已发布 npm spec 做发布后检查，但 Package Acceptance 对 `source=npm`、`ref`、`url`、`artifact` 传解析产物。仅有意跳过 Telegram 凭证化包证明的定向重跑用 `telegram_mode=none`。

Docker E2E 镜像**从不**把仓库源码复制为被测应用：bare 镜像是 Node/Git runner，functional 镜像安装与 bare lane 挂载的相同预构建 npm tarball。`scripts/package-openclaw-for-docker.mjs` 是本地脚本与 CI 的单一打包器，Docker 消费前校验 tarball 清单。`scripts/test-docker-all.mjs --plan-json` 是调度器持有的 CI 计划（镜像种类、包、live 镜像、lane、凭证需求）。lane 定义在单一场景目录 `scripts/lib/docker-e2e-scenarios.mjs`；规划逻辑在 `scripts/lib/docker-e2e-plan.mjs`。`scripts/docker-e2e.mjs` 将计划与摘要 JSON 转为 GitHub 输出与步骤摘要。每次调度运行写入 `.artifacts/docker-tests/**/summary.json` 与 `failures.json`。重跑前读这些。lane 项含 `command`、`rerunCommand`、状态、计时、超时状态、镜像种类、日志路径。摘要还含 preflight、镜像构建、包准备、lane 池、清理等顶层阶段计时。在决定更广重跑前用 `pnpm test:docker:timings <summary.json>` 对慢 lane 与阶段排序。

## 廉价 Docker 重跑

先从产物推导最小重跑命令：

```bash
pnpm test:docker:rerun <github-run-id>
pnpm test:docker:rerun .artifacts/docker-tests/<run>/failures.json
```

脚本下载 GitHub run 的 Docker E2E 产物，读 `summary.json`/`failures.json`，打印合并的定向工作流命令与各 lane 命令。多 lane 因同一补丁失败时优先合并定向命令：

```bash
gh workflow run openclaw-live-and-e2e-checks-reusable.yml \
  -f ref=<sha> \
  -f include_repo_e2e=false \
  -f include_release_path_suites=false \
  -f include_openwebui=false \
  -f docker_lanes='install-e2e bundled-channel-update-acpx' \
  -f include_live_suites=false \
  -f live_models_only=false
```

该路径仍跑 prepare job，会为 `<sha>` 创建新 tarball。若 SHA 标记的 GHCR bare/functional 镜像已存在，CI 跳过重建该镜像，仅在定向 lane job 前上传新包产物。除非失败 lane 列表或触及面真的需要，否则不要重跑完整发布路径。

## Docker 预期耗时

以下为粗略量级。Blacksmith 队列、GHCR 拉取速度、provider 延迟、npm 缓存状态与 Docker 守护进程健康可能占主导。

当前本地计时产物（`.artifacts/docker-tests/lane-timings.json`）大致区间（与英文 `SKILL.md` 一致）：秒级到小 lane；1–5 分钟中等；6–10 分钟重确定性；在线 provider 常约 15–20 分钟；`install-e2e` 与 package-update 路径因 npm、provider、注册表行为变化大，预算可至数十分钟；优先 GitHub 定向重跑而非本地重复。

默认 lane 超时回退 120 分钟。超时通常意味着先调试 lane 日志/产物，而非「整坨再跑一遍」。

## 失败工作流

1. 精确定位失败 job、SHA、lane、产物路径。
2. 读 `failures.json`、`summary.json` 与失败 lane 日志尾部。
3. 用 `pnpm test:docker:rerun <run-id|failures.json>` 生成定向 GitHub 重跑命令。
4. 若 lane 有 `rerunCommand`，仅作本地起点。
5. Docker 发布失败时，在考虑本地 Docker 前先在 GitHub dispatch 定向 `docker_lanes=<failed-lane>`。
6. 窄补丁后仅重跑失败文件/lane。
7. 隔离证明通过后再扩大到 `pnpm check:changed` 或 CI。

## 何时升级范围

- 公共 SDK/插件契约变更：跑变更门禁加相关扩展验证。
- 构建输出、惰性导入、包边界或已发布面：包含 `pnpm build`。
- 工作流编辑：跑 `pnpm check:workflows`。
- 发布分支或 tag 验证：用发布文档与 GitHub 工作流；除非 Peter 明确要求，否则避免本地 Docker。
