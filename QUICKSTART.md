# Kimi CLI 快速开始指南

## 前置条件

- Python 3.9+
- 已安装 kimi-cli（在虚拟环境中）
- Kimi API 密钥（如需要）

## 1. 激活环境

```bash
cd /Users/wangping/Documents/ai-coding/kimi-code
source venv/bin/activate
```

## 2. 验证安装

```bash
# 查看版本
kimi --version

# 查看帮助
kimi --help
```

预期输出：
```
Kimi CLI version 1.3
```

## 3. 首次运行

### 登录账户（如需要）

```bash
kimi login
```

### 开始第一次对话

```bash
kimi -p "你好，请介绍一下你自己"
```

## 4. 基础命令

### 交互模式

```bash
kimi
```

进入交互模式后，可以持续对话。按 `Ctrl+C` 或输入 `/exit` 退出。

### 继续上一个会话

```bash
kimi -C
```

### 指定工作目录

```bash
kimi -w ~/my-project -p "分析这个项目的结构"
```

## 5. 常用任务

### 代码分析

```bash
kimi -p "分析当前目录的 Python 代码，找出可以优化的地方"
```

### 生成代码

```bash
kimi -p "创建一个 Python 函数，用于计算斐波那契数列"
```

### 文档生成

```bash
kimi -p "为 main.py 生成详细的文档注释"
```

## 6. 配置（可选）

### 创建配置文件

```bash
mkdir -p ~/.kimi
cat > ~/.kimi/config.toml << 'EOF'
[llm]
default_model = "moonshot-v1-auto"

[agent]
max_steps_per_turn = 30
thinking = true
EOF
```

### 设置 API 密钥（如需要）

```bash
export MOONSHOT_API_KEY="your-api-key-here"
```

## 7. 学习路径

### 阶段 1：基础使用（推荐从这里开始）

1. 阅读 [核心概念](docs/01-core-concepts.md)
2. 查看 [基础使用示例](examples/basic-usage/README.md)
3. 完成简单的代码分析任务

### 阶段 2：深入理解

1. 阅读 [架构设计](docs/02-architecture.md)
2. 阅读 [技术栈分析](docs/03-tech-stack.md)
3. 理解 Agent 的工作原理

### 阶段 3：高级特性

1. 学习 [ACP 协议](docs/04-acp-protocol.md)
2. 配置 [MCP 集成](docs/05-mcp-integration.md)
3. 开发 [自定义 Agent](docs/06-agent-system.md)

## 8. 实践项目

### 项目 1：代码审查助手

使用 Kimi CLI 审查你的代码：

```bash
kimi -p "审查 src/ 目录下的代码，关注：
1. 代码质量
2. 潜在 bug
3. 性能问题
4. 最佳实践"
```

### 项目 2：文档生成器

自动生成项目文档：

```bash
kimi -p "分析整个项目，生成一份包含以下内容的 README：
1. 项目简介
2. 功能特性
3. 安装步骤
4. 使用示例"
```

### 项目 3：测试生成器

为代码生成测试：

```bash
kimi -p "为 utils.py 中的所有函数生成完整的单元测试，使用 pytest 框架"
```

## 9. 常见问题

### Q: Kimi CLI 找不到？

确保已激活虚拟环境：
```bash
source venv/bin/activate
```

### Q: API 调用失败？

检查 API 密钥设置：
```bash
echo $MOONSHOT_API_KEY
```

### Q: 如何查看详细日志？

启用调试模式：
```bash
kimi --debug -p "你的指令"
```

### Q: Agent 执行时间太长？

减少最大步数：
```bash
kimi --max-steps-per-turn 10 -p "你的指令"
```

## 10. 获取帮助

### 查看命令帮助

```bash
kimi --help
kimi acp --help
kimi mcp --help
```

### 查看文档

- 项目文档：[docs/](docs/)
- 示例代码：[examples/](examples/)
- 学习日志：[notes/learning-log.md](notes/learning-log.md)

### 官方资源

- 官方文档：https://moonshotai.github.io/kimi-cli/
- GitHub：https://github.com/moonshotai/kimi-cli

## 11. 下一步

现在你已经掌握了基础，可以：

1. ✅ 开始记录你的 [学习日志](notes/learning-log.md)
2. ✅ 尝试 [基础使用示例](examples/basic-usage/README.md)
3. ✅ 阅读 [核心概念文档](docs/01-core-concepts.md)
4. ✅ 在 [experiments/](experiments/) 中做实验
5. ✅ 开发自己的 Agent 或 Skills

## 12. 学习目标检查清单

完成以下任务来验证你的学习成果：

- [ ] 成功运行 kimi 命令
- [ ] 完成第一次代码分析任务
- [ ] 理解会话管理概念
- [ ] 配置个人配置文件
- [ ] 阅读完所有核心概念文档
- [ ] 理解 Agent 系统架构
- [ ] 配置至少一个 MCP 服务器
- [ ] 开发一个自定义工具或 Skill
- [ ] 完成一个实践项目
- [ ] 能够独立解决常见问题

## 祝学习愉快！

如有问题，请参考 [文档](docs/) 或在 [experiments/](experiments/) 中做实验。
