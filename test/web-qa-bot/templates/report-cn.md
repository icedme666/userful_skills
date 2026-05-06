# {{title}}

**生成时间：** {{timestamp}}
**URL：** {{url}}

## 摘要

| 指标 | 数值 |
|--------|-------|
| 总测试数 | {{total}} |
| 通过 | {{passed}} |
| 失败 | {{failed}} |
| 跳过 | {{skipped}} |
| 警告 | {{warnings}} |
| 通过率 | {{passRate}}% |
| 耗时 | {{duration}} |

## 测试结果

{{#each tests}}
### {{name}}

**状态：** {{status}}
**耗时：** {{duration}}ms

{{#if error}}
**错误：** {{error}}
{{/if}}

{{#if steps.length}}
#### 步骤

{{#each steps}}
- {{#if (eq status "pass")}}✓{{else}}✗{{/if}} {{name}}{{#if error}} - {{error}}{{/if}}
{{/each}}
{{/if}}

{{#if consoleEvents.length}}
#### 控制台事件

{{#each consoleEvents}}
- [{{type}}] {{text}}
{{/each}}
{{/if}}

---

{{/each}}

## 控制台错误摘要

{{#if hasErrors}}
{{#each uniqueErrors}}
- `{{this}}`
{{/each}}
{{else}}
未检测到控制台错误。
{{/if}}

---

*报告由 [web-qa-bot](https://github.com/NextFrontierBuilds/web-qa-bot) 生成*
