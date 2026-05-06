---
name: perf-tester
description: >
  面向 API 与 Web 服务的性能与负载测试。设计测试场景，生成 k6/Locust/JMeter 脚本，分析响应时间、吞吐、错误率并定位瓶颈。遵循业界常见方法（RFC 6390、ISO 25010）。
  适用于：(1) 负载/压力/尖峰/浸泡测试，(2) 编写 k6 或 Locust 脚本，
  (3) 分析性能指标（P50/P95/P99、TPS、错误率），(4) 容量规划，
  (5) 性能基线对比，(6) SLA 校验，
  (7) 「性能测试」「压测」「负载测试」「并发测试」「TPS」「响应时间」
  「k6 脚本」「locust 脚本」「JMeter」。
  不适用于：代码级剖析（请用剖析器工具）、基础设施监控（请用 Prometheus/Grafana）、
  或功能性 API 测试（请用 api-tester）。
---

# 性能测试（Performance Tester）

设计、执行并分析性能测试。

## 测试类型（ISO 25010 性能效率）

| 类型 | 目的 | 模式 | 时长 |
|------|------|------|------|
| **基线（Baseline）** | 建立正常指标 | 恒定低负载 | 5–10 分钟 |
| **负载（Load）** | 在预期负载下验证 | 爬坡至目标用户数 | 15–30 分钟 |
| **压力（Stress）** | 找到崩溃点 | 超过容量继续爬坡 | 直至失败 |
| **尖峰（Spike）** | 突发流量 | 瞬时冲高再回落 | 5–10 分钟 |
| **浸泡/耐久（Soak）** | 发现泄漏与衰减 | 中等恒定负载 | 2–8 小时 |
| **可扩展性（Scalability）** | 观察扩展行为 | 阶梯式增加负载 | 30–60 分钟 |

## 工作流

1. **定义目标**：SLA 目标（P95 < 500ms、错误率 < 1%、TPS > 1000）
2. **设计场景**：用户旅程、思考时间、数据变化
3. **准备环境**：隔离的测试环境、开启监控
4. **执行基线**：低负载建立参考指标
5. **执行测试**：按测试类型设计爬坡模式
6. **采集指标**：响应时间分位、吞吐、错误、资源使用
7. **分析与报告**：对照 SLA、识别瓶颈

## k6 脚本生成

生成 k6 脚本时使用下列模式：

```javascript
// k6 load test - {scenario_name}
// Reference: https://grafana.com/docs/k6/latest/
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

// Custom metrics
const errorRate = new Rate('errors');
const latency = new Trend('request_latency');

// Test configuration
export const options = {
  // Load test: ramp up → hold → ramp down
  stages: [
    { duration: '2m', target: 50 },   // ramp up
    { duration: '5m', target: 50 },   // hold
    { duration: '2m', target: 100 },  // push higher
    { duration: '5m', target: 100 },  // hold peak
    { duration: '2m', target: 0 },    // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500', 'p(99)<1000'], // ms
    errors: ['rate<0.01'],                           // <1% error
    http_req_failed: ['rate<0.01'],
  },
};

const BASE_URL = __ENV.BASE_URL || 'https://api.example.com';
const TOKEN = __ENV.TOKEN || '';

export default function () {
  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${TOKEN}`,
  };

  // Scenario: List → Detail → Create
  const listRes = http.get(`${BASE_URL}/items`, { headers });
  check(listRes, {
    'list status 200': (r) => r.status === 200,
    'list has data': (r) => JSON.parse(r.body).length > 0,
  });
  errorRate.add(listRes.status !== 200);
  latency.add(listRes.timings.duration);

  sleep(1); // think time (RFC 6390 recommends realistic pacing)

  const detailRes = http.get(`${BASE_URL}/items/1`, { headers });
  check(detailRes, { 'detail status 200': (r) => r.status === 200 });
  errorRate.add(detailRes.status !== 200);

  sleep(0.5);

  const createRes = http.post(`${BASE_URL}/items`,
    JSON.stringify({ name: `test-${Date.now()}`, value: Math.random() }),
    { headers }
  );
  check(createRes, { 'create status 201': (r) => r.status === 201 });
  errorRate.add(createRes.status !== 201);

  sleep(1);
}
```

运行方式：

```bash
# Install k6: https://grafana.com/docs/k6/latest/set-up/install-k6/
# Basic run
k6 run test.js

# With environment variables
k6 run --env BASE_URL=https://staging.example.com --env TOKEN=xxx test.js

# Output to JSON for analysis
k6 run --out json=results.json test.js

# Output to CSV
k6 run --out csv=results.csv test.js
```

### k6 压力测试变体

```javascript
export const options = {
  stages: [
    { duration: '2m', target: 100 },
    { duration: '5m', target: 100 },
    { duration: '2m', target: 200 },
    { duration: '5m', target: 200 },
    { duration: '2m', target: 300 },  // push beyond expected
    { duration: '5m', target: 300 },
    { duration: '5m', target: 0 },
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000'],  // relaxed for stress
  },
};
```

### k6 尖峰测试变体

```javascript
export const options = {
  stages: [
    { duration: '1m', target: 10 },    // warm up
    { duration: '10s', target: 500 },   // spike!
    { duration: '3m', target: 500 },    // hold spike
    { duration: '10s', target: 10 },    // drop
    { duration: '3m', target: 10 },     // recovery
    { duration: '1m', target: 0 },
  ],
};
```

## Locust 脚本生成

面向 Python 团队时生成 Locust 脚本：

```python
"""Locust load test - {scenario_name}
Reference: https://docs.locust.io/en/stable/
"""
from locust import HttpUser, task, between, tag

class APIUser(HttpUser):
    wait_time = between(1, 3)  # think time 1-3s
    host = "https://api.example.com"

    def on_start(self):
        """Login and get token on virtual user start."""
        resp = self.client.post("/auth/login",
            json={"username": "test", "password": "test"})
        self.token = resp.json().get("token", "")
        self.headers = {"Authorization": f"Bearer {self.token}"}

    @tag("read")
    @task(5)  # weight: 5x more likely than write
    def list_items(self):
        with self.client.get("/items", headers=self.headers,
                            catch_response=True) as resp:
            if resp.status_code != 200:
                resp.failure(f"Status {resp.status_code}")

    @tag("read")
    @task(3)
    def get_item(self):
        self.client.get("/items/1", headers=self.headers)

    @tag("write")
    @task(1)
    def create_item(self):
        self.client.post("/items",
            json={"name": "load-test", "value": 42},
            headers=self.headers)
```

运行方式：

```bash
# Install: pip install locust
# Web UI mode
locust -f test_perf.py --host=https://api.example.com

# Headless mode (CI-friendly)
locust -f test_perf.py --headless -u 100 -r 10 --run-time 10m \
  --host=https://api.example.com --csv=results

# -u: total users, -r: spawn rate (users/sec)
```

## 关键指标（RFC 6390 / ISO 25010）

| 指标 | 定义 | 健康范围 |
|------|------|----------|
| **P50（中位数）** | 第 50 百分位响应时间 | < 200ms（API） |
| **P95** | 第 95 百分位响应时间 | < 500ms |
| **P99** | 第 99 百分位响应时间 | < 1000ms |
| **TPS/RPS** | 每秒事务数/请求数 | 按 SLA |
| **错误率** | 失败请求 / 总请求 | < 1% |
| **吞吐** | 每秒传输数据量 | 负载下稳定 |
| **并发用户** | 同时活跃连接数 | 按容量 |
| **Apdex** | (满意 + 可容忍×0.5) / 总数 | > 0.85 |

### Apdex 分数（应用性能指数）

参考：[Apdex Alliance Specification](http://apdex.org/specs.html)

```
Apdex_T = (Satisfied + Tolerating × 0.5) / Total_Samples

Where T = target threshold (e.g., 500ms):
- Satisfied: response ≤ T
- Tolerating: T < response ≤ 4T
- Frustrated: response > 4T
```

| Apdex | 评级 |
|-------|------|
| 0.94–1.00 | 优秀 |
| 0.85–0.93 | 良好 |
| 0.70–0.84 | 一般 |
| 0.50–0.69 | 较差 |
| < 0.50 | 不可接受 |

## 性能分析模板

```markdown
## 📊 Performance Test Report

**Test Type**: Load / Stress / Spike / Soak
**Target System**: {service_name} {version}
**Test Duration**: {duration}
**Max Virtual Users**: {max_vus}

### Results Summary

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| P50 | < 200ms | {val}ms | ✅/❌ |
| P95 | < 500ms | {val}ms | ✅/❌ |
| P99 | < 1000ms | {val}ms | ✅/❌ |
| Max TPS | > 1000 | {val} | ✅/❌ |
| Error Rate | < 1% | {val}% | ✅/❌ |
| Apdex (T=500ms) | > 0.85 | {val} | ✅/❌ |

### Observations
- {finding_1}
- {finding_2}

### Bottleneck Analysis
- **CPU**: {observation}
- **Memory**: {observation}
- **Network I/O**: {observation}
- **Database**: {observation} (slow queries, connection pool)

### Recommendations
1. {recommendation}
```

## 快速 curl 基准

用于简单、无额外依赖的压测采样：

```bash
# Sequential latency sampling (20 requests)
for i in $(seq 1 20); do
  curl -s -o /dev/null -w "%{time_total}" \
    -H "Authorization: Bearer $TOKEN" \
    "$URL/endpoint"
  echo
done | awk '{sum+=$1; if($1>max)max=$1; n++} END{printf "Avg: %.3fs, Max: %.3fs, N: %d\n", sum/n, max, n}'

# Apache Bench (ab) quick test
ab -n 1000 -c 50 -H "Authorization: Bearer $TOKEN" "$URL/endpoint"
```

## 参考

各工具详细配置见 `references` 目录：

- **k6 进阶模式**：`references/k6-patterns.md`
- **Locust 分布式**：`references/locust-distributed.md`
