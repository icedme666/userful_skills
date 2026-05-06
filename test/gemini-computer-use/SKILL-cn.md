---
name: gemini-computer-use
description: 使用 Playwright 构建并运行 Gemini 2.5 Computer Use 浏览器控制智能体。适用于通过 Gemini Computer Use 模型自动化网页、需要「截图 → function_call → 操作 → function_response」的智能体循环，或为高风险 UI 操作集成安全确认时使用。
---

# Gemini Computer Use

## 快速开始

1. 准备环境变量并设置 API Key：

   ```bash
   cp env.example env.sh
   $EDITOR env.sh
   source env.sh
   ```

2. 创建虚拟环境并安装依赖：

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install google-genai playwright
   playwright install chromium
   ```

3. 使用提示词运行智能体脚本：

   ```bash
   python scripts/computer_use_agent.py \
     --prompt "Find the latest blog post title on example.com" \
     --start-url "https://example.com" \
     --turn-limit 6
   ```

## 浏览器选择

- 默认：Playwright 自带的 Chromium（无需额外环境变量）。
- 使用 `COMPUTER_USE_BROWSER_CHANNEL` 选择通道（Chrome/Edge 等）。
- 使用 `COMPUTER_USE_BROWSER_EXECUTABLE` 指定自定义 Chromium 系可执行文件（如 Brave）。

若两者均设置，以 `COMPUTER_USE_BROWSER_EXECUTABLE` 为准。

## 核心工作流（智能体循环）

1. 截图并将用户目标与截图发给模型。
2. 解析响应中的 `function_call` 动作。
3. 在 Playwright 中执行每个动作。
4. 若 `safety_decision` 为 `require_confirmation`，执行前向用户确认。
5. 发送包含最新 URL 与截图的 `function_response`。
6. 重复直到模型仅返回文本（无动作）或达到轮次上限。

## 运维建议

- 在沙箱浏览器配置或容器中运行。
- 使用 `--exclude` 屏蔽不希望模型执行的高危动作。
- 除非有特殊原因，保持视口为 1440×900。

## 资源

- 脚本：`scripts/computer_use_agent.py`
- 参考笔记：`references/google-computer-use.md`
- 环境模板：`env.example`
