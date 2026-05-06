---
name: openclaw-test-performance
description: 对 OpenClaw 测试与插件套件的运行时间、导入热点、CPU/RSS、堆增长与慢覆盖路径进行基准测试、诊断与优化。
---

# OpenClaw 测试性能

先拿证据再动手。目标是在**保持覆盖不变**的前提下，真实改善 `pnpm test`、插件套件与 plugin-inspector 的速度与 RSS，而不是凭感觉调 runner。

## 工作流

1. 修改前先读相关本地 `AGENTS.md`：
   - `src/agents/AGENTS.md`：智能体/导入热点。
   - `src/channels/AGENTS.md` 与 `src/plugins/AGENTS.md`：插件/通道惰性加载。
   - `src/gateway/AGENTS.md`：服务端生命周期测试。
   - `test/helpers/AGENTS.md` 与 `test/helpers/channels/AGENTS.md`：共享契约辅助。
   - `src/infra/outbound/AGENTS.md`：出站/媒体/动作测试。
2. 改代码前先建立基线：
   - 全套件排序优先：`pnpm test:perf:groups --full-suite --allow-failures --output <file>`。
   - 针对打包插件广度，在跑完整扩展扫之前先跑最小相关的 `pnpm test:extensions:batch <plugin[,plugin...]>` 或 plugin-inspector 命令。
   - 针对局部热点：`/usr/bin/time -l pnpm test <file-or-files> --maxWorkers=1 --reporter=verbose`。
   - 若怀疑导入过重，加上：`OPENCLAW_VITEST_IMPORT_DURATIONS=1 OPENCLAW_VITEST_PRINT_IMPORT_BREAKDOWN=1`。
3. 区分 wall/runner 噪声与真实文件成本：
   - 对比 Vitest 耗时、测试体耗时、导入分解、墙钟时间与最大 RSS。
   - 分组/全套件数字陈旧或嘈杂时重跑单文件。
   - 若全套件分组跑报某 lane 失败但 JSON 显示测试已通过，记为 harness/噪声，并直接验证可疑文件。
4. 按收益与风险选下一刀：
   - 高回报：单文件/单测占数秒或大量 RSS 且根因清晰。
   - 高杠杆：某插件或 SDK barrel 导致每次 plugin-inspector 或 extension-batch 都加载庞大运行时。
   - 低风险：静态描述符、目标解析、路由、认证旁路、setup 提示、注册表 fixture、测试服务端生命周期。
   - 高风险：真实内存/运行时行为、在线 provider、协议契约或大范围生产重构。
5. 修根因而非表象：
   - 将静态元数据/解析挪到窄辅助或轻量产物，供完整运行时与快路径复用。
   - 优先依赖注入、仅加载插件的查找、显式 fixture 与纯辅助，而非宽泛 mock。
   - 若新鲜握手无关紧要，复用套件级 server/client。
   - 除非测试要证明调度，否则保持调度器/后台循环关闭。
   - 在插件路径中，将静态元数据放进 manifest/轻量产物，把运行时插件加载放在显式执行边界之后。
6. 保持覆盖形态：
   - 除非已将确切生产组合抽成具名 helper 并测试，否则不要删掉慢的集成证明。
   - 跨组件接线重要时保留一条廉价集成冒烟。
   - 若有附带覆盖被移除，需明确写出。
7. 变更后用**同一命令**再测，计算秒数与百分比收益。
8. 被要求或本线程在跟踪报告时，更新运行中报告：含前后命令、产物、覆盖说明、验证与下一攻击顺序。
9. 用户要求提交/推送时，用 `scripts/committer "<message>" <paths...>` 提交并推送。仅暂存本次攻击触及的文件。

## 插件套件工作流

当性能工作涉及打包插件、plugin-inspector、SDK barrel、包边界测试或扩展套件时使用本节。

1. 先摸清套件形态：
   - 源码测试：`pnpm test extensions/<id>` 或 `pnpm test:extensions:batch <id>`。
   - 包边界：`pnpm run test:extensions:package-boundary:canary` 与 `pnpm run test:extensions:package-boundary:compile`。
   - 全部打包源码测试：`pnpm test:extensions`。
   - 插件导入内存：`pnpm test:extensions:memory -- --json .artifacts/test-perf/extensions-memory.json`。
   - plugin-inspector/报告：报告原语放在 `plugin-inspector`；wrapper 保持薄，命令支持时采集峰值 RSS。
2. 先窄后宽：
   - 只改一个插件：跑该插件测试与 plugin-inspector 切片。
   - SDK/公共 barrel 变更：加代表性 provider、channel、内存与 feature 插件。
   - loader/运行时镜像变更：按需加包边界检查与 build/package 证明。
   - 未知共享插件行为：在 `pnpm test:extensions` 之前先跑 `test:extensions:batch` 分组。
3. 将 plugin-inspector 失败视为产品信号：
   - JSON 必须可解析。
   - 警告/错误需分类，不可隐藏。
   - 运行时采集应安静且容忍配置。
   - 命令输出在可用时应含墙钟时间、退出码与峰值 RSS。
4. 对宽泛或包重的插件证明，维护者机器上默认用 Blacksmith Testbox。预热一次并复用同一 box：
   - `blacksmith testbox warmup ci-check-testbox.yml --ref main --idle-timeout 90`
   - `blacksmith testbox run --id <ID> "OPENCLAW_TESTBOX=1 pnpm test:extensions:batch <ids>"`
   - 用完后停止 box。
5. 若插件性能对包产物敏感，改用 `openclaw-pre-release-plugin-testing` 与 Package Acceptance，勿仅信源码侧计时。

## 指标采集

变更前后至少采集一项稳定指标。优先同一机器、同一命令。Testbox 对比时尽量用同一 `tbx_...` id。

| 指标 | 用途 | 首选来源 |
| ---------------- | ---------------------------------- | --------------------------------------------------------------------------- |
| 墙钟时间 | 用户可见套件成本 | `/usr/bin/time -l`、测试 wrapper 耗时、Testbox 运行时间 |
| Vitest 耗时 | 测试体/导入成本 | Vitest 按文件/分片输出 |
| 导入耗时 | 宽泛 barrel/运行时加载 | `OPENCLAW_VITEST_IMPORT_DURATIONS=1` |
| 最大 RSS | 内存压力与 OOM 风险 | `/usr/bin/time -l`、`pnpm test:extensions:memory`、wrapper 内存摘要 |
| CPU user/sys | CPU 绑定 vs 等待绑定 | 本地 `/usr/bin/time -l`，本地 CPU 嘈杂时用 Testbox 任务计时 |
| 堆快照 | 真泄漏 vs 保留模块图 | `openclaw-test-heap-leaks` 工作流 |

带 CPU/RSS 的本地范围命令：

```bash
timeout 240 /usr/bin/time -l pnpm test <file> --maxWorkers=1 --reporter=verbose
```

插件导入内存画像：

```bash
pnpm build
pnpm test:extensions:memory -- --top 20 --json .artifacts/test-perf/extensions-memory.json
```

定向插件导入内存：

```bash
pnpm test:extensions:memory -- --extension discord --extension telegram --skip-combined
```

堆/RSS 升级排查：

```bash
OPENCLAW_TEST_MEMORY_TRACE=1 \
OPENCLAW_TEST_HEAPSNAPSHOT_INTERVAL_MS=60000 \
OPENCLAW_TEST_HEAPSNAPSHOT_DIR=.tmp/heapsnap \
OPENCLAW_TEST_WORKERS=2 \
OPENCLAW_TEST_MAX_OLD_SPACE_SIZE_MB=6144 \
pnpm test
```

当 RSS 在间隔间持续增长、worker OOM，或可疑命令存在应用对象保留时，使用 `openclaw-test-heap-leaks`。在快照或保留器支持结论之前，勿将 RSS 增长一概称为「泄漏」。

## 常见根因

- 为静态数据加载完整打包通道/插件运行时。
- 在已有加载的 fixture 或纯解析器足够时仍走 `getChannelPlugin()` 回退。
- 热路径中拉入宽泛的 `api.ts`、`runtime-api.ts`、`test-api.ts` 或 plugin-sdk barrel。
- SDK 根别名或包 barrel 把聚焦子路径又拉回宽泛插件图。
- plugin-inspector 仅为渲染元数据、报告或 CI 策略分数而加载运行时代码。
- 打包插件采集复用真实 config/home 状态，而非合成、脱敏、隔离状态。
- 对宽泛模块使用 `importActual()` 的部分真实 mock。
- 每测循环里 `vi.resetModules()` 加重 fresh import。
- `beforeAll` 播种测试插件注册表而 `afterEach` 重置运行时状态。
- 本可状态重置却每测启动 gateway/server/client。
- 空闲快照或 fixture 仍支付运行时/默认模型/认证选择成本。
- 在检查参数是否含插件自有字段之前就触发插件自有媒体/动作发现。
- `test/fixtures/test-timings.unit.json` 缺耗时，导致热点文件留在共享 worker。
- 并行 Vitest 共享 `node_modules/.experimental-vitest-cache` 且未设置不同的 `OPENCLAW_VITEST_FS_MODULE_CACHE_PATH`。

## 基准命令

单文件：

```bash
timeout 240 /usr/bin/time -l pnpm test <file> --maxWorkers=1 --reporter=verbose
```

单文件 + 导入分解：

```bash
timeout 240 /usr/bin/time -l env \
  OPENCLAW_VITEST_IMPORT_DURATIONS=1 \
  OPENCLAW_VITEST_PRINT_IMPORT_BREAKDOWN=1 \
  pnpm test <file> --maxWorkers=1 --reporter=verbose
```

分组套件：

```bash
pnpm test:perf:groups --full-suite --allow-failures \
  --output .artifacts/test-perf/<name>.json
```

扩展 batch：

```bash
pnpm test:extensions:batch <plugin[,plugin...]> -- --reporter=verbose
```

全部扩展测试：

```bash
pnpm test:extensions
```

包边界插件检查：

```bash
pnpm run test:extensions:package-boundary:canary
pnpm run test:extensions:package-boundary:compile
```

复用已有 Vitest JSON 报告：

```bash
pnpm test:perf:groups --report <vitest-json> \
  --output .artifacts/test-perf/<name>.json
```

## 验证

- 始终运行能证明变更的定向测试面。
- 源码变更推送前跑 `pnpm check:changed`；维护者 Testbox 模式在已预热 Testbox 内跑。
- 仅测变更跑 `pnpm test:changed` 或精确编辑过的测试。
- 触及惰性加载、打包产物、包边界、动态导入、构建输出或公共面时跑 `pnpm build`。
- 插件 SDK/barrel/运行时变更时，若 API 面可能漂移，加 `pnpm plugin-sdk:api:check` 或 `pnpm plugin-sdk:api:gen`。
- 插件套件性能修复至少验证一个代表性插件 batch 加变更门禁；若 bug 仅存在于打包产物则用 Package Acceptance。
- 若依赖缺失/陈旧，先 `pnpm install` 再重试失败命令一次。
- 使用如下报告格式：

```markdown
| Metric         | Before |  After |          Gain |
| -------------- | -----: | -----: | ------------: |
| File wall time |   `Xs` |   `Ys` |  `-Zs` (`P%`) |
| Max RSS        |  `XMB` |  `YMB` | `-ZMB` (`P%`) |
| CPU user/sys   | `X/Ys` | `A/Bs` |       explain |
```

## 交接

收尾保持简洁：

- 根因。
- 套件/插件范围。
- 变更文件。
- 可用的前后墙钟、Vitest/导入、CPU、RSS 数字。
- 若涉及内存：真泄漏、保留模块图或尚无定论。
- 保留的覆盖。
- 验证命令。
- 远程证明的 Testbox ID 或工作流 URL。
- 提交哈希与推送状态。
