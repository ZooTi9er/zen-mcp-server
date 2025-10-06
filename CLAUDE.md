# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Zen MCP Server 开发指南

Zen MCP Server 是一个支持多 AI 模型的 MCP (Model Context Protocol) 服务器，为 Claude Code、Gemini CLI、Codex CLI 等 AI 客户端提供丰富的代码分析和开发工具。

## 核心架构

### 多层架构设计
```
zen-mcp-server/
├── server.py                 # MCP 服务器主入口，处理 JSON-RPC 协议通信
├── config.py                 # 配置中心，管理模型设置、版本、环境变量
├── tools/                    # 工具层 - 各种 AI 驱动的开发工具
│   ├── shared/              # 共享基础设施
│   │   ├── base_tool.py     # 所有工具的抽象基类
│   │   └── workflow/        # 工作流工具的混入类
│   ├── chat.py             # 聊天工具 - 基础对话和头脑风暴
│   ├── codereview.py       # 代码审查 - 多轮代码质量分析
│   ├── debug.py            # 调试工具 - 系统性问题根因分析
│   ├── planner.py          # 规划工具 - 复杂项目结构化规划
│   ├── consensus.py        # 共识工具 - 多模型专家意见收集
│   ├── thinkdeep.py        # 深度思考 - 扩展推理和边缘案例分析
│   ├── clink.py            # CLI 桥接 - 连接外部 AI CLI 工具
│   └── [other tools...]    # 其他专用工具
├── providers/               # 提供商层 - AI 模型提供商抽象
│   ├── registry.py         # 模型注册表，统一管理所有可用模型
│   ├── base.py             # 提供商基类
│   ├── gemini.py           # Google Gemini 模型接入
│   ├── openai_provider.py  # OpenAI GPT 系列模型接入
│   ├── openrouter.py       # OpenRouter 多模型聚合服务
│   ├── xai.py              # xAI Grok 模型接入
│   └── custom.py           # 自定义/本地模型接入 (Ollama 等)
├── systemprompts/          # 系统提示词层 - 各工具的专业提示词
├── utils/                  # 工具层 - 通用功能模块
│   ├── conversation_memory.py  # 对话记忆管理 - 跨工具上下文持久化
│   ├── file_utils.py          # 文件处理工具
│   ├── model_context.py       # 模型上下文管理
│   └── token_utils.py         # Token 计算和管理
└── logs/                   # 日志目录 - 服务器运行日志
```

### 关键设计原则

1. **跨工具对话连续性**：通过 `utils/conversation_memory.py` 实现的对话记忆系统，允许在不同工具之间保持完整的上下文历史。

2. **模型无关架构**：通过 `providers/registry.py` 统一管理多个 AI 提供商，支持动态模型选择和故障转移。

3. **工作流驱动**：复杂工具通过 `tools/shared/workflow/` 实现多步骤工作流，提供系统性的分析和解决方案。

## 开发命令

### 环境设置和启动
```bash
# 完整环境设置（推荐首次使用）
./run-server.sh

# 仅查看配置说明
./run-server.sh -c

# 启动后跟踪日志
./run-server.sh -f

# 清理 Python 缓存（解决导入问题）
./run-server.sh --clear-cache
```

### 代码质量检查
```bash
# 运行完整的代码质量检查（提交前必须运行）
./code_quality_checks.sh
```

该脚本会自动执行：
- **Ruff linting** - 代码风格和潜在问题检查，支持自动修复
- **Black formatting** - 代码格式化，确保一致性
- **isort** - 导入语句排序和整理
- **Unit tests** - 完整单元测试套件（排除集成测试）

### 测试命令

#### 单元测试（无需 API 密钥）
```bash
# 运行所有单元测试
python -m pytest tests/ -v -m "not integration"

# 运行特定测试文件
python -m pytest tests/test_refactor.py -v

# 运行特定测试函数
python -m pytest tests/test_refactor.py::TestRefactorTool::test_format_response -v

# 生成覆盖率报告
python -m pytest tests/ --cov=. --cov-report=html -m "not integration"
```

#### 集成测试（需要本地 Ollama）
```bash
# 设置本地 Ollama 环境
ollama serve
ollama pull llama3.2
export CUSTOM_API_URL="http://localhost:11434"

# 运行集成测试
./run_integration_tests.sh

# 运行集成测试 + 模拟器测试
./run_integration_tests.sh --with-simulator
```

#### 端到端模拟器测试（需要 API 密钥）
```bash
# 运行快速测试模式（6 个核心测试，推荐日常验证）
python communication_simulator_test.py --quick

# 运行完整测试套件
python communication_simulator_test.py

# 运行单个测试（推荐用于调试）
python communication_simulator_test.py --individual basic_conversation

# 列出所有可用测试
python communication_simulator_test.py --list-tests

# 详细输出模式
python communication_simulator_test.py --quick --verbose
```

**快速模式测试覆盖**：
- `cross_tool_continuation` - 跨工具对话记忆测试
- `conversation_chain_validation` - 对话链和记忆验证
- `consensus_workflow_accurate` - 共识工具工作流测试
- `codereview_validation` - 代码审查多步骤工作流
- `planner_validation` - 规划工具复杂工作流
- `token_allocation_validation` - Token 分配和历史累积测试

## 开发工作流

### 修改代码前的检查
1. 确保虚拟环境已激活：`source .zen_venv/bin/activate`
2. 运行质量检查：`./code_quality_checks.sh`
3. 检查服务器健康状态：`tail -n 50 logs/mcp_server.log`

### 修改代码后的验证
1. 再次运行质量检查：`./code_quality_checks.sh`
2. 运行本地集成测试：`./run_integration_tests.sh`
3. 运行快速模式验证：`python communication_simulator_test.py --quick`
4. 如需要，运行特定测试：`python communication_simulator_test.py --individual <test_name>`
5. 检查日志：`tail -n 100 logs/mcp_server.log`
6. **重启 Claude 会话**以使更改生效

### 提交/PR 前的最终检查
1. 最终质量检查：`./code_quality_checks.sh`
2. 集成测试：`./run_integration_tests.sh`
3. 快速验证：`python communication_simulator_test.py --quick`
4. 完整模拟器测试（可选）：`./run_integration_tests.sh --with-simulator`
5. 确保所有测试 100% 通过

## 日志管理

### 主要日志文件
```bash
# 服务器主日志（所有活动，包括调试信息）- 20MB 限制，10 个备份
tail -f logs/mcp_server.log

# 工具活动日志（仅 TOOL_CALL, TOOL_COMPLETED 等）- 20MB 限制，5 个备份
tail -f logs/mcp_activity.log
```

### 日志查看命令
```bash
# 查看最近 500 行服务器日志
tail -n 500 logs/mcp_server.log

# 实时跟踪工具活动
tail -f logs/mcp_activity.log | grep -E "(TOOL_CALL|TOOL_COMPLETED|ERROR|WARNING)"

# 搜索特定模式
grep "ERROR" logs/mcp_server.log | tail -20
grep "codereview" logs/mcp_activity.log
```

### 程序化日志分析（测试中使用）
```python
# 从 simulator_tests 导入 LogUtils 类
from simulator_tests.log_utils import LogUtils

# 获取最近日志
recent_logs = LogUtils.get_recent_server_logs(lines=500)

# 检查错误
errors = LogUtils.check_server_logs_for_errors()

# 搜索特定模式
matches = LogUtils.search_logs_for_pattern("TOOL_CALL.*debug")
```

## 核心组件理解

### 对话记忆系统 (`utils/conversation_memory.py`)
这是 Zen 的核心创新，实现了：
- **UUID 基础的对话线程**：每个对话都有唯一标识符
- **跨工具连续性**：从 `analyze` 开始的对话可以用 `codereview` 继续
- **文件上下文持久化**：早期分享的文件在后续工具调用中仍然可用
- **最新优先原则**：同一文件在多个轮次中出现时，最新轮次的引用优先
- **自动轮次限制**：最多 20 轮对话，防止无限扩展

### 模型注册表 (`providers/registry.py`)
统一管理所有 AI 模型：
- **API 密钥过滤**：只显示已配置提供商的模型
- **智能路由**：模型名称自动路由到正确的 API 端点
- **故障转移**：支持模型不可用时的降级策略
- **动态发现**：运行时自动发现可用模型

### 工作流系统 (`tools/shared/workflow/`)
为复杂工具提供多步骤处理能力：
- **状态机驱动**：通过置信度级别（exploring → low → medium → high → certain）跟踪进展
- **文件去重**：智能处理相同文件在多个工作流步骤中的重复
- **Token 管理**：在 MCP 25K token 限制内优化上下文使用
- **累计知识**：后续步骤可以访问前面步骤的所有发现

## 常见问题解决

### 服务器问题
```bash
# 检查 Python 环境设置
./run-server.sh

# 查看最近错误
grep "ERROR" logs/mcp_server.log | tail -20

# 验证虚拟环境
which python
# 应该显示：.../zen-mcp-server/.zen_venv/bin/python
```

### 测试失败
```bash
# 首先尝试快速测试模式确认是否为普遍问题
python communication_simulator_test.py --quick --verbose

# 单独运行失败的测试，详细输出
python communication_simulator_test.py --individual <test_name> --verbose

# 测试执行期间检查服务器日志
tail -f logs/mcp_server.log

# 使用调试输出运行测试
LOG_LEVEL=DEBUG python communication_simulator_test.py --individual <test_name>
```

### 代码风格问题
```bash
# 自动修复大部分风格问题
ruff check . --fix
black .
isort .

# 检查会进行哪些更改（不应用）
ruff check .
black --check .
isort --check-only .
```

## 环境要求

- **Python**: 3.9+（推荐 3.12）
- **虚拟环境**: 使用 `.zen_venv` 目录
- **依赖管理**: 基于 requirements.txt 和 requirements-dev.txt
- **API 密钥**: 在 .env 文件中配置至少一个提供商
- **操作系统**: macOS, Linux, WSL 支持

## 项目特色

### 多模型协作
Zen 的独特优势在于能够：
- 在单个对话中链接多个 AI 模型
- 利用每个模型的专长（Gemini 的深度思考，O3 的推理，Flash 的速度）
- 实现真正的 AI 间协作和知识传递

### 上下文复活魔法
即使 Claude 的上下文重置，其他模型也能"提醒" Claude 之前的讨论内容，实现无缝对话继续。

### 专业工作流
每个工具都提供系统性的多步骤分析：
- **代码审查**: 多轮分析，严重性分级，可操作反馈
- **调试**: 系统性根因分析，假设跟踪，置信度评估
- **规划**: 结构化分解，渐进式规划，依赖关系分析

记住：**你在控制** - Claude 协调 AI 团队，但**你**决定工作流。精心设计强大的提示词，让 Claude 在需要时引入 Gemini、Flash、O3 或其他模型。

---
*本指南涵盖了使用 Claude Code 高效工作 with Zen MCP Server 代码库所需的一切。始终保持质量检查，以确保代码完整性。*