# 自动化框架

## 高阶框架模式

### Screenplay 模式

```typescript
// 比 POM 更清晰的职责分离
export class Actor {
  constructor(private page: Page) {}
  attemptsTo(...tasks: Task[]) {
    return Promise.all(tasks.map(t => t.performAs(this)));
  }
}

class Login implements Task {
  constructor(private email: string, private password: string) {}
  async performAs(actor: Actor) {
    await actor.page.getByLabel('Email').fill(this.email);
    await actor.page.getByLabel('Password').fill(this.password);
    await actor.page.getByRole('button', { name: 'Login' }).click();
  }
}

// 清晰、可维护的测试代码
await new Actor(page).attemptsTo(new Login('user@test.com', 'pass'));
```

### 关键字驱动测试

```typescript
const keywords = {
  NAVIGATE: (page, url) => page.goto(url),
  CLICK: (page, selector) => page.click(selector),
  TYPE: (page, selector, text) => page.fill(selector, text),
  VERIFY: (page, selector) => expect(page.locator(selector)).toBeVisible(),
};

// 数据驱动执行 — 适合非技术编写者
const steps = [
  { keyword: 'NAVIGATE', args: ['/login'] },
  { keyword: 'TYPE', args: ['#email', 'user@test.com'] },
  { keyword: 'CLICK', args: ['#submit'] },
];

for (const step of steps) await keywords[step.keyword](page, ...step.args);
```

### 基于模型的测试

```typescript
// 状态机定义合法迁移
const cartModel = {
  empty: { addItem: 'hasItems' },
  hasItems: { addItem: 'hasItems', removeItem: 'hasItems|empty', checkout: 'checkingOut' },
  checkingOut: { confirm: 'complete', cancel: 'hasItems' },
};

// 从模型自动生成覆盖路径
const testPaths = generatePathsFromModel(cartModel);
```

## 维护策略

### 自愈合定位器

```typescript
// 多策略查找，自动回退
async function findElement(page: Page, strategies: string[]): Promise<Locator> {
  for (const selector of strategies) {
    const el = page.locator(selector);
    if (await el.count() > 0) return el;
  }
  throw new Error(`Not found: ${strategies.join(', ')}`);
}

// 用法：最优 -> 次优 -> 兜底
const submit = await findElement(page, [
  '[data-testid="submit"]',     // 最佳：稳定 test ID
  'button:has-text("Submit")',  // 较好：语义
  'button.primary',             // 兜底：CSS
]);
```

### 错误恢复与智能重试

```typescript
// 带恢复动作自动重试点击
async function clickWithRecovery(page: Page, selector: string, retries = 3) {
  for (let i = 0; i < retries; i++) {
    try {
      await page.click(selector, { timeout: 5000 });
      return;
    } catch (e) {
      if (i === retries - 1) throw e;
      await page.reload();
      await page.waitForLoadState('networkidle');
    }
  }
}

// 不稳定操作指数退避
async function retryWithBackoff<T>(fn: () => Promise<T>, retries = 3): Promise<T> {
  for (let i = 0; i < retries; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === retries - 1) throw e;
      await new Promise(r => setTimeout(r, 1000 * Math.pow(2, i)));
    }
  }
}
```

## 扩展策略

### 并行与分布式执行

```typescript
// playwright.config.ts
export default defineConfig({
  workers: process.env.CI ? 8 : 4,
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  
  // 跨机器分片
  shard: process.env.SHARD ? {
    current: parseInt(process.env.SHARD_INDEX),
    total: parseInt(process.env.SHARD_TOTAL),
  } : undefined,
});
```

```yaml
# GitHub Actions：5 个 worker 分发
strategy:
  matrix:
    shard: [1, 2, 3, 4, 5]
steps:
  - run: npx playwright test --shard=${{ matrix.shard }}/5
```

### 资源优化

```typescript
// 复用浏览器上下文加快执行
let browser: Browser;
let context: BrowserContext;

test.beforeAll(async () => {
  browser = await chromium.launch();
  context = await browser.newContext();
});

test('test 1', async () => {
  const page = await context.newPage();
  // 测试逻辑
  await page.close();
});

test.afterAll(async () => {
  await context.close();
  await browser.close();
});
```

## CI/CD 集成

### 完整流水线

```yaml
name: E2E Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npx playwright install --with-deps
      
      - run: npx playwright test --shard=${{ matrix.shard }}/4
        env:
          CI: true
      
      - uses: actions/upload-artifact@v3
        if: always()
        with:
          name: report-${{ matrix.shard }}
          path: playwright-report/
```

### 测试数据工厂

```typescript
export class UserFactory {
  static create(overrides?: Partial<User>): User {
    return {
      id: faker.string.uuid(),
      email: faker.internet.email(),
      name: faker.person.fullName(),
      role: 'user',
      ...overrides,
    };
  }

  static createMany(count: number) {
    return Array.from({ length: count }, () => this.create());
  }
}

// 播种测试数据
test.beforeEach(async ({ page }) => {
  await page.request.post('/api/test/seed', {
    data: { users: UserFactory.createMany(10) },
  });
});
```

## 团队赋能

### 培训计划

```markdown
**Week 1-2**: 框架基础、页面对象、首条测试
**Week 3-4**: 数据驱动、API 集成、CI/CD
**Week 5-6**: 性能、错误处理、扩展
**Ongoing**: Code review、知识分享
```

### Code Review 清单

```markdown
- [ ] 测试独立（无顺序依赖）
- [ ] 语义定位器（getByRole、getByLabel）
- [ ] 合理等待（无随意 sleep）
- [ ] 覆盖错误场景
- [ ] 测试数据清理
- [ ] 测试名有意义
- [ ] 页面对象已更新
```

## 自动化策略

### ROI 计算

```typescript
const manual = { timePerRun: 30, runsPerSprint: 10 };
const automation = { development: 120, maintenance: 5 };

const timeSaved = (manual.timePerRun * manual.runsPerSprint) - automation.maintenance;
const breakEven = Math.ceil(automation.development / timeSaved);
const annualSavings = (timeSaved * 26 - automation.development) / 60; // 小时

// 示例：约 1 个 sprint 回本，年省约 110 小时
```

### 选型标准

```markdown
**适合自动化**: 重复、UI 稳定、关键路径、数据驱动、ROI 为正
**不适合自动化**: 探索、UI 频繁变、一次性、可用性、ROI 为负
```

## 报告与指标

### 自定义 Reporter

```typescript
class MetricsReporter implements Reporter {
  onTestEnd(test: TestCase, result: TestResult) {
    this.sendMetrics({
      name: test.title,
      duration: result.duration,
      status: result.status,
      retries: result.retry,
    });
  }
}
```

## 速查

| 模式 | 最适合 | 复杂度 |
|---------|----------|-----------|
| Page Object | 可复用组件 | 中 |
| Screenplay | 复杂工作流 | 高 |
| Keyword-Driven | 非技术测试人员 | 低 |
| Model-Based | 状态机 | 高 |

| 扩展手段 | 场景 |
|---------|----------|
| Parallel | 缩短时间 |
| Distributed | 大套件 |
| Cloud | 跨浏览器 |
| Resource Reuse | 提速 |

| 工具 | 类别 |
|------|----------|
| Playwright, Cypress | Web E2E |
| Appium, Detox | 移动端 |
| k6, Gatling | 性能 |
