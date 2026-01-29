# Kimi CLI 核心概念

## 1. CLI Agent

### 什么是 CLI Agent？

Kimi CLI 是一个智能命令行代理（CLI Agent），它能够：
- 理解自然语言指令
- 自动执行命令行任务
- 与代码库和文件系统交互
- 提供智能建议和自动化解决方案

### Agent 的工作流程

```
用户输入 → Agent 理解 → 规划任务 → 执行操作 → 返回结果
```

## 2. 会话管理（Sessions）

### 会话的概念

会话是 Kimi CLI 与用户交互的上下文环境，包含：
- 对话历史
- 工作目录状态
- 配置信息
- 执行上下文

### 会话类型

#### 新会话
```bash
kimi
# 或
kimi -w /path/to/project
```

#### 继续上一个会话
```bash
kimi --continue
# 或
kimi -C
```

#### 指定会话 ID
```bash
kimi --session SESSION_ID
# 或
kimi -S SESSION_ID
```

### 会话存储位置

会话数据存储在用户配置目录下：
```
~/.kimi/sessions/
```

## 3. 工作目录（Working Directory）

### 工作目录的作用

工作目录定义了 Agent 操作的范围：
- 代码库根目录
- 文件读写范围
- 配置文件查找路径

### 指定工作目录

```bash
kimi -w /path/to/project
# 或
kimi --work-dir /path/to/project
```

### 默认行为

如果不指定工作目录，Kimi CLI 使用当前目录作为工作目录。

## 4. 模型（Models）

### 支持的模型

Kimi CLI 支持多种 LLM 模型：
- Kimi 系列模型（默认）
- OpenAI GPT 系列
- Anthropic Claude 系列
- 其他兼容的 LLM

### 指定模型

```bash
kimi -m model-name
# 或
kimi --model model-name
```

### 模型配置

在配置文件中设置默认模型：
```toml
# ~/.kimi/config.toml
[llm]
default_model = "moonshot-v1-auto"
```

## 5. Thinking Mode（思考模式）

### 什么是 Thinking Mode？

Thinking Mode 是一种让 AI 展示其思考过程的模式：
- 显示推理步骤
- 展示决策过程
- 帮助理解 AI 的工作方式

### 启用/禁用 Thinking Mode

```bash
# 启用
kimi --thinking

# 禁用
kimi --no-thinking
```

## 6. 运行模式

### 交互模式（Interactive Mode）

默认模式，支持实时对话：
```bash
kimi
```

### Print 模式（非交互模式）

用于批处理和脚本化：
```bash
kimi --print -p "你的指令"
```

特点：
- 自动批准所有操作（--yolo）
- 适合 CI/CD 流程
- 可通过管道传输数据

### Wire 模式（实验性）

作为服务器运行：
```bash
kimi --wire
```

### ACP 服务器模式

运行为 ACP（Agent Client Protocol）服务器：
```bash
kimi acp
```

## 7. 自动批准模式（YOLO Mode）

### 什么是 YOLO 模式？

YOLO（You Only Live Once）模式会自动批准所有 Agent 操作：

```bash
kimi --yolo
# 或
kimi -y
```

### 使用场景

- 信任的自动化脚本
- 批处理任务
- CI/CD 流程

### 安全注意事项

⚠️ **警告**：YOLO 模式会自动执行所有操作，包括：
- 文件修改
- 命令执行
- 网络请求

仅在信任的环境中使用！

## 8. 提示（Prompt）

### 直接提供提示

```bash
kimi -p "分析这个项目的结构"
# 或
kimi --prompt "帮我修复这个 bug"
```

### 交互式提示

不提供 `-p` 参数时，进入交互模式，可以持续对话。

## 9. Skills（技能）

### 什么是 Skills？

Skills 是 Agent 的扩展能力模块：
- 预定义的任务模板
- 可复用的工作流
- 自定义命令集

### Skills 目录

```bash
kimi --skills-dir /path/to/skills
```

默认搜索路径：
- `~/.kimi/skills/`
- 项目根目录的 `.kimi/skills/`

## 10. 配置层级

Kimi CLI 的配置遵循以下优先级（从高到低）：

1. 命令行参数
2. 环境变量
3. 项目配置文件（`./.kimi/config.toml`）
4. 用户配置文件（`~/.kimi/config.toml`）
5. 默认值

### 配置文件格式

支持 TOML 和 JSON 格式：

```toml
# ~/.kimi/config.toml
[llm]
default_model = "moonshot-v1-auto"
thinking = true

[agent]
max_steps_per_turn = 30
max_retries_per_step = 3
```

## 11. 调试模式

### Verbose 模式

显示详细信息：
```bash
kimi --verbose
```

### Debug 模式

记录调试信息：
```bash
kimi --debug
```

## 核心概念关系图

```
┌─────────────────────────────────────────────┐
│              Kimi CLI                       │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │         Session Management          │   │
│  │  ┌──────────────┐  ┌─────────────┐  │   │
│  │  │ New Session  │  │  Continue   │  │   │
│  │  └──────────────┘  └─────────────┘  │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │         Agent System                │   │
│  │  ┌────────┐  ┌────────┐  ┌────────┐ │   │
│  │  │ Model  │  │ Skills │  │  Tools │ │   │
│  │  └────────┘  └────────┘  └────────┘ │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │      Protocol Integration           │   │
│  │  ┌──────────┐      ┌──────────┐     │   │
│  │  │   ACP    │      │   MCP    │     │   │
│  │  └──────────┘      └──────────┘     │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │       Execution Modes               │   │
│  │  Interactive | Print | Wire | ACP   │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

## 下一步

继续学习：
- [架构设计](./02-architecture.md)
- [技术栈分析](./03-tech-stack.md)
- [ACP 协议](./04-acp-protocol.md)
