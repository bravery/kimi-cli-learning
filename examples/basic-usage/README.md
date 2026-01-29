# 基础使用示例

## 1. 启动 Kimi CLI

### 交互模式

```bash
# 激活虚拟环境
source venv/bin/activate

# 启动交互模式
kimi
```

### 指定工作目录

```bash
kimi -w /path/to/your/project
```

### 直接提供命令

```bash
kimi -p "分析当前项目结构"
```

## 2. 会话管理

### 创建新会话

```bash
# 每次运行 kimi 都会创建新会话
kimi
```

### 继续上一个会话

```bash
# 继续上次的对话
kimi --continue
# 或
kimi -C
```

### 指定会话 ID

```bash
# 恢复特定会话
kimi -S session-id-here
```

### 查看会话历史

```bash
# 会话存储位置
ls ~/.kimi/sessions/
```

## 3. 模型选择

### 使用不同模型

```bash
# 使用特定模型
kimi -m moonshot-v1-8k -p "你的指令"

# 可用模型通常包括：
# - moonshot-v1-8k
# - moonshot-v1-32k
# - moonshot-v1-128k
# - moonshot-v1-auto (自动选择)
```

## 4. 常见任务示例

### 代码分析

```bash
kimi -p "分析 src/ 目录下的 Python 代码，找出潜在的性能问题"
```

### 文件操作

```bash
kimi -p "读取 README.md 文件，总结主要内容"
```

### 代码生成

```bash
kimi -p "创建一个 FastAPI 应用的基础结构，包含健康检查端点"
```

### Bug 修复

```bash
kimi -p "这个函数有 bug，帮我修复：\n\`\`\`python\ndef calculate(x, y):\n    return x / y\n\`\`\`"
```

### 文档生成

```bash
kimi -p "为 main.py 中的所有函数生成 docstring"
```

## 5. 配置文件

### 创建用户配置

```bash
mkdir -p ~/.kimi
cat > ~/.kimi/config.toml << 'EOF'
[llm]
default_model = "moonshot-v1-auto"

[agent]
max_steps_per_turn = 30
thinking = true

[ui]
theme = "dark"
EOF
```

### 项目级配置

```bash
mkdir -p .kimi
cat > .kimi/config.toml << 'EOF'
[llm]
default_model = "moonshot-v1-32k"

[agent]
max_steps_per_turn = 50
EOF
```

## 6. Print 模式（非交互）

### 基础用法

```bash
# Print 模式会自动批准所有操作
kimi --print -p "分析项目并生成报告"
```

### 仅输出最终消息

```bash
kimi --quiet -p "总结 README.md"
```

### 在脚本中使用

```bash
#!/bin/bash

# 自动化任务
result=$(kimi --quiet -p "检查代码风格问题")
echo "$result"

if echo "$result" | grep -q "错误"; then
    echo "发现代码问题！"
    exit 1
fi
```

## 7. 调试和详细输出

### 启用详细输出

```bash
kimi --verbose -p "你的指令"
```

### 启用调试模式

```bash
kimi --debug -p "你的指令"
```

### 查看日志

```bash
# 日志位置
tail -f ~/.kimi/logs/kimi_*.log
```

## 8. 环境变量

### 设置 API 密钥

```bash
export MOONSHOT_API_KEY="your-api-key-here"
kimi -p "测试连接"
```

### 常用环境变量

```bash
# API 密钥
export MOONSHOT_API_KEY="..."

# 自定义配置文件位置
export KIMI_CONFIG_PATH="~/.config/kimi/config.toml"

# 工作目录
export KIMI_WORK_DIR="/path/to/project"
```

## 9. 实用技巧

### 快速代码审查

```bash
kimi -p "审查最近的 Git 提交中的代码更改"
```

### 生成测试

```bash
kimi -p "为 src/utils.py 中的所有函数生成单元测试"
```

### 重构代码

```bash
kimi -p "重构 main.py，提取重复代码为函数"
```

### 解释代码

```bash
kimi -p "解释 algorithm.py 中的快速排序实现"
```

## 10. 常见问题

### Q: 如何停止 Agent 执行？

按 `Ctrl+C` 中断执行。

### Q: Agent 一直在执行，如何设置超时？

在配置文件中设置：
```toml
[agent]
max_steps_per_turn = 10  # 降低最大步数
```

### Q: 如何清理旧会话？

```bash
# 删除所有会话
rm -rf ~/.kimi/sessions/*

# 删除超过 7 天的会话
find ~/.kimi/sessions -mtime +7 -exec rm -rf {} \;
```

### Q: 如何重置配置？

```bash
# 备份配置
cp ~/.kimi/config.toml ~/.kimi/config.toml.backup

# 删除配置（将使用默认值）
rm ~/.kimi/config.toml
```

## 下一步

- 学习 [Agent Skills](../agent-skills/)
- 配置 [MCP 服务器](../mcp-configs/)
- 开发 [自定义 Agent](../custom-agents/)
