# Kimi CLI 架构设计

## 整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                         用户界面层                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  CLI 命令行  │  │  TUI 界面    │  │  IDE 插件    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      核心 Agent 层                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Main Agent                           │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │   │
│  │  │ 任务规划     │  │ 上下文管理   │  │ 决策引擎     │  │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  Sub-Agents                             │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐        │   │
│  │  │ Code Agent │  │ File Agent │  │ Tool Agent │  ...   │   │
│  │  └────────────┘  └────────────┘  └────────────┘        │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      协议与服务层                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  ACP 服务器  │  │  MCP 客户端  │  │  Tool Server │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      工具与集成层                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │ 文件系统 │  │ Git 集成 │  │ 代码搜索 │  │ LLM API  │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

## 核心组件

### 1. CLI 命令处理器（kimi_cli/app.py）

**职责**：
- 解析命令行参数
- 初始化配置
- 启动相应的运行模式

**技术**：
- Typer: CLI 框架
- Rich: 终端输出美化

**关键流程**：
```python
用户输入命令
    ↓
参数解析（Typer）
    ↓
配置加载（config.py）
    ↓
会话初始化（session.py）
    ↓
启动 Agent 循环
```

### 2. Agent 系统（kimi_cli/acp/）

#### 主 Agent（Main Agent）

**文件**: `kimi_cli/acp/server.py`

**职责**：
- 接收用户指令
- 规划任务执行路径
- 协调 Sub-Agent
- 管理执行上下文

**核心能力**：
- 自然语言理解
- 任务分解
- 错误恢复
- 结果聚合

#### Sub-Agent 系统

**文件**: `kimi_cli/acp/AGENTS.md`, `kimi_cli/agents/`

**特点**：
- 专门化：每个 Sub-Agent 负责特定领域
- 可组合：通过主 Agent 协调组合使用
- 可扩展：支持自定义 Agent

**常见 Sub-Agent 类型**：
```yaml
# kimi_cli/agents/default/agent.yaml
- CodeAnalysisAgent: 代码分析
- FileOperationAgent: 文件操作
- GitAgent: Git 操作
- SearchAgent: 代码搜索
- TestAgent: 测试执行
```

### 3. 协议层

#### ACP（Agent Client Protocol）

**文件**: `kimi_cli/acp/`

**核心模块**：
- `server.py`: ACP 服务器实现
- `session.py`: 会话管理
- `tools.py`: 工具定义
- `types.py`: 类型定义
- `convert.py`: 消息转换

**协议特点**：
```json
{
  "protocol": "ACP",
  "version": "1.0",
  "capabilities": {
    "tools": true,
    "streaming": true,
    "session_management": true
  }
}
```

#### MCP（Model Context Protocol）

**文件**: `kimi_cli/acp/mcp.py`

**集成方式**：
- 支持外部 MCP 服务器
- 动态工具注册
- 上下文共享

**配置示例**：
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem"]
    }
  }
}
```

### 4. LLM 集成层（kimi_cli/llm.py）

**职责**：
- 管理多个 LLM 提供商
- 处理 API 调用
- 流式响应处理
- 重试和错误处理

**支持的提供商**：
```python
providers = {
    "moonshot": "Kimi API",
    "openai": "OpenAI API",
    "anthropic": "Claude API",
    # ... 其他
}
```

**关键特性**：
- 异步调用（httpx, aiohttp）
- 重试机制（tenacity）
- 流式处理（streamingjson）
- 错误恢复

### 5. 会话管理（kimi_cli/session.py）

**职责**：
- 持久化对话历史
- 管理上下文状态
- 会话恢复和继续

**存储结构**：
```
~/.kimi/sessions/
├── {work_dir_hash}/
│   ├── {session_id}/
│   │   ├── metadata.json
│   │   ├── messages.jsonl
│   │   └── context.json
│   └── latest -> {session_id}
```

**会话生命周期**：
```
创建会话 → 初始化上下文 → 执行交互 → 保存状态 → 关闭/恢复
```

### 6. 配置系统（kimi_cli/config.py）

**配置层级**：
```
1. 命令行参数（最高优先级）
2. 环境变量
3. 项目配置 (./.kimi/config.toml)
4. 用户配置 (~/.kimi/config.toml)
5. 默认配置
```

**配置合并策略**：
- 深度合并（Deep Merge）
- 类型验证（Pydantic）
- 动态加载

### 7. 工具系统（kimi_cli/acp/tools.py）

**工具类型**：

#### 内置工具
- `read_file`: 读取文件
- `write_file`: 写入文件
- `search_code`: 搜索代码
- `execute_command`: 执行命令
- `git_operations`: Git 操作

#### MCP 工具
- 动态从 MCP 服务器加载
- 运行时注册

#### 自定义工具
- Skills 目录中定义
- 通过配置文件注册

**工具执行流程**：
```
Agent 决策
    ↓
选择工具
    ↓
参数验证
    ↓
权限检查
    ↓
执行工具
    ↓
结果返回
```

### 8. Kaos 编排系统（kimi_cli/acp/kaos.py）

**职责**：
- 任务编排
- 并行执行
- 依赖管理

**特性**：
- 基于 pykaos
- 支持复杂工作流
- 错误处理和回滚

## 数据流

### 用户请求处理流程

```
1. 用户输入
   ↓
2. CLI 解析（typer）
   ↓
3. 配置加载（config.py）
   ↓
4. 会话初始化/恢复（session.py）
   ↓
5. 创建 Agent 上下文
   ↓
6. LLM 调用（llm.py）
   ↓
7. Agent 推理
   ↓
8. 工具调用（tools.py）
   ├─→ 文件操作
   ├─→ 命令执行
   ├─→ MCP 工具
   └─→ 自定义 Skills
   ↓
9. 结果聚合
   ↓
10. 响应渲染（rich）
    ↓
11. 会话保存
```

### ACP 服务器模式流程

```
1. 启动 ACP 服务器
   ↓
2. 等待客户端连接
   ↓
3. 接收 ACP 请求
   ↓
4. 解析协议消息（convert.py）
   ↓
5. 创建会话（session.py）
   ↓
6. 执行 Agent 流程
   ↓
7. 返回 ACP 响应
   ↓
8. 保持连接/关闭
```

## 关键设计模式

### 1. 插件架构

- Skills 系统：动态加载
- MCP 集成：运行时扩展
- 工具注册：可插拔设计

### 2. 异步处理

```python
# 使用 asyncio 处理并发
async def execute_tools(tools):
    tasks = [tool.execute() for tool in tools]
    results = await asyncio.gather(*tasks)
    return results
```

### 3. 策略模式

- 不同的 LLM 提供商
- 多种执行模式
- 可配置的 Agent 行为

### 4. 责任链模式

```
配置加载链：
命令行参数 → 环境变量 → 项目配置 → 用户配置 → 默认值
```

### 5. 观察者模式

- 会话状态变化通知
- 工具执行监听
- 进度报告

## 扩展点

### 1. 自定义 Agent

在 `~/.kimi/agents/` 或项目的 `.kimi/agents/` 中定义：

```yaml
# custom-agent.yaml
name: MyCustomAgent
description: 自定义 Agent
tools:
  - read_file
  - write_file
  - custom_tool
prompts:
  system: "你是一个自定义 Agent..."
```

### 2. 自定义 Skills

在 Skills 目录中创建：

```python
# ~/.kimi/skills/my_skill.py
from kimi_cli import Skill

class MySkill(Skill):
    name = "my_skill"

    async def execute(self, context):
        # 实现逻辑
        pass
```

### 3. MCP 服务器集成

配置外部 MCP 服务器：

```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["path/to/server.js"]
    }
  }
}
```

### 4. 自定义 LLM 提供商

在配置中添加新的提供商：

```toml
[llm.providers.custom]
api_base = "https://api.example.com"
api_key_env = "CUSTOM_API_KEY"
model_prefix = "custom-"
```

## 性能优化

### 1. 缓存机制

- LLM 响应缓存
- 文件内容缓存
- 配置缓存

### 2. 并发处理

- 异步 I/O（aiofiles, aiohttp）
- 并行工具执行
- 流式响应

### 3. 资源管理

- 连接池
- 会话复用
- 内存限制

## 安全考虑

### 1. 权限控制

- 文件访问限制在工作目录
- 命令执行白名单
- API 密钥安全存储（keyring）

### 2. 输入验证

- Pydantic 模型验证
- 命令注入防护
- 路径遍历防护

### 3. 审计日志

- 操作记录
- 错误追踪（loguru）
- 调试信息

## 下一步

继续学习：
- [技术栈分析](./03-tech-stack.md)
- [ACP 协议详解](./04-acp-protocol.md)
- [MCP 集成](./05-mcp-integration.md)
