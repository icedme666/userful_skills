---
name: afrexai-performance-engineering
description: 完整性能工程体系 — 剖析、优化、负载测试、容量规划与性能文化。适用于诊断慢应用、优化代码/查询/基础设施、上线前压测、容量规划，或将性能纳入 CI/CD。涵盖 Node.js、Python、Go、Java、数据库、API 与前端。
metadata:
  openclaw:
    os: [linux, darwin, win32]
---

# 性能工程体系

> 从「很慢」到「原因是什么、怎么修」— 一套用于度量、诊断、优化与预防性能问题的完整方法论。

## Phase 1：性能调查简报

在动手改任何东西之前，先定义问题。

```yaml
# performance-brief.yaml
investigation:
  reported_by: ""
  reported_date: ""
  system: ""              # service/app name
  environment: ""         # production, staging, dev

problem_statement:
  symptom: ""             # "API response time increased 3x"
  impact: ""              # "15% of users seeing timeouts"
  since_when: ""          # "After deploy v2.14 on Feb 20"
  affected_scope: ""      # "All endpoints" | "Only /search" | "Users in EU"

baselines:
  target_p50: ""          # e.g., "200ms"
  target_p95: ""          # e.g., "500ms"
  target_p99: ""          # e.g., "1000ms"
  current_p50: ""
  current_p95: ""
  current_p99: ""
  throughput_target: ""   # e.g., "1000 rps"
  error_rate_target: ""   # e.g., "<0.1%"

constraints:
  budget: ""              # time/money for optimization
  risk_tolerance: ""      # "Can we change the schema?" "Can we add caching?"
  deadline: ""            # "Must fix before Black Friday"

hypothesis:
  primary: ""             # "N+1 queries in the new recommendation engine"
  secondary: ""           # "Connection pool exhaustion under load"
  evidence: ""            # "Slow query log shows 200+ queries per request"
```

### 性能预算框架

在构建**之前**就设定预算，而不是等投诉之后再补：

| 指标 | Web 应用 | API | 移动端 | 批处理 |
|--------|---------|-----|--------|-----------|
| P50 响应 | <200ms | <100ms | <300ms | 不适用 |
| P95 响应 | <500ms | <250ms | <800ms | 不适用 |
| P99 响应 | <1s | <500ms | <1.5s | 不适用 |
| 错误率 | <0.1% | <0.01% | <0.5% | <0.001% |
| 可交互时间 (TTI) | <3s | 不适用 | <2s | 不适用 |
| 每请求内存 | <50MB | <20MB | <100MB | <1GB |
| 每请求 CPU | <100ms | <50ms | <200ms | 不适用 |
| 吞吐 | 100+ rps | 500+ rps | 不适用 | items/min |

## Phase 2：度量与剖析

### 黄金法则
**没有度量就不要优化。没有假设就不要度量。**

### 剖析决策树

```
慢吗？
├── 是 → 时间花在哪？
│   ├── CPU 受限 → 剖析 CPU（火焰图）
│   │   ├── 发现热点函数 → 优化算法/数据结构
│   │   └── 时间均匀分散 → 架构问题（层次过多）
│   ├── I/O 受限 → 剖析 I/O
│   │   ├── 数据库 → 查询分析（Phase 4）
│   │   ├── 网络 → 连接剖析
│   │   ├── 磁盘 → I/O 调度 + 缓冲
│   │   └── 外部 API → 缓存 + 异步 + 熔断
│   ├── 内存受限 → 剖析分配
│   │   ├── GC 压力 → 减少分配、对象池
│   │   ├── 内存泄漏 → 堆快照对比
│   │   └── 缓存颠簸 → 调整容量或淘汰策略
│   └── 并发受限 → 剖析锁/争用
│       ├── 锁争用 → 缩短临界区、无锁结构
│       ├── 线程饥饿 → 池大小
│       └── 死锁 → 锁顺序分析
└── 否 → 定义「足够快」（见上文预算）
```

### 按语言的 CPU 剖析

#### Node.js
```bash
# Built-in profiler (V8)
node --prof app.js
node --prof-process isolate-*.log > profile.txt

# Inspector-based (connect Chrome DevTools)
node --inspect app.js
# Open chrome://inspect → Profiler → Start

# Clinic.js (best overall Node.js profiler)
npx clinic doctor -- node app.js
npx clinic flame -- node app.js    # Flame graph
npx clinic bubbleprof -- node app.js  # Async bottlenecks

# 0x (flame graphs)
npx 0x app.js
```

#### Python
```python
# cProfile (built-in)
import cProfile
import pstats

profiler = cProfile.Profile()
profiler.enable()
# ... code to profile ...
profiler.disable()

stats = pstats.Stats(profiler)
stats.sort_stats('cumulative')
stats.print_stats(20)  # Top 20

# Line profiler (pip install line-profiler)
# Add @profile decorator, then:
# kernprof -l -v script.py

# py-spy (sampling profiler, no code changes)
# pip install py-spy
# py-spy top --pid <PID>
# py-spy record -o profile.svg --pid <PID>  # Flame graph

# Scalene (CPU + memory + GPU)
# pip install scalene
# scalene script.py
```

#### Go
```go
// Built-in pprof
import (
    "net/http"
    _ "net/http/pprof"
    "runtime/pprof"
)

// HTTP server (add to existing server)
// Access: http://localhost:6060/debug/pprof/
go func() { http.ListenAndServe(":6060", nil) }()

// CLI analysis
// go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
// go tool pprof -http=:8080 profile.out  # Web UI
```

#### Java
```bash
# async-profiler (best for JVM)
# https://github.com/async-profiler/async-profiler
./asprof -d 30 -f profile.html <PID>

# JFR (built-in since JDK 11)
java -XX:StartFlightRecording=duration=60s,filename=rec.jfr MyApp
jfr print --events CPULoad rec.jfr

# jstack (thread dump)
jstack <PID> > threads.txt
```

### 内存剖析

#### 泄漏检测模式（任意语言）
```
1. 在 T0 拍堆快照
2. 将可疑操作执行 N 次
3. 强制 GC
4. 在 T1 再拍堆快照
5. 对比：持续增长的对象 = 潜在泄漏
6. 检查：是否仍可达？从哪条路径保留？（retention path）
```

#### Node.js 内存
```javascript
// Heap snapshot
const v8 = require('v8');
const fs = require('fs');

function takeSnapshot(label) {
  const snapshotStream = v8.writeHeapSnapshot();
  console.log(`Heap snapshot written to ${snapshotStream}`);
}

// Process memory monitoring
setInterval(() => {
  const mem = process.memoryUsage();
  console.log({
    rss_mb: (mem.rss / 1048576).toFixed(1),
    heap_used_mb: (mem.heapUsed / 1048576).toFixed(1),
    heap_total_mb: (mem.heapTotal / 1048576).toFixed(1),
    external_mb: (mem.external / 1048576).toFixed(1),
  });
}, 10000);
```

#### Python 内存
```python
# tracemalloc (built-in)
import tracemalloc

tracemalloc.start()
# ... code ...
snapshot = tracemalloc.take_snapshot()
top = snapshot.statistics('lineno')
for stat in top[:10]:
    print(stat)

# objgraph (pip install objgraph)
import objgraph
objgraph.show_most_common_types(limit=20)
objgraph.show_growth(limit=10)  # Call twice to see what's growing
```

### 火焰图解读

```
阅读火焰图：
┌─────────────────────────────────────────────┐
│                  main()                      │  ← 入口（底部）
├──────────────────────┬──────────────────────┤
│     processData()    │    renderOutput()     │  ← 宽度 = 耗时占比
├──────────┬───────────┤                      │
│ parseCSV │ validate  │                      │  ← 高 = 调用栈深
├──────────┤           │                      │
│ readline │           │                      │  ← 顶部 = CPU 真正燃烧处
└──────────┴───────────┴──────────────────────┘

关注什么：
1. 顶部宽平台 → CPU 密集的叶子函数（优先优化）
2. 许多细塔 → 函数调用过多（批处理或减少调用）
3. 递归形态 → 栈溢出风险
4. 意外宽度 → 某函数耗时超出预期
5. GC/runtime 帧 → 内存压力

行动规则：
- 平台宽度 >20% → 必须深入调查
- 平台宽度 >40% → 几乎可断定是瓶颈
- 若前 3 个函数占 80% 时间 → 集中优化有效
- 若时间均匀分布 → 需要架构层面调整
```

## Phase 3：常见优化模式

### 算法与数据结构

| 问题 | 较差复杂度 | 修复 | 较好复杂度 |
|---------|---------|-----|----------|
| 无序数组查找 | O(n) | 排序+二分，或用 Set/Map | O(log n) 或 O(1) |
| 嵌套循环匹配 | O(n²) | 哈希映射查找 | O(n) |
| 反复字符串拼接 | O(n²) | StringBuilder / 数组合并 | O(n) |
| 对已排序数据再全量排序 | O(n log n) | 先判断是否已排序 | O(n) |
| 找重复 | O(n²) | 基于 Set | O(n) |
| 频繁对变化数据求最值 | 每次 O(n) | 堆/优先队列 | O(log n) |

### 缓存策略决策矩阵

```
该不该缓存？
├── 相同输入是否总得到相同输出？
│   ├── 是 → 可缓存候选 ✓
│   └── 否 → 能否定义合理 TTL？
│       ├── 是 → 带 TTL 缓存 ✓
│       └── 否 → 不要缓存 ✗
├── 调用是否频繁？
│   ├── <10 次/分钟 → 多半不值得
│   └── >10 次/分钟 → 可缓存 ✓
├── 源数据计算/拉取是否昂贵？
│   ├── <10ms → 多半不值得
│   └── >10ms → 可缓存 ✓
└── 陈旧数据是否会造成问题？
    ├── 关键（金融、鉴权）→ 短 TTL 或 cache-aside + 失效
    ├── 重要（用户数据）→ 1–5 分钟 TTL + 失效
    └── 可容忍（内容、搜索）→ 5–60 分钟 TTL

缓存层次（按顺序考虑）：
1. 进程内 (Map/LRU) → <1μs，受内存限制，每实例一份
2. 共享缓存 (Redis/Memcached) → <1ms，多实例共享
3. CDN/边缘 → <10ms，地理分布
4. 浏览器缓存 → 对用户 0ms，有陈旧风险

失效策略：
- 基于 TTL：最简单，适合读多且可容忍陈旧
- 基于事件：写时发失效消息，一致性最好
- Write-through：每次写都更新缓存，适合写后读
- Cache-aside：应用显式管缓存，最灵活
```

### 连接池

```yaml
# Sizing formula
pool_size: min(available_cores * 2 + effective_spindle_count, max_connections / num_instances)

# Rules of thumb:
# - PostgreSQL: connections = cores * 2 + 1 (per pgBouncer docs)
# - MySQL: keep total connections < 150 for most workloads
# - HTTP clients: match to concurrent request volume
# - Redis: usually 5-10 per instance is enough

# Warning signs of pool problems:
# - "connection timeout" errors under load
# - Response time spikes at regular intervals
# - Idle connections holding resources
# - Connection count hitting max_connections
```

### 异步与并发模式

```javascript
// BAD: Sequential when independent
const user = await getUser(id);
const orders = await getOrders(id);
const prefs = await getPreferences(id);
// Total: user_time + orders_time + prefs_time

// GOOD: Parallel when independent
const [user, orders, prefs] = await Promise.all([
  getUser(id),
  getOrders(id),
  getPreferences(id),
]);
// Total: max(user_time, orders_time, prefs_time)

// GOOD: Controlled concurrency for many items
// (npm: p-limit, p-map, or manual semaphore)
import pLimit from 'p-limit';
const limit = pLimit(10); // Max 10 concurrent
const results = await Promise.all(
  items.map(item => limit(() => processItem(item)))
);
```

```python
# Python: asyncio for I/O-bound
import asyncio

async def fetch_all(ids):
    # Parallel
    tasks = [fetch_one(id) for id in ids]
    return await asyncio.gather(*tasks)

# Python: ProcessPoolExecutor for CPU-bound
from concurrent.futures import ProcessPoolExecutor
with ProcessPoolExecutor(max_workers=4) as pool:
    results = list(pool.map(cpu_intensive_fn, items))
```

### N+1 查询的识别与修复

```
症状：响应时间随结果条数近似线性增长
检测：打开查询日志，统计每个请求的 SQL 条数

# 坏：N+1
users = db.query("SELECT * FROM users LIMIT 100")
for user in users:
    orders = db.query(f"SELECT * FROM orders WHERE user_id = {user.id}")
# 结果：1 + 100 = 101 条查询

# 修复 1：JOIN
SELECT u.*, o.* FROM users u
LEFT JOIN orders o ON o.user_id = u.id
LIMIT 100

# 修复 2：批量加载（大数据集更合适）
users = db.query("SELECT * FROM users LIMIT 100")
user_ids = [u.id for u in users]
orders = db.query(f"SELECT * FROM orders WHERE user_id IN ({','.join(user_ids)})")
# 结果：无论条数多少，2 条查询

# 修复 3：ORM 预加载
# Drizzle: .with(users.orders)
# SQLAlchemy: joinedload(User.orders)
# Prisma: include: { orders: true }
```

## Phase 4：数据库性能

### 查询优化清单

```
对每条慢查询：
□ 运行 EXPLAIN ANALYZE（不要只看 EXPLAIN）
□ 是否在大表上做顺序扫描？
□ 行数估计是否准确？（统计信息差 → 计划差）
□ 是否有隐式类型转换导致无法用索引？
□ 是否在排序过多数据？（更早加 LIMIT）
□ JOIN 顺序是否合理？
□ 覆盖索引能否避免回表？
□ 是否在业务高峰跑批？（可改调度）
```

### EXPLAIN ANALYZE 解读

```sql
-- PostgreSQL EXPLAIN output reading guide:
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) SELECT ...;

-- Key metrics to check:
-- 1. Actual time vs estimated time (large gap = stale stats → ANALYZE)
-- 2. Rows actual vs estimated (>10x off = bad stats)
-- 3. Seq Scan on large table (>10K rows) = needs index
-- 4. Sort with external merge = needs more work_mem or index
-- 5. Nested Loop with large outer = consider hash/merge join
-- 6. Buffers shared hit vs read (low hit ratio = needs more shared_buffers)
```

### 索引策略指南

```
何时加索引：
✓ WHERE 列（等值或范围）
✓ JOIN 条件列
✓ ORDER BY 列（若可走仅索引扫描）
✓ 外键列（减轻父表删除时的表锁）
✓ 唯一约束列

何时不加：
✗ 表行数 <1000（顺序扫描足够）
✗ 基数极低（布尔、三态 status）
✗ 写多读少
✗ 单表已有 8+ 个索引（收益递减、写放大）

索引类型：
- B-tree（默认）：等值、范围、排序、LIKE 'prefix%'
- Hash：仅等值（多数情况不如 B-tree）
- GIN：数组、JSONB、全文
- GiST：几何、范围类型、全文
- BRIN：大体量且自然有序（时间戳、连续 ID）

复合索引规则：
1. 等值列在前，范围列在后
2. 若全是等值，选择性最高的在前
3. (a,b) 可用于 WHERE a=1 AND b=2 以及 WHERE a=1
4. (a,b) 不能单独服务 WHERE b=2
```

## Phase 5：负载测试

### 负载测试设计

```yaml
# load-test-plan.yaml
test_name: ""
target: ""              # URL/endpoint
date: ""

scenarios:
  - name: "Baseline"
    description: "Normal traffic pattern"
    vus: 50               # Virtual users
    duration: "5m"
    ramp_up: "30s"
    think_time: "1-3s"    # Pause between requests

  - name: "Peak"
    description: "2x normal traffic (expected peak)"
    vus: 100
    duration: "10m"
    ramp_up: "1m"

  - name: "Stress"
    description: "Find the breaking point"
    vus_start: 50
    vus_end: 500
    step_duration: "2m"   # Add users every 2 min
    step_size: 50

  - name: "Soak"
    description: "Memory leaks, connection exhaustion"
    vus: 50
    duration: "2h"

pass_criteria:
  p95_response_ms: 500
  error_rate_pct: 0.1
  throughput_rps: 200
```

### k6 负载测试模板

```javascript
// load-test.js (run: k6 run load-test.js)
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

const errorRate = new Rate('errors');
const responseTime = new Trend('response_time');

export const options = {
  stages: [
    { duration: '30s', target: 20 },   // Ramp up
    { duration: '3m', target: 20 },    // Steady
    { duration: '30s', target: 50 },   // Peak
    { duration: '3m', target: 50 },    // Steady peak
    { duration: '30s', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],   // 95% under 500ms
    errors: ['rate<0.01'],              // <1% error rate
  },
};

export default function () {
  const res = http.get('https://api.example.com/endpoint');

  check(res, {
    'status 200': (r) => r.status === 200,
    'response < 500ms': (r) => r.timings.duration < 500,
  });

  errorRate.add(res.status !== 200);
  responseTime.add(res.timings.duration);

  sleep(Math.random() * 2 + 1); // 1-3s think time
}
```

### 负载测试结果分析

```
阅读结果：
┌──────────────────────────────────────────┐
│ 指标            │ 健康  │ 警告   │ 差  │
├──────────────────────────────────────────┤
│ p50/p95 比      │ <2x   │ 2-5x   │>5x │  ← 比高 = 尾延迟问题
│ p95/p99 比      │ <2x   │ 2-3x   │>3x │  ← 离群点影响部分用户
│ 错误率          │ <0.1% │ 0.1-1% │>1% │  ← >1% 用户可感知
│ 吞吐下降        │ <5%   │ 5-20%  │>20%│ ← 系统承压
│ 峰值 CPU        │ <70%  │70-85%  │>85%│ ← 无余量
│ 峰值内存        │ <75%  │75-90%  │>90%│ ← OOM 风险
│ GC 暂停         │ <50ms │50-200ms│>200ms│ ← GC 风暴
└──────────────────────────────────────────┘

瓶颈识别：
- 吞吐平台期但 CPU 低 → I/O 受限（DB、网络、磁盘）
- 吞吐平台期且 CPU 高 → CPU 受限（优化热路径）
- 响应时间线性上升 → 排队（容量上限）
- 响应时间指数上升 → 资源耗尽（连接池、内存）
- 特定 VU 数错误突增 → 硬限制（最大连接、fd）
```

## Phase 6：前端性能

### Core Web Vitals 优化

```
指标        │ 良好    │ 需改进   │ 差     │ 如何修
────────────┼─────────┼──────────┼────────┼────────────────────────
LCP         │ <2.5s   │ 2.5-4s   │ >4s    │ 优化最大图/首屏文本
FID/INP     │ <100ms  │100-300ms │ >300ms │ 拆分长任务、延后 JS
CLS         │ <0.1    │0.1-0.25  │ >0.25  │ 尺寸、font-display

LCP（优先级）：
1. 预加载 LCP 图：<link rel="preload" as="image" href="...">
2. 响应式图：srcset + sizes
3. WebP/AVIF（约小 30–50%）
4. 去掉阻塞渲染的 head 内 CSS/JS
5. 静态资源走 CDN
6. 首屏内容 SSR

INP：
1. >50ms 长任务用 requestIdleCallback 或 setTimeout(0) 切分
2. CPU 重活放 Web Worker
3. 事件 debounce/throttle
4. 非关键 JS：defer 或动态 import
5. 避免布局抖动（先批量读 DOM 再批量写）

CLS：
1. <img>/<video> 始终设宽高
2. 动态内容用 aspect-ratio
3. 广告/嵌入预留空间
4. font-display: swap + 调整过的回退字体
5. 不要在已有内容上方插入内容
```

### 打包体积优化

```
分析：
- Webpack: npx webpack-bundle-analyzer stats.json
- Vite: npx vite-bundle-visualizer
- Next.js: @next/bundle-analyzer

缩减策略（按影响排序）：
1. 代码分割：路由与重组件用 dynamic import()
2. Tree shaking：ESM，避免 barrel（index.ts 再导出一切）
3. 替换重库：
   - moment.js (330KB) → date-fns（可摇树）或 dayjs (2KB)
   - lodash (530KB) → lodash-es 或原生
   - chart.js → 简单场景用更轻方案
4. 首屏以下组件懒加载
5. 大依赖外置到 CDN（如 React）
6. 压缩：Brotli 优于 gzip（约小 15–20%）
```

## Phase 7：基础设施与扩展

### 扩展决策框架

```
垂直扩展（scale up）：
✓ 见效快、常无需改代码
✓ 数据库（常是第一选择）
✓ 内存受限型负载
✗ 超过 8–16 核后收益递减
✗ 单点故障
✗ 高端机型昂贵

水平扩展（scale out）：
✓ 无状态服务（API、worker）
✓ 读多（只读副本）
✓ 地理分布
✗ 需要无状态设计
✗ 复杂度上升（负载均衡、会话）
✗ 并非所有负载可并行

扩展清单：
□ 能否先优化代码？（最便宜）
□ 能否加缓存？（常 10–100 倍）
□ 能否加只读副本？（读多）
□ 能否队列异步？（可容忍延迟）
□ 能否先垂直扩容？（CPU/内存受限）
□ 是否必须水平扩展？（以上用尽后）
```

### 自动扩缩容配置

```yaml
# Kubernetes HPA example
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-server
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # Scale at 70% CPU
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60    # Wait 1m before scaling up
      policies:
        - type: Percent
          value: 50                      # Max 50% increase per step
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300   # Wait 5m before scaling down
      policies:
        - type: Percent
          value: 25                      # Max 25% decrease per step
          periodSeconds: 120
```

## Phase 8：容量规划

### 容量模型模板

```yaml
# capacity-model.yaml
service: ""
last_updated: ""

current_state:
  daily_requests: 0
  peak_rps: 0
  avg_response_ms: 0
  instances: 0
  cpu_peak_pct: 0
  memory_peak_pct: 0
  db_connections_peak: 0
  storage_used_gb: 0

growth_model:
  request_growth_monthly_pct: 0    # e.g., 15%
  storage_growth_monthly_gb: 0
  seasonal_peak_multiplier: 0      # e.g., 3x for Black Friday

projections:
  # Formula: current * (1 + growth_rate)^months * seasonal_multiplier
  3_month:
    daily_requests: 0
    peak_rps: 0
    instances_needed: 0
    storage_gb: 0
    estimated_cost: ""
  6_month:
    daily_requests: 0
    peak_rps: 0
    instances_needed: 0
    storage_gb: 0
    estimated_cost: ""
  12_month:
    daily_requests: 0
    peak_rps: 0
    instances_needed: 0
    storage_gb: 0
    estimated_cost: ""

headroom_rules:
  cpu: "Scale when sustained >70% for 5m"
  memory: "Scale when >80%"
  storage: "Alert when >75%, expand when >85%"
  db_connections: "Alert when >80% of max"
```

### 成本与性能权衡

```
对每次优化计算：

ROI = (每月节省的时间 × 每小时成本) / 实施成本

示例：
- P95：800ms → 优化后 200ms
- 每月请求：1000 万
- 节省时间：600ms × 1000 万 ≈ 1667 计算小时
- 计算单价 $0.05/小时 → 约 $83/月
- 实施：16h × $150/h = $2400
- 回本：约 29 个月 ← 纯算账可能不值

但也要考虑：
- 体验提升 → 转化
- 基础设施减少 → 更少实例
- 增长余量 → 延后扩容投入
- 研发效率 → 本地迭代更快
```

## Phase 9：CI/CD 中的性能

### 自动化性能门禁

```yaml
# .github/workflows/perf-gate.yml
name: Performance Gate
on: pull_request

jobs:
  benchmark:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run benchmarks
        run: |
          # Run your benchmark suite
          npm run benchmark -- --json > bench-results.json

      - name: Compare with baseline
        run: |
          # Compare against main branch baseline
          node scripts/compare-benchmarks.js \
            --baseline benchmarks/baseline.json \
            --current bench-results.json \
            --threshold 10  # Fail if >10% regression

      - name: Load test (on staging)
        if: github.base_ref == 'main'
        run: |
          k6 run --out json=load-results.json tests/load-test.js
          # Check thresholds automatically via k6

      - name: Bundle size check
        run: |
          npm run build
          node scripts/check-bundle-size.js \
            --max-size 250KB \
            --max-increase 5%
```

### 性能回归检测

```
自动化（每个 PR）：
□ 单元基准：关键路径函数低于阈值
□ 打包体积：总量与分 chunk 上限
□ Lighthouse CI：Core Web Vitals 通过
□ 查询条数：无 N+1 回退（每测试统计 SQL）
□ 内存：测试套件中无泄漏模式

每周（定时）：
□ 生产 p50/p95/p99 趋势（对比四周均值）
□ 错误率趋势
□ 数据库慢查询日志复查
□ 基础设施成本 vs 流量
□ 缓存命中率

每月复盘：
□ 更新容量模型
□ 复审性能预算
□ 最慢 10 个端点 → 优化候选
□ 成本-性能分析
□ 对 staging 跑全套负载测试
```

## Phase 10：性能文化

### 性能评审清单

为系统打分（0–100）：

```
度量（25 分）：
□ (5) 关键指标均有性能预算
□ (5) 生产环境有 RUM
□ (5) p95 劣化有告警
□ (5) 团队可见的看板
□ (5) 定期负载测试

预防（25 分）：
□ (5) CI/CD 有性能门禁
□ (5) 强制执行打包体积上限
□ (5) 测试中有查询条数检查
□ (5) Code review 含性能视角
□ (5) 维护容量规划模型

优化（25 分）：
□ (5) 缓存策略有文档
□ (5) 数据库索引季度评审
□ (5) 无已知 N+1
□ (5) 连接池尺寸合理
□ (5) I/O 使用异步模式

运维（25 分）：
□ (5) 自动扩缩容已配置并验证
□ (5) 开启慢查询日志
□ (5) 内存泄漏监控
□ (5) 有性能事故 runbook
□ (5) 月度性能复盘
```

### 常见反模式

```
1. 过早优化
   问题：未度量就优化
   修复：先剖析，只优化已证实的瓶颈

2. 孤立微基准
   问题：单测很快，真实环境慢（缓存、争用）
   修复：在真实数据与真实条件下压测

3. 优化错层次
   问题：DB 是瓶颈却在调应用代码
   修复：用分布式追踪找真正瓶颈

4. 万物皆缓存
   问题：失效 bug、陈旧数据、内存压力
   修复：按 Phase 3 决策矩阵选择性缓存

5. 过早水平扩展
   问题：单实例未优化就加机器
   修复：先垂直/代码优化，再扩展

6. 忽视尾延迟
   问题：p50 好但 p99 很差
   修复：追查离群点 — 往往是最关键用户

7. 在开发环境压测
   问题：与生产不一致
   修复：在 staging 用接近生产的数据压测

8. 优化冷路径
   问题：精力花在很少执行的代码
   修复：在生产剖析找真实热路径
```

## 速查：工具选型

| 任务 | 推荐 | 备选 |
|------|-----------------|-------------|
| HTTP 压测 | k6 | wrk, ab, hey |
| CPU 剖析 (Node) | clinic flame | 0x, --prof |
| CPU 剖析 (Python) | py-spy | Scalene, cProfile |
| CPU 剖析 (Go) | pprof | go tool trace |
| CPU 剖析 (Java) | async-profiler | JFR, VisualVM |
| 内存剖析 | 按语言（见 Phase 2） | |
| CLI 基准 | hyperfine | time |
| 打包分析 | webpack-bundle-analyzer | source-map-explorer |
| Web 性能 | Lighthouse | WebPageTest |
| DB 查询分析 | EXPLAIN ANALYZE | pgMustard, pganalyze |
| 分布式追踪 | Jaeger, Zipkin | OpenTelemetry |
| APM | Datadog, New Relic | Grafana + Prometheus |
| 持续剖析 | Pyroscope | Parca |

## 自然语言指令映射

```
"剖析这个函数"           → CPU 剖析 + 火焰图
"这个端点为什么慢"       → 完整调查简报 + 剖析
"给 API 做负载测试"      → k6 设计与执行
"查内存泄漏"             → 堆快照对比流程
"优化这条查询"           → EXPLAIN ANALYZE + 索引建议
"评审前端性能"           → Core Web Vitals + 打包分析
"按 10 倍流量做容量规划" → 容量模型与预测
"搭性能监控"             → CI 门禁 + 看板 + 告警
"找瓶颈"                 → 剖析决策树走查
"给我们性能打分"         → 性能评审清单 (0–100)
"对比优化前后"           → 基准对比方法
"减小打包体积"           → 打包分析 + 缩减策略
```
