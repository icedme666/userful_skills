# QA 方法论

## 手工测试类型

### 探索性测试

```markdown
**Charter**: 探索 {feature}，聚焦 {aspect}
**Duration**: 60-90 min
**Mission**: 在 {specific functionality} 中找缺陷

Test Ideas:
- 边界条件与边缘场景
- 错误处理与恢复
- 用户流程变体
- 集成点

Findings:
1. [HIGH] {Issue + impact}
2. [MED] {Issue + impact}

Coverage: {Areas explored} | Risks: {Identified risks}
```

### 可用性测试

```markdown
**Task**: 用户能否直观完成 {action}？
**Metrics**: 完成时间、犯错次数、满意度（1-5）
**Success**: 80% 在 5 分钟内无帮助完成

Observations:
- 在 {step} 导航困惑
- 用户期望 {A} 却得到 {B}
- 正面：{feature feedback}
```

### 无障碍测试（WCAG 2.1 AA）

```typescript
test('accessibility compliance', async ({ page }) => {
  // 键盘导航
  await page.keyboard.press('Tab');
  expect(['A', 'BUTTON', 'INPUT']).toContain(
    await page.evaluate(() => document.activeElement.tagName)
  );
  
  // ARIA 标签
  expect(await page.getByRole('button').first().getAttribute('aria-label')).toBeTruthy();
  
  // 颜色对比（axe-core）
  const violations = await page.evaluate(async () => {
    const axe = await import('axe-core');
    return (await axe.run()).violations;
  });
  expect(violations).toHaveLength(0);
});
```

### 本地化测试

```markdown
**Test**: {language/locale} 下的 {Feature}
- [ ] 文案无截断
- [ ] 日期/时间/货币格式正确
- [ ] 从右到左布局（阿拉伯语、希伯来语）
- [ ] 字符编码 UTF-8
- [ ] 排序符合区域设置
```

### 兼容性矩阵

```markdown
| Browser | Version | OS | Status |
|---------|---------|----|--------|
| Chrome | Latest | Win/Mac | ✓ |
| Firefox | Latest | Win/Mac | ✓ |
| Safari | Latest | macOS/iOS | ✓ |
| Edge | Latest | Windows | ✓ |
```

## 测试设计技术

### 成对测试（Pairwise）

```typescript
// 高效覆盖参数两两组合
const pairwiseTests = [
  { browser: 'chrome', os: 'windows', lang: 'en' },
  { browser: 'firefox', os: 'mac', lang: 'es' },
  { browser: 'safari', os: 'windows', lang: 'fr' },
  // 用最少用例覆盖所有参数对
];
```

### 基于风险的测试

```markdown
| Risk | Probability | Impact | Priority | Test Effort |
|------|-------------|--------|----------|-------------|
| Critical | High | High | P0 | 穷尽 |
| High | Med-High | High | P1 | 全面 |
| Medium | Low-Med | Med | P2 | 标准 |
| Low | Low | Low | P3 | 仅冒烟 |
```

## 缺陷管理

### 根因分析（5 Whys）

```markdown
1. 为何出现缺陷？{User input not validated}
2. 为何未校验？{Validation logic missing}
3. 为何缺失？{Requirement unclear}
4. 为何需求不清？{Acceptance criteria incomplete}
5. 为何验收不完整？{No QA review in planning}

**Root Cause**: 需求阶段未纳入 QA
**Prevention**: 所有规划会议邀请 QA
```

### 缺陷报告模板

```markdown
## [CRITICAL] {Defect Title}

**Steps to Reproduce**:
1. {Step 1}
2. {Step 2}

**Expected**: {Should happen}
**Actual**: {Actually happens}
**Impact**: {Business/user impact}
**Root Cause**: {Why it happened}
**Fix**: {Recommended solution}
```

## 质量指标

### 关键计算

```typescript
// 缺陷移除效率（目标: >95%）
const dre = (defectsInTesting / (defectsInTesting + defectsInProd)) * 100;

// 缺陷泄漏（目标: <5%）
const leakage = (defectsInProd / totalDefects) * 100;

// 测试有效性（目标: >90%）
const effectiveness = (defectsFoundByTests / totalDefects) * 100;

// 自动化 ROI
const roi = (timeSaved - maintenanceCost - developmentCost) / developmentCost;
```

### 质量看板

```markdown
| Metric | Target | Actual | Trend | Status |
|--------|--------|--------|-------|--------|
| Coverage | >80% | 87% | ↑ | ✓ |
| Defect Leakage | <5% | 3% | ↓ | ✓ |
| Automation | >70% | 68% | ↑ | ⚠ |
| Critical Defects | 0 | 0 | → | ✓ |
| MTTR | <48h | 36h | ↓ | ✓ |
```

## 持续测试与左移

### 左移活动

```markdown
**Early Testing**:
- 评审需求可测性
- 设计阶段编写用例
- TDD：与代码同步单测
- CI 流水线自动化测试
- 提交时静态分析
- 合并前安全扫描

**Benefits**: 修复成本低约 10 倍，反馈更快
```

### 反馈周期目标

```typescript
const feedbackCycle = {
  unitTests: '< 5 min',       // 保存时
  integration: '< 15 min',    // 提交时
  e2e: '< 30 min',            // PR 时
  regression: '< 2 hours',    // 夜间
};
```

## 质量倡导

### 质量门禁

```markdown
## Production Release Gate

**Must Pass (Blockers)**:
- [ ] 零严重缺陷
- [ ] 覆盖率 >80%
- [ ] 所有 P0/P1 测试通过
- [ ] 性能满足 SLA
- [ ] 安全扫描无阻塞项
- [ ] 无障碍 WCAG AA

**Decision**: GO | NO-GO | GO with exceptions
```

### 团队培训计划

```markdown
**Week 1-2**: 测试基础
**Week 3-4**: 自动化入门
**Week 5-6**: 进阶（性能、安全、API）
**Ongoing**: 最佳实践、工具更新
```

## 测试计划

### 测试计划模板

```markdown
## Test Plan: {Feature}

**Scope**: {What to test}
**Types**: Unit, Integration, E2E, Perf, Security
**Resources**: {Team allocation}
**Dependencies**: {Prerequisites}
**Schedule**: {Timeline}
**Entry Criteria**: {Start conditions}
**Exit Criteria**: {Completion conditions}
**Risks**: {Identified risks + mitigation}
```

### 环境策略

```markdown
| Env | Purpose | Data | Refresh | Access |
|-----|---------|------|---------|--------|
| Dev | Development | Synthetic | On-demand | All |
| Test | QA testing | Test data | Daily | QA |
| Stage | Pre-prod | Prod-like | Weekly | Limited |
| Prod | Live | Real | N/A | Ops |
```

## 速查

| 测试类型 | 时机 | 时长 |
|--------------|------|----------|
| 探索性 | 新功能 | 60-120 min |
| 可用性 | UI 变更 | 2-4 hours |
| 无障碍 | 每次发布 | 1-2 hours |
| 本地化 | 多区域 | 1 day/locale |

| Metric | Excellent | Good | Needs Work |
|--------|-----------|------|------------|
| Coverage | >90% | 70-90% | <70% |
| Leakage | <2% | 2-5% | >5% |
| Automation | >80% | 60-80% | <60% |
| MTTR | <24h | 24-48h | >48h |
