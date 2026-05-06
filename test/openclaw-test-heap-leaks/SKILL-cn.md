---
name: openclaw-test-heap-leaks
description: 排查 OpenClaw 在 `pnpm test` 下的内存增长、Vitest OOM、RSS 峰值与堆快照差异。
---

# OpenClaw 测试堆内存泄漏

本技能用于**测试内存**相关调查。在可采集堆快照时，不要仅凭 RSS 猜测。在获得保留器（retainers）或支配树（dominators）证据之前，快照名称差异仅作分诊线索，不能当作定论。

针对**运行时修复**（例如网关等长驻服务中的闭包泄漏），见下文 [验证运行时修复（非测试内存）](#验证运行时修复非测试内存) —— 使用专用 harness，而非测试并行快照机制。

## 工作流

1. **先复现失败形态。**
   - 尽量贴近真实入口。对 Linux CI 风格的单元失败，可先从：
   - `pnpm canvas:a2ui:bundle && OPENCLAW_TEST_MEMORY_TRACE=1 OPENCLAW_TEST_HEAPSNAPSHOT_INTERVAL_MS=60000 OPENCLAW_TEST_HEAPSNAPSHOT_DIR=.tmp/heapsnap OPENCLAW_TEST_WORKERS=2 OPENCLAW_TEST_MAX_OLD_SPACE_SIZE_MB=6144 pnpm test`
   - 保持 `OPENCLAW_TEST_MEMORY_TRACE=1`，以便 wrapper 在快照旁打印逐文件 RSS 摘要。
   - 若报告针对特定分片或 worker 预算，保持相同形态。
   - 分析快照前，从 `[test-parallel] start ...` 行或 `pnpm test --plan` 确认真实 lane 名称。不要假设只有一个 `unit-fast`；本地计划常拆成 `unit-fast-batch-*`。

2. **在得出结论前，等待多次间隔快照。**
   - 同一 lane 至少取两个间隔。
   - 在同一 lane 目录（如 `.tmp/heapsnap/unit-fast-batch-2/`）内比较同一 PID 的快照。
   - 使用 `.agents/skills/openclaw-test-heap-leaks/scripts/heapsnapshot-delta.mjs` 直接比较两个文件，或比较某 lane 目录下每 PID 的最早/最晚一对。
   - 若辅助工具提示「转换后模块」类保留，先在 DevTools 保留器/支配树中确认顶部条目，再宣称已解决。

3. **在选修复前先分类增长。**
   - 若增长主要由 Vite/Vitest 转换源码字符串、`Module`、`system / Context`、字节码、描述符数组或属性图等主导，视为**长生命周期 worker 中保留的模块图**增长可能性大。
   - 若增长主要由应用对象、缓存、缓冲区、服务端句柄、定时器、mock 状态、sqlite 状态等主导，视为**清理或生命周期泄漏**可能性大。
   - 若名称模糊，不要贸然下结论，应在 DevTools 中对顶部增量查看保留器/支配树。

4. **在正确的层次修复。**
   - 对**疑似共享 worker 中保留的转换模块**增长：
   - 优先采用基于耗时与热点的调度修复。检查文件是否已在 `test/fixtures/test-timings.unit.json` 中，以及是否应先运行 `scripts/test-update-memory-hotspots.mjs` 刷新测量热点清单，再手工改行为覆盖。
   - 仅当基于耗时的剥离不足时，才通过更新 `test/fixtures/test-parallel.behavior.json` 将热点文件移出真实共享 lane。
   - 对单独安全但会撑大共享堆的文件，优先 `singletonIsolated`。
   - 若文件本应已被耗时剥离却未出现在 `test/fixtures/test-timings.unit.json`，需明确指出；**缺失耗时是调度盲区**。
   - 对**真实泄漏**：
   - 修补相关测试或运行时清理路径。
   - 查找缺失的 `afterEach`/`afterAll`、模块重置缺口、保留的全局状态、未释放的 DB 句柄、或测试后仍存在的监听器/定时器。

5. **用最直接的证据验证。**
   - 若套件仍在合理时间内结束，对目标 lane 或文件在开启堆快照的情况下重跑。
   - 若快照开销导致超过 Vitest 超时，则在不带快照的同一 lane 上回退，确认 RSS 趋势或 OOM 是否缓解。
   - 对仅 wrapper 的改动，至少验证预期 lane 已启动且写入了快照文件。

## 启发式规则

- 不要什么都叫「泄漏」。本仓库中 `unit-fast` 或 `unit-fast-batch-*` 的大幅增长，有时是 **worker 生命周期问题** 而非应用对象泄漏。
- `scripts/test-parallel.mjs` 与 `scripts/test-parallel-memory.mjs` 是 wrapper 诊断的主要控制点。
- `[test-parallel] start ...` 与 `[test-parallel][mem] summary ...` 打印的 lane 名称决定排查焦点。
- 当一两个文件占增量大部分且未出现在 timings 中时，通常第一步是将其隔离以降低影响。
- 当同一 worker PID 在多个间隔中同类保留对象家族持续增长时，先信快照再凭直觉；模糊结论需保留器证据支撑。

## 快照对比

- 直接比较：
  - `node .agents/skills/openclaw-test-heap-leaks/scripts/heapsnapshot-delta.mjs before.heapsnapshot after.heapsnapshot`
- 在单个 lane 目录内按 PID 自动选最早/最晚快照：
  - `node .agents/skills/openclaw-test-heap-leaks/scripts/heapsnapshot-delta.mjs --lane-dir .tmp/heapsnap/unit-fast-batch-2`
- 常用参数：
  - `--top 40`
  - `--min-kb 32`
  - `--pid 16133`

优先阅读**正增量最大**的行。模块转换类伪影的大幅正增长提示 lane 隔离；运行时对象的大幅正增长提示真实泄漏。若仅名称无法定论，在 DevTools 中对同一对快照打开保留器/支配树，再宣布根因。

## 验证运行时修复（非测试内存）

上述流程针对 Vitest worker 内存增长。要验证**运行时/闭包修复**是否真正释放捕获状态，请使用专用 harness：

- `pnpm leak:embedded-run` — 运行 `scripts/embedded-run-abort-leak.ts`。在仿 `runEmbeddedAttempt` 的函数形作用域内循环 N 次中止运行，写入堆快照，并通过 `FinalizationRegistry` 跟踪实例计数加上 RSS 增量，给出保留增长上的 PASS/FAIL。

模式：

- `closure-extracted`（默认）— 生产修复形态（辅助函数在模块作用域）。
- `closure-inline` — 修复前形态（闭包在 runner 作用域内）。敏感性检查：若它仍 PASS，说明 harness 坏了而非 bug 修好。
- `synthetic-leak` — 通过模块级桶故意保留。用于确认 harness 能检出泄漏后再信任真实修复上的 PASS。

快照位于 `.tmp/embedded-run-abort-leak/`。可用同一脚本对比：

```
node .agents/skills/openclaw-test-heap-leaks/scripts/heapsnapshot-delta.mjs \
  .tmp/embedded-run-abort-leak/baseline-*.heapsnapshot \
  .tmp/embedded-run-abort-leak/batch-N-*.heapsnapshot --top 30
```

修复**其他**运行时泄漏时，应在本 harness 旁新增专用 harness，而非硬改本脚本。fixture 函数应模仿泄漏所在处的词法作用域，而非通用 abort 循环。

## 输出要求

使用本技能时，报告应包含：

- 精确复现命令。
- 对比的 lane 与 PID。
- 快照差异中占主导的保留对象家族。
- 问题更可能是真实泄漏还是共享 worker 保留模块图，以及保留器/支配树是否支持该判断。
- 具体修复或降影响补丁。
- 验证内容与快照开销阻止了哪些验证。
