# MCP（Model Context Protocol）集成

## 什么是 MCP？

MCP（Model Context Protocol）是一个开放协议，用于：
- 在 AI 应用和外部数据源之间建立标准化连接
- 动态注册和调用工具
- 共享上下文和资源
- 扩展 Agent 的能力

## MCP 架构

```
┌──────────────────────────────────────────────────────┐
│              Kimi CLI (MCP Client)                   │
│  ┌─────────────────────────────────────────────┐    │
│  │         MCP Client Manager                  │    │
│  │  ┌───────────┐  ┌───────────┐  ┌─────────┐ │    │
│  │  │ Server 1  │  │ Server 2  │  │ Server N│ │    │
│  │  └───────────┘  └───────────┘  └─────────┘ │    │
│  └─────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────┘
                        ↕
┌──────────────────────────────────────────────────────┐
│            MCP Servers (External)                    │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐     │
│  │Filesystem  │  │  GitHub    │  │  Database  │     │
│  │  Server    │  │  Server    │  │  Server    │     │
│  └────────────┘  └────────────┘  └────────────┘     │
└──────────────────────────────────────────────────────┘
```

## MCP 核心概念

### 1. Resources（资源）

资源是 MCP 服务器暴露的数据或内容：

```json
{
  "uri": "file:///path/to/file.txt",
  "mimeType": "text/plain",
  "name": "文件名",
  "description": "资源描述"
}
```

### 2. Tools（工具）

工具是 MCP 服务器提供的功能：

```json
{
  "name": "search_files",
  "description": "搜索文件",
  "inputSchema": {
    "type": "object",
    "properties": {
      "pattern": {"type": "string"},
      "path": {"type": "string"}
    },
    "required": ["pattern"]
  }
}
```

### 3. Prompts（提示词）

预定义的提示词模板：

```json
{
  "name": "code_review",
  "description": "代码审查提示词",
  "arguments": [
    {
      "name": "file_path",
      "description": "要审查的文件路径",
      "required": true
    }
  ]
}
```

## Kimi CLI 中的 MCP 集成

### 配置文件位置

MCP 配置可以放在：
- 用户配置: `~/.kimi/mcp.json`
- 项目配置: `./.kimi/mcp.json`
- 命令行指定: `--mcp-config-file`

### MCP 配置示例

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/root"],
      "env": {
        "NODE_ENV": "production"
      }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "database": {
      "command": "python",
      "args": ["-m", "mcp_server_sqlite", "/path/to/database.db"]
    }
  }
}
```

### 使用多个配置文件

```bash
kimi --mcp-config-file config1.json --mcp-config-file config2.json
```

### 通过命令行传递配置

```bash
kimi --mcp-config '{"mcpServers": {"fs": {"command": "npx", "args": [...]}}'
```

## MCP 服务器管理

### 查看已配置的 MCP 服务器

```bash
kimi mcp list
```

### 测试 MCP 服务器连接

```bash
kimi mcp test filesystem
```

### 查看服务器提供的工具

```bash
kimi mcp tools filesystem
```

## 常用 MCP 服务器

### 1. Filesystem Server

提供文件系统访问能力。

**安装**:
```bash
npm install -g @modelcontextprotocol/server-filesystem
```

**配置**:
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/allowed/path"
      ]
    }
  }
}
```

**提供的工具**:
- `read_file`: 读取文件
- `write_file`: 写入文件
- `list_directory`: 列出目录
- `create_directory`: 创建目录
- `move_file`: 移动文件
- `search_files`: 搜索文件

### 2. GitHub Server

提供 GitHub API 访问。

**配置**:
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

**提供的工具**:
- `create_issue`: 创建 Issue
- `create_pull_request`: 创建 PR
- `search_repositories`: 搜索仓库
- `get_file_contents`: 获取文件内容

### 3. PostgreSQL Server

提供数据库查询能力。

**配置**:
```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "postgresql://user:pass@localhost/db"
      }
    }
  }
}
```

### 4. Brave Search Server

提供网络搜索能力。

**配置**:
```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "your_api_key"
      }
    }
  }
}
```

## 开发自定义 MCP 服务器

### Python MCP 服务器示例

使用 FastMCP 快速开发：

```python
from fastmcp import FastMCP

# 创建 MCP 服务器
mcp = FastMCP("my-custom-server")

# 定义工具
@mcp.tool()
def calculate_sum(a: int, b: int) -> int:
    """计算两个数的和"""
    return a + b

@mcp.tool()
def analyze_code(code: str, language: str = "python") -> dict:
    """分析代码质量"""
    # 实现代码分析逻辑
    return {
        "lines": len(code.split("\n")),
        "language": language,
        "issues": []
    }

# 定义资源
@mcp.resource("config://settings")
def get_settings():
    """获取配置设置"""
    return {
        "version": "1.0",
        "features": ["analysis", "formatting"]
    }

# 定义提示词
@mcp.prompt()
def code_review_prompt(file_path: str):
    """代码审查提示词"""
    return f"""请审查以下文件: {file_path}

重点关注:
1. 代码质量
2. 潜在 bug
3. 性能问题
4. 最佳实践
"""

# 运行服务器
if __name__ == "__main__":
    mcp.run()
```

### 在 Kimi CLI 中使用

**配置**:
```json
{
  "mcpServers": {
    "my-server": {
      "command": "python",
      "args": ["/path/to/my_server.py"]
    }
  }
}
```

**使用**:
```bash
kimi -p "使用 my-server 的 calculate_sum 工具计算 10 + 20"
```

## MCP 集成实现细节

### Kimi CLI 的 MCP 客户端

**文件**: `kimi_cli/acp/mcp.py`

```python
from fastmcp import FastMCP
import asyncio
import subprocess

class MCPClient:
    """MCP 客户端管理器"""

    def __init__(self, config):
        self.config = config
        self.servers = {}
        self.tools = {}

    async def initialize(self):
        """初始化所有 MCP 服务器"""
        for name, server_config in self.config.get("mcpServers", {}).items():
            await self.start_server(name, server_config)

    async def start_server(self, name, config):
        """启动 MCP 服务器"""
        command = config["command"]
        args = config.get("args", [])
        env = config.get("env", {})

        # 启动子进程
        process = await asyncio.create_subprocess_exec(
            command, *args,
            env={**os.environ, **env},
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE
        )

        # 创建 MCP 连接
        client = await MCPConnection.create(process)
        self.servers[name] = client

        # 注册工具
        tools = await client.list_tools()
        for tool in tools:
            self.tools[f"{name}.{tool['name']}"] = tool

    async def call_tool(self, tool_name, arguments):
        """调用 MCP 工具"""
        server_name, tool = tool_name.split(".", 1)
        client = self.servers.get(server_name)

        if not client:
            raise ValueError(f"MCP server {server_name} not found")

        result = await client.call_tool(tool, arguments)
        return result

    async def shutdown(self):
        """关闭所有 MCP 服务器"""
        for client in self.servers.values():
            await client.close()
```

### 工具注册

MCP 工具会被自动注册到 Kimi CLI 的工具系统：

```python
class ToolRegistry:
    def __init__(self):
        self.builtin_tools = {}
        self.mcp_tools = {}

    def register_mcp_tools(self, mcp_client):
        """注册 MCP 工具"""
        for tool_name, tool_spec in mcp_client.tools.items():
            self.mcp_tools[tool_name] = MCPToolWrapper(
                name=tool_name,
                spec=tool_spec,
                client=mcp_client
            )

    def get_tool(self, name):
        """获取工具（优先内置，然后 MCP）"""
        return self.builtin_tools.get(name) or self.mcp_tools.get(name)
```

## MCP 使用场景

### 1. 文件系统操作

```bash
kimi -p "读取 src/ 目录下所有 Python 文件并分析"
```

Agent 会使用 filesystem MCP 服务器的工具。

### 2. GitHub 集成

```bash
kimi -p "在当前仓库创建一个 Issue，标题是'优化性能'，内容包含当前的性能问题"
```

### 3. 数据库查询

```bash
kimi -p "查询数据库中所有活跃用户，并生成报告"
```

### 4. 网络搜索

```bash
kimi -p "搜索最新的 Python 3.12 新特性，并总结"
```

## 高级配置

### 环境变量替换

配置中可以使用环境变量：

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}",
        "GITHUB_ORG": "${GITHUB_ORG:-default-org}"
      }
    }
  }
}
```

### 条件配置

根据不同环境使用不同配置：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "${HOME}/projects"
      ],
      "enabled": "${ENABLE_FS_MCP:-true}"
    }
  }
}
```

### 超时和重试

```python
class MCPClient:
    def __init__(self, config):
        self.timeout = config.get("timeout", 30)
        self.max_retries = config.get("max_retries", 3)

    async def call_tool(self, tool_name, arguments):
        """带重试的工具调用"""
        for attempt in range(self.max_retries):
            try:
                return await asyncio.wait_for(
                    self._call_tool(tool_name, arguments),
                    timeout=self.timeout
                )
            except asyncio.TimeoutError:
                if attempt == self.max_retries - 1:
                    raise
                await asyncio.sleep(2 ** attempt)
```

## 调试 MCP 集成

### 启用 MCP 调试日志

```bash
kimi --debug -p "你的指令"
```

### 查看 MCP 服务器输出

```bash
# 日志会包含 MCP 服务器的 stderr
tail -f ~/.kimi/logs/mcp_*.log
```

### 测试 MCP 工具

```python
# test_mcp.py
import asyncio
from kimi_cli.acp.mcp import MCPClient

async def test():
    config = {
        "mcpServers": {
            "filesystem": {
                "command": "npx",
                "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
            }
        }
    }

    client = MCPClient(config)
    await client.initialize()

    # 测试工具调用
    result = await client.call_tool(
        "filesystem.read_file",
        {"path": "README.md"}
    )
    print(result)

    await client.shutdown()

asyncio.run(test())
```

## MCP 最佳实践

### 1. 安全性

- 限制文件系统访问范围
- 使用环境变量存储敏感信息
- 验证工具参数

### 2. 性能

- 复用 MCP 连接
- 实现工具结果缓存
- 设置合理的超时

### 3. 可靠性

- 实现错误重试
- 记录详细日志
- 优雅处理服务器崩溃

### 4. 可维护性

- 使用配置文件管理 MCP 服务器
- 为自定义服务器编写文档
- 版本化 MCP 服务器

## 常见问题

### Q: MCP 服务器启动失败？

检查：
1. 命令是否在 PATH 中
2. 依赖是否安装
3. 环境变量是否正确
4. 查看错误日志

### Q: 工具调用超时？

解决：
1. 增加超时时间
2. 检查网络连接
3. 优化工具实现

### Q: 如何处理多个相同名称的工具？

使用前缀：
- `filesystem.read_file`
- `custom.read_file`

## 参考资源

- MCP 官方文档: https://modelcontextprotocol.io/
- FastMCP GitHub: https://github.com/jlowin/fastmcp
- MCP 服务器列表: https://github.com/modelcontextprotocol/servers

## 下一步

继续学习：
- [Agent 系统设计](./06-agent-system.md)
- [实践示例](../examples/)
- [自定义 MCP 服务器](../examples/mcp-configs/)
