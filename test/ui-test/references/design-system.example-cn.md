# 设计系统参考（示例）

> **本文件仅为示例。** 复制为 `design-system.md` 并替换为你们品牌的 token。ui-test 技能以 `design-system.md`（不是本文件）作为视觉一致性检查的基准。
>
> ```bash
> cp references/design-system.example.md references/design-system.md
> # 然后编辑 design-system.md 填入你们的品牌值
> ```

---

下面是 Browserbase 设计系统，作为**格式与详细程度**的参考。

## 品牌色

```
brand-primary: #F03603   （亮橙红 — 主品牌色）
brand-blue:    #4DA9E4   （运行中/活跃态）
brand-yellow:  #F4BA41   （警告、高亮）
brand-purple:  #9C71F0   （点缀）
brand-pink:    #EC679B   （点缀）
brand-green:   #90C94D   （成功/完成）
brand-black:   #100D0D   （正文、悬停）
brand-gray:    #514F4F   （边框、次要文字）
brand-white:   #F9F6F4   （暖灰白背景）
```

### 语义色用法

| 状态 | 颜色 | Hex |
|-------|-------|-----|
| 成功/完成 | brand-green | #90C94D |
| 运行中/活跃 | brand-blue | #4DA9E4 |
| 警告/超时 | brand-yellow | #F4BA41 |
| 错误/失败 | brand-primary | #F03603 |
| 中性 | brand-gray | #514F4F |

### UI 元素

- **主操作**：brand-primary (#F03603)
- **主按钮悬停**：brand-black (#100D0D)
- **主按钮上文字**：白 (#FFFFFF)
- **边框**：brand-gray (#514F4F) 或 gray-200 (#edebeb)
- **背景**：白 (#FFFFFF) 或 brand-white (#F9F6F4)

## 字体

- **正文**：Inter 400/500/600/700（Google Fonts）
- **展示/品牌**：PP Supply Sans（自定义，woff2 加载）
- **代码**：JetBrains Mono（等宽）
- **正文默认**：14px（`text-sm`）
- **标签**：14px medium（`text-sm font-medium`）
- **徽章**：12px semibold（`text-xs font-semibold`）

## 圆角

基于 `--radius: 6px` 的分级：

| Token | 尺寸 | 用途 |
|-------|------|-------|
| `rounded-none` | 0px | 品牌向前的按钮（browserbase 变体） |
| `rounded-[2px]` | 2px | 徽章、小指示器 |
| `rounded-sm` | 4px | **最常见** — 按钮、输入、卡片 |
| `rounded-md` | 6px | 中等容器 |
| `rounded-lg` | 8px | 提示、大模态 |
| `rounded-full` | 100% | 状态点、头像 |

## 间距

4px 基准单位。常见模式：

- `p-2` / `px-2` / `py-2` — 8px
- `p-3` / `px-3` / `py-3` — 12px（很常用）
- `p-4` / `px-4` / `py-4` — 16px（很常用）
- `gap-2` — 8px，`gap-3` — 12px，`gap-4` — 16px

## 组件模式

### 按钮

| 变体 | 背景 | 悬停 | 圆角 |
|---------|-----------|-------|---------------|
| `browserbase` | #F03603 | #100D0D | `rounded-none` |
| `default` | primary 背景 | 更深 | `rounded-sm` |
| `destructive` | 红 | 更深红 | `rounded-sm` |
| `outline` | 透明 | gray-100 | `rounded-sm` |
| `ghost` | 透明 | accent 背景 | `rounded-sm` |

**尺寸**：default=40px（h-10），sm=36px（h-9），lg=44px（h-11），icon=40×40

### 输入框

- 高度：40px（`h-10`）
- 边框：`border border-brand-gray`（#514F4F）
- 圆角：`rounded-sm`（4px）
- 内边距：`px-3 py-2`
- 聚焦：`ring-2 ring-ring ring-offset-2`

### 徽章

- 圆角：`rounded-[2px]`（2px）
- 内边距：`px-2.5 py-0.5`
- 字体：`text-xs font-semibold`

### 卡片

- 圆角：`rounded-sm`（4px）
- 边框：`border border-gray-200`
- 内边距：`p-4`

### 状态点

- 尺寸：`h-2 w-2`
- 形状：`rounded-full`
- 颜色：与上文语义状态色一致

## 聚焦态

所有可交互元素：

```
focus-visible:outline-none
focus-visible:ring-2
focus-visible:ring-ring
focus-visible:ring-offset-2
```

## 禁用态

```
disabled:pointer-events-none
disabled:cursor-not-allowed
disabled:opacity-50
```

## 视觉原则

- **边框优于阴影** — Browserbase 倾向用边框分隔，少用 box-shadow
- **锐利品牌边** — 品牌 CTA 用 `rounded-none`（尖角）
- **暖中性色** — 背景用暖灰白 (#F9F6F4)，非纯白
- **基于 class 的暗色** — `<html>` 上 `.dark` class
- **4px 间距栅格** — 所有间距应为 4px 的倍数
