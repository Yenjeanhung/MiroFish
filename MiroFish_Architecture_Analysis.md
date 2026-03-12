# MiroFish 项目技术架构与数据流转分析报告

## 1. 项目概述

MiroFish 是一款基于多智能体技术的新一代 AI 预测引擎，通过提取现实世界的种子信息（如突发新闻、政策草案、金融信号），自动构建出高保真的平行数字世界。在此空间内，成千上万个具备独立人格、长期记忆与行为逻辑的智能体进行自由交互与社会演化，用户可透过「上帝视角」动态注入变量，精准推演未来走向。

## 2. 技术架构

### 2.1 整体架构

MiroFish 采用前后端分离的架构设计：

```mermaid
flowchart TD
    subgraph 前端层
        A[Vue.js 前端应用]
        B[Vue Router 路由管理]
        C[组件库]
    end
    
    subgraph 后端层
        D[Flask 后端服务]
        E[API 路由]
        F[核心服务]
        G[工具服务]
    end
    
    subgraph 数据层
        H[Zep 知识图谱]
        I[本地文件存储]
        J[LLM API 接口]
    end
    
    A --> B
    B --> C
    C --> E
    E --> D
    D --> F
    F --> G
    G --> H
    G --> I
    G --> J
```

### 2.2 核心组件

| 组件 | 职责 | 技术实现 | 位置 |
|------|------|----------|------|
| 前端应用 | 用户界面，流程控制 | Vue 3, Vue Router | frontend/ |
| 后端服务 | API 处理，业务逻辑 | Flask, Flask-CORS | backend/run.py |
| 图谱服务 | 知识图谱构建与管理 | Zep API | backend/app/services/graph_builder.py |
| 本体生成器 | 从文档生成本体定义 | LLM | backend/app/services/ontology_generator.py |
| 模拟管理器 | 智能体配置与模拟管理 | 自定义服务 | backend/app/services/simulation_manager.py |
| 报告生成器 | 分析报告生成 | ReportAgent | backend/app/services/report_agent.py |

## 3. 核心流程

MiroFish 的工作流程分为五个主要步骤，构成完整的数据流转闭环：

### 3.1 步骤 1：图谱构建

**流程描述：**
1. 用户上传文档文件（PDF/MD/TXT）并描述模拟需求
2. 系统提取文档文本，使用 LLM 生成本体定义
3. 基于本体定义构建知识图谱，存储到 Zep

**数据流转：**
```mermaid
flowchart LR
    A[用户上传文档] --> B[文本提取]
    B --> C[LLM 生成本体]
    C --> D[文本分块]
    D --> E[构建 Zep 图谱]
    E --> F[图谱数据存储]
```

**核心代码：**
- 文档上传与本体生成：`backend/app/api/graph.py:121-254`
- 图谱构建：`backend/app/api/graph.py:259-524`

### 3.2 步骤 2：环境搭建

**流程描述：**
1. 从 Zep 图谱中读取并过滤实体
2. 为每个实体生成 OASIS Agent Profile
3. LLM 智能生成模拟配置（时间、事件、平台等）

**数据流转：**
```mermaid
flowchart LR
    A[读取 Zep 图谱实体] --> B[过滤实体]
    B --> C[生成 Agent Profile]
    C --> D[生成模拟配置]
    D --> E[保存配置文件]
```

**核心代码：**
- 实体读取：`backend/app/api/simulation.py:47-160`
- 模拟准备：`backend/app/api/simulation.py:358-634`

### 3.3 步骤 3：开始模拟

**流程描述：**
1. 启动模拟运行器，加载配置和 Agent Profile
2. 双平台（Twitter/Reddit）并行模拟
3. 动态更新智能体记忆和行为

**数据流转：**
```mermaid
flowchart LR
    A[加载模拟配置] --> B[初始化智能体]
    B --> C[启动模拟循环]
    C --> D[智能体交互]
    D --> E[更新记忆]
    E --> C
    C --> F[模拟完成]
```

**核心代码：**
- 模拟管理：`backend/app/services/simulation_runner.py`
- 并行模拟：`backend/scripts/run_parallel_simulation.py`

### 3.4 步骤 4：报告生成

**流程描述：**
1. Report Agent 分析模拟结果和图谱数据
2. 生成结构化分析报告，包括执行摘要、关键发现等
3. 保存报告并提供下载

**数据流转：**
```mermaid
flowchart LR
    A[分析模拟结果] --> B[检索图谱数据]
    B --> C[生成报告大纲]
    C --> D[分章节生成内容]
    D --> E[整合报告]
    E --> F[保存报告]
```

**核心代码：**
- 报告生成：`backend/app/api/report.py:24-195`
- Report Agent：`backend/app/services/report_agent.py`

### 3.5 步骤 5：深度互动

**流程描述：**
1. 用户与 Report Agent 对话，获取分析见解
2. 用户与模拟世界中的智能体进行对话
3. 支持实时查询和交互

**数据流转：**
```mermaid
flowchart LR
    A[用户提问] --> B[Report Agent 处理]
    B --> C[检索相关信息]
    C --> D[生成回答]
    D --> A
    A --> E[与智能体对话]
    E --> F[智能体响应]
    F --> A
```

**核心代码：**
- 对话接口：`backend/app/api/report.py:467-560`
- 智能体交互：`backend/app/services/simulation_ipc.py`

## 4. 核心 API 接口

| API 路径 | 方法 | 功能 | 模块 |
|----------|------|------|------|
| `/api/graph/ontology/generate` | POST | 上传文件并生成本体 | graph.py |
| `/api/graph/build` | POST | 构建知识图谱 | graph.py |
| `/api/simulation/create` | POST | 创建模拟 | simulation.py |
| `/api/simulation/prepare` | POST | 准备模拟环境 | simulation.py |
| `/api/simulation/entities/<graph_id>` | GET | 获取图谱实体 | simulation.py |
| `/api/report/generate` | POST | 生成分析报告 | report.py |
| `/api/report/chat` | POST | 与 Report Agent 对话 | report.py |

## 5. 数据存储与管理

### 5.1 项目管理

- 项目状态跟踪：从创建、本体生成、图谱构建到完成
- 文件存储：上传的文档和提取的文本
- 任务管理：异步任务的状态跟踪和进度更新

### 5.2 图谱存储

- 使用 Zep 平台存储知识图谱
- 支持实体和关系的管理
- 提供图谱数据查询和统计功能

### 5.3 模拟数据

- Agent Profile 存储（JSON/CSV格式）
- 模拟配置文件
- 模拟运行状态和结果

### 5.4 报告数据

- Markdown 格式报告
- 章节化存储
- 报告生成进度和日志

## 6. 技术特点与优势

1. **多智能体系统**：基于 OASIS 引擎，支持大规模智能体模拟
2. **知识图谱**：使用 Zep 构建和管理知识图谱，提升智能体的知识理解能力
3. **LLM 集成**：深度整合大语言模型，用于本体生成、配置生成和报告生成
4. **并行模拟**：支持多平台并行模拟，提高模拟效率
5. **实时交互**：提供与智能体和报告 Agent 的实时对话能力
6. **可视化界面**：直观的前端界面，支持图谱可视化和流程跟踪

## 7. 系统架构图

```mermaid
flowchart TD
    subgraph 前端应用
        A[用户界面]
        B[文件上传]
        C[图谱可视化]
        D[模拟控制]
        E[报告查看]
        F[智能体对话]
    end
    
    subgraph 后端服务
        G[Flask API]
        H[图谱服务]
        I[模拟服务]
        J[报告服务]
        K[工具服务]
    end
    
    subgraph 外部服务
        L[LLM API]
        M[Zep 图谱]
        N[文件存储]
    end
    
    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G
    
    G --> H
    G --> I
    G --> J
    G --> K
    
    H --> M
    I --> N
    J --> N
    K --> L
    K --> M
```

## 8. 典型使用场景

### 8.1 舆情分析与预测

1. 上传相关新闻报道和社交媒体数据
2. 构建包含人物、事件、情感的知识图谱
3. 模拟社交媒体上的信息传播和用户反应
4. 生成舆情发展趋势分析报告
5. 与模拟中的用户进行对话，了解不同视角

### 8.2 小说剧情推演

1. 上传小说文本
2. 构建人物关系和情节发展的知识图谱
3. 模拟人物在特定情境下的行为和决策
4. 生成多种可能的剧情发展路径
5. 与小说中的人物进行互动，探索不同选择的后果

### 8.3 市场趋势预测

1. 上传市场报告和行业数据
2. 构建包含公司、产品、消费者的知识图谱
3. 模拟市场竞争和消费者行为
4. 生成市场趋势预测报告
5. 测试不同市场策略的效果

## 9. 技术栈总结

| 类别 | 技术/框架 | 用途 | 来源 |
|------|-----------|------|------|
| 前端 | Vue 3, Vue Router | 用户界面和路由管理 | frontend/package.json |
| 后端 | Flask, Flask-CORS | API 服务和跨域支持 | backend/run.py |
| 知识图谱 | Zep | 图谱存储和管理 | backend/app/services/graph_builder.py |
| 大语言模型 | 支持 OpenAI SDK 格式的 LLM | 本体生成、配置生成、报告生成 | backend/app/config.py |
| 模拟引擎 | OASIS | 智能体模拟 | README.md |
| 数据存储 | 本地文件系统 | 项目文件、配置、报告 | backend/app/models/project.py |

## 10. 未来发展潜力

1. **多领域扩展**：从舆情分析扩展到金融、政治、社会等更多领域
2. **智能体增强**：提升智能体的认知能力和决策质量
3. **实时数据集成**：接入实时数据源，提高模拟的时效性
4. **可视化增强**：提供更丰富的模拟过程和结果可视化
5. **多语言支持**：支持多语言文档和智能体交互

## 11. 结论

MiroFish 作为一款基于多智能体技术的 AI 预测引擎，通过构建知识图谱、模拟智能体行为、生成分析报告等核心功能，为用户提供了一个强大的预测工具。其技术架构设计合理，数据流转清晰，具有广阔的应用前景和发展潜力。

该系统不仅可以用于严肃的决策支持场景，也可以用于创意探索和娱乐用途，真正实现了"预测万物"的愿景。随着技术的不断发展和应用场景的拓展，MiroFish 有望成为未来决策支持和场景模拟的重要工具。