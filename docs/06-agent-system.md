# Agent 系统设计

## Agent 架构概述

Kimi CLI 采用分层 Agent 架构：

```
┌─────────────────────────────────────────────────────┐
│                  Main Agent                         │
│  ┌─────────────────────────────────────────────┐   │
│  │  任务规划 → 执行协调 → 结果聚合              │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│               Sub-Agents Layer                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │ Code     │  │ File     │  │ Git      │          │
│  │ Agent    │  │ Agent    │  │ Agent    │  ...     │
│  └──────────┘  └──────────┘  └──────────┘          │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│                 Tools Layer                         │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐           │
│  │Built-│  │ MCP  │  │Custom│  │Skills│           │
│  │  in  │  │Tools │  │Tools │  │      │           │
│  └──────┘  └──────┘  └──────┘  └──────┘           │
└─────────────────────────────────────────────────────┘
```

## Agent 定义

### Agent 配置文件

Agent 使用 YAML 格式定义：

```yaml
# kimi_cli/agents/default/agent.yaml
name: default
description: 默认 Kimi Agent

# 系统提示词
prompts:
  system: |
    你是 Kimi，一个智能编程助手。
    你的目标是帮助用户完成编程任务。

    可用工具:
    {% for tool in tools %}
    - {{ tool.name }}: {{ tool.description }}
    {% endfor %}

  user_template: |
    用户请求: {{ message }}

    当前上下文:
    - 工作目录: {{ context.work_dir }}
    - 当前文件: {{ context.current_file }}

# 可用工具列表
tools:
  - read_file
  - write_file
  - search_code
  - execute_command
  - git_operations

# Agent 配置
config:
  max_steps: 30
  thinking_enabled: true
  auto_approve: false

# Sub-Agents
sub_agents:
  - name: code_analyzer
    file: sub.yaml
    trigger: "需要分析代码时"

  - name: test_runner
    file: test_agent.yaml
    trigger: "需要运行测试时"
```

### Sub-Agent 定义

```yaml
# kimi_cli/agents/default/sub.yaml
name: code_analyzer
description: 专门用于代码分析的 Sub-Agent

prompts:
  system: |
    你是一个代码分析专家。
    你的任务是深入分析代码质量、结构和潜在问题。

tools:
  - read_file
  - search_code
  - analyze_ast  # 自定义工具

config:
  max_steps: 10
  focus: "code_quality"
```

## Agent 生命周期

```
1. 初始化
   ↓
2. 接收任务
   ↓
3. 规划执行路径
   ↓
4. [循环] 执行步骤
   ├─ 选择工具/Sub-Agent
   ├─ 执行操作
   ├─ 评估结果
   └─ 决定下一步
   ↓
5. 聚合结果
   ↓
6. 返回响应
   ↓
7. 保存状态
```

## Main Agent 实现

### 核心逻辑

```python
class MainAgent:
    """主 Agent"""

    def __init__(self, spec, llm_client, tools):
        self.spec = spec
        self.llm = llm_client
        self.tools = tools
        self.sub_agents = {}
        self.context = AgentContext()

    async def run(self, user_message):
        """执行 Agent 循环"""
        # 初始化对话历史
        messages = [
            {"role": "system", "content": self.spec.prompts["system"]},
            {"role": "user", "content": user_message}
        ]

        for step in range(self.spec.config.max_steps):
            # LLM 推理
            response = await self.llm.chat(messages)

            # 处理响应
            if response.finish_reason == "stop":
                # 任务完成
                return response.content

            elif response.finish_reason == "tool_calls":
                # 需要调用工具
                tool_results = await self.execute_tools(response.tool_calls)

                # 添加工具结果到历史
                messages.append({
                    "role": "assistant",
                    "content": response.content,
                    "tool_calls": response.tool_calls
                })
                messages.append({
                    "role": "tool",
                    "content": tool_results
                })

            elif response.finish_reason == "sub_agent":
                # 委派给 Sub-Agent
                sub_result = await self.delegate_to_sub_agent(
                    response.sub_agent_name,
                    response.sub_task
                )
                messages.append({
                    "role": "assistant",
                    "content": sub_result
                })

        raise MaxStepsExceededError()

    async def execute_tools(self, tool_calls):
        """执行工具调用"""
        results = []
        for tool_call in tool_calls:
            tool = self.tools.get_tool(tool_call.name)
            if not tool:
                results.append({"error": f"Tool {tool_call.name} not found"})
                continue

            # 权限检查
            if not await self.check_permission(tool_call):
                results.append({"error": "Permission denied"})
                continue

            # 执行工具
            try:
                result = await tool.execute(tool_call.arguments)
                results.append({"success": True, "result": result})
            except Exception as e:
                results.append({"error": str(e)})

        return results

    async def delegate_to_sub_agent(self, name, task):
        """委派任务给 Sub-Agent"""
        sub_agent = self.sub_agents.get(name)
        if not sub_agent:
            raise SubAgentNotFoundError(name)

        # 创建子上下文
        sub_context = self.context.create_sub_context()

        # 运行 Sub-Agent
        result = await sub_agent.run(task, sub_context)

        # 合并上下文
        self.context.merge(sub_context)

        return result
```

## Sub-Agent 系统

### Sub-Agent 触发机制

```python
class SubAgentTrigger:
    """Sub-Agent 触发器"""

    def __init__(self, spec):
        self.triggers = spec.sub_agents

    def should_trigger(self, context, message):
        """判断是否应该触发 Sub-Agent"""
        for trigger in self.triggers:
            if self.match_condition(trigger.trigger, message):
                return trigger.name
        return None

    def match_condition(self, condition, message):
        """匹配触发条件"""
        # 简单的关键词匹配
        keywords = self.extract_keywords(condition)
        return any(kw in message.lower() for kw in keywords)
```

### Sub-Agent 协调

```python
class SubAgentCoordinator:
    """Sub-Agent 协调器"""

    def __init__(self, main_agent):
        self.main_agent = main_agent
        self.active_sub_agents = {}

    async def coordinate(self, task):
        """协调多个 Sub-Agent"""
        # 分析任务
        subtasks = await self.analyze_task(task)

        # 并行执行
        results = await asyncio.gather(*[
            self.execute_subtask(subtask)
            for subtask in subtasks
        ])

        # 聚合结果
        return self.aggregate_results(results)

    async def execute_subtask(self, subtask):
        """执行子任务"""
        agent_name = subtask.agent
        sub_agent = self.main_agent.sub_agents[agent_name]
        return await sub_agent.run(subtask.description)
```

## Agent 上下文管理

### Context 类

```python
class AgentContext:
    """Agent 执行上下文"""

    def __init__(self):
        self.work_dir = Path.cwd()
        self.files_read = []
        self.files_modified = []
        self.commands_executed = []
        self.variables = {}

    def add_file_read(self, path):
        """记录读取的文件"""
        self.files_read.append(path)

    def add_file_modified(self, path):
        """记录修改的文件"""
        self.files_modified.append(path)

    def set_variable(self, key, value):
        """设置上下文变量"""
        self.variables[key] = value

    def get_variable(self, key, default=None):
        """获取上下文变量"""
        return self.variables.get(key, default)

    def create_sub_context(self):
        """创建子上下文"""
        sub_context = AgentContext()
        sub_context.work_dir = self.work_dir
        sub_context.variables = self.variables.copy()
        return sub_context

    def merge(self, sub_context):
        """合并子上下文"""
        self.files_read.extend(sub_context.files_read)
        self.files_modified.extend(sub_context.files_modified)
        self.commands_executed.extend(sub_context.commands_executed)
        self.variables.update(sub_context.variables)
```

## Agent Skills

### Skill 定义

```python
from kimi_cli import Skill

class RefactorSkill(Skill):
    """重构技能"""

    name = "refactor"
    description = "代码重构助手"

    async def execute(self, context, args):
        """执行技能"""
        file_path = args.get("file")
        refactor_type = args.get("type", "extract_method")

        # 读取文件
        content = await self.read_file(file_path)

        # 分析代码
        analysis = await self.analyze_code(content)

        # 生成重构建议
        suggestions = await self.generate_suggestions(
            analysis,
            refactor_type
        )

        # 应用重构
        if args.get("auto_apply"):
            new_content = await self.apply_refactoring(
                content,
                suggestions
            )
            await self.write_file(file_path, new_content)

        return {
            "file": file_path,
            "suggestions": suggestions,
            "applied": args.get("auto_apply", False)
        }
```

### Skills 目录结构

```
~/.kimi/skills/
├── refactor/
│   ├── skill.py
│   ├── config.yaml
│   └── templates/
├── code_review/
│   ├── skill.py
│   └── config.yaml
└── test_generator/
    ├── skill.py
    └── config.yaml
```

### Skill 配置

```yaml
# ~/.kimi/skills/refactor/config.yaml
name: refactor
version: 1.0.0
description: 智能代码重构工具

parameters:
  - name: file
    type: string
    required: true
    description: 要重构的文件路径

  - name: type
    type: string
    required: false
    default: extract_method
    options:
      - extract_method
      - rename_variable
      - inline_function

dependencies:
  - ast
  - rope
```

## Agent 内存系统

### 短期记忆

对话历史和当前会话状态：

```python
class ShortTermMemory:
    """短期记忆"""

    def __init__(self, max_messages=100):
        self.messages = []
        self.max_messages = max_messages

    def add_message(self, role, content):
        """添加消息"""
        self.messages.append({
            "role": role,
            "content": content,
            "timestamp": datetime.now()
        })

        # 保持消息数量限制
        if len(self.messages) > self.max_messages:
            self.messages = self.messages[-self.max_messages:]

    def get_context_window(self, size=10):
        """获取上下文窗口"""
        return self.messages[-size:]
```

### 长期记忆

持久化的知识和经验：

```python
class LongTermMemory:
    """长期记忆"""

    def __init__(self, storage_path):
        self.storage_path = storage_path
        self.index = self.load_index()

    def store_experience(self, task, solution, outcome):
        """存储经验"""
        experience = {
            "task": task,
            "solution": solution,
            "outcome": outcome,
            "timestamp": datetime.now(),
            "embedding": self.compute_embedding(task)
        }

        self.index.add(experience)
        self.save_index()

    def recall_similar(self, task, top_k=5):
        """召回相似经验"""
        query_embedding = self.compute_embedding(task)
        return self.index.search(query_embedding, top_k)
```

## Agent 学习与优化

### 反馈循环

```python
class AgentLearning:
    """Agent 学习系统"""

    def __init__(self, agent):
        self.agent = agent
        self.feedback_log = []

    async def learn_from_feedback(self, task, result, feedback):
        """从反馈中学习"""
        # 记录反馈
        self.feedback_log.append({
            "task": task,
            "result": result,
            "feedback": feedback,
            "timestamp": datetime.now()
        })

        # 分析反馈
        if feedback.rating < 3:
            # 负面反馈，需要改进
            await self.analyze_failure(task, result, feedback)

        elif feedback.rating >= 4:
            # 正面反馈，记录成功经验
            await self.agent.memory.store_experience(
                task, result, "success"
            )

    async def analyze_failure(self, task, result, feedback):
        """分析失败案例"""
        # 提取失败原因
        reasons = self.extract_failure_reasons(feedback)

        # 生成改进建议
        improvements = await self.generate_improvements(
            task, result, reasons
        )

        # 更新 Agent 策略
        await self.update_strategy(improvements)
```

## 多 Agent 协作

### Agent 间通信

```python
class AgentCommunication:
    """Agent 通信协议"""

    def __init__(self):
        self.message_queue = asyncio.Queue()

    async def send_message(self, from_agent, to_agent, message):
        """发送消息"""
        await self.message_queue.put({
            "from": from_agent,
            "to": to_agent,
            "message": message,
            "timestamp": datetime.now()
        })

    async def receive_message(self, agent_name):
        """接收消息"""
        while True:
            msg = await self.message_queue.get()
            if msg["to"] == agent_name:
                return msg
```

### 协作模式

```python
class CollaborationPattern:
    """协作模式"""

    async def parallel_execution(self, agents, task):
        """并行执行"""
        results = await asyncio.gather(*[
            agent.run(task) for agent in agents
        ])
        return self.merge_results(results)

    async def pipeline_execution(self, agents, task):
        """流水线执行"""
        result = task
        for agent in agents:
            result = await agent.run(result)
        return result

    async def hierarchical_execution(self, main_agent, sub_agents, task):
        """层次化执行"""
        subtasks = await main_agent.decompose_task(task)
        results = await asyncio.gather(*[
            sub_agents[i].run(subtask)
            for i, subtask in enumerate(subtasks)
        ])
        return await main_agent.aggregate_results(results)
```

## Agent 监控与调试

### 性能监控

```python
class AgentMonitor:
    """Agent 监控"""

    def __init__(self):
        self.metrics = {
            "total_tasks": 0,
            "successful_tasks": 0,
            "failed_tasks": 0,
            "avg_execution_time": 0,
            "tool_usage": {}
        }

    def record_task_start(self, task_id):
        """记录任务开始"""
        self.tasks[task_id] = {
            "start_time": time.time(),
            "status": "running"
        }

    def record_task_end(self, task_id, success):
        """记录任务结束"""
        task = self.tasks[task_id]
        task["end_time"] = time.time()
        task["duration"] = task["end_time"] - task["start_time"]
        task["status"] = "success" if success else "failed"

        self.metrics["total_tasks"] += 1
        if success:
            self.metrics["successful_tasks"] += 1
        else:
            self.metrics["failed_tasks"] += 1

    def get_metrics(self):
        """获取指标"""
        return self.metrics
```

## 自定义 Agent 示例

### 完整的自定义 Agent

```yaml
# custom_agent.yaml
name: web_scraper
description: 网页抓取和分析 Agent

prompts:
  system: |
    你是一个网页抓取专家。
    你的任务是抓取网页内容并进行分析。

tools:
  - fetch_url
  - parse_html
  - extract_data
  - save_results

config:
  max_steps: 20
  timeout: 60
  retry_on_failure: true

sub_agents:
  - name: data_analyzer
    trigger: "需要分析数据时"
```

```python
# custom_agent.py
from kimi_cli import BaseAgent

class WebScraperAgent(BaseAgent):
    """网页抓取 Agent"""

    def __init__(self, spec):
        super().__init__(spec)

    async def fetch_url(self, url):
        """抓取 URL"""
        # 实现抓取逻辑
        pass

    async def parse_html(self, html):
        """解析 HTML"""
        # 实现解析逻辑
        pass

    async def extract_data(self, parsed_html, selectors):
        """提取数据"""
        # 实现数据提取逻辑
        pass
```

## 下一步

继续学习：
- [实践示例](../examples/)
- [开发自定义 Agent](../examples/custom-agents/)
- [Skills 开发](../examples/agent-skills/)
