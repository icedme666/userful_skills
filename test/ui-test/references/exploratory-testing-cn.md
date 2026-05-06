# 探索性测试

探索性测试由智能体驱动：用 `browse` 命令在应用中自由导航，决定点什么、试什么、哪里看起来不对——像人工 QA。

## 运作方式

与套件化执行（针对固定路由的结构化测试）不同，探索性测试是开放式的。智能体用 `browse snapshot` 理解页面，判断下一步，执行动作，观察结果。

## 工作流

```
1. browse open "TARGET_URL"
2. browse snapshot          → 理解页面上有什么
3. browse screenshot        → 看长什么样（用 Read 读截图）
4. 决策：哪里不对？该试什么？
5. browse click/fill/press  → 交互
6. browse snapshot          → 观察结果
7. 重复 4–6，在应用中自由导航
```

## 要关注什么

### 第一印象（约 30 秒）

- 页面目的是否一眼能懂？
- 视觉层次是否清晰？
- 是否有错位、损坏或违和感？
- 控制台是否有错误？（`browse eval "JSON.stringify(window.__logs || [])"`）

### 导航

- 从当前页能否到达各主要区块？
- 后退是否可用？
- 面包屑是否准确？
- 是否有死胡同（无法离开的页面）？
- Logo 是否链回首页？

### 表单压力

- 空表单直接提交
- 极长文本（200+ 字符）
- 特殊字符：`<script>alert('xss')</script>`、`"引号"`、`emoji 🎉`
- 快速双击提交按钮
- Tab 遍历所有字段 — 顺序是否合理？
- 校验失败时如何？错误是否有帮助？

### 状态持久

- 表单填一半离开再回来 — 数据是否保留？
- 创建一条后刷新 — 是否还在？
- 设好筛选后刷新 — 筛选是否保留？
- 打开模态按 Escape — 是否干净关闭？

### 边缘场景

- 无数据时空状态长什么样？
- 访问不存在 URL（404）如何？
- 会话过期 / 未登录如何？
- 视口缩到手机 — 是否仍可用？

### 性能体感

- 页面感觉快还是拖？
- 慢操作是否有加载指示？
- 内容是弹出还是平滑载入？

## 探索性测试报告格式

每条发现：

```
FINDING: [简述]
SEVERITY: critical / high / medium / low
ROUTE: /path/where/found
EVIDENCE: [截图路径或快照摘录]
RECOMMENDATION: [具体修复建议]
```

示例：

```
FINDING: 设置页 —「重新生成 API Key」按钮无确认对话框
SEVERITY: high
ROUTE: /orgs/:slug/:projectId/settings/general
EVIDENCE: 点击「重新生成」后密钥立即变更，无任何警告
RECOMMENDATION: 增加确认框：「将使现有密钥失效，确定吗？」
```
