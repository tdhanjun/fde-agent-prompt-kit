# Agent Prompt Assembly System - 设计文档

## 项目概述

这是一个面向 Multi-agent System 的工程化组装系统，旨在通过模块化设计实现 prompt 和 tool 的复用、组合和质量管理。

**技术背景**:
- 基于公司内部 AI Agent Platform (低代码画布)
- 最终产物是 Multi-agent Template (YAML 配置文件)
- Agent 由 Prompt + Tools 组成，Tools 背后是 Workflow 系统

**核心理念**:
- **模块化复用**: 提供可参数化的 prompt 和 tool 积木
- **组合优于编写**: 优先从模块组合，再进行微调
- **分层设计**: 从底层 modules 到顶层 multi-agent templates
- **工程化管理**: 规范化的设计、评估和工具支撑

## 系统架构

```
agent-prompt-engineering/
│
├── docs/                    # 📘 设计规范和指导原则
│   ├── philosophy.md        # 为什么要工程化组装
│   ├── module-guide.md      # 如何设计好的 module
│   ├── agent-guide.md       # 如何组合 module 成 agent
│   └── system-guide.md      # 如何设计 multi-agent system
│
├── modules/                 # 🧱 可复用的组件积木
│   ├── prompts/            # Prompt 积木库
│   │   ├── auth/           # 授权相关 prompt 能力
│   │   ├── input/          # 输入理解能力  
│   │   ├── output/         # 输出格式控制
│   │   └── safety/         # 安全和治理
│   └── tools/              # Tool/Workflow 积木库
│       ├── auth/           # 授权验证 workflows
│       ├── data/           # 数据处理 workflows
│       └── integration/    # 第三方集成 workflows
│
├── agents/                 # 🤖 Agent 模板 (Prompt + Tools 组合)
│   └── [具体业务场景]/
│
├── systems/                # 🏗️ Multi-agent 模板 (最终交付物)
│   └── [完整业务系统]/
│
├── eval/                   # 🧪 质量评估体系
│   ├── modules/           # module 级别测试
│   ├── agents/            # agent 级别测试
│   └── systems/           # system 级别测试
│
└── tools/                  # 🛠️ 工程化工具
    ├── render.py          # 模板渲染
    └── validate.py        # 质量检查
```

## 核心组件说明

### 1. modules/ - 可复用组件积木库

#### modules/prompts/ - Prompt 积木

**核心理念**: 每个 prompt module 是一个经过验证的、解决特定问题的 prompt 最佳实践片段

**设计原则**:
- **通用性**: 跨业务、跨场景可复用
- **原子性**: 专注解决一个明确的问题  
- **参数化**: 通过参数适配不同具体需求

**典型结构**:
```
modules/prompts/
├── auth/                           # 授权相关能力
│   ├── requirement.template.md     # 参数化模板
│   ├── requirement.schema.json     # 参数定义
│   └── README.md                   # 使用说明
│
├── output/                         # 输出格式控制
│   ├── json-strict.prompt          # 严格JSON输出
│   └── structured.template.md      # 结构化输出模板
│
└── safety/                         # 安全治理
    └── pii-protection.prompt       # PII保护规则
```

#### modules/tools/ - Tool/Workflow 积木

**核心理念**: 可复用的 workflow 定义，从通用工具到业务相关功能

**设计原则**:
- **分层设计**: 支持从通用到业务相关的不同粒度
- **参数化**: 同一 workflow 适配不同业务场景
- **平台集成**: 与内部 Workflow 系统无缝对接

**典型结构**:
```
modules/tools/
├── auth/                           # 授权验证相关
│   ├── phone-sms.workflow.yaml     # 手机短信验证
│   ├── bank-card.workflow.yaml     # 银行卡验证  
│   └── README.md
│
├── data/                           # 数据处理相关
│   ├── web-scraping.workflow.yaml  # 网页抓取
│   ├── date-parser.workflow.yaml   # 日期解析
│   └── README.md
│
└── integration/                    # 第三方集成
    ├── api-caller.workflow.yaml    # 通用API调用
    └── README.md
```

### 2. agents/ - Agent 模板

**核心理念**: 通过组合 prompt modules 和 tool modules 构建面向具体业务场景的完整 agent

**设计约束**:
- 必须先从 modules 组合，再进行业务微调
- Prompt 和 Tools 通过画布节点连接，prompt 无需显式描述工具调用逻辑
- 禁止在 agent 中重新编写已有的通用逻辑

### 3. systems/ - Multi-agent 模板

**核心理念**: 完整的 multi-agent system 配置，是最终的交付产物

**包含内容**:
- Agent 编排逻辑和流程控制
- 每个 Agent 的完整配置 (Prompt + Tools)
- 系统级参数和环境配置
- 最终渲染为 YAML 格式的 Multi-agent Template

### 4. eval/ - 质量评估体系

**核心理念**: 分层的质量保证，从 module 到 system 的全链路评估

**评估重点**:
- **Module 级**: 单个组件的质量和最佳实践符合性
- **Agent 级**: 组合后的功能完整性和一致性  
- **System 级**: 端到端的业务流程验证

### 5. tools/ - 工程化工具

**核心功能**:
- **模板渲染**: 将参数化的 prompt 和 tool 模板渲染成最终配置
- **质量检查**: 验证 module 参数合法性和组件质量
- **变更管理**: 组件变更 diff 和影响分析

## 设计哲学

### 分层复用设计
- **Module 层**: 最小粒度的可复用组件 (Prompt + Tool)
- **Agent 层**: 业务场景的功能组合
- **System 层**: 完整的多智能体系统

### 组件独立性
- 每个 module 都是自包含的功能单元
- 避免组件间的直接依赖关系
- 如需组合，通过参数传递和画布连接实现

### 参数化设计
- 抽象通用逻辑，参数化差异点
- 同一 module 适配不同业务场景
- 保持核心逻辑的一致性和复用性

### 平台集成
- 与 AI Agent Platform 无缝对接
- 支持低代码画布的可视化组装
- 最终产出标准化的 YAML 配置

### 版本控制策略
- 通过设计保证兼容性，而非版本管理
- Modules 应足够通用，避免频繁破坏性变更
- 重点关注如何设计出真正通用的 modules

## 下一步计划

1. **建立基础项目结构**
   - 创建完整的目录架构
   - 建立 modules/prompts 和 modules/tools 的基础结构

2. **设计核心 modules 规范**
   - 定义 prompt module 的模板和参数化规范
   - 设计 tool module 与 Workflow 系统的集成标准

3. **实现工程化工具**
   - 开发模板渲染引擎 (支持 prompt 和 tool)
   - 建立参数验证和质量检查工具

4. **建立评估体系**
   - 设计分层的质量评估标准
   - 实现自动化的组件测试框架

5. **创建示例和验证**
   - 构建典型的 agent 和 system 示例
   - 验证整体设计的可行性和易用性

6. **平台集成**
   - 与 AI Agent Platform 的集成方案
   - Multi-agent Template 的标准化输出格式

---

*本文档用于项目初期的架构讨论和设计验证*