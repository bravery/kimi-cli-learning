# 实验代码目录

这个目录用于存放各种实验性代码和测试。

## 目录结构

```
experiments/
├── README.md           # 本文件
├── acp-client/        # ACP 客户端实验
├── mcp-server/        # MCP 服务器实验
├── custom-tools/      # 自定义工具实验
└── agent-tests/       # Agent 测试代码
```

## 实验想法

### 1. ACP 客户端
- 用 Python 实现简单的 ACP 客户端
- 测试与 Kimi CLI 的通信
- 探索流式响应处理

### 2. 自定义 MCP 服务器
- 开发特定领域的 MCP 服务器
- 例如：数据分析、图像处理、API 集成

### 3. 工具扩展
- 开发自定义工具
- 集成第三方 API
- 实现复杂的工作流

### 4. Agent 行为测试
- 测试不同提示词的效果
- 评估 Agent 性能
- 优化 Agent 配置

## 实验记录模板

创建新实验时，在对应目录下创建 `README.md`：

```markdown
# 实验名称

## 目标
描述实验目标...

## 假设
列出你的假设...

## 方法
描述实验方法...

## 结果
记录实验结果...

## 结论
总结你的发现...

## 下一步
后续改进方向...
```

## 开始实验

1. 创建实验目录：
```bash
mkdir experiments/my-experiment
cd experiments/my-experiment
```

2. 编写实验代码

3. 记录实验过程

4. 总结实验结果

## 有用的脚本

### 测试 ACP 连接

```python
# experiments/test_acp.py
import asyncio
import httpx

async def test_acp_connection():
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "http://localhost:8765/rpc",
            json={
                "jsonrpc": "2.0",
                "id": "1",
                "method": "tools/list",
                "params": {}
            }
        )
        print(response.json())

if __name__ == "__main__":
    asyncio.run(test_acp_connection())
```

### 基准测试

```python
# experiments/benchmark.py
import time
import subprocess

def benchmark_kimi_cli(command, iterations=10):
    """测试 Kimi CLI 性能"""
    times = []

    for i in range(iterations):
        start = time.time()
        result = subprocess.run(
            ["kimi", "--quiet", "-p", command],
            capture_output=True,
            text=True
        )
        end = time.time()
        times.append(end - start)

    return {
        "avg": sum(times) / len(times),
        "min": min(times),
        "max": max(times)
    }
```

## 注意事项

- 实验代码可能不稳定，仅用于学习和测试
- 记得记录实验结果
- 成功的实验可以提取到 examples/ 目录
- 失败的实验也很有价值，记录原因
