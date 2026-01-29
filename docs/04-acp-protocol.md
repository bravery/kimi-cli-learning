# ACP（Agent Client Protocol）协议详解

## 什么是 ACP？

ACP（Agent Client Protocol）是一个标准化的 Agent 通信协议，用于：
- 客户端与 Agent 服务器之间的通信
- 工具调用和结果返回
- 会话状态管理
- 流式响应处理

## 协议层次结构

```
┌─────────────────────────────────────────────┐
│          应用层（Client/IDE）                │
└─────────────────────────────────────────────┘
                    ↕
┌─────────────────────────────────────────────┐
│            ACP 协议层                        │
│  ┌────────────┐  ┌────────────┐            │
│  │ 消息格式   │  │ 会话管理   │            │
│  └────────────┘  └────────────┘            │
└─────────────────────────────────────────────┘
                    ↕
┌─────────────────────────────────────────────┐
│          传输层（HTTP/WebSocket）            │
└─────────────────────────────────────────────┘
                    ↕
┌─────────────────────────────────────────────┐
│            Agent 执行引擎                    │
└─────────────────────────────────────────────┘
```

## 核心概念

### 1. 消息类型

ACP 定义了几种核心消息类型：

#### Request（请求）
```json
{
  "jsonrpc": "2.0",
  "id": "req-1",
  "method": "agent/invoke",
  "params": {
    "message": "帮我分析这个文件",
    "sessionId": "session-123",
    "context": {
      "workDir": "/path/to/project"
    }
  }
}
```

#### Response（响应）
```json
{
  "jsonrpc": "2.0",
  "id": "req-1",
  "result": {
    "message": "分析结果...",
    "tool_calls": [],
    "finished": true
  }
}
```

#### Notification（通知）
```json
{
  "jsonrpc": "2.0",
  "method": "agent/progress",
  "params": {
    "sessionId": "session-123",
    "progress": 0.5,
    "status": "analyzing"
  }
}
```

#### Error（错误）
```json
{
  "jsonrpc": "2.0",
  "id": "req-1",
  "error": {
    "code": -32600,
    "message": "Invalid request",
    "data": {
      "details": "..."
    }
  }
}
```

### 2. 方法（Methods）

#### agent/invoke
启动 Agent 执行：

```json
{
  "method": "agent/invoke",
  "params": {
    "message": "用户消息",
    "sessionId": "可选的会话 ID",
    "context": {
      "workDir": "/path",
      "files": ["file1.py", "file2.py"]
    }
  }
}
```

#### agent/continue
继续现有会话：

```json
{
  "method": "agent/continue",
  "params": {
    "sessionId": "session-123",
    "message": "继续上一个任务"
  }
}
```

#### tools/list
列出可用工具：

```json
{
  "method": "tools/list",
  "params": {}
}
```

响应：
```json
{
  "result": {
    "tools": [
      {
        "name": "read_file",
        "description": "读取文件内容",
        "parameters": {
          "type": "object",
          "properties": {
            "path": {"type": "string"}
          },
          "required": ["path"]
        }
      }
    ]
  }
}
```

#### tools/call
调用工具：

```json
{
  "method": "tools/call",
  "params": {
    "name": "read_file",
    "arguments": {
      "path": "/path/to/file.py"
    }
  }
}
```

#### session/create
创建新会话：

```json
{
  "method": "session/create",
  "params": {
    "workDir": "/path/to/project",
    "config": {
      "model": "moonshot-v1-auto"
    }
  }
}
```

#### session/get
获取会话信息：

```json
{
  "method": "session/get",
  "params": {
    "sessionId": "session-123"
  }
}
```

#### session/delete
删除会话：

```json
{
  "method": "session/delete",
  "params": {
    "sessionId": "session-123"
  }
}
```

### 3. 工具调用流程

```
1. Client 发送 agent/invoke
        ↓
2. Agent 分析任务
        ↓
3. Agent 决定调用工具
        ↓
4. 发送 tool_use 通知给 Client
        ↓
5. Client 批准/拒绝
        ↓
6. Agent 执行工具
        ↓
7. 返回工具结果
        ↓
8. Agent 继续推理
        ↓
9. 返回最终结果
```

### 4. 流式响应

ACP 支持流式响应，适用于长时间运行的任务：

**开始流**:
```json
{
  "jsonrpc": "2.0",
  "method": "agent/stream/start",
  "params": {
    "sessionId": "session-123"
  }
}
```

**流式数据**:
```json
{
  "jsonrpc": "2.0",
  "method": "agent/stream/data",
  "params": {
    "sessionId": "session-123",
    "type": "text",
    "content": "部分响应..."
  }
}
```

**结束流**:
```json
{
  "jsonrpc": "2.0",
  "method": "agent/stream/end",
  "params": {
    "sessionId": "session-123"
  }
}
```

## Kimi CLI 中的 ACP 实现

### 文件结构

```
kimi_cli/acp/
├── __init__.py
├── server.py       # ACP 服务器实现
├── session.py      # 会话管理
├── tools.py        # 工具定义和注册
├── types.py        # 类型定义
├── convert.py      # 消息转换
├── mcp.py          # MCP 集成
└── kaos.py         # 任务编排
```

### 核心类

#### ACPServer

**文件**: `kimi_cli/acp/server.py`

```python
class ACPServer:
    """ACP 协议服务器"""

    def __init__(self, config):
        self.config = config
        self.sessions = {}
        self.tools = ToolRegistry()

    async def handle_request(self, request):
        """处理 ACP 请求"""
        method = request["method"]
        params = request.get("params", {})

        if method == "agent/invoke":
            return await self.invoke_agent(params)
        elif method == "tools/list":
            return await self.list_tools()
        elif method == "tools/call":
            return await self.call_tool(params)
        # ... 其他方法
```

#### SessionManager

**文件**: `kimi_cli/acp/session.py`

```python
class SessionManager:
    """会话管理器"""

    def __init__(self, storage_path):
        self.storage_path = storage_path
        self.active_sessions = {}

    def create_session(self, work_dir, config):
        """创建新会话"""
        session_id = generate_session_id()
        session = Session(
            id=session_id,
            work_dir=work_dir,
            config=config,
            created_at=datetime.now()
        )
        self.active_sessions[session_id] = session
        return session

    def get_session(self, session_id):
        """获取会话"""
        return self.active_sessions.get(session_id)

    async def save_session(self, session):
        """保存会话到磁盘"""
        path = self.storage_path / session.id
        async with aiofiles.open(path / "metadata.json", "w") as f:
            await f.write(session.to_json())
```

#### ToolRegistry

**文件**: `kimi_cli/acp/tools.py`

```python
class ToolRegistry:
    """工具注册表"""

    def __init__(self):
        self._tools = {}

    def register(self, tool):
        """注册工具"""
        self._tools[tool.name] = tool

    def get_tool(self, name):
        """获取工具"""
        return self._tools.get(name)

    def list_tools(self):
        """列出所有工具"""
        return [
            {
                "name": tool.name,
                "description": tool.description,
                "parameters": tool.parameters
            }
            for tool in self._tools.values()
        ]

    async def call_tool(self, name, arguments):
        """调用工具"""
        tool = self.get_tool(name)
        if not tool:
            raise ToolNotFoundError(name)
        return await tool.execute(arguments)
```

### 消息转换

**文件**: `kimi_cli/acp/convert.py`

```python
def convert_to_acp_format(internal_message):
    """将内部消息格式转换为 ACP 格式"""
    return {
        "jsonrpc": "2.0",
        "method": internal_message.get("type"),
        "params": internal_message.get("data")
    }

def convert_from_acp_format(acp_message):
    """将 ACP 格式转换为内部消息格式"""
    return {
        "type": acp_message.get("method"),
        "data": acp_message.get("params")
    }
```

## 使用 ACP 服务器

### 启动服务器

```bash
kimi acp
```

默认配置：
- 主机: `localhost`
- 端口: `8765`
- 协议: HTTP 或 WebSocket

### 配置服务器

```toml
# ~/.kimi/config.toml
[acp]
host = "127.0.0.1"
port = 8765
protocol = "websocket"  # 或 "http"
```

### 客户端连接示例

#### Python 客户端

```python
import asyncio
import httpx

async def call_agent():
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "http://localhost:8765/rpc",
            json={
                "jsonrpc": "2.0",
                "id": "1",
                "method": "agent/invoke",
                "params": {
                    "message": "分析这个项目",
                    "context": {
                        "workDir": "/path/to/project"
                    }
                }
            }
        )
        return response.json()

result = asyncio.run(call_agent())
print(result)
```

#### JavaScript 客户端

```javascript
async function callAgent() {
  const response = await fetch('http://localhost:8765/rpc', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      jsonrpc: '2.0',
      id: '1',
      method: 'agent/invoke',
      params: {
        message: '分析这个项目',
        context: {
          workDir: '/path/to/project'
        }
      }
    })
  });

  return await response.json();
}
```

## 安全考虑

### 1. 认证

建议实现认证机制：

```python
class ACPServer:
    def __init__(self, config):
        self.api_key = config.get("api_key")

    async def authenticate(self, request):
        """验证请求"""
        auth_header = request.headers.get("Authorization")
        if not auth_header or auth_header != f"Bearer {self.api_key}":
            raise UnauthorizedError()
```

### 2. 权限控制

限制工具访问：

```python
class Tool:
    def __init__(self, name, execute_fn, permissions=None):
        self.name = name
        self.execute = execute_fn
        self.permissions = permissions or []

    async def can_execute(self, session):
        """检查权限"""
        for permission in self.permissions:
            if not session.has_permission(permission):
                raise PermissionDeniedError()
```

### 3. 速率限制

防止滥用：

```python
from tenacity import AsyncRetrying, stop_after_attempt

class RateLimiter:
    def __init__(self, max_requests_per_minute):
        self.max_requests = max_requests_per_minute
        self.requests = []

    async def check_limit(self):
        """检查速率限制"""
        now = time.time()
        self.requests = [r for r in self.requests if now - r < 60]
        if len(self.requests) >= self.max_requests:
            raise RateLimitExceededError()
        self.requests.append(now)
```

## 调试与监控

### 启用详细日志

```bash
kimi acp --debug
```

### 日志格式

```python
from loguru import logger

logger.add(
    "acp_{time}.log",
    format="{time} | {level} | {message}",
    level="DEBUG"
)

logger.debug("Received request: {}", request)
logger.info("Tool executed: {}", tool_name)
logger.error("Error occurred: {}", error)
```

### 监控指标

```python
class Metrics:
    def __init__(self):
        self.request_count = 0
        self.tool_calls = {}
        self.errors = 0

    def record_request(self):
        self.request_count += 1

    def record_tool_call(self, tool_name):
        self.tool_calls[tool_name] = self.tool_calls.get(tool_name, 0) + 1

    def record_error(self):
        self.errors += 1
```

## 扩展 ACP

### 自定义方法

```python
class CustomACPServer(ACPServer):
    async def handle_request(self, request):
        method = request["method"]

        if method == "custom/analyze":
            return await self.custom_analyze(request["params"])

        return await super().handle_request(request)

    async def custom_analyze(self, params):
        """自定义分析方法"""
        # 实现逻辑
        return {"result": "analysis complete"}
```

### 自定义工具

```python
from kimi_cli.acp.tools import Tool

class CustomTool(Tool):
    name = "custom_tool"
    description = "自定义工具"
    parameters = {
        "type": "object",
        "properties": {
            "input": {"type": "string"}
        },
        "required": ["input"]
    }

    async def execute(self, arguments):
        input_data = arguments["input"]
        # 处理逻辑
        return {"output": f"处理结果: {input_data}"}

# 注册工具
tool_registry.register(CustomTool())
```

## 最佳实践

1. **错误处理**: 始终返回结构化的错误信息
2. **超时控制**: 为长时间运行的任务设置超时
3. **资源清理**: 及时清理不活跃的会话
4. **日志记录**: 记录所有关键操作
5. **版本管理**: 使用协议版本号确保兼容性

## 下一步

继续学习：
- [MCP 集成](./05-mcp-integration.md)
- [Agent 系统设计](./06-agent-system.md)
- [实践示例](../examples/)
