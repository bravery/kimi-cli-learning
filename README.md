# Kimi CLI 学习项目

这是一个用于系统学习 Kimi Code CLI 核心概念和架构设计的项目。

## 项目简介

Kimi CLI 是一个 AI 驱动的命令行代理工具，提供智能化的代码辅助和自动化能力。

## 项目结构

```
kimi-code/
├── README.md                  # 项目说明
├── docs/                      # 文档目录
│   ├── 01-core-concepts.md    # 核心概念
│   ├── 02-architecture.md     # 架构设计
│   ├── 03-tech-stack.md       # 技术栈分析
│   ├── 04-acp-protocol.md     # ACP 协议
│   ├── 05-mcp-integration.md  # MCP 集成
│   └── 06-agent-system.md     # Agent 系统
├── examples/                  # 示例代码
│   ├── basic-usage/           # 基础使用示例
│   ├── agent-skills/          # Agent 技能示例
│   ├── mcp-configs/           # MCP 配置示例
│   └── custom-agents/         # 自定义 Agent 示例
├── experiments/               # 实验代码
│   └── README.md
├── notes/                     # 学习笔记
│   └── learning-log.md
└── venv/                      # Python 虚拟环境
```

## 快速开始

### 1. 激活虚拟环境

```bash
source venv/bin/activate
```

### 2. 验证安装

```bash
kimi --version
kimi --help
```

### 3. 登录账户

```bash
kimi login
```

### 4. 开始交互

```bash
kimi
```

## 学习路径

### 阶段一：基础概念（第1-2天）
- [ ] 理解 CLI Agent 的概念
- [ ] 学习会话（Session）管理
- [ ] 了解工作目录和配置文件
- [ ] 掌握基本命令和参数

### 阶段二：核心架构（第3-5天）
- [ ] 深入 ACP（Agent Client Protocol）协议
- [ ] 研究 MCP（Model Context Protocol）集成
- [ ] 理解 Agent 与 Sub-Agent 架构
- [ ] 学习工具链集成机制

### 阶段三：高级特性（第6-8天）
- [ ] 自定义 Agent Skills
- [ ] 配置多种 LLM 模型
- [ ] Print Mode 和 Wire Mode
- [ ] IDE 集成和工作流自动化

### 阶段四：实践项目（第9-10天）
- [ ] 开发自定义 Agent
- [ ] 集成第三方工具
- [ ] 构建自动化工作流
- [ ] 性能优化和最佳实践

## 核心特性

### 1. Agent 系统
- **主 Agent**：处理用户交互和任务分发
- **Sub-Agent**：处理特定子任务
- **Agent Skills**：可扩展的技能系统

### 2. 协议支持
- **ACP（Agent Client Protocol）**：Agent 客户端协议
- **MCP（Model Context Protocol）**：模型上下文协议

### 3. 会话管理
- 持久化上下文
- 会话恢复和继续
- 多工作目录支持

### 4. 模式支持
- **交互模式**：实时对话
- **Print 模式**：非交互式批处理
- **Wire 模式**：实验性服务器模式

## 技术栈

### 核心依赖
- **agent-client-protocol**: ACP 协议实现
- **fastmcp**: MCP 快速集成框架
- **typer**: CLI 框架
- **rich**: 终端富文本渲染
- **prompt-toolkit**: 交互式提示工具

### AI/LLM 相关
- **httpx**: HTTP 客户端（API 调用）
- **aiohttp**: 异步 HTTP
- **tenacity**: 重试机制

### 工具链
- **ripgrepy**: 代码搜索
- **pykaos**: Kaos 编排系统
- **batrachian-toad**: TUI 支持

### 数据处理
- **pydantic**: 数据验证
- **pyyaml/tomlkit**: 配置文件解析
- **jinja2**: 模板引擎

## 资源链接

- 官方文档: https://moonshotai.github.io/kimi-cli/
- LLM 友好文档: https://moonshotai.github.io/kimi-cli/llms.txt
- GitHub: https://github.com/moonshotai/kimi-cli

## 学习目标

通过这个项目，你将：

1. ✅ 掌握 Kimi CLI 的核心概念和使用方法
2. ✅ 理解 Agent 系统的架构设计
3. ✅ 学会配置和扩展 Kimi CLI
4. ✅ 能够开发自定义 Agent 和 Skills
5. ✅ 理解 ACP 和 MCP 协议的工作原理

## 贡献指南

这是一个个人学习项目，随着学习的深入会持续更新内容。

## License

MIT
