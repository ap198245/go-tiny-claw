# go-tiny-claw

一个基于 Harness 驾驭工程理念的极简智能助手框架，采用分层架构设计，支持多种大模型接口，提供强大的工具执行能力和上下文管理。

## 架构设计

go-tiny-claw 采用四层架构设计，各层职责明确，边界清晰：

### 1. 入口交互层（Entry & UI Layer）
- **终端命令行（CLI）**：提供命令行交互接口
- **飞书集成**：支持飞书机器人交互
- **人工审批机制**：实现 Human-in-the-loop 的异步回调

### 2. 核心引擎层（Core Engine Layer）
- **Main Loop**：维持 ReAct 循环，控制整个系统的运行
- **大模型适配器**：抹平不同大模型（如 Claude 和 OpenAI 兼容）底层 API 的差异
- **Thinking 模块**：强制模型在行动前进行慢思考，提高决策质量

### 3. 上下文工程层（Context Engineering Layer）
- **Prompt 动态组装器**：动态拼装模块化的系统规则（如读取 AGENTS.md）
- **Token 监控与阶梯压缩器**：监控 Token 水位线，触发压缩机制
- **运行时事件提醒注入**：在模型做决定前注入干预指令，防止走神
- **基于文件系统的状态与记忆**：将进度直接写在本地 TODO.md，实现极简状态管理

### 4. 工具与执行层（Tool Execution Layer）
- **ToolRegistry**：动态工具注册表
- **极简工具集**：提供 read/write/edit/bash 等基础工具
- **Middleware 机制**：拦截危险命令并对接审批流程

## 目录结构

```
go-tiny-claw/
 ├── cmd/
 │   └── claw/
 │       └── main.go          # 程序入口
 ├── internal/
 │   ├── engine/              # MainLoop 核心实现
 │   ├── provider/            # 大模型接口抽象与具体厂商 SDK 实现
 │   ├── context/             # Token 监控、Prompt 动态组装
 │   ├── tools/               # 工具注册表、Middleware、基础极简工具(bash/edit等)
 │   ├── memory/              # 基于文件系统的记忆状态存取
 │   └── feishu/              # 飞书机器人交互回调
 ├── go.mod
 └── README.md
```

## 核心功能

1. **多模型支持**：通过适配器模式支持多种大模型
2. **智能上下文管理**：动态监控和压缩 Token，优化模型调用
3. **强大的工具执行能力**：支持文件操作、命令执行等多种工具
4. **人工审批机制**：关键操作需要人工确认，提高安全性
5. **飞书集成**：通过飞书机器人进行交互
6. **基于文件系统的记忆**：使用本地文件存储状态，实现持久化

## 技术栈

- **语言**：Go 1.26.2
- **大模型接口**：支持 Claude、OpenAI 等
- **工具集成**：文件操作、命令执行
- **通信**：飞书机器人 API

## 快速开始

### 环境要求

- Go 1.26.2 或更高版本
- 大模型 API 密钥（如 OpenAI API Key）
- 飞书机器人配置（可选）

### 安装

```bash
go get github.com/ap198245/go-tiny-claw
```

### 运行

```bash
cd cmd/claw
go run main.go
```

## 配置
安装阿里云百炼平台的 Go 语言 SDK
go get github.com/aliyun/alibabacloud-bailian-go-sdk
### 大模型配置

在运行前，需要配置大模型 API 密钥：

```bash
export OPENAI_API_KEY=your_api_key
# 或
export CLAUDE_API_KEY=your_api_key
```

### 飞书配置

如需使用飞书集成，需要配置飞书机器人：

1. 在飞书开发者平台创建机器人
2. 获取 App ID 和 App Secret
3. 配置回调地址

## 使用示例

### 命令行交互

```bash
# 启动助手
go run main.go

# 输入任务
> 帮我创建一个 Go 项目的 README.md 文件
```

### 飞书交互

1. 在飞书群中@机器人
2. 发送任务指令
3. 机器人会执行任务并返回结果
4. 对于需要审批的操作，会发送审批请求

## 安全注意事项

1. **命令执行安全**：所有 bash 命令都会经过 Middleware 检查，危险命令会被拦截
2. **API 密钥保护**：不要将 API 密钥硬编码在代码中
3. **权限控制**：人工审批机制确保关键操作需要人工确认

## 未来规划

1. **扩展工具集**：增加更多实用工具
2. **优化上下文管理**：进一步提升 Token 使用效率
3. **支持更多大模型**：扩展模型适配器
4. **增强飞书集成**：提供更丰富的交互功能
5. **添加插件系统**：支持第三方插件扩展

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License
