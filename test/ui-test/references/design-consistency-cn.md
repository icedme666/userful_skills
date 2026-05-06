# 设计一致性

检查变更后的 UI 是否与应用其余部分在视觉上**一致**。用于抓「能用但看着不对」——间距、颜色、圆角、组件样式不一致。

### 若存在 `references/design-system.md`

用户已记录设计 token 与约定，以此为**基准**。（格式示例见 `references/design-system.example.md`。）

```bash
# 阅读设计系统
cat references/design-system.md
# 或：cat .claude/skills/ui-test/references/design-system.md

# 对变更页截图并对照文档中的模式
browse screenshot
# 对比：间距是否符合栅格？颜色是否来自色板？字重是否正确？
```

任何与文档系统的偏离记为 `STEP_FAIL`：

```
STEP_FAIL|design-spacing|设计系统规定 8px 栅格 → 新模态用 6px gap
STEP_FAIL|design-button|设计系统：destructive 按钮为 outline → 新删除按钮为实心红
```

### 若无设计系统 — 从应用里学

在测变更页之前，对 **2–3 个未变更页面**截图建立基线：

```bash
# 步骤 1：从已有页面抓基线
browse open http://localhost:3000/
browse screenshot
# 注意：间距节奏、圆角、字号、按钮样式、色板

browse open http://localhost:3000/settings  # 或其他成熟页面
browse screenshot
# 注意：相同模式 — 确认一致

# 步骤 2：再访问变更页
browse open http://localhost:3000/changed-page
browse screenshot
# 与基线对比：是否符合既有模式？
```

关注：

- **间距节奏** — 新 UI 的 gap/padding 是否与既有页面一致？
- **圆角** — rounded-sm / md / lg 是否统一？
- **按钮样式** — primary/secondary/destructive 模式是否相同？
- **排版** — 标题字号、字重、正文大小是否一致？
- **颜色** — 同一套色板？语义色是否一致（红=错误、绿=成功）？
- **组件模式** — 其他页用行内确认，新页是否突然改成模态？

结构化报告：

```
STEP_PASS|design-consistency|新侧栏与 /sessions 既有侧栏使用相同 border-l、bg-white、阴影模式
STEP_FAIL|design-inconsistency|既有页面卡片用 rounded-lg → 新组件用 rounded-sm
```

设计一致性属于**视觉判断**——断言类型里最弱的一种。务必写明对比对象（哪一页、哪一元素、哪一属性）。
