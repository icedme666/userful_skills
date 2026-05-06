# 测试反模式

---

## 核心原则

> **「测代码在做什么，不要测 mock 在做什么。」**

若测试验证的是 mock 行为而非真实功能，会带来虚假信心，却抓不到真实 bug。

---

## 五大反模式

### 反模式 1：测 Mock 行为

**问题：** 验证 mock 是否存在、是否被调用，而不是测真实组件输出。

```typescript
// ❌ 不好：在测 mock，不是行为
it('should call the API', () => {
  const mockApi = jest.fn().mockResolvedValue({ data: 'test' });
  const service = new UserService(mockApi);

  service.getUser(1);

  expect(mockApi).toHaveBeenCalledWith(1); // 在测 mock，不是结果
});
```

```typescript
// ✅ 好：测真实行为
it('should return user data from API', async () => {
  const mockApi = jest.fn().mockResolvedValue({ id: 1, name: 'Alice' });
  const service = new UserService(mockApi);

  const user = await service.getUser(1);

  expect(user.name).toBe('Alice'); // 测真实输出
});
```

**对策：** 验证真实组件输出。若只能断言 mock 调用，反思该测试是否还有价值。

---

### 反模式 2：生产代码里的「仅测试用」方法

**问题：** 仅为测试 setup/cleanup 在生产类上增加方法。

```typescript
// ❌ 不好：生产代码被测试关切污染
class UserCache {
  private cache: Map<number, User> = new Map();

  getUser(id: number): User | undefined {
    return this.cache.get(id);
  }

  // 此方法仅因测试存在
  _resetForTesting(): void {
    this.cache.clear();
  }
}
```

```typescript
// ✅ 好：测试工具与生产分离
// production/UserCache.ts
class UserCache {
  private cache: Map<number, User> = new Map();

  getUser(id: number): User | undefined {
    return this.cache.get(id);
  }
}

// test/helpers.ts
function createFreshCache(): UserCache {
  return new UserCache(); // 每条测试新实例
}
```

**对策：** 把清理逻辑放到测试工具函数；每条测试用新实例，而非 reset 方法。

---

### 反模式 3：不理解就乱 Mock

**问题：** 过度 mock 且不理解副作用，测试全绿却掩盖真实问题。

```typescript
// ❌ 不好：不理解就 mock 一切
it('should process order', async () => {
  jest.mock('./inventory');
  jest.mock('./payment');
  jest.mock('./shipping');
  jest.mock('./notifications');

  const result = await processOrder(order);

  expect(result.success).toBe(true); // 我们到底测了什么？
});
```

```typescript
// ✅ 好：有策略地 mock，尽量用真实组件
it('should process order with real inventory check', async () => {
  // 对测试库使用真实库存服务
  const inventory = new InventoryService(testDb);

  // 只 mock 外部服务
  const payment = mockPaymentGateway();

  const processor = new OrderProcessor(inventory, payment);
  const result = await processor.process(order);

  expect(result.success).toBe(true);
  expect(await inventory.getStock(order.itemId)).toBe(originalStock - 1);
});
```

**对策：** 先用真实实现跑通以理解行为；再在合适层次 mock——外部服务，而非内部逻辑。

---

### 反模式 4：不完整的 Mock

**问题：** Mock 响应缺字段，生产代码下游却依赖这些字段。

```typescript
// ❌ 不好：mock 不完整
const mockUserApi = jest.fn().mockResolvedValue({
  id: 1,
  name: 'Test User'
  // 缺少：email、createdAt、permissions、settings...
});

// 测试过了，但生产访问 user.email 时崩溃
```

```typescript
// ✅ 好：与真实 API 结构一致的完整 mock
const mockUserApi = jest.fn().mockResolvedValue({
  id: 1,
  name: 'Test User',
  email: 'test@example.com',
  createdAt: '2024-01-01T00:00:00Z',
  permissions: ['read', 'write'],
  settings: {
    theme: 'light',
    notifications: true
  }
});

// 或使用工厂
const mockUserApi = jest.fn().mockResolvedValue(
  createMockUser({ name: 'Test User' }) // 工厂补全默认值
);
```

**对策：** 镜像真实 API 的完整结构；用工厂生成带合理默认的完整 mock 对象。

---

### 反模式 5：集成测试当「事后补充」

**问题：** 把测试当成可选收尾，而非开发不可分割的一部分。

```typescript
// ❌ 不好：「以后再补测试」
// Day 1: 写 500 行代码
// Day 2: 再写 500 行
// Day 3: 「要上线了，测试等等」
// Day 30: 线上灾难级 bug
// Day 31: 「为啥没测试？」
```

```typescript
// ✅ 好：测试是实现的一部分
// 先写失败测试
it('should reject duplicate usernames', async () => {
  await createUser({ username: 'alice' });

  await expect(createUser({ username: 'alice' }))
    .rejects.toThrow('Username already exists');
});

// 再让它通过
async function createUser(data: UserInput): Promise<User> {
  const existing = await db.users.findByUsername(data.username);
  if (existing) {
    throw new Error('Username already exists');
  }
  return db.users.create(data);
}

// 功能与测试一起交付
```

**对策：** 遵循 TDD——测试是实现，不是文档。没有测试就不算「做完」。

---

## 自检清单

对照下列信号检查测试：

| 警告信号 | 反模式 |
|-------------|--------------|
| 只 `expect(mock).toHaveBeenCalled()`，不测输出 | 测 mock 行为 |
| 生产代码里有 `_` 开头或 `ForTesting` 方法 | 仅测试用方法 |
| 每个依赖都被 mock | 不理解就 mock |
| Mock 只返回 `{ success: true }` | Mock 不完整 |
| 功能上线数周后才补测试文件 | 测试当后话 |

---

## 速查

| 反模式 | 症状 | 修复 |
|-------------|---------|-----|
| 测 mock | 只有 mock 断言，无行为断言 | 断言真实输出 |
| 仅测试用方法 | 生产里有 `_reset()`、`_setForTest()` | 用新实例 |
| 过度 mock | 单测 10+ mock | 先用真实依赖理解 |
| Mock 不完整 | 极简桩响应 | 用工厂，贴近真实 |
| 测试当后话 | 功能无测上线 | 从一开始 TDD |

---

*内容改编自 [obra/superpowers](https://github.com/obra/superpowers)（Jesse Vincent @obra），MIT License。*
