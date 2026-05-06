# 性能测试

## k6 负载测试

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 20 },   // 升至 20 用户
    { duration: '1m', target: 20 },    // 维持 20 用户
    { duration: '30s', target: 0 },    // 降压
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% 请求 <500ms
    http_req_failed: ['rate<0.01'],    // 错误率 <1%
  },
};

export default function () {
  const res = http.get('http://localhost:3000/api/users');

  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });

  sleep(1);
}
```

## 压力测试

```javascript
export const options = {
  stages: [
    { duration: '2m', target: 100 },   // 升至 100 用户
    { duration: '5m', target: 100 },   // 维持
    { duration: '2m', target: 200 },   // 推到 200
    { duration: '5m', target: 200 },   // 维持
    { duration: '2m', target: 0 },     // 降压
  ],
};
```

## 尖峰测试

```javascript
export const options = {
  stages: [
    { duration: '10s', target: 10 },   // 正常负载
    { duration: '1m', target: 10 },
    { duration: '10s', target: 200 },  // 尖峰
    { duration: '3m', target: 200 },
    { duration: '10s', target: 10 },   // 回落
    { duration: '3m', target: 10 },
    { duration: '10s', target: 0 },
  ],
};
```

## 带认证的 API 测试

```javascript
import http from 'k6/http';

export function setup() {
  const loginRes = http.post('http://localhost:3000/api/login', {
    email: 'test@test.com',
    password: 'password',
  });
  return { token: loginRes.json('token') };
}

export default function (data) {
  const params = {
    headers: { Authorization: `Bearer ${data.token}` },
  };

  http.get('http://localhost:3000/api/protected', params);
}
```

## 阈值参考

```javascript
thresholds: {
  // 响应时间
  http_req_duration: ['p(95)<500', 'p(99)<1000'],

  // 错误率
  http_req_failed: ['rate<0.01'],

  // 吞吐
  http_reqs: ['rate>100'],

  // 自定义指标
  'http_req_duration{name:login}': ['p(95)<200'],
}
```

## 速查

| 指标 | 说明 |
|--------|-------------|
| `http_req_duration` | 响应时间 |
| `http_req_failed` | 失败请求率 |
| `http_reqs` | 请求速率 |
| `p(95)` | 第 95 百分位 |
| `rate` | 每秒速率 |

| 测试类型 | 目的 |
|-----------|---------|
| Load | 预期正常负载 |
| Stress | 找崩溃点 |
| Spike | 突发流量 |
| Soak | 长时间稳定性 |
