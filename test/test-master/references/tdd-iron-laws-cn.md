# TDD 铁律

---

## 根本原则

> **没有先失败的测试，就不写生产代码。**

没有商量余地。若你先写了生产代码才补测试，删掉重来。无一例外。

---

## 三条铁律

### 铁律 1：基本规则

> 「除非为了让一个失败测试通过，否则不要写任何生产代码。」

每一行生产代码都必须有对应测试，且满足：

1. 测试先写
2. 曾观察到失败
3. 因这段代码而通过

### 铁律 2：靠观察证明

> 「你没看过测试失败，就不知道它测的是不是对的东西。」

必须执行的验证步骤：

- 写测试
- 运行并**观察到失败**
- 确认失败信息有意义
- 然后再实现修复

从未见过失败的测试什么也证明不了。

### 铁律 3：最终规则

> 「有生产代码 → 必先有曾失败的测试。否则 → 不是 TDD。」

没有中间地带。没有「先写代码再补一堆测试」这回事，那不算测试驱动开发。

---

## 红-绿-重构循环

### 红：写一个最小失败测试

```typescript
// 从最小可失败测试开始
it('should return 0 for empty array', () => {
  expect(sum([])).toBe(0);
});
// 运行: ✗ FAIL - sum is not defined
```

**要求：**

- 一次只加一个测试
- 范围最小
- 失败信息清晰
- 亲眼看到红

### 绿：实现最简单能通过代码

```typescript
// 只写够通过当前测试的代码
function sum(numbers: number[]): number {
  return 0;
}
// 运行: ✓ PASS
```

**要求：**

- 实现尽可能简单
- 不加额外功能
- 不做优化
- 先让它绿

### 重构：保持全绿前提下改进

```typescript
// 测试仍绿时改进代码
function sum(numbers: number[]): number {
  return numbers.reduce((acc, n) => acc + n, 0);
}
// 运行: ✓ PASS（仍然）
```

**要求：**

- 测试必须保持绿
- 消除重复
- 提升可读性
- 不加新行为

---

## 应拒绝的常见借口

这些想法说明你要违反 TDD：

| 借口 | 为何错误 |
|-----------------|----------------|
| 「我手动测一下很快」 | 手动测挡不住回归 |
| 「我先写代码省时间再补测」 | 会漏边界、会测实现而非行为 |
| 「太简单了不用测」 | 简单代码也会改；测试是契约文档 |
| 「代码都写好了不能删」 | 沉没成本；该删就删 |
| 「我以前写过，肯定对」 | 记忆不是文档 |
| 「赶时间」 | 技术债往往比 TDD 更贵 |

---

## 实践应用

### 新功能起步

```typescript
// 1. 红：为最简单行为写失败测试
describe('UserValidator', () => {
  it('should reject empty email', () => {
    expect(validateEmail('')).toBe(false);
  });
});

// 2. 绿：最小实现通过
function validateEmail(email: string): boolean {
  return email.length > 0;
}

// 3. 红：下一个失败测试
it('should reject email without @', () => {
  expect(validateEmail('invalid')).toBe(false);
});

// 4. 绿：扩展以通过两条测试
function validateEmail(email: string): boolean {
  return email.length > 0 && email.includes('@');
}

// 继续循环...
```

### 修 Bug

```typescript
// 1. 红：写暴露 bug 的测试
it('should handle negative numbers in sum', () => {
  expect(sum([-1, -2, -3])).toBe(-6);
});
// 运行: ✗ FAIL - got 0 instead of -6

// 2. 绿：修复
function sum(numbers: number[]): number {
  return numbers.reduce((acc, n) => acc + n, 0);
}
// 运行: ✓ PASS

// Bug 已修且防回归
```

---

## 完成前自检清单

在声称代码完成前：

- [ ] 每个生产函数都有对应测试
- [ ] 每个测试都先于实现编写
- [ ] 每个测试都先被观察到失败
- [ ] 测试验证行为，不是实现细节
- [ ] 重构时保持全部测试绿
- [ ] 不存在无测试支撑的生产代码

---

*内容改编自 [obra/superpowers](https://github.com/obra/superpowers)（Jesse Vincent @obra），MIT License。*
