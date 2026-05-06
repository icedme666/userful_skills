---
name: "APITester Agent-Driven API Testing"
description: "测试 API 端点并记录响应。用自然语言定义测试、运行并获得格式化结果。智能体驱动的 Postman 替代方案。"
author: "@TheShadowRose"
version: "1.0.0"
tags: ["api-tester"]
license: "MIT"
---

# APITester — 智能体驱动 API 测试

测试 API 端点并记录响应。用自然语言定义测试、运行并获得格式化结果。智能体驱动的 Postman 替代方案。

---

用自然语言定义 API 测试 → 运行 → 获得文档化结果。

## 用法

```yaml
tests:
  - name: "Get all users"
    method: GET
    url: "https://api.example.com/users"
    expect:
      status: 200
      body_contains: "users"

  - name: "Create user"
    method: POST
    url: "https://api.example.com/users"
    body:
      name: "Test User"
      email: "test@example.com"
    expect:
      status: 201
```

## 测试结果示例

```
API Test Results — 2026-02-28
✅ Get all users        200 OK    145ms
✅ Create user          201 OK    230ms
❌ Delete user          403 FORBIDDEN
✅ Update user          200 OK    189ms

Pass: 3/4 (75%) | Avg response: 188ms
```

## 特性

- **YAML 测试定义** — 无需写代码  
- **变量链式传递** — 在后续请求中使用响应值  
- **环境配置** — dev、staging、prod  
- **自动文档** — 由测试结果生成 API 文档  
- **并行执行** — 独立测试可并发运行  
- **报告生成** — HTML、JSON 或 Markdown  

---

## ⚠️ 免责声明

本软件按「原样」提供，不提供任何明示或暗示担保。

**使用风险自负。**

- 作者不对因使用或滥用本软件导致的损害、损失或后果承担责任 — 包括但不限于财务损失、数据丢失、安全事件、业务中断或任何间接/后果性损害。  
- 本软件不构成财务、法律、交易或专业建议。  
- 用户须自行评估是否适合其场景、环境与风险承受力。  
- 不保证准确性、可靠性、完整性或适用于特定目的。  
- 作者不对第三方使用、修改或分发本软件的方式负责。  

下载、安装或使用本软件即表示你已阅读本免责声明并同意自担风险使用。

**数据声明：** 本软件在本地处理与存储数据。作者不对因软件缺陷、系统故障或用户操作导致的数据丢失、损坏或未授权访问负责。重要数据请自行独立备份。除非用户显式配置，本软件不会向外部传输数据。

---

## 支持与链接

| | |
|---|---|
| 🐛 **缺陷报告** | TheShadowyRose@proton.me |
| ☕ **Ko-fi** | [ko-fi.com/theshadowrose](https://ko-fi.com/theshadowrose) |
| 🛒 **Gumroad** | [shadowyrose.gumroad.com](https://shadowyrose.gumroad.com) |
| 🐦 **Twitter** | [@TheShadowyRose](https://twitter.com/TheShadowyRose) |
| 🐙 **GitHub** | [github.com/TheShadowRose](https://github.com/TheShadowRose) |
| 🧠 **PromptBase** | [promptbase.com/profile/shadowrose](https://promptbase.com/profile/shadowrose) |

*基于 [OpenClaw](https://github.com/openclaw/openclaw) 构建 — 感谢支持。*

---

🛠️ **需要定制？** 定制 OpenClaw 智能体与技能起价 $500。能说清需求就能做 → [在 Fiverr 联系我](https://www.fiverr.com/s/jjmlZ0v)
