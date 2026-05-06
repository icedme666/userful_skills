---
name: playwright-cli
description: 通过 Playwright CLI 进行浏览器自动化。打开页面、与元素交互、截图等。适合编码智能体与自动化测试流程。
metadata: {"clawdbot":{"emoji":"🎭","requires":{"bins":["playwright-cli"]},"install":[{"id":"node","kind":"node","package":"@playwright/mcp","bins":["playwright-cli"],"label":"安装 Playwright CLI (npm)"}]}}
---

# Playwright CLI

基于 Playwright 的浏览器自动化。面向编码智能体、省 token 的命令行接口。

## 安装

```bash
npm install -g @playwright/mcp@latest
playwright-cli --help
```

## 核心命令

| 命令 | 说明 |
|---------|-------------|
| `playwright-cli open <url>` | 在浏览器中打开 URL |
| `playwright-cli close` | 关闭页面 |
| `playwright-cli type <text>` | 在可编辑元素中输入文本 |
| `playwright-cli click <ref> [button]` | 点击元素 |
| `playwright-cli dblclick <ref> [button]` | 双击 |
| `playwright-cli fill <ref> <text>` | 向输入框填入文本 |
| `playwright-cli drag <startRef> <endRef>` | 拖放 |
| `playwright-cli hover <ref>` | 悬停 |
| `playwright-cli check <ref>` | 勾选复选框/单选 |
| `playwright-cli uncheck <ref>` | 取消勾选 |
| `playwright-cli select <ref> <val>` | 选择下拉选项 |
| `playwright-cli snapshot` | 捕获页面快照以获取 ref |

## 导航

```bash
playwright-cli go-back           # 后退
playwright-cli go-forward        # 前进
playwright-cli reload            # 刷新页面
```

## 键盘与鼠标

```bash
playwright-cli press <key>       # 按键（a、arrowleft、enter 等）
playwright-cli keydown <key>     # 按下
playwright-cli keyup <key>       # 松开
playwright-cli mousemove <x> <y> # 移动鼠标
playwright-cli mousedown [button] # 按下鼠标
playwright-cli mouseup [button]   # 松开鼠标
playwright-cli mousewheel <dx> <dy> # 滚动
```

## 保存与导出

```bash
playwright-cli screenshot [ref]  # 页面或元素截图
playwright-cli pdf               # 保存为 PDF
```

## 标签页

```bash
playwright-cli tab-list          # 列出所有标签
playwright-cli tab-new [url]     # 新建标签
playwright-cli tab-close [index] # 关闭标签
playwright-cli tab-select <index> # 切换标签
```

## DevTools

```bash
playwright-cli console [min-level]  # 查看控制台消息
playwright-cli network              # 查看网络请求
playwright-cli run-code <code>      # 执行 JS 片段
playwright-cli tracing-start        # 开始 trace
playwright-cli tracing-stop         # 结束 trace
```

## 会话

```bash
playwright-cli session-list         # 列出会话
playwright-cli session-stop [name]  # 停止会话
playwright-cli session-stop-all     # 停止全部
playwright-cli session-delete [name] # 删除会话数据
```

## 有界面模式（Headed）

```bash
playwright-cli open https://example.com --headed
```

## 示例

```bash
# 打开并交互
playwright-cli open https://example.com
playwright-cli type "search query"
playwright-cli press Enter
playwright-cli screenshot

# 使用会话
playwright-cli open https://site1.com
playwright-cli --session=project-a open https://site2.com
```

## 环境变量

| 变量 | 说明 |
|----------|-------------|
| `PLAYWRIGHT_MCP_BROWSER` | 浏览器：chrome、firefox、webkit、msedge |
| `PLAYWRIGHT_MCP_HEADLESS` | 无头运行（默认：有界面） |
| `PLAYWRIGHT_MCP_ALLOWED_HOSTS` | 允许的主机列表（逗号分隔） |
| `PLAYWRIGHT_MCP_CONFIG` | 配置文件路径 |

## 配置

可创建 `playwright-cli.json` 持久化设置：

```json
{
  "browser": {
    "browserName": "chromium",
    "headless": false
  },
  "outputDir": "./playwright-output",
  "console": {
    "level": "info"
  }
}
```

## 说明

- **跨平台** — 需要 Node.js 18+（Linux、macOS、Windows）
- 默认会话会持久化 cookie/存储
- 使用 `--session` 可隔离多个浏览器实例
- 快照返回元素 ref，供后续命令引用

## 源码

https://github.com/microsoft/playwright-cli
