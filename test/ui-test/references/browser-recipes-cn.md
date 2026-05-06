# UI 测试用的浏览器配方（browse CLI）

可复制粘贴的 `browse` CLI 配方，用于确定性 UI 检查。本地与远程浏览器均适用。

**重要**：`browse eval` **不支持**顶层 `await`。异步操作用 `.then()`，或拆成多次 eval。

## 无障碍审计（axe-core）

两步（先加载脚本，再运行）：

```bash
browse open "TARGET_URL"
browse wait load

# 步骤 1：加载 axe-core
browse eval "const s = document.createElement('script'); s.src = 'https://cdnjs.cloudflare.com/ajax/libs/axe-core/4.10.2/axe.min.js'; document.head.appendChild(s); 'loading'"

# 步骤 2：等待脚本加载
browse wait timeout 3000

# 步骤 3：运行审计
browse eval "axe.run().then(r => JSON.stringify({ violations: r.violations.map(v => ({ id: v.id, impact: v.impact, description: v.description, nodes: v.nodes.length, help: v.helpUrl })), passes: r.passes.length, incomplete: r.incomplete.length }))"
```

结果解读：

- `impact: "critical"` 或 `"serious"` → 必须修
- `impact: "moderate"` 或 `"minor"` → 应该修
- 查看 `helpUrl` 获取修复指引

## 性能指标

```bash
browse open "TARGET_URL"
browse wait load
browse eval "
  const nav = performance.getEntriesByType('navigation')[0];
  const paint = performance.getEntriesByType('paint');
  JSON.stringify({
    domContentLoaded: Math.round(nav?.domContentLoadedEventEnd),
    loadComplete: Math.round(nav?.loadEventEnd),
    firstPaint: Math.round(paint.find(p => p.name === 'first-paint')?.startTime),
    firstContentfulPaint: Math.round(paint.find(p => p.name === 'first-contentful-paint')?.startTime),
    transferSize: nav?.transferSize,
    domInteractive: Math.round(nav?.domInteractive),
  });
"
```

阈值（Doherty + Web Vitals）：

- FCP < 1.8s = 好，< 3s = 需改进，> 3s = 差
- 加载完成 < 3s = SaaS 看板类可接受
- DOM interactive < 400ms = 体感即时（Doherty）

## 坏图检测

```bash
browse open "TARGET_URL"
browse wait load
browse eval "
  const imgs = Array.from(document.querySelectorAll('img'));
  const broken = imgs.filter(i => !i.complete || i.naturalWidth === 0);
  JSON.stringify(broken.map(i => ({ src: i.src, alt: i.alt })));
"
```

## 控制台错误

**重要**：在 `about:blank` 注入后再导航会清空捕获（页面上下文不同）。请用下面方式之一：

### 方法 1：页面加载时检查失败资源（确定性）

```bash
browse open "TARGET_URL"
browse wait load
browse eval "JSON.stringify(performance.getEntries().filter(e => e.entryType === 'resource' && e.responseStatus >= 400).map(e => ({ url: e.name, status: e.responseStatus })))"
```

### 方法 2：交互过程中捕获运行时错误

```bash
browse open "TARGET_URL"
browse wait load

# 在页面内注入捕获
browse eval "window.__logs = []; const orig = { error: console.error, warn: console.warn }; console.error = (...args) => { window.__logs.push({type:'error', text: args.join(' ')}); orig.error(...args); }; console.warn = (...args) => { window.__logs.push({type:'warn', text: args.join(' ')}); orig.warn(...args); }; window.addEventListener('error', e => window.__logs.push({type:'uncaught', text: e.message})); window.addEventListener('unhandledrejection', e => window.__logs.push({type:'rejection', text: String(e.reason)})); 'installed'"

# 与页面交互（点击、提交表单等）
browse click @some-ref
browse eval "JSON.stringify(window.__logs)"
```

这捕获的是**交互中**发生的错误，不是首屏加载。首屏加载错误用方法 1。

## 键盘导航

逐个 Tab 并记录顺序：

```bash
browse open "TARGET_URL"
browse wait load

browse press Tab
browse eval "JSON.stringify({tag: document.activeElement?.tagName, text: document.activeElement?.textContent?.trim().slice(0,40), role: document.activeElement?.getAttribute('role'), ariaLabel: document.activeElement?.getAttribute('aria-label'), hasFocus: (() => { const s = window.getComputedStyle(document.activeElement); return s.outlineStyle !== 'none' || s.boxShadow !== 'none'; })()})"

# 重复 browse press Tab + eval 直到构建完整 Tab 顺序
# activeElement 回到 BODY 时停止（绕回）
```

结果里要核对：

- 每个可交互元素都应出现在 Tab 顺序中
- 顺序应跟随视觉布局（自上而下、从左到右）
- 每个元素的 `hasFocus` 应为 true（可见焦点环）
- 不应有元素被跳过或顺序错乱

## 响应式截图扫一遍

```bash
browse open "TARGET_URL"
browse wait load

# 手机（iPhone SE）
browse viewport 375 812
browse wait timeout 1000
browse screenshot /tmp/mobile.png --full-page

# 平板（iPad）
browse viewport 768 1024
browse wait timeout 1000
browse screenshot /tmp/tablet.png --full-page

# 桌面
browse viewport 1440 900
browse wait timeout 1000
browse screenshot /tmp/desktop.png --full-page
```

截完后用 Read 工具读每张图并评估：

- 手机：有无汉堡菜单？触摸目标是否 ≥44px？内容是否溢出？
- 平板：布局是适配还是单纯缩小？侧栏行为是否正确？
- 桌面：内容宽度是否合理？不要无边际拉满？

## 检查所有链接

```bash
browse open "TARGET_URL"
browse wait load
browse eval "
  const links = Array.from(document.querySelectorAll('a[href]'));
  JSON.stringify(links.map(a => ({
    href: a.href,
    text: a.textContent?.trim().slice(0, 50),
    isExternal: !a.href.startsWith(location.origin),
    opensNewTab: a.target === '_blank'
  })));
"
```

## 检查表单结构

```bash
browse open "TARGET_URL"
browse wait load
browse eval "
  const forms = Array.from(document.querySelectorAll('form'));
  JSON.stringify(forms.map(f => ({
    action: f.action,
    method: f.method,
    inputs: Array.from(f.querySelectorAll('input,select,textarea')).map(i => ({
      name: i.name, type: i.type, required: i.required,
      hasLabel: !!(i.labels?.length || i.getAttribute('aria-label') || i.getAttribute('aria-labelledby')),
      placeholder: i.placeholder
    }))
  })));
"
```

## 检查空状态

导航到无数据的页面/区块并截图：

```bash
browse open "TARGET_URL"  # 例如无会话时的 /sessions
browse wait load
browse screenshot /tmp/empty-state.png --full-page
browse snapshot  # 是否有有帮助的文案/CTA
```

评估：是否有说明？插图？创建首条的 CTA？还是一片空白？
