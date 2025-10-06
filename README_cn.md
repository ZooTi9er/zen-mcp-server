# Zen MCP: 多重工作流。单一上下文。

<div align="center">

  [Zen 实际操作](https://github.com/user-attachments/assets/0d26061e-5f21-4ab1-b7d0-f883ddc2c3da)

### 您的 CLI + 多个模型 = 您的 AI 开发团队

**使用您喜爱的 🤖 CLI：**
[Claude Code](https://www.anthropic.com/claude-code) · [Gemini CLI](https://github.com/google-gemini/gemini-cli) · [Codex CLI](https://github.com/openai/codex) · [Qwen Code CLI](https://qwenlm.github.io/qwen-code-docs/) · _等等_

**搭配多个模型：**
Gemini · OpenAI · Anthropic · Grok · Azure · Ollama · OpenRouter · DIAL · 本地设备模型

</div>

---

## 🆕 现已支持 CLI-to-CLI 桥接

全新的 **[`clink`](docs/tools/clink.md)** (CLI + Link) 工具将外部 AI CLI 直接连接到您的工作流中：

- **连接外部 CLI**，例如 [Gemini CLI](https://github.com/google-gemini/gemini-cli) 和 [Codex CLI](https://github.com/openai/codex)，直接集成到您的工作流中
- **Codex 子代理** - 从 Codex 内部启动独立的 Codex 实例！将繁重任务（代码审查、bug 查找）卸载到全新的上下文，同时您的主会话上下文窗口保持清洁。每个子代理只返回最终结果。
- **上下文隔离** - 运行独立的调查，而不会污染您的主工作区
- **角色专业化** - 派生具有专门系统提示的 `planner`、`codereviewer` 或自定义角色代理
- **完整的 CLI 功能** - Web 搜索、文件检查、MCP 工具访问、最新文档查找
- **无缝连续性** - 子 CLI 作为一流成员参与，工具之间具有完整的对话上下文

```bash
# Codex 派生 Codex 子代理，用于在全新上下文中进行隔离代码审查
clink with codex codereviewer to audit auth module for security issues
# 子代理独立审查，返回最终报告，而不会在 codex 读取每个文件并遍历目录结构时占用您的上下文
 
# 来自不同 AI 模型的共识 → 在工具之间完整保留上下文的情况下进行实现交接
Use consensus with gpt-5 and gemini-pro to decide: dark mode or offline support next
Continue with clink gemini - implement the recommended feature
# Gemini 接收完整的讨论上下文并立即开始编码
```

👉 **[了解更多关于 clink](docs/tools/clink.md)**

---

## 为什么选择 Zen MCP？

**当您可以协调所有 AI 模型时，为何只依赖一个？**

一个模型上下文协议 (MCP) 服务器，可增强 [Claude Code](https://www.anthropic.com/claude-code)、[Codex CLI](https://developers.openai.com/codex/cli) 等工具以及 [Cursor](https://cursor.com) 或 [Claude Dev VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=Anthropic.claude-vscode) 等 IDE 客户端的功能。**Zen MCP 将您喜爱的 AI 工具连接到多个 AI 模型**，以增强代码分析、问题解决和协作开发。

### 真正的 AI 协作与对话连续性

Zen 支持**对话线程**，因此您的 CLI 可以**与多个 AI 模型讨论想法、交换推理、获取第二意见，甚至在模型之间进行协作辩论**，帮助您获得更深入的见解和更好的解决方案。

您的 CLI 始终保持控制，但可以从最适合每个子任务的 AI 中获取观点。上下文在工具和模型之间无缝传递，从而实现复杂的工作流，例如：多个模型的代码审查 → 自动化规划 → 实现 → 预提交验证。

> **您掌控一切。** 您选择的 CLI 协调 AI 团队，但您决定工作流。制作强大的提示，在需要时引入 Gemini Pro、GPT 5、Flash 或本地离线模型。

<details>
<summary><b>使用 Zen MCP 的理由</b></summary>

以 Claude Code 为例的典型工作流：

1. **多模型编排** - Claude 与 Gemini Pro、O3、GPT-5 和 50 多个其他模型协调，为每个任务获取最佳分析

2. **上下文复活魔法** - 即使 Claude 的上下文重置后，通过让其他模型“提醒”Claude 对话内容，无缝地继续对话

3. **引导式工作流** - 强制执行系统化的调查阶段，防止仓促分析并确保彻底的代码检查

4. **扩展上下文窗口** - 通过将大型代码库委托给 Gemini（1M 令牌）或 O3（200K 令牌）来突破 Claude 的限制

5. **真正的对话连续性** - 完整的上下文在工具和模型之间流动 - Gemini 记得 O3 在 10 步之前说过什么

6. **模型特定优势** - 使用 Gemini Pro 进行深入思考，使用 Flash 进行极速处理，使用 O3 进行强大推理，使用本地 Ollama 保护隐私

7. **专业代码审查** - 多次分析，具有严重性级别、可操作的反馈以及来自多个 AI 专家的共识

8. **智能调试助手** - 系统化根本原因分析，具有假设跟踪和置信度级别

9. **自动模型选择** - Claude 智能地为每个子任务选择合适的模型（或者您可以指定）

10. **视觉能力** - 使用支持视觉的模型分析屏幕截图、图表和视觉内容

11. **本地模型支持** - 在本地运行 Llama、Mistral 或其他模型，实现完全隐私和零 API 成本

12. **绕过 MCP 令牌限制** - 自动绕过 MCP 的 25K 限制，处理大型提示和响应

**杀手级功能：** 当 Claude 的上下文重置时，只需要求“继续使用 O3”——其他模型的响应神奇地恢复 Claude 的理解，而无需重新摄取文档！

#### 示例：多模型代码审查工作流

1. `Perform a codereview using gemini pro and o3 and use planner to generate a detailed plan, implement the fixes and do a final precommit check by continuing from the previous codereview`
2. 这将触发一个 [`codereview`](docs/tools/codereview.md) 工作流，其中 Claude 遍历代码，查找各种问题
3. 经过多次遍历后，收集相关代码并一路记录问题
4. 在 `exploring`、`low`、`medium`、`high` 和 `certain` 之间保持一个 `confidence` 级别，以跟踪其发现和识别问题的置信度
5. 生成一份详细的从关键到低级别问题的列表
6. 与 **Gemini Pro** 共享相关文件、发现等，以进行第二次深入的 [`codereview`](docs/tools/codereview.md)
7. 返回响应，然后与 O3 执行相同的操作，如果出现新的发现则添加到提示中
8. 完成后，Claude 吸收所有反馈，并结合所有从关键到低级别问题的单一列表，包括代码中的良好模式。最终列表包括新的发现或修订，以防 Claude 误解或遗漏了重要内容，并且其他模型指出了这一点
9. 然后它使用 [`planner`](docs/tools/planner.md) 工作流将工作分解为更简单的步骤，如果需要进行重大重构
10. Claude 然后执行实际的修复突出显示的问题的工作
11. 完成后，Claude 返回 Gemini Pro 进行 [`precommit`](docs/tools/precommit.md) 审查

所有这些都在一个对话线程中完成！步骤 11 中的 Gemini Pro _知道_ 步骤 7 中 O3 推荐了什么！它将这些上下文和审查考虑在内，以协助其最终的预提交审查。

**可以将其视为 Claude Code _的_ Claude Code。** 这个 MCP 并非魔法。它只是**超强胶水**。

> **请记住：** Claude 始终完全掌控一切 — 但**您**说了算。
> Zen 旨在让 Claude 仅在需要时与其他模型互动 — 并进行有意义的来回沟通。
> **您**是那个制作强大提示的人，让 Claude 引入 Gemini、Flash、O3 — 或独自行动。
> 您是向导。提示者。提线木偶师。
> #### 您是 AI —— **真正智能**。
</details>

#### 推荐的 AI 堆栈

<details>
<summary>适用于 Claude Code 用户</summary>

使用 [Claude Code](https://claude.ai/code) 时获得最佳结果：
- **Sonnet 4.5** - 所有代理工作和编排
- **Gemini 2.5 Pro** - 深入思考、额外代码审查、调试和验证、预提交分析
</details>

<details>
<summary>适用于 Codex 用户</summary>

使用 [Codex CLI](https://developers.openai.com/codex/cli) 时获得最佳结果：
- **GPT-5 Codex Medium** - 所有代理工作和编排
- **Gemini 2.5 Pro** - 深入思考、额外代码审查、调试和验证、预提交分析
</details>

## 快速入门 (5 分钟)

**先决条件：** Python 3.10+、Git、[已安装 uv](https://docs.astral.sh/uv/getting-started/installation/)

**1. 获取 API 密钥** (选择一个或多个)：
- **[OpenRouter](https://openrouter.ai/)** - 通过一个 API 访问多个模型
- **[Gemini](https://makersuite.google.com/app/apikey)** - Google 最新的模型
- **[OpenAI](https://platform.openai.com/api-keys)** - O3、GPT-5 系列
- **[Azure OpenAI](https://learn.microsoft.com/azure/ai-services/openai/)** - GPT-4o、GPT-4.1、GPT-5 系列的企业部署
- **[X.AI](https://console.x.ai/)** - Grok 模型
- **[DIAL](https://dialx.ai/)** - 供应商无关的模型访问
- **[Ollama](https://ollama.ai/)** - 本地模型 (免费)

**2. 安装** (选择一个)：

**选项 A: 克隆并自动设置** (推荐)
```bash
git clone https://github.com/BeehiveInnovations/zen-mcp-server.git
cd zen-mcp-server

# 处理所有事项：设置、配置、从系统环境获取 API 密钥。
# 自动配置 Claude Desktop、Claude Code、Gemini CLI、Codex CLI、Qwen CLI
# 在 .env 中启用/禁用其他设置
./run-server.sh  
```

**选项 B: 使用 [uvx](https://docs.astral.sh/uv/getting-started/installation/) 即时设置**
```json
// 添加到 ~/.claude/settings.json 或 .mcp.json
// 不要忘记在 env 下添加您的 API 密钥
{
  "mcpServers": {
    "zen": {
      "command": "bash",
      "args": ["-c", "for p in $(which uvx 2>/dev/null) $HOME/.local/bin/uvx /opt/homebrew/bin/uvx /usr/local/bin/uvx uvx; do [ -x \"$p\" ] && exec \"$p\" --from git+https://github.com/BeehiveInnovations/zen-mcp-server.git zen-mcp-server; done; echo 'uvx not found' >&2; exit 1"],
      "env": {
        "PATH": "/usr/local/bin:/usr/bin:/bin:/opt/homebrew/bin:~/.local/bin",
        "GEMINI_API_KEY": "your-key-here",
        "DISABLED_TOOLS": "analyze,refactor,testgen,secaudit,docgen,tracer",
        "DEFAULT_MODEL": "auto"
      }
    }
  }
}
```

**3. 开始使用！**
```
"Use zen to analyze this code for security issues with gemini pro"
"Debug this error with o3 and then get flash to suggest optimizations"
"Plan the migration strategy with zen, get consensus from multiple models"
"clink with cli_name=\"gemini\" role=\"planner\" to draft a phased rollout plan"
```

👉 **[完整设置指南](docs/getting-started.md)** 包含详细的安装、Gemini / Codex / Qwen 配置和故障排除
👉 **[Cursor 和 VS Code 设置](docs/getting-started.md#ide-clients)** 用于 IDE 集成说明

## 提供商配置

Zen 会激活您 `.env` 中具有凭据的任何提供商。有关更深入的自定义，请参阅 `.env.example`。

## 核心工具

> **注意：** 每个工具都有自己的多步骤工作流、参数和描述，即使不使用也会占用宝贵的上下文窗口空间。为了优化性能，默认禁用某些工具。请参阅下面的 [工具配置](#tool-configuration) 以启用它们。

**协作与规划** *(默认启用)*
- **[`clink`](docs/tools/clink.md)** - 将请求桥接到外部 AI CLI（Gemini 规划器、代码审查器等）
- **[`chat`](docs/tools/chat.md)** - 碰撞想法、获取第二意见、验证方法
- **[`thinkdeep`](docs/tools/thinkdeep.md)** - 扩展推理、边缘案例分析、替代视角
- **[`planner`](docs/tools/planner.md)** - 将复杂项目分解为结构化、可操作的计划
- **[`consensus`](docs/tools/consensus.md)** - 通过立场引导从多个 AI 模型获取专家意见

**代码分析与质量**
- **[`debug`](docs/tools/debug.md)** - 系统化调查和根本原因分析
- **[`precommit`](docs/tools/precommit.md)** - 在提交前验证更改，防止回归
- **[`codereview`](docs/tools/codereview.md)** - 具有严重性级别和可操作反馈的专业审查
- **[`analyze`](docs/tools/analyze.md)** *(默认禁用 - [启用](#tool-configuration))* - 理解整个代码库的架构、模式、依赖项

**开发工具** *(默认禁用 - [启用](#tool-configuration))*
- **[`refactor`](docs/tools/refactor.md)** - 专注于分解的智能代码重构
- **[`testgen`](docs/tools/testgen.md)** - 包含边缘案例的全面测试生成
- **[`secaudit`](docs/tools/secaudit.md)** - 包含 OWASP Top 10 分析的安全审计
- **[`docgen`](docs/tools/docgen.md)** - 包含复杂性分析的文档生成

**实用工具**
- **[`apilookup`](docs/tools/apilookup.md)** - 在子进程中强制查找当年 API/SDK 文档（在当前上下文窗口中节省令牌），防止过时训练数据响应
- **[`challenge`](docs/tools/challenge.md)** - 通过批判性分析防止“您说得完全正确！”的响应
- **[`tracer`](docs/tools/tracer.md)** *(默认禁用 - [启用](#tool-configuration))* - 用于调用流映射的静态分析提示

<details>
<summary><b id="tool-configuration">👉 工具配置</b></summary>

### 默认配置

为优化上下文窗口使用，默认仅启用基本工具：

**默认启用：**
- `chat`、`thinkdeep`、`planner`、`consensus` - 核心协作工具
- `codereview`、`precommit`、`debug` - 基本代码质量工具
- `apilookup` - 快速 API/SDK 信息查找
- `challenge` - 批判性思维实用工具

**默认禁用：**
- `analyze`、`refactor`、`testgen`、`secaudit`、`docgen`、`tracer`

### 启用附加工具

要启用附加工具，请将其从 `DISABLED_TOOLS` 列表中删除：

**选项 1: 编辑您的 .env 文件**
```bash
# 默认配置 (来自 .env.example)
DISABLED_TOOLS=analyze,refactor,testgen,secaudit,docgen,tracer

# 要启用特定工具，请将其从列表中删除
# 示例：启用 analyze 工具
DISABLED_TOOLS=refactor,testgen,secaudit,docgen,tracer

# 启用所有工具
DISABLED_TOOLS=
```

**选项 2: 在 MCP 设置中配置**
```json
// 在 ~/.claude/settings.json 或 .mcp.json 中
{
  "mcpServers": {
    "zen": {
      "env": {
        // 工具配置
        "DISABLED_TOOLS": "refactor,testgen,secaudit,docgen,tracer",
        "DEFAULT_MODEL": "pro",
        "DEFAULT_THINKING_MODE_THINKDEEP": "high",
        
        // API 配置
        "GEMINI_API_KEY": "your-gemini-key",
        "OPENAI_API_KEY": "your-openai-key",
        "OPENROUTER_API_KEY": "your-openrouter-key",
        
        // 日志和性能
        "LOG_LEVEL": "INFO",
        "CONVERSATION_TIMEOUT_HOURS": "6",
        "MAX_CONVERSATION_TURNS": "50"
      }
    }
  }
}
```

**选项 3: 启用所有工具**
```json
// 删除或清空 DISABLED_TOOLS 以启用所有工具
{
  "mcpServers": {
    "zen": {
      "env": {
        "DISABLED_TOOLS": ""
      }
    }
  }
}
```

**注意：**
- 基本工具（`version`、`listmodels`）无法禁用
- 更改工具配置后，请重新启动您的 Claude 会话以使更改生效
- 每个工具都会增加上下文窗口使用量，因此只启用您需要的工具

</details>

## 主要功能

**AI 编排**
- **自动模型选择** - Claude 为每个任务选择合适的 AI
- **多模型工作流** - 在单一对话中链接不同的模型
- **对话连续性** - 上下文在工具和模型之间保留
- **[上下文复活](docs/context-revival.md)** - 即使上下文重置后也能继续对话

**模型支持**
- **多个提供商** - Gemini、OpenAI、Azure、X.AI、OpenRouter、DIAL、Ollama
- **最新模型** - GPT-5、Gemini 2.5 Pro、O3、Grok-4、本地 Llama
- **[思维模式](docs/advanced-usage.md#thinking-modes)** - 控制推理深度与成本
- **视觉支持** - 分析图像、图表、屏幕截图

**开发者体验**
- **引导式工作流** - 系统化调查防止仓促分析
- **智能文件处理** - 自动展开目录、管理令牌限制
- **Web 搜索集成** - 访问最新文档和最佳实践
- **[大提示支持](docs/advanced-usage.md#working-with-large-prompts)** - 绕过 MCP 的 25K 令牌限制

## 示例工作流

**多模型代码审查：**
```
"Perform a codereview using gemini pro and o3, then use planner to create a fix strategy"
```
→ Claude 系统地审查代码 → 咨询 Gemini Pro → 获取 O3 的观点 → 创建统一行动计划

**协作调试：**
```
"Debug this race condition with max thinking mode, then validate the fix with precommit"
```
→ 深入调查 → 专家分析 → 解决方案实施 → 预提交验证

**架构规划：**
```
"Plan our microservices migration, get consensus from pro and o3 on the approach"
```
→ 结构化规划 → 多个专家意见 → 共识建立 → 实施路线图

👉 **[高级使用指南](docs/advanced-usage.md)** 适用于复杂工作流、模型配置和高级用户功能

## 快速链接

**📖 文档**
- [文档概览](docs/index.md) - 主要指南的高级地图
- [入门](docs/getting-started.md) - 完整设置指南
- [工具参考](docs/tools/) - 所有工具及示例
- [高级用法](docs/advanced-usage.md) - 高级用户功能
- [配置](docs/configuration.md) - 环境变量、限制
- [添加提供商](docs/adding_providers.md) - 特定提供商设置（OpenAI、Azure、自定义网关）
- [模型排名指南](docs/model_ranking.md) - 智能分数如何驱动自动模式建议

**🔧 设置与支持**
- [WSL 设置](docs/wsl-setup.md) - Windows 用户
- [故障排除](docs/troubleshooting.md) - 常见问题
- [贡献](docs/contributions.md) - 代码标准、PR 流程

## 许可证

Apache 2.0 许可证 - 详见 [LICENSE](LICENSE) 文件。

## 致谢

由 **多模型 AI** 协作的力量构建 🤝
- 真实人类的 **A**ctual **I**ntelligence
- [MCP (模型上下文协议)](https://modelcontextprotocol.com)
- [Codex CLI](https://developers.openai.com/codex/cli)
- [Claude Code](https://claude.ai/code)
- [Gemini](https://ai.google.dev/)
- [OpenAI](https://openai.com/)
- [Azure OpenAI](https://learn.microsoft.com/azure/ai-services/openai/)

### Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=BeehiveInnovations/zen-mcp-server&type=Date)](https://www.star-history.com/#BeehiveInnovations/zen-mcp-server&Date)