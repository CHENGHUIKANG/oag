# 架构说明

## 1. 顶层架构

当前仓库采用三项目拆分：

```text
.
├─ frontend-web
├─ modeling-service
├─ runtime-platform
└─ pom.xml
```

三者关系如下：

```mermaid
flowchart LR
    FE["frontend-web"] --> MS["modeling-service"]
    FE --> RS["runtime-platform / runtime-service"]
    MS -->|发布模型| RT["runtime-platform"]
    MS -->|知识库入口| RAG["runtime-rag"]
    RT --> OAG["runtime-oag"]
    RT --> AGENT["runtime-agent"]
    RT --> MCP["runtime-mcp-client"]
    RT --> CONN["connector-sdk"]
```

## 2. `frontend-web` 职责

前端一期承担两个角色：

- 建模平台前端
- Agent 控制台前端

主要页面范围：

- 对象模型管理
- 关系模型管理
- 页面 schema 管理
- Skill / Agent / MCP 配置页
- 知识库与文档上传页
- 发布中心页
- Agent 会话页
- 审批列表页 / 审批详情页

## 3. `modeling-service` 职责

`modeling-service` 是定义面，不直接负责业务运行态对象执行。它主要负责：

- Ontology 建模：object type、property、link、view、page、security
- AI 建模：LLM、SkillDefinition、AgentDefinition、McpServerConfig、ApprovalPolicy
- 知识库管理：文档集、文档元数据、切片策略、索引任务
- 发布流程：draft / publish / version / 发布事件

当前方向上，建模平台最终应该成为“唯一真源”，Runtime 只消费已发布模型。

## 4. `runtime-platform` 职责

`runtime-platform` 是运行时执行底座，内部继续拆分为多个子模块。

### 4.1 模块划分

- `runtime-common`：基础 DTO、统一响应、异常、审计模型
- `runtime-core`：Ontology 元模型、对象/关系/视图/action/function/权限核心执行
- `runtime-ignite`：Ignite 配置、缓存、分布式对象/关系/会话/审批存储、模型发布监听
- `runtime-oag`：Ontology grounding，上下文拼装
- `runtime-rag`：Embedding、检索、引用整理、权限裁剪
- `runtime-agent`：会话、路由、计划、审批前挂起、审批后继续执行
- `runtime-mcp-client`：远程 MCP Client
- `runtime-a2a-spi`：A2A 接口和扩展点
- `runtime-service`：对外 API 服务
- `connector-sdk`：连接器 SPI
- `connector-jobs`：索引任务、Embedding 任务、发布衍生任务

### 4.2 运行时 API 方向

Runtime 目标是提供通用 API，而不是业务专用接口：

- 对象查询
- 对象详情
- 关系查询
- Action / Function 执行
- 页面 schema / 页面数据
- Agent 会话、审批、可用工具查询

## 5. 模型驱动的核心思路

项目讨论中已经明确：

- 目标不是再做 `app.flightmonitor`、`domain.civilaviation` 这种业务 Java 层
- 业务域知识应更多存成“模型数据”，比如对象类型、页面定义、动作定义、脚本定义、权限规则
- Runtime 尽量直接消费模型定义，为前端提供通用 API

这意味着长期目标是：

- 业务对象 = Runtime 中的对象实例
- 页面 = schema 驱动
- 动作 = 通用 Action 执行器 + JS/Rhino 脚本
- Agent = 基于 OAG/RAG 的可控执行编排层

## 6. OAG / RAG / Agent / MCP 的定位

### 6.1 OAG

OAG 与 Ontology 相关，但不是 Ontology 本体本身。

- Ontology 解决“世界如何建模”
- OAG 解决“如何围绕本体对象构造结构化上下文，供 LLM / Agent 使用”

### 6.2 RAG

RAG 面向文档与知识片段检索，用于补充结构化 Ontology 数据之外的文本知识。

### 6.3 Agent

Agent 建议放在 Runtime 底座内，职责是：

- 接会话
- 选择 Skill
- 调用 OAG / RAG
- 生成候选 action
- 走审批链
- 审批通过后执行受控 action

### 6.4 MCP / Skills / A2A

- MCP：外部工具与资源接入
- Skills：Agent 可用能力清单，可视为更高层的技能定义
- A2A：多 Agent 协作扩展点，一期只保留 SPI

## 7. 本地调试特殊说明

为了在当前样例仓库里更方便启动，增加了 `local` profile：

- `modeling-service`：本地走 H2 文件库，模型发布事件只记录日志，不依赖 Ignite
- `runtime-service`：本地走内存对象仓储 / 关系仓储 / 会话仓储 / 审批仓储

这只是本地调试方案，不代表最终生产部署形态。
