<p align="center">
  <img src="assets/cover.png" alt="PromptMesh — AI Strategy & Canary Config Center" width="880">
</p>

<h1 align="center">PromptMesh</h1>

<p align="center"><strong>不用改代码发版，把 AI 策略变更变成可验证、可灰度、可秒级回滚的工程动作。</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17%20%2B%20Spring%20Boot%203.5-1A636E?style=flat-square" alt="Java 17 + Spring Boot 3.5" />
  <img src="https://img.shields.io/badge/AI%20Engine-Spring%20AI%20Sandbox-D95D39?style=flat-square" alt="Spring AI" />
  <img src="https://img.shields.io/badge/Sync-Long%20Polling%20%2B%20Redis%20Pub%2FSub-201E1C?style=flat-square" alt="Long Polling + Redis" />
  <img src="https://img.shields.io/badge/Stage-Architecture%20%26%20Design%20Baseline-52525B?style=flat-square" alt="Architecture Baseline" />
</p>

<p align="center">
  <a href="#结果预览">结果预览</a> ·
  <a href="#工作流">工作流</a> ·
  <a href="#系统架构">系统架构</a> ·
  <a href="#评测方案">评测方案</a> ·
  <a href="https://myhexu.xyz/">作者主页</a>
</p>

AI 应用上线之后，最频繁的迭代往往不在业务逻辑，而在 Prompt 模板、RAG 检索参数（Top-K、混合检索权重、重排阈值、索引集合路由）以及模型渠道与降级链路。把这些策略写死在代码里，每次微调都要重新打包发版，改坏结构化输出或检索质量时也缺少快速回退手段。PromptMesh 是一个面向 AI 应用的轻量级策略配置与灰度治理中心，通过极简 SDK 接入线上服务，在发布前校验模板契约并跑通核心回归样本，发布时通过长轮询与多级缓存实现毫秒级热更新、按用户一致性分桶灰度以及异常指标自动回滚。

| 给 PromptMesh | 从 PromptMesh 获得 |
| --- | --- |
| Prompt 模板、检索策略、模型路由与核心回归样例 | 契约校验结果、v1/v2 试跑 Diff、版本快照与审计记录 |
| 业务服务传入 `strategyId` 与路由键（如 `userId`） | 毫秒级本地缓存策略、一致性灰度分流与自动熔断回滚 |

## 结果预览

**场景**　线上客服 RAG 服务需要将 Prompt 从 `v12` 升级到 `v13`，同时将混合检索重排阈值从 `0.62` 调整为 `0.70` 并开启备用模型降级。先对 10% 流量灰度观察，再全量放量或触发异常回滚。

以下是发布与观测控制台的预期状态输出，用于说明核心交互：

```text
策略     rag.support.answer · v12 (stable) -> v13 (canary 10%)
校验     变量契约通过 ({{query}}, {{context}}) · JSON Schema 合法
回归     10/10 核心样例通过 · 平均耗时 -140ms · Token -8.3%
分发     长轮询推送 3/3 实例已同步 · 端到端延迟 P99 42ms
分桶     MurmurHash(userId) % 100 < 10 -> 命中 v13（同会话粘性一致）
熔断     规则: json_parse_error_rate > 3% (2m) -> 自动回滚至 v12
```

策略明确区分**在线推理期参数**（Prompt、Top-K、融合权重、重排阈值、模型 Fallback 链路，支持毫秒级热更新）与**离线索引期配置**（如不同切片策略对应的向量集合，通过灰度切换 `indexAlias` 路由实现无缝对照，避免对已入库向量产生误更新）。

## 工作流

| 阶段 | PromptMesh 的工作 | 开发者可以核对 |
| --- | --- | --- |
| 契约校验 | 解析模板占位符变量与预期 JSON Schema，拦截漏写变量或破坏输出契约的改动 | 哪些必填变量缺失，输出结构是否兼容当前代码 |
| 沙箱回归 | 用绑定的核心样例集并行试跑新旧版本，输出回答 Diff、耗时、Token 与格式合法率 | 改完 Prompt 是否引入格式退化或成本激增 |
| 灰度发布 | 写入不可变版本快照，服务端集群广播并通过长轮询推送至业务 SDK，按路由键分桶切流 | 当前灰度比例、各实例同步版本号与延迟 |
| 熔断观测 | 异步聚合 SDK 上报的调用耗时、Token、解析失败率与降级次数，异常时触发自动回滚 | v12 与 v13 的关键质量指标对比与告警状态 |
| 秒级回滚 | 人工一键或自动将活跃指针切回上一个稳定快照，无需重新构建与重启业务服务 | 回滚触发原因、生效耗时与全量实例收敛状态 |

## 系统架构

```mermaid
flowchart LR
    UI["管理控制台 · Diff/灰度/回滚"] --> API["PromptMesh Server (Spring Boot)"]
    API --> DB["MySQL (不可变版本快照 · 审计)"]
    API --> SYNC["Redis Pub/Sub (服务端集群广播)"]
    API --> EVAL["Spring AI 沙箱回归试跑"]
    SYNC --> API
    API -->|HTTP 长轮询 / SSE + MD5 兜底| SDK["业务 SDK (本地多级缓存 + 磁盘快照)"]
    SDK -->|一致性 Hash 分桶| APP["AI 应用 / RAG 服务"]
    SDK -->|异步指标上报| API
```

**技术方案**　Java 17 · Spring Boot 3.5 · Spring AI · MySQL · Redis · Java / Python SDK

PromptMesh 服务端以无状态集群部署，MySQL 持久化不可变版本快照与灰度规则，Redis Pub/Sub 仅负责服务端节点间变更广播而不直接暴露给业务侧。业务 SDK 通过 HTTP 长轮询（配合定时 Pull 与 MD5 校验）维持配置强收敛，并保留本地内存缓存与磁盘容灾快照，确保配置中心故障时业务服务零中断启动与运行。

| 关键设计 | 如何落地 |
| --- | --- |
| 不可变快照与并发发布锁 | 每次发布生成递增版本号的只读快照，通过数据库乐观锁/分布式锁防止并发覆盖 |
| Push + Pull 混合同步 | 服务端变更经 Redis Pub/Sub 唤醒挂起的长轮询请求；SDK 周期性拉取校验，避免断网丢消息 |
| 配置中心宕机容灾 | SDK 将最新合法配置落盘为本地快照，服务端不可达时自动降级读取本地缓存并持续探测恢复 |
| 粘性灰度与自动回滚 | 基于 `MurmurHash(routingKey) % 100` 保证同用户会话不抖动；灰度组解析失败率超阈值自动切回稳态 |
| AI 原生发布门禁 | 内置模板变量契约校验、输出 Schema 检查与基于 Spring AI 的发布前小样本对照回归 |

<details>
<summary><strong>查看边界和异常处理</strong></summary>

- **配置中心宕机或网络分区**。SDK 命中本地内存缓存，服务重启时回退加载本地磁盘快照，绝不阻塞业务主链路启动；恢复连通后按版本号自动追平。
- **并发发布与乱序推送**。所有策略快照携带单调递增 `version` 与内容摘要 `checksum`；SDK 拒绝应用低于当前版本号的旧配置，防止网络乱序导致配置倒退。
- **RAG 离线参数边界**。切片大小与 Embedding 模型变更不伪装成热更新，而是通过维护多版本 `collectionAlias` 映射并在策略中心做别名灰度切换完成对照。
- **指标上报反压**。SDK 侧遥测数据采用有界内存队列 + 批量异步上报，队列满时主动丢弃监控样本，绝不影响线上推理 P99 延迟。

</details>

## 评测方案

通过并发压测脚本、故障注入实验和固定 Prompt/RAG 回归样例集，对配置同步性能、一致性容错和灰度治理能力进行可复现量化验证。所有数据由自动化测试与压测报告直接生成。

| 指标 | 核对方式 |
| --- | --- |
| 推送端到端延迟 P99 | 从控制台提交发布到多实例 SDK 本地缓存更新完成的毫秒级分布 |
| 断网重连收敛率 | 模拟实例断网、重启与消息丢失，校验 Pull 兜底后最终版本 100% 一致 |
| 契约破坏拦截率 | 构造缺失变量、非法占位符与破坏 JSON Schema 的测试用例，验证发布前拦截率 |
| 灰度分桶偏差与粘性 | 10 万次模拟请求统计分桶比例误差（< 0.5%）与同 `userId` 100% 路由一致 |
| 异常自动回滚耗时 | 注入高比例格式解析错误，验证从触发熔断到全实例切回稳态版本的秒级耗时 |
| 宕机零中断启动 | 停止 PromptMesh 服务端后重启业务实例，验证基于磁盘快照的 100% 可用性 |

仓库当前发布项目设计与架构基线。服务端、SDK 实现与实测压测/对照报告以仓库后续提交为准。

## 技术参考

配置推送、缓存一致性与模型集成设计参考相关开源工程与官方文档。 [Spring AI](https://docs.spring.io/spring-ai/reference/) · [Nacos](https://github.com/alibaba/nacos)

---

<p align="center">
  <strong><a href="https://myhexu.xyz/">Lexian</a> 独立作品矩阵</strong><br/>
  <sub>桌面工作台 &amp; 开源教材：</sub>
  <a href="https://github.com/LexianLix/Codara">构川 Codara</a> ·
  <a href="https://github.com/LexianLix/foliora">阅屿 Foliora</a> ·
  <a href="https://github.com/LexianLix/neiora">邻栖 Neiora</a> ·
  <a href="https://github.com/LexianLix/OpenCS-Textbooks">知序 OpenCS</a> ·
  <a href="https://github.com/LexianLix/asteria">Asteria</a><br/>
  <sub>移动应用 &amp; 声场：</sub>
  <a href="https://github.com/LexianLix/ondune">音潋 Ondune</a> ·
  <a href="https://github.com/LexianLix/manxia">漫匣 Manxia</a> ·
  <a href="https://github.com/LexianLix/echora">聆汐 Echora</a> ·
  <a href="https://myhexu.xyz/hexu/">禾序 Hexu</a><br/>
  <sub>AI 工程系统：</sub>
  <a href="https://github.com/LexianLix/PromptMesh">PromptMesh</a> ·
  <a href="https://github.com/LexianLix/CodeVoyager">CodeVoyager</a>
</p>
