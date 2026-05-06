---
name: api-test-automation
description: 从 OpenAPI/Swagger、Postman 集合、Markdown API 文档或端点表等接口文档生成完整可执行 API 自动化用例。适用于：分析接口文档、生成可运行测试、配置前置脚本与后置断言脚本、按用户运行时环境适配套件、执行生成用例并输出含通过/失败详情、诊断与环境摘要的完整报告。
---

# API 测试自动化

## 概览

使用本技能将 API 或接口文档转为**可执行的自动化测试套件**。务必端到端完成：理解规格、生成完整用例、连接前置与后置断言逻辑、在指定环境执行套件、输出完整报告。

## 工作流

1. 识别输入产物  
2. 规范化执行环境  
3. 生成测试工作区与用例  
4. 添加前置脚本与后置响应断言脚本  
5. 在指定环境执行套件  
6. 生成报告并标明缺口或假设  

## 步骤 1：识别输入产物

以下任一均可作为事实来源：

- OpenAPI 或 Swagger（JSON/YAML）  
- Postman 集合或环境导出  
- Markdown、Word、PDF、表格或纯文本 API 文档  
- 描述端点、方法、请求头、参数、请求体与期望响应的表格  

生成测试前至少提取：

- 基础 URL 或按环境的 host 映射  
- 认证机制  
- 路径与 HTTP 方法  
- 请求参数、请求头、body schema  
- 期望状态码与业务断言  
- 端点之间的 setup/依赖关系  

若文档不完整，在**明确假设**的前提下继续，并在最终报告中记录假设。

## 步骤 2：规范化执行环境

当用户提供运行时/环境信息或要求执行生成套件时，阅读 [environment-contract.md](references/environment-contract.md)。

执行前捕获：

- 运行器选择：`postman`、`newman`、`pytest` 或用户指定的其他运行器  
- 基础 URL 与环境名  
- 认证密钥或注入方式  
- 公共请求头与变量  
- setup/teardown 钩子  
- 报告输出路径  

执行策略偏好：

- 环境已依赖 Postman 集合或 JS 测试脚本时，使用 `newman`  
- 偏好 Python 或环境明显更适合 Python 时，使用 `pytest` + `requests`  
- 用户指定运行器时，按其要求执行  

## 步骤 3：生成测试工作区与用例

在填充测试逻辑前运行 `scripts/prepare_test_workspace.py` 创建工作区骨架。

示例：

```powershell
python scripts/prepare_test_workspace.py --output C:\work\api-test-output --runner postman --env-name sit
```

然后在生成的工作区中填充：

- 逐端点主路径用例  
- 必填、类型、边界、权限等校验与错误用例  
- 创建/查询/更新/删除等依赖链用例  
- 文档中有枚举或边界值时的数据驱动变体  

始终创建或更新 `case-manifest.json`，以便报告阶段将结果映射回端点与覆盖率。

## 步骤 4：前置与后置断言逻辑

需要快速起点时使用 `assets/templates/` 中的模板。

前置逻辑可处理：

- 获取/刷新 token  
- 时间戳或签名  
- 公共请求头或 trace ID  
- setup 请求与变量提取  

后置断言应同时校验**传输层与业务语义**：

- HTTP 状态码  
- 响应时间或基础性能预算（若要求）  
- 必填字段与 schema 片段  
- 业务码或消息  
- 跨步骤状态传递  

环境相关值放在配置或 env 文件中，避免硬编码进每条用例。

## 步骤 5：执行套件

若用户要求运行，在根据本地上下文确认运行器与前置条件后执行。

执行检查清单：

- 确认所需 CLI/运行时存在（`newman`、`node`、`python`、`pytest` 等）  
- 注入环境变量或环境文件  
- 在生成的工作区运行套件  
- 尽可能捕获原始 stdout/stderr 与机器可读结果产物  
- **不要**静默跳过失败的 setup；需报告  

若环境缺少依赖，报告**确切阻塞项**，并在适当时给出最小安装命令。

## 步骤 6：生成报告

执行后运行 `scripts/build_test_report.py` 生成可读摘要与 JSON 报告。

示例：

```powershell
python scripts/build_test_report.py --manifest C:\work\api-test-output\case-manifest.json --results-dir C:\work\api-test-output\reports --output-md C:\work\api-test-output\reports\test-report.md --output-json C:\work\api-test-output\reports\test-report.json
```

最终报告应包含：

- 环境摘要  
- 使用的源产物  
- 生成套件摘要  
- 总数/通过/失败/跳过  
- 每条失败详情  
- 端点覆盖率或未覆盖项  
- 假设、阻塞项与后续建议  

## 资源

### `scripts/prepare_test_workspace.py`

创建可复用输出骨架（配置、报告、脚本目录及初始 `case-manifest.json`）。

### `scripts/build_test_report.py`

将执行产物合并为完整 Markdown 与 JSON 报告。

### `references/environment-contract.md`

在提供运行时/环境或决定如何执行生成测试时阅读。

### `references/report-contract.md`

需要报告章节或结果文件形态时阅读。

### `assets/templates/`

环境配置、前置脚本、后置断言与测试计划笔记的起步模板；复制后改编，避免重复造样板。
