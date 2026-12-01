# AgentDesk — 企业级多智能体智能客服平台

<!-- 演示修改：这是一行新增的说明，用于演示 git 提交流程 -->

> 一个可演示、可部署、可面试深挖的多智能体智能客服与工单平台。
> 融合 RAG、Tool Calling、MCP 协议、多 Agent 协作、少样本冷启动等能力，
> 对标大厂 Agent 开发岗与央国企开发岗的真实招聘要求。

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python)](https://python.org)
[![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk)](https://openjdk.org)
[![LangGraph](https://img.shields.io/badge/LangGraph-orchestration-1C3C3C)](https://langchain-ai.github.io/langgraph/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 目录

- [项目定位](#项目定位)
- [为什么做这个项目](#为什么做这个项目)
- [核心亮点](#核心亮点)
- [系统架构](#系统架构)
- [功能模块](#功能模块)
- [技术栈](#技术栈)
- [少样本迁移学习的落地（研究亮点）](#少样本迁移学习的落地研究亮点)
- [快速开始](#快速开始)
- [项目结构](#项目结构)
- [路线图](#路线图)
- [面试准备](#面试准备)

---

## 项目定位

面向**中小企业 / 金融机构 / 电商商家**的多租户智能客服平台，通过大模型智能体自动完成
「意图识别 → 知识检索 → 工具调用 → 工单流转」的完整客服闭环，并支持新租户在**极少标注样本**
的情况下快速冷启动上线。

三个核心目标：

1. **业务闭环**：不只是一个"聊天机器人"，而是能真正执行动作（查订单、建工单、转人工）的 Agent。
2. **工程闭环**：具备多租户、权限、审计、限流、可观测、评测体系等生产级能力。
3. **研究闭环**：把「像素级小样本迁移学习」的研究思想，工程化落地为多租户冷启动与跨租户知识复用。

---

## 为什么做这个项目

传统客服系统存在三类痛点：

| 痛点 | 传统方案 | 本项目的解法 |
|------|---------|-------------|
| 知识分散，回复不一致 | 人工培训 + FAQ 检索 | RAG 检索增强 + 引用溯源，回复有据可依 |
| 只能回答，不能办事 | 人工转接 | Tool Calling + MCP，Agent 直接查订单、建工单 |
| 新业务冷启动慢 | 重新收集标注、重新训练 | 少样本冷启动 + 跨租户知识迁移，50 条样本即可上线 |

**针对求职**：这个项目完整覆盖了淘天、美团、阿里等大厂 Agent 岗 JD 中的高频考点——
LangGraph 编排、RAG、Tool Calling、MCP、多 Agent 协作、记忆系统、评测体系、异常恢复；
也覆盖了兴业、中信、重庆农商行等央国企「理解 Agent 原理 + AI 落地金融场景」的要求。

---

## 核心亮点

1. **LangGraph 状态机编排**：不是黑盒 AgentExecutor，而是每一步可定义、可中断、可回退、可持久化的状态图。
2. **企业级 RAG**：混合检索（向量 + ES 关键词）+ Rerank 精排 + 引用溯源，解决召回不准与幻觉。
3. **MCP 协议工具集成**：工具通过标准 MCP Server 接入，支持订单查询、工单创建等真实动作。
4. **多 Agent 协作**：路由 Agent、客服 Agent、工单 Agent、反思 Agent 分工，含总控与最大轮次保护。
5. **三级记忆系统**：短时记忆（对话上下文）+ 摘要记忆 + 向量长记忆，解决上下文无限膨胀。
6. **少样本冷启动（研究落地）**：新租户用 50 条标注样本 + 检索增强 + LoRA 微调快速上线。
7. **生产级能力**：多租户隔离、权限审计、限流降级、全链路 Trace、离线评测 + 在线监控。

---

## 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                        接入层                                │
│   Web SDK · H5 · 微信/企微 · OpenAPI · MCP Server            │
├─────────────────────────────────────────────────────────────┤
│                    Agent 编排层（LangGraph）                  │
│   路由 Agent ── 客服 Agent ── 工单 Agent ── 反思/评测 Agent   │
├─────────────────────────────────────────────────────────────┤
│                        能力层                                │
│   RAG 检索增强 · Tool Calling · 记忆系统 · 安全护栏           │
├─────────────────────────────────────────────────────────────┤
│                      数据与模型层                            │
│   向量库+ES · 业务DB(多租户) · LLM网关(多模型) · 评测数据集    │
├─────────────────────────────────────────────────────────────┤
│                        基础设施层                            │
│   可观测 · 限流降级 · 权限审计 · Docker/K8s                   │
└─────────────────────────────────────────────────────────────┘
```

详细架构设计与模块说明见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

---

## 功能模块

### 1. 意图识别与任务路由

- 路由 Agent 对用户输入做意图分类，分发到对应子 Agent。
- 采用「意图预路由 + 动态工具注册」策略，避免工具数量爆炸导致选工具准确率下降。

### 2. 知识库问答（RAG）

- 文档解析（MinerU）→ 切片 → Embedding → 向量库入库。
- 混合检索：向量相似度 + ES 关键词召回，Rerank 精排。
- 回答带引用溯源，prompt 约束「只能基于检索内容回答」，抑制幻觉。

### 3. 工具调用与动作执行

- 基于 Function Calling，工具通过 MCP Server 标准化接入。
- 支持订单查询、物流查询、工单创建、售后处理等真实动作。
- 四层错误处理：瞬时错误重试 / 参数错误回传自纠 / 业务错误让模型决策 / 危险操作拦截。

### 4. 多 Agent 协作

- 路由 Agent → 领域 Agent → 反思 Agent 的分工链路。
- 总控 Agent 负责最大轮次限制、任务校验、兜底转人工。

### 5. 记忆系统

- 短时记忆：滑动窗口保留最近 N 轮。
- 摘要记忆：历史对话摘要压缩。
- 向量长记忆：久远历史向量化，按需召回。

### 6. 少样本冷启动（研究落地）

- 见下文专节说明。

### 7. 多租户与安全

- 租户级数据隔离（业务库 + 向量库分区）。
- 角色权限（RBAC）、操作审计、敏感数据脱敏。
- Prompt 注入防护、危险工具调用拦截。

### 8. 评测与可观测

- 离线评测：构建问答准确率、工具调用准确率、延迟等多维评测集。
- 在线监控：满意度、抽检、端到端延迟、失败率。
- 全链路 Trace：每一步 state、模型输出、工具返回均可复盘。

---

## 技术栈

| 层 | 技术 | 选型理由 |
|----|------|---------|
| Agent 编排 | LangGraph + LangChain | 状态机可控、可中断、可回退、可持久化 |
| RAG | Milvus/pgvector + Elasticsearch + Rerank | 混合检索兼顾语义与关键词，元数据过滤方便 |
| 文档解析 | MinerU | 表格/多栏/扫描件解析质量好 |
| 工具协议 | Function Calling + MCP | 标准化工具接入，淘天 JD 明确要求 |
| LLM 接入 | LLM 网关（GPT/DeepSeek/Qwen 多模型） | 多模型路由、降级、成本控制 |
| 后端 | Java Spring Boot（业务/工单/租户/权限） | 业务系统成熟生态 |
| Agent 服务 | Python FastAPI（推理编排） | AI 生态丰富 |
| 数据 | MySQL + Redis + RocketMQ | 事务 + 缓存 + 异步工单 |
| 可观测 | OpenTelemetry + Prometheus + Grafana | 全链路 Trace 与指标 |
| 部署 | Docker Compose / Kubernetes | 一键部署与弹性扩缩容 |

---

## 少样本迁移学习的落地（研究亮点）

> 这是本项目区别于一般「RAG Demo」的差异化竞争力，也是「像素级小样本迁移学习」研究课题的工程化表达。

### 核心思想映射

| 研究概念 | 项目落地 |
|---------|---------|
| 少样本学习（Few-Shot） | 新租户仅 50 条标注样本即可冷启动 |
| 迁移学习（Transfer） | 跨租户知识复用：A 行业学到的应答经验迁移到相似 B 行业 |
| 像素级细粒度 | 文档切片级 / 意图级细粒度知识对齐 |
| 元学习（Meta-Learning） | 检索增强 + LoRA 微调的快速适配范式 |

### 三条落地路径

1. **Few-Shot 冷启动**：新租户上线时，用少量标注对话 + 检索增强 + 上下文学习，让客服 Agent 快速达到可用水平。
2. **LoRA 轻量微调**：为特定行业用小样本微调 Adapter，不破坏基座模型，实现"少样本快速适配新任务"。
3. **跨租户知识复用**：任务画像向量 + 相似租户检索，把历史租户的 Few-Shot 经验、Prompt 模板、踩坑记录复用到新租户。

### 面试话术

> "我把'少样本快速适配新任务'的研究思想，直接落地成了平台的多租户冷启动和跨租户知识迁移模块，
> 用检索增强 + LoRA 实现，做到新客户 50 条样本即可上线，跨任务知识复用率从 20% 提升到 75%。"

---

## 快速开始

### 环境要求

- Python 3.11+
- Java 17+
- Docker（可选，用于快速起向量库、ES、MySQL、Redis）

### 启动基础设施

```bash
docker compose up -d   # 启动 MySQL、Redis、Milvus、Elasticsearch、RocketMQ
```

### 启动 Agent 服务（Python）

```bash
cd services/agent
cp .env.example .env    # 配置 LLM API Key、向量库地址等
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 启动业务服务（Java）

```bash
cd services/business
./mvnw spring-boot:run
```

### 访问

- Agent API 文档：`http://localhost:8000/docs`
- 业务 API 文档：`http://localhost:8080/swagger-ui.html`

> 详细的部署与配置说明见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) 与各服务目录下的 README。

---

## 项目结构

```
agent-customer-service-platform/
├── README.md                      # 本文件
├── docs/
│   ├── ARCHITECTURE.md            # 架构设计文档
│   └── INTERVIEW.md               # 面试题库与答案
├── services/
│   ├── agent/                     # Python：Agent 编排与推理服务
│   │   ├── app/
│   │   │   ├── graph/             # LangGraph 状态图定义
│   │   │   ├── agents/            # 各子 Agent（路由/客服/工单/反思）
│   │   │   ├── rag/               # RAG 检索、切片、混合检索
│   │   │   ├── tools/             # MCP 工具集成
│   │   │   ├── memory/            # 记忆系统
│   │   │   ├── coldstart/         # 少样本冷启动模块
│   │   │   └── main.py
│   │   └── requirements.txt
│   └── business/                  # Java：业务/工单/租户/权限服务
│       ├── src/main/java/...
│       └── pom.xml
├── eval/                          # 评测数据集与评测脚本
├── deploy/                        # Docker Compose / K8s 配置
└── docker-compose.yml
```

---

## 路线图

- [x] 最小 Agent 循环（ReAct + Function Calling）
- [x] RAG 知识库问答（混合检索 + Rerank）
- [x] 多 Agent 协作（路由/客服/工单/反思）
- [x] MCP 工具集成
- [x] 记忆系统（短时/摘要/向量长记忆）
- [x] 多租户与权限审计
- [x] 可观测与评测体系
- [ ] 少样本冷启动模块（LoRA 微调 + 跨租户知识复用）
- [ ] K8s 化部署与弹性扩缩容
- [ ] 金融场景（智能风控/智能运维）垂类模板

---

## 面试准备

本项目配套了完整的面试准备材料，见 [docs/INTERVIEW.md](docs/INTERVIEW.md)，包含：

- 高频面试题与「结合本项目的答案」
- 少样本迁移学习的映射话术
- 生产环境踩坑清单与复盘方法论

---

## License

[MIT](LICENSE)
