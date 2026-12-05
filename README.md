# Academic & Engineering Mermaid Templates（学术论文与研发架构 Mermaid 模板库）

> 告别 Word / PPT 手动拉框改一个字全歪！精选 **10 套开箱即用的学术开题与工程架构 Mermaid 模板**，支持直接复制到 GitHub / 掘金 / Notion / 本地 Markdown 渲染，或在线一键换配色、免登录无水印导出高清 PNG / SVG / Word。

🚀 **免登录在线预览与高清导出（GitHub Pages 纯前端本地运行）**：[打开 10 套模板在线预览工具](https://poetsc.github.io/academic-mermaid-templates/)（支持切换 4 套学术/工程配色、实时改代码、一键导出 SVG & 2x 白底 PNG）

👉 **需要可视化拖拽排版 / Word 导出**：[在 图搭子 Diagramate 中打开编辑器](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

国内访问较慢可使用 Gitee 镜像仓库：https://gitee.com/sammiller/academic-mermaid-templates

---

## 目录 / Contents

### 学术论文与开题报告（`academic/`）
1. [01 - 开题报告 4 层标准技术路线图](#1-开题报告-4-层标准技术路线图--4-layer-thesis-tech-roadmap)（`academic/01-thesis-tech-roadmap.mmd`）
2. [02 - 算法对比与消融实验流程图](#2-算法对比与消融实验流程图--experiment--ablation-pipeline)（`academic/02-experiment-ablation-flow.mmd`）
3. [03 - 文献综述分类演进树](#3-文献综述分类演进树--literature-review-taxonomy)（`academic/03-literature-review-tree.mmd`）
4. [04 - 毕业论文与科研进度甘特图](#4-毕业论文与科研进度甘特图--research-schedule-gantt)（`academic/04-research-gantt-schedule.mmd`）

### 研发架构与工程文档（`engineering/`）
5. [05 - 微服务系统分层架构图](#5-微服务系统分层架构图--microservice-layered-architecture)（`engineering/05-microservice-architecture.mmd`）
6. [06 - 高并发下单与超时取消时序图](#6-高并发下单与超时取消时序图--order--timeout-sequence)（`engineering/06-order-timeout-sequence.mmd`）
7. [07 - 订单支付状态机图](#7-订单支付状态机图--order-payment-state-machine)（`engineering/07-order-state-machine.mmd`）
8. [08 - CI/CD 灰度发布流水线](#8-cicd-灰度发布流水线--cicd-canary-release-pipeline)（`engineering/08-cicd-release-pipeline.mmd`）
9. [09 - 核心业务数据库 ER 实体关系图](#9-核心业务数据库-er-实体关系图--database-er-diagram)（`engineering/09-er-database-schema.mmd`）
10. [10 - RAG 检索增强与大模型系统架构图](#10-rag-检索增强与大模型系统架构图--rag--llm-pipeline)（`engineering/10-rag-llm-architecture.mmd`）

---

## 推荐学术清爽配色（可直接用于 Mermaid `classDef`）

| 风格 | 主色边框 | 浅底填充 | 强调色 | 适用场景 |
|---|---|---|---|---|
| **清华学术蓝** | `#1E40AF` | `#EFF6FF` | `#2563EB` | 工科/计算机开题路线图 |
| **顶刊莫兰迪绿** | `#047857` | `#ECFDF5` | `#10B981` | 实验对比与消融分析 |
| **极简黑白灰** | `#334155` | `#F8FAFC` | `#0F172A` | 黑白打印版毕业论文 |
| **工程架构暖橙** | `#C2410C` | `#FFF7ED` | `#EA580C` | 系统 RFC 与微服务架构 |

---

## 1. 开题报告 4 层标准技术路线图 / 4-Layer Thesis Tech Roadmap

适合硕博/本科开题报告与毕业论文第一章，完整呈现「问题提出 → 核心方法 → 实验验证 → 总结落地」闭环。

- 源文件：[`academic/01-thesis-tech-roadmap.mmd`](./academic/01-thesis-tech-roadmap.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
flowchart TB
  subgraph S1["一、问题提出与文献综述"]
    A1["行业痛点与研究背景"] --> A2["国内外研究现状梳理"]
    A2 --> A3["明确研究缺口与核心目标"]
  end

  subgraph S2["二、核心方法与模型构建"]
    B1["多源数据采集与预处理"] --> B2["核心特征提取与模块设计"]
    B2 --> B3["关键算法优化与策略融合"]
  end

  subgraph S3["三、实验验证与对比分析"]
    C1["公开基准数据集测试"] --> C2["与主流基线方法对比"]
    C2 --> C3["消融实验与敏感性分析"]
  end

  subgraph S4["四、原型实现与研究总结"]
    D1["原型系统工程落地验证"] --> D2["研究结论与未来工作展望"]
  end

  S1 --> S2 --> S3 --> S4
```

---

## 2. 算法对比与消融实验流程图 / Experiment & Ablation Pipeline

适合论文实验章节，清晰展示数据集划分、基线对比、消融变体与统一评估指标闭环。

- 源文件：[`academic/02-experiment-ablation-flow.mmd`](./academic/02-experiment-ablation-flow.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
flowchart LR
  D["原始数据集<br/>(清洗 / 去重 / 归一化)"] --> Split{"分层抽样划分"}
  Split -->|"70%"| Train["训练集"]
  Split -->|"15%"| Val["验证集<br/>(超参数调优)"]
  Split -->|"15%"| Test["测试集<br/>(盲测评估)"]

  Train --> Model["本文方法"]
  Val --> Model
  Model --> Eval["统一评估指标<br/>(F1 / Precision / Latency)"]

  Test --> Eval
  Base["主流基线模型<br/>(Baseline 1/2/3)"] --> Eval
  Ablation["消融变体<br/>(去除模块 A / B)"] --> Eval
  Eval --> Out["统计显著性检验与可视化分析"]
```

---

## 3. 文献综述分类演进树 / Literature Review Taxonomy

适合论文第二章文献综述，按技术演进路线归类代表方法与局限，自然引出本文切入点。

- 源文件：[`academic/03-literature-review-tree.mmd`](./academic/03-literature-review-tree.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
flowchart LR
  Root["核心研究领域<br/>方法演进分类"] --> M1["一、传统规则与统计方法"]
  Root --> M2["二、深度学习端到端方法"]
  Root --> M3["三、大模型与多模态融合"]

  M1 --> M1a["优点：可解释性强、开销低"]
  M1 --> M1b["局限：依赖人工特征、泛化弱"]

  M2 --> M2a["优点：自动特征提取、精度高"]
  M2 --> M2b["局限：标注成本高、跨域退化"]

  M3 --> M3a["优点：零样本与上下文推理强"]
  M3 --> M3b["本文切入点：轻量化推理 + 领域对齐"]
```

---

## 4. 毕业论文与科研进度甘特图 / Research Schedule Gantt

适合开题报告「研究进度安排」或基金申报时间规划表，阶段里程碑一目了然。

- 源文件：[`academic/04-research-gantt-schedule.mmd`](./academic/04-research-gantt-schedule.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
gantt
  title 毕业论文研究进度与里程碑安排
  dateFormat YYYY-MM-DD
  axisFormat %Y-%m

  section 选题与开题
  文献调研与问题凝练      :done,    p1, 2026-09-01, 35d
  开题报告撰写与答辩      :done,    p2, after p1, 25d

  section 方法与实验
  数据构建与基线复现      :active,  p3, after p2, 40d
  核心模型设计与消融实验  :         p4, after p3, 50d

  section 撰写与答辩
  论文初稿撰写与导师修改  :         p5, after p4, 45d
  查重盲审与最终答辩      :         p6, after p5, 25d
```

---

## 5. 微服务系统分层架构图 / Microservice Layered Architecture

适合技术方案评审（RFC）与毕业设计系统架构章，清晰划定接入层、网关、核心服务与存储边界。

- 源文件：[`engineering/05-microservice-architecture.mmd`](./engineering/05-microservice-architecture.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
flowchart TB
  subgraph Client["接入层"]
    Web["Web 管理端"]
    App["移动端 / 小程序"]
  end

  subgraph Gateway["网关与安全层"]
    GW["API Gateway<br/>(鉴权 / 限流 / 路由)"]
  end

  subgraph Service["核心业务服务层"]
    UserSvc["用户与权限服务"]
    OrderSvc["订单核心服务"]
    PaySvc["支付结算服务"]
    NotifySvc["异步通知服务"]
  end

  subgraph Storage["数据与消息层"]
    DB[("MySQL 主从库")]
    Redis[("Redis 缓存与分布式锁")]
    MQ[["消息队列 (Kafka / RabbitMQ)"]]
  end

  Web --> GW
  App --> GW
  GW --> UserSvc
  GW --> OrderSvc
  OrderSvc --> PaySvc
  OrderSvc --> Redis
  OrderSvc --> DB
  PaySvc --> MQ
  MQ --> NotifySvc
```

---

## 6. 高并发下单与超时取消时序图 / Order & Timeout Sequence

适合接口设计与高并发系统详细设计，明确 Redis 原子扣减、正常分支与超时关单异步链路。

- 源文件：[`engineering/06-order-timeout-sequence.mmd`](./engineering/06-order-timeout-sequence.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
sequenceDiagram
  autonumber
  actor U as 用户
  participant GW as API网关
  participant O as 订单服务
  participant R as Redis
  participant DB as MySQL
  participant MQ as 延迟队列

  U->>GW: 提交下单请求
  GW->>O: 鉴权通过，转发请求
  O->>R: Lua 原子扣减库存
  alt 库存不足
    R-->>O: 返回扣减失败
    O-->>U: 提示「库存已售罄」
  else 扣减成功
    R-->>O: 返回扣减成功
    O->>DB: 写入待支付订单
    O->>MQ: 投递 15 分钟延迟消息
    O-->>U: 返回订单号与支付参数
  end
  Note over MQ,O: 超时未支付则自动关单并回补库存
```

---

## 7. 订单支付状态机图 / Order Payment State Machine

适合电商/SaaS 计费系统状态流转文档，防止非法状态跃迁与边界遗漏。

- 源文件：[`engineering/07-order-state-machine.mmd`](./engineering/07-order-state-machine.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
stateDiagram-v2
  [*] --> 待支付: 创建订单
  待支付 --> 已支付: 支付回调成功
  待支付 --> 已关闭: 15分钟超时 / 用户取消
  已支付 --> 履约中: 审核通过并派单
  已支付 --> 退款中: 用户申请退款
  履约中 --> 已完成: 确认收货 / 交付验收
  退款中 --> 已退款: 退款回调成功
  已完成 --> [*]
  已关闭 --> [*]
  已退款 --> [*]
```

---

## 8. CI/CD 灰度发布流水线 / CI/CD Canary Release Pipeline

适合研发效能、DevOps 方案与工程实践报告，串联代码检查、构建、灰度观测与回滚闭环。

- 源文件：[`engineering/08-cicd-release-pipeline.mmd`](./engineering/08-cicd-release-pipeline.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
flowchart LR
  Commit["Git Push / PR"] --> CI["CI 自动化检查<br/>(Lint + 单测 + 类型检查)"]
  CI --> Build["构建 Docker 镜像<br/>推送制品库"]
  Build --> Stage["预发环境回归测试"]
  Stage --> Canary["生产灰度发布<br/>(5% -> 20% 流量)"]
  Canary --> Metric{"核心指标监控<br/>(错误率 / P99延迟)"}
  Metric -->|"指标正常"| Full["100% 全量发布"]
  Metric -->|"触发告警"| Rollback["一键秒级回滚"]
```

---

## 9. 核心业务数据库 ER 实体关系图 / Database ER Diagram

适合毕业设计数据库章节、后端表结构评审与系统设计文档，完整呈现实体、主外键与一对多关系。

- 源文件：[`engineering/09-er-database-schema.mmd`](./engineering/09-er-database-schema.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ ADDRESS : has
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : referenced_in
    CATEGORY ||--o{ PRODUCT : classifies
    ORDER ||--o| PAYMENT : paid_by

    USER {
        bigint id PK
        varchar phone UK
        varchar nickname
        datetime created_at
    }
    ORDER {
        bigint id PK
        bigint user_id FK
        varchar status
        decimal total_amount
        datetime created_at
    }
    PRODUCT {
        bigint id PK
        bigint category_id FK
        varchar sku UK
        decimal price
        int stock
    }
```

---

## 10. RAG 检索增强与大模型系统架构图 / RAG & LLM Pipeline

适合大模型应用论文、AI 工程架构方案与技术评审，清晰拆分离线知识库构建与在线混合召回/重排/核验链路。

- 源文件：[`engineering/10-rag-llm-architecture.mmd`](./engineering/10-rag-llm-architecture.mmd)
- 在线美化与无水印导出：[在 图搭子 中编辑此模板](https://diagramate.cn/editor?utm_source=github&utm_medium=readme&utm_campaign=academic-mermaid-templates)

```mermaid
flowchart TB
  subgraph Offline["离线知识库构建（Ingestion Pipeline）"]
    Doc["原始文档<br/>(PDF / Markdown / HTML)"] --> Parse["版面解析与清洗"]
    Parse --> Chunk["语义分块<br/>(Chunking + Overlap)"]
    Chunk --> Emb1["Embedding 向量化"]
    Emb1 --> VecDB[("向量数据库<br/>+ 倒排索引")]
  end

  subgraph Online["在线检索与生成（RAG Query Pipeline）"]
    Q["用户提问"] --> Rewrite["查询改写与意图识别"]
    Rewrite --> Recall["混合召回<br/>(Vector + BM25)"]
    VecDB -.-> Recall
    Recall --> Rerank["重排模型 (Reranker)<br/>Top-K 精选"]
    Rerank --> Prompt["构造带引用来源的 Prompt"]
    Prompt --> LLM["大语言模型生成回答"]
    LLM --> Guard["幻觉与引用核验"]
    Guard --> Ans["输出答案 + 溯源引用"]
  end
```


---

## 常见 Mermaid 语法避坑（4 条）

1. **含括号/冒号的中文节点务必加双引号**：写 `A["API Gateway (鉴权)"]`，不要写 `A[API Gateway (鉴权)]`。
2. **不要用小写 `end` 当节点 ID**：会与 `subgraph ... end` 关键字冲突，改用 `EndNode["结束"]`。
3. **箭头使用英文半角连字符**：避免从聊天工具复制时 `-->` 被替换成中文破折号。
4. **导出高清图放进 Word 论文**：推荐导出 **SVG 矢量图** 或 **2x/3x 高清 PNG**，避免低清截图打印发虚。

## License

[MIT](./LICENSE)
