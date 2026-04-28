# 交接说明

## 1. 交接时间点

- 交接日期：2026-04-20
- 当前仓库：三项目拆分后的 `artificial-intelligence-platform` 样例版本

## 2. 已完成的主要工作

### 2.1 工程拆分

已完成三项目结构：

- `frontend-web`
- `modeling-service`
- `runtime-platform`

### 2.2 前端

前端知识库页已接入真实后端能力，支持：

- 文档上传
- 文档索引状态查看
- 单文档重建
- 批量重建
- 异步任务进度展示
- 失败任务重试

### 2.3 建模服务

已经具备：

- Ontology / AI / Knowledge / Publish 四类接口骨架
- 文档上传到对象存储
- 文档正文抽取、切片、Embedding、写入 Manticore
- 异步索引任务、失败重试、进度查询

同时补充了 `local` profile，用于本地调试：

- H2 文件库替代 MySQL
- 本地发布事件改为日志记录，不依赖 Ignite

### 2.4 Runtime

已经具备：

- Runtime 多模块骨架
- Ontology 元模型、对象、关系、脚本执行引擎
- OAG / RAG / Agent / MCP / A2A / 连接器骨架
- `runtime-service` 本地 `local` profile
- 本地内存仓储实现，便于调试

## 3. 最近补过的关键修复

### 3.1 建模服务侧

- 修正 `PublishService` 中的语法错误和发布事件调用方式
- 新增本地数据源配置，避免本地直接依赖 MySQL
- `ai_mcp_server_config` 表字段从 `authorization` 调整到 `authorization_value`，避开 H2 关键字冲突
- `KnowledgeEmbeddingClient` / `KnowledgeManticoreClient` 切换为 `SimpleClientHttpRequestFactory`，避免 Java `HttpClient` 在异常环境中初始化失败

### 3.2 Runtime 侧

- 修正 `runtime-core` 缺失 `slf4j-api` 依赖
- 修正 `SampleRuntimeDataFactory` 中 `Map.of` 参数过多的问题，改为 `Map.ofEntries`
- 修正运行时启动脚本，先安装父 POM 和各子模块，再从 `runtime-service` 模块目录启动
- 修正 `spring-boot:run` 参数传递方式，确保 `local` profile 与 `8081` 生效

## 4. 当前仍存在的问题

### 4.1 当前 Codex 会话中的 Windows Socket 10106

在这个会话环境里，Java 进程创建或绑定 socket 时仍会报：

- `Unrecognized Windows Sockets error: 10106: socket`

它会影响：

- Maven 访问远程仓库
- Java `HttpClient`
- Tomcat 绑定端口

因此，在当前会话中：

- 服务能跑到 `Tomcat initialized with port ...`
- 但在真正开始监听端口时失败

这更像是当前执行会话环境的问题，而不是项目主逻辑的问题。

### 4.2 ZooKeeper 端口冲突要点

用户此前贴过 ZooKeeper 日志，说明：

- ZooKeeper 主服务：`2181`
- ZooKeeper Jetty AdminServer：`8080`

所以 Runtime 本地启动默认应走：

- `runtime-service`：`8081`

## 5. 当前推荐的本地启动方式

- 建模服务：`C:\Users\lenovo\Desktop\智能体-本体\OAG（ontology-augmented generation）- 本体增强生成\.local-run\start-modeling.cmd`
- 运行时服务：`C:\Users\lenovo\Desktop\智能体-本体\OAG（ontology-augmented generation）- 本体增强生成\.local-run\start-runtime.cmd`

## 6. 建议下一个会话优先关注的事情

1. 在用户自己的普通终端里验证两个脚本能否启动成功
2. 若服务正常启动，再联调前端代理与后端端口
3. 继续把建模数据与 Runtime 加载链路打通
4. 继续推进 OAG / RAG / Agent 的主链路联调

## 7. 旧文档说明

- `docs/oag-runtime-architecture.md` 是旧阶段文档，记录了更早期的 `platform / domain / app` 分层
- 迁移到新项目时，不建议把它当主文档，除非要追溯早期设计演化
