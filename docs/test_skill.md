# 与「测试 / QA / 自动化验证」相关的 OpenClaw 技能

依据 `awesome-openclaw-skills/README.md` 全文检索（含 `test`、`testing`、`Playwright`、`E2E`、`QA`、`unit test`、`API testing`、`CI`、`penetration` 等关键词）整理。**安装名**用于 `npx sundial-hub add <安装名>`。

## 软件测试与质量（核心）

| 展示名 | 安装名 | 简要说明 |
|--------|--------|----------|
| UI Test | `ui-test` | 自然语言描述 E2E UI 测试，经浏览器工具执行，并导出真实 Playwright 脚本供 CI/CD。 |
| playwright-cli | `playwright-cli` | 通过 Playwright CLI 做浏览器自动化；面向编码智能体与自动化测试流程。 |
| Test Master | `test-master` | 编写测试、测试策略与自动化框架；覆盖单测、集成测试、E2E、覆盖率、性能与安全测试。 |
| Unit Test Generator | `test-gen` | 用 AI 从源码生成单元测试；补充测试覆盖率时使用。 |
| Web Qa Bot | `web-qa-bot` | 基于无障碍树的 Web 应用 QA 自动化；冒烟、测试套件与 PDF 报告。 |

## 浏览器自动化（常用于 Web / E2E 场景）

| 展示名 | 安装名 | 简要说明 |
|--------|--------|----------|
| Agent Browser | `agent-browser-3` | 自动化浏览器交互，明确包含 web testing、表单、截图与数据提取。 |
| Agent Browser | `agent-browser-4` | 同上（另一发布者变体）。 |
| Gemini Computer Use | `gemini-computer-use` | 使用 Playwright 构建 Gemini 2.5 Computer Use 浏览器控制智能体。 |
| AutoFillIn | `autofillin` | 基于 Playwright 的表单填写与上传；含登录持久化与人工确认。 |

## CI、PR 与构建流水线中的验证

| 展示名 | 安装名 | 简要说明 |
|--------|--------|----------|
| GitHub PR Tool | `github-pr` | 拉取、预览、合并并在本地**测试** GitHub PR。 |
| C.R.A.B Deploy Agent | `deploy-agent` | 全栈部署流程含 **Build → Test** → GitHub → Cloudflare Pages。 |
| OpenAI Codex Sub Agents | `codex-cli` | 触发词含 **fix CI**、code review 等，将编码任务交给 Codex CLI。 |
| CI/CD Pipeline Generator | `ci-gen` | 从项目生成 GitHub Actions 工作流；从零搭建 CI/CD。 |
| GitHub Action Generator | `github-action-gen` | 用自然语言生成 GitHub Actions；搭建 CI 时。 |

## API / HTTP 与本地监视（偏测试辅助）

| 展示名 | 安装名 | 简要说明 |
|--------|--------|----------|
| Curl Http | `curl-http` | 常用 curl 命令：HTTP 请求、**API testing**、文件传输。 |
| entr | `entr` | 文件变更时运行命令；适合 watch 构建或**测试**。 |

## iOS / 无障碍 / 静态分析（与验证、审计相关）

| 展示名 | 安装名 | 简要说明 |
|--------|--------|----------|
| iOS Simulator Skill | `ios-simulator` | iOS 应用**测试**、构建与自动化脚本；含无障碍测试与模拟器生命周期。 |
| SwiftUI Empty App Init | `swiftui-empty-app-init` | 初始化 SwiftUI 工程；说明中含「除非明确要求否则不含 tests」。 |
| security-reviewer | `security-reviewer` | 安全审计与漏洞排查；含 **penetration testing**、SAST、DevSecOps。 |
| Security Audit (Sona) | `security-audit-2` | 技能与仓库的 fail-closed 安全审计（含 **semgrep SAST**、trufflehog 等）。 |

## 产品实验（非工程单测，但与「实验/对照」相关）

| 展示名 | 安装名 | 简要说明 |
|--------|--------|----------|
| ab-test-setup | `ab-test-setup` | 规划、设计或实施 **A/B 测试**与实验（增长/产品，非单元测试框架）。 |

## 未收录但曾命中关键词（按需甄别）

- **Testosterone Optimization**（`testosterone-optimization`）：健康领域，与软件测试无关。
- **Units**（`units`）：GNU Units **单位换算**，与单元测试无关。
- **Answer Overflow**：社区 **Q&A** 搜索，非测试框架。
- **Google Search Console**（`gsc`）：SEO 与「search analytics」，非自动化测试。

---

*说明：若需完整描述与下载量，请对照 `awesome-openclaw-skills/README.md` 或 Clawhub 链接。*
