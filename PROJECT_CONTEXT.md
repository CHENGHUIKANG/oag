# 项目上下文总览

## 1. 项目定位

这是一个围绕 `Ontology / OAG / RAG / Agent / MCP / Skills / A2A` 构建的模型驱动平台样例工程，目标不是做单一业务系统，而是沉淀一个可复用的智能应用底座。

平台当前采用“三项目拆分”形态：

- `frontend-web`：建模平台前端 + Agent 控制台前端
- `modeling-service`：建模平台后端，负责模型定义、知识库入口、版本发布
- `runtime-platform`：运行时底座，负责 Ontology 运行时、OAG、RAG、Agent、MCP、连接器等能力

## 2. 设计目标

核心目标有 4 个：

1. 把业务语义从硬编码 Java 场景模块中抽出来，收敛为可建模、可发布、可运行的 Ontology 模型
2. 让 Runtime 底座直接承接对象、关系、页面、动作、函数、权限、脚本执行等通用能力
3. 在 Runtime 上叠加 OAG、RAG、Agent、MCP、Skills 等 AI 能力，而不是把 AI 做成外挂
4. 让前端更多依赖通用页面 schema / 通用 API，而不是依赖一堆业务专属 Controller

## 3. 关键架构原则

### 3.1 模型驱动

平台参考 Palantir 风格的“模型驱动”思路：

- Ontology 不只是类定义，而是一整套对象类型、关系类型、属性、视图、页面、动作、函数、权限规则
- 业务系统尽量通过“建模 + 发布 + 运行时解析”来驱动，而不是每个业务都重新写一套 Java 模块

### 3.2 Runtime 与 Modeling 分离

- `modeling-service` 是定义面，负责建模、发布、知识库接入和 AI 配置管理
- `runtime-platform` 是执行面，负责加载已发布模型并对外提供运行时 API
- 目标上，建模平台可以有前端，底座不一定要有自己的前端

### 3.3 OAG / RAG / Agent 一体化

- OAG：围绕 Ontology 对象、关系、页面、视图、动作构造结构化上下文
- RAG：围绕知识库文档做检索增强
- Agent：在 OAG + RAG 的上下文基础上做规划、推理、工具调用、审批和执行

## 4. 当前仓库的重要结论

### 4.1 已经从旧的 `platform + domain + app` 思路，转向三项目拆分

旧文档 `docs/oag-runtime-architecture.md` 记录的是更早期的三层结构（platform / domain-civil-aviation / app-flight-monitor），现在它更适合作为历史演进参考，而不是当前主文档。

### 4.2 当前仓库已经具备的主要方向

- Runtime 多模块骨架已拆分完成
- 建模服务 CRUD 骨架、知识库上传与异步索引链路已打通
- 前端知识库页面已接入真实接口
- 本地调试 profile 已补充：`modeling-service` 可本地用 H2，`runtime-service` 可本地走内存仓储

### 4.3 当前仓库仍处于“一期骨架 + 持续收敛”状态

项目还不是完整生产级平台，当前重点是：

- 把底座能力边界梳理清楚
- 把模型驱动链路打通
- 把 OAG / RAG / Agent / MCP 的挂接点稳定下来

## 5. 适合迁移到新项目的内容

如果把当前对话迁移到另一个项目，最建议迁移的是这些结论，而不是逐字复制整段聊天：

- 目标架构
- 模块职责
- 技术栈与版本
- 外部配置
- 当前进展
- 已知问题
- 下一步计划

这也是当前“聊天记录移植包”的用途。

## 6. 建议新项目接续方式

在新项目中，建议优先复制以下文件：

- `PROJECT_CONTEXT.md`
- `ARCHITECTURE.md`
- `HANDOVER.md`
- `docs/context-transfer/` 目录全部文档

然后在新会话里对 AI 直接说明：

> 请先阅读 `PROJECT_CONTEXT.md`、`ARCHITECTURE.md`、`HANDOVER.md` 和 `docs/context-transfer/`，再继续推进项目。
