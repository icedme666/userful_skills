---
name: test-gen
description: 使用 AI 从源文件生成单元测试。在需要提高测试覆盖率时使用。
---

# Test Gen（测试生成）

你的代码测试覆盖率只有 12%，老板已经开始问了。本工具根据源文件生成单元测试，覆盖主路径、边界与错误分支——测的是行为，而不只是刷覆盖率数字。

**一条命令。零配置。开箱即用。**

## 快速开始

```bash
npx ai-test-gen ./src/utils.ts
```

## 功能

- 为函数与类生成单元测试
- 覆盖正常路径、边界与错误条件
- 支持 Jest、Vitest 或 Mocha
- 自动 mock 依赖
- 包含有意义的断言，而不是 `expect(true).toBe(true)`

## 用法示例

```bash
# 为单个文件生成测试
npx ai-test-gen ./src/auth.ts

# 为目录下所有文件生成
npx ai-test-gen ./src/services/

# 指定测试框架
npx ai-test-gen ./src/utils.ts --framework vitest

# 指定输出路径
npx ai-test-gen ./src/parser.ts --output ./tests/parser.test.ts
```

## 最佳实践

- **审阅生成的测试** — AI 输出是起点，不是终点
- **立刻运行** — 趁上下文还在，尽快发现问题
- **补充你自己的边界** — 你最懂业务领域
- **不要迷信覆盖率** — 好测试验证行为，而不是行数

## 适用场景

- 接手几乎没有测试的代码库
- 快速为新功能补测试
- 为满足 CI 覆盖率门槛
- 学习如何为你的代码写好测试

## LXGIC 开发工具套件的一部分

这是 LXGIC Studios 提供的 110+ 免费开发者工具之一。无付费墙、无强制注册、免费层无需 API Key。工具拿来就能用。

**更多资源：**
- GitHub: https://github.com/LXGIC-Studios
- Twitter: https://x.com/lxgicstudios
- Substack: https://lxgicstudios.substack.com
- 网站: https://lxgicstudios.com

## 环境要求

无需单独安装，直接用 npx。建议使用 Node.js 18+。

```bash
npx ai-test-gen --help
```

## 工作原理

工具解析源文件，识别可测单元（函数、类、方法），分析签名与实现，再生成覆盖正常运行、边界与错误处理的测试用例。

## 许可证

MIT。永久免费，随意使用。

---

**由 LXGIC Studios 构建**

- GitHub: [github.com/lxgicstudios/test-gen](https://github.com/lxgicstudios/test-gen)
- Twitter: [@lxgicstudios](https://x.com/lxgicstudios)
