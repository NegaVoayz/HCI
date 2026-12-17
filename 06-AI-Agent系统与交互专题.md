# 06 — AI Agent 系统与交互专题

> **核心问题**：Agent 如何从模型变成能行动的系统？人应如何理解、监督和控制它？不同工具调用方式对延迟、上下文与交互有什么影响？

- [1. Agent 的定义与组件](#1-agent-的定义与组件)
- [2. 人机协同的多阶段 Agent](#2-人机协同的多阶段-agent)
- [3. 自动化等级](#3-自动化等级)
- [4. Function Calling](#4-function-calling)
- [5. 串行、并行与 PTC](#5-串行并行与-ptc)
- [6. Agent 基础设施](#6-agent-基础设施)
- [7. AI 交互的核心问题](#7-ai-交互的核心问题)
- [8. 面向 AI 的 18 条交互准则](#8-面向-ai-的-18-条交互准则)
- [9. AI 系统评估](#9-ai-系统评估)
- [常见考点](#常见考点)
- [关键词索引](#关键词索引)
- [返回总目录](00-总目录与索引.md)

---

## 1. Agent 的定义与组件

**Agent 是能够采取行动的系统。** LLM 驱动的 Agent 以模型为中心，周围包含四类组件：

| 组件 | 作用 | 示例 |
| :--- | :--- | :--- |
| Memory | 保存短期与长期信息 | 会话历史、用户偏好、知识库 |
| Tools | 与外部世界交互 | 搜索、日历、计算器、代码解释器 |
| Planning | 分解、反思与调整 | 子目标、思维链、自我批判 |
| Action | 执行并改变状态 | 发请求、写文件、调用 API |

记忆支持规划，工具支持行动。Agent 的完整系统可概括为 **Model + Harness**：模型负责智能，Harness 负责运行时、工具、权限、记忆、编排、可观测与评估。Harness 组装上下文、执行工具调用、把结果回填给模型，并**决定何时停止**（decides when to stop）。

两个相关概念：

- **Scaffold（脚手架）**：管理 prompt、记忆、工具访问、规划与重试的周边代码。模型不变、只改 scaffold，测得的性能也会变——所以评估的是**完整系统**（模型 + scaffold + 工具 + 预算），不是裸模型。
- **Agentic workflow**：不是对 prompt 给出一次性回答，而是能规划多步流程、迭代执行，并通过反思（reflection）与工具使用改进输出。

```mermaid
flowchart LR
    M["Memory 记忆"] --> A["Agent 模型"]
    T["Tools 工具"] <--> A
    A --> P["Planning 规划"]
    P --> R["反思 / 自我批判 / 思维链 / 子目标分解"]
    A --> AC["Action 行动"]
    M <--> P
```

> 图 1-1（重绘）：Agent 的 Memory、Tools、Planning、Action 四类组件及关系。

---

## 2. 人机协同的多阶段 Agent

```mermaid
flowchart LR
    H[人：目标与约束] --> S[Supervisor Agent]
    S --> R[Research Team]
    S --> D[Document Authoring]
    R --> O[检索与抓取结果]
    D --> O
    O --> S
    S --> P[建议与证据]
    P --> H
    H -->|接受、拒绝或修正| S
```

> 图 2-1（重绘）：人机协同的多阶段 Agent。

多阶段系统通常包括：

- 人提出目标或假设；
- Supervisor 分解任务并路由；
- Worker 查询数据库、云端或文档；
- 结果返回 Supervisor；
- Supervisor 形成建议；
- 人决定接受、拒绝或修正。

ReAct 的基本循环是推理与行动交替。多 Agent 系统把不同角色分配给 Searcher、Web Scraper、Writer、Note Taker、Chart Generator 等。

设计含义：用户不应只看到最终答案，还应理解任务分配、关键证据、当前状态和接管点。

---

## 3. 自动化等级

| 等级 | 含义 | 自动驾驶例子 | 医疗例子 | 客服例子 |
| :--- | :--- | :--- | :--- | :--- |
| Assisted AI | 提醒与建议 | 车道偏离预警 | 健康风险提醒 | 路由到人工 |
| Augmented AI | 增强人的判断 | 车道居中 | 不良事件预测 | 推荐话术 |
| Autonomous AI | 自动执行 | 全自动驾驶 | 算法胰腺 | 自动处理请求 |

自动化程度越高，界面越需要处理权限、确认、审计、撤销与责任边界。Coding Agent 属于较高自动化程度；AI for Science 是否属于 Agentic AI 取决于它是否真正进行多步规划与工具行动。

---

## 4. Function Calling

OpenAI Function Calling 的五步流程：

1. 用户提问，例如“我的订单在哪里？”
2. 模型选择函数；
3. 应用执行后端逻辑，如 Server、Database、API；
4. 工具结果以 JSON 返回模型；
5. 模型给出最终回答。

关键点：

- 模型选择调用，不直接拥有后端权限；
- 应用负责真实执行；
- 结果通过结构化数据回到模型；
- 最终回答由模型基于工具结果生成。

交互设计需要让用户知道：调用了什么工具、是否成功、结果是否可信、失败后怎么办。

```mermaid
sequenceDiagram
    participant U as 用户
    participant M as 模型
    participant A as 应用 / 后端
    participant T as 工具 / API
    U->>M: 用户问题
    M->>M: 选择函数
    M->>A: 发起函数调用
    A->>T: 执行 Server / Database / API 逻辑
    T-->>A: 返回结果
    A-->>M: 以 JSON 回传工具结果
    M-->>U: 生成最终回答
```

> 图 4-1（重绘）：Function Calling 五步流程。

---

## 5. 串行、并行与 PTC

### 5.1 串行 Tool Call

每次调用都等待结果返回，再发起下一次。

- N 次调用需要 N 次模型往返；
- 每次往返包含完整模型推理；
- 原始结果不断堆积在上下文；
- 延迟高，但控制流简单。

### 5.2 并行 Function Calls

模型在同一响应中给出多个调用，客户端并发执行，结果按 tool_call_id 配对后成批返回。

- 一次模型往返；
- 延迟约等于最慢调用；
- 编排决策仍逐轮交还模型；
- 中间结果仍全部进入上下文。

### 5.3 PTC（Programmatic Tool Calling）

模型生成 JS、TS 或 Python 编排程序，由沙箱或运行时执行循环、分支、并发、路由与重试，只回传压缩结果与日志。

- 模型往返可降至约一次；
- 中间数据留在执行环境；
- 适合复杂编排；
- 需要沙箱、权限、超时、资源限制与审计。

| 方式 | 模型往返 | 延迟 | 上下文压力 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| 串行 | 多 | 高 | 高 | 简单、强顺序依赖 |
| 并行 | 少 | 中 | 中高 | 独立调用、可并发 |
| PTC | 很少 | 低 | 低 | 循环、分支、重试、复杂编排 |

选择依据不只是速度，还包括可控性、可解释性、失败隔离和安全边界。

```mermaid
flowchart LR
    subgraph S["串行 Tool Call"]
        direction TB
        S1["模型调用 1"] --> S2["客户端执行"] --> S3["工具返回 1"] --> S4["模型调用 2"]
        S5["N 次调用 = N 次模型往返<br/>中间结果全部进入上下文"]
    end
    subgraph P["并行 Function Calls"]
        direction TB
        P1["模型一次发起多个调用"] --> P2["客户端并发执行"] --> P3["按 tool_call_id 配对"] --> P4["成批返回模型"]
        P5["延迟约等于最慢调用<br/>中间结果仍进入上下文"]
    end
    subgraph C["PTC 程序化工具调用"]
        direction TB
        C1["模型生成 JS / TS / Python 程序"] --> C2["沙箱 / 运行时编排"] --> C3["循环、分支、并发、重试"] --> C4["仅回传压缩结果与日志"]
        C5["模型往返约 1 次<br/>中间数据留在执行环境"]
    end
```

> 图 5-1（重绘）：串行、并行与 PTC 的控制流差异。

---

## 6. Agent 基础设施

Agent 产品像冰山：水面上是应用，水面下大部分是软件工程。

主要层次包括：

- **开发工具**：Coding Agent、CLI、Harness；
- **应用形态**：个人助手、Chatbot、Agent 产品；
- **框架与工作流**：LangGraph、OpenAI Agents SDK、n8n、Dify；
- **运行时**：记忆、上下文、RAG、沙箱、协议；
- **工具**：Browser Use、Agent Browser、API；
- **可观测与评估**：Langfuse、Opik、Promptfoo；
- **模型服务**：Serving、推理、微调、训练；
- **数据与基础设施**：ETL、数据库、算力、调度。

“AI Agents are 90% Software Engineering, 10% AI”强调：真实 Agent 的难点大量在认证、鉴权、编排、协议、模型路由、数据库、监控和可靠性。

---

## 7. AI 交互的核心问题

### 7.1 控制

用户需要知道：

- Agent 能做什么；
- 正在做什么；
- 哪些操作需要确认；
- 如何暂停、停止、撤销和接管。

### 7.2 信任

信任应被校准，而不是越大越好。用户需要理解能力边界、证据和失败可能。过度信任会导致误用，信任不足会导致不用。

### 7.3 可解释性

解释应帮助用户判断与行动，而不是堆砌内部细节。关键是说明为什么这样做、依据是什么、有哪些不确定性。

### 7.4 伦理

AI 界面会影响金钱、生命、选票和社会机会。坏界面不只是体验问题，也可能造成真实伤害。

### 7.5 失败案例

美航事故中，机组输入“R”，系统自动补全为 Romeo 而非 Rozo，最终撞山。不能只归咎于飞行员：自动补全缺少确认、清晰反馈和可撤销机制，也是 HCI 问题。

AI 时代仍会出现类似问题。设计要求：

- 对高风险自动补全进行确认；
- 显示候选与差异；
- 提供明确反馈；
- 支持撤销；
- 避免静默改变用户意图。

### 7.6 AI 系统思维模型

**DATA → INTELLIGENCE → UX → VALUE**

数据决定智能上限，智能能力通过 UX 转化为用户价值。脱离用户体验，模型能力可能无法成为产品价值。

```mermaid
flowchart LR
    D["DATA 数据"] --> I["INTELLIGENCE 智能"] --> U["UX 体验"] --> V["VALUE 价值"]
    G["GOVERNANCE 治理<br/>用护栏降低责任与合规风险"]
    G --- D
    G --- I
    G --- U
```

> 图 7-1（重绘）：DATA → INTELLIGENCE → UX → VALUE，治理贯穿全程。

---

## 8. 面向 AI 的 18 条交互准则

### 8.1 初始阶段

1. 说清系统能做什么。
2. 说清系统能把这件事做到多好。

### 8.2 交互中

3. 按情境把握服务时机。
4. 呈现与情境相关的信息。
5. 符合相关社会规范。
6. 减少社会偏见。
7. 支持高效调用。
8. 支持高效关闭。
9. 支持高效纠正。

### 8.3 出错时

10. 有疑问时限定服务范围。
11. 说清系统为什么这么做。

### 8.4 长期

12. 记住最近交互。
13. 从用户行为中学习。
14. 谨慎更新与适配。
15. 鼓励细粒度反馈。
16. 传达用户行为的后果。
17. 提供全局控制。
18. 通知用户变更。

这些准则补充传统启发式评估，重点处理不确定性、纠正、反馈、记忆、变化和全局控制。

---

## 9. AI 系统评估

### 9.1 阶段

- 设计；
- 生产前；
- 生产后。

### 9.2 基准

评估的对象是**完整 Agent 系统**（模型 + scaffold + 工具 + 执行预算），不能把裸模型与 Agent 并列为评估对象。

基准由任务与指标组成，可覆盖：通用 Agent、专用 Agent、Prompt、RAG、工具与具身动作。

**环境家族与代表基准**

| 环境家族 | 代表基准 | 交互方式 | 典型评分 |
| :--- | :--- | :--- | :--- |
| 固定问题集 | GAIA、HLE、AssistantBench | 可能使用工具与浏览 | 答案检查或模型裁判 |
| 工具与 API | ToolBench、BFCL、AppWorld | 函数调用或代码执行 | 调用匹配、执行、状态检查 |
| 浏览器 | WebArena、WorkArena、WebVoyager | 自托管站点或真实网页 | 状态检查或视觉/模型裁判 |
| 桌面与移动 | OSWorld、AndroidWorld、OSWorld 2.0 | 截图、无障碍树、动作 | 应用与设备状态检查 |
| 职场与科研 | TheAgentCompany、MLE-bench、PaperBench、RE-Bench | 多工具长任务 | 测试、rubric、专家比较 |

**早期基准的人机差距**（原始论文结果）：WebArena：agent 14.41% vs 人 78.24%（812 个任务、自托管网站）；OSWorld：agent 12.24% vs 人 72.36%（369 个任务）；GAIA：≈15% vs ≈92%。不同基准的任务集、grader 与人类研究不同，**不能按原始成功率直接排名**。

**代表性基准的要点**

- **WebArena**：812 个任务，自托管网站（购物、论坛、代码托管、内容管理）；functional evaluator 检查输出与环境状态。相关：VisualWebArena、WorkArena、WebVoyager、AssistantBench、SafeArena。
- **OSWorld**：369 个真实计算机任务，人 72.36% vs 最佳 agent 12.24%；感知—动作误差会跨步传播；强调环境重置与动作预算。AndroidWorld：116 任务 / 20 个 app。
- **SWE-bench**：2,294 个 GitHub issue / 12 个 Python 仓库；判分看 **FAIL_TO_PASS**（修复后必须通过）与 **PASS_TO_PASS**（必须保持通过）；Claude 2 1.96%；SWE-agent 研究 agent–computer interface。SWE-bench Verified：500 个人工验证题；SWE-bench Pro：1,865 题 / 41 repos；Terminal-Bench。
- **MLE-bench**：75 个 Kaggle 赛题，o1-preview + AIDE 16.9%，pass@8 34.1%；**PaperBench**：20 篇 ICML 2024 论文、8,316 条 rubric item，21.0%（rubric 完成度，不是完全复现率）。分母不同，不可直接比较。
- **METR 50% time horizon**：达到 50% 成功率时对应的人类任务时长（**不是** agent 的运行时间），约每 7 个月翻倍；170 个任务；Claude 3.7 Sonnet ≈50 分钟。
- **TheAgentCompany**：175 个任务，OpenHands scaffold；有部分得分（partial credit）；cost per completed task 要把失败成本算进去。
- **τ-bench / τ²-bench**：retail、airline 客服；模拟用户对话 + 工具改共享数据库，检查最终状态，用 passᵏ；τ²-bench 是 dual control：agent 和用户都能改环境（含 telecom）。**控制权归属**是关键区别。
- **BrowseComp**：1,266 题，短答案、难定位，AI grader 判语义等价；GPT-4o+browsing 1.9%、o1 9.9%、Deep Research 51.5%。
- **Online-Mind2Web**：300 个任务 / 136 个网站。

**基准有效性会随时间退化**：Initial release → Performance growth → Validity review → Benchmark revision。四种质疑：saturation（饱和）、contamination（污染）、任务模糊、grader 错误。

### 9.3 评估方式

传统 HCI 的四种方式：

- **分析式评估**：无用户参与，可用 LLM 裁判；
- **真实用户测试**：目标用户完成真实任务；
- **专家评估**：启发式评估与走查；
- **受控可用性研究**：成本较高但证据更强。

针对 Agent 评估，课件给出两套术语：Agent Evaluation 的**三种 evaluator 设计**（programmatic checks / LLM judges / human assessment），以及 Langfuse 的**六种打分流程**（见 9.11）。

**三种 evaluator 设计**

- **Programmatic checks**：检查输出或环境状态（单元测试、数据库查询）；有效性取决于 checker 的覆盖范围。
- **LLM judges**：按 rubric 评输出或轨迹；灵活，但**必须用参考标签校准**，并报告一致性与误差。
- **Human assessment**：提供专家解释与参考标签，同样需要清晰 rubric 与评分者一致性。

**Agent 评估的常见指标**：task success rate、重复运行一致性（passᵏ）、cost per success、latency 与 steps、rubric-based partial credit。

### 9.4 指标

- 完成率；
- 幻觉；
- 准确率；
- 精确率；
- 召回；
- 任务时间；
- 错误与恢复；
- 满意度；
- 信任校准；
- 可解释性；
- 相关性；
- 重复试验一致性（passᵏ）；
- 每次成功成本（cost per success）、步数（steps）、延迟；
- 部分得分（partial credit）。

按决策给指标分组（避免不透明的 1–10 总分）：

| 类别 | 例子 |
| :--- | :--- |
| Goal（目标） | 任务完成、正确性、满意度 |
| Risk（风险） | 隐私、有害输出、违反策略 |
| Operational（运行） | 延迟、成本、工具成功率、重复循环 |

课件把 “不报告资源” 列为常见陷阱：预算不等的比较会混淆增益，须报告 cost、steps、latency、limits。

### 9.5 原型与评估结合

不同原型回答不同问题：

- 合意性：值不值得做；
- 可用性：用户能否用；
- 可解释性：解释是否帮助；
- 相关性：结果是否有用；
- 可靠性：系统是否稳定。

### 9.6 Agent 评估的挑战与组成

**六大挑战**：

1. **长任务链（long task horizons）**：错误会跨多个动作传播，失败分析要定位进度在哪里断裂；
2. **随机性（stochastic behavior）**：模型采样与环境变化，必须重复试验；
3. **结果验证（outcome verification）**：transcript 看似成功，环境状态仍可能不正确；
4. **评估器误差（evaluator error）**：自动裁判与人工评分者会不一致或标准不一致；
5. **资源约束（resource constraints）**：成本、延迟、工具使用影响实用价值；
6. **安全与滥用（safety and misuse）**：既要达成目标，又要遵守授权与安全约束。

严格评估必须写明：任务分布、环境、agent 配置、grader、资源预算。

**评估的五个组件**：Task suite（目标与初始状态）、Environment（Web、OS、repo、API）、Agent system（model、scaffold、tools）、Trajectory（动作与观察）、Evaluator（规则、模型、人）。

三种 evaluator 设计见 9.3；常用指标：task success rate、passᵏ、cost per success、latency 与 steps、rubric-based partial credit。

### 9.7 重复试验：pass@k 与 passᵏ

设某任务一次试验的成功概率为 $p$，独立同分布地试 $k$ 次：

$$\text{pass@}k = 1-(1-p)^k \qquad \text{pass}^k = p^k$$

- **pass@k**：$k$ 次里**至少一次成功**的概率（给多次机会）；
- **passᵏ**：$k$ 次**全部成功**的概率（重复执行时的一致性）。

例：$p=0.8$ 时，pass¹ = 80%，pass⁴ = $0.8^4$ = **40.96%**。

注意：基准的 passᵏ 是个任务 $p_i^k$ 的**平均**，不是“平均成功率的 k 次方”。$n$ 次试验中成功 $c$ 次时，估计量为 passᵏ = C(c,k)/C(n,k)，pass@k = 1 − C(n−c,k)/C(n,k)。报告须写明 $k$、每任务试验次数、每次预算与不确定性。

### 9.8 可观测性：Trace、Observation 与 Score

**Agent 改变了工程问题**——三个新挑战：

1. **失败藏在 trace 中段**：错误的工具、错误的文档或死循环，仍可能给出貌似合理的最终答案；
2. **Agent 自主决定花费**：要按 trace / user / model 实时跟踪成本；
3. **Agent 运行很久**：trace 可达数千到数十万条 observation。

数据：72% 的企业已在生产环境运行 agentic AI，60% 缺乏正式的可观测实践。

**Langfuse 数据模型**：

| 概念 | 含义 |
| :--- | :--- |
| Trace | 根单元：一次请求或一次 agent 运行（含 user、session、tags、environment、metadata） |
| Observation | 带类型的嵌套步骤（含 input/output、延迟、token 用量、成本） |
| Score | 附在 trace、observation、session 或 dataset run 上的质量信号 |
| Session / User | 分组多轮对话、按最终用户归因 |
| Evaluator / Dataset / Experiment | 评分规则、评测数据集、一次受控实验 |

**10 种 Observation 类型**：

| 类别 | 类型 | 含义 |
| :--- | :--- | :--- |
| 执行 / 结构 | AGENT | 自主目标驱动单元：ReAct 循环、planner–executor、supervisor 与子 agent 编排 |
| | CHAIN | 固定步骤序列，如 retrieve → rerank → generate |
| | SPAN | 通用计时操作 |
| | EVENT | 没有时长的时间点事件（缓存命中、webhook） |
| 模型 / 数据 | GENERATION | LLM 调用，含用量与成本 |
| | RETRIEVER | RAG 检索步骤 |
| | TOOL | 函数 / 工具调用 |
| | EMBEDDING | 嵌入调用 |
| 质量 / 安全 | EVALUATOR | 产生 score 的评估执行（LLM-as-a-Judge） |
| | GUARDRAIL | 安全 / 策略检查：PII 脱敏、内容审核、prompt 注入检测、输出 schema 校验 |

**Score 的数据模型**：

- 字段：name、value、dataType、source、configId、目标 ID（traceId / observationId / sessionId / datasetRunId）、comment；
- **4 种 dataType**：NUMERIC、CATEGORICAL、BOOLEAN（SDK 用 0/1）、TEXT（1–500 字符，不参与数值分析）；
- **3 种 source**：API、EVAL、ANNOTATION；
- Score Config：name + dataType、minValue/maxValue、categories（如 Pass→1、Fail→0、Uncertain→−1）、description；Uncertain 是显式类别而不是缺失；保留 config 版本；
- Score Analytics：分布 / 直方图、双分数热图、Pearson / Spearman、MAE / RMSE、Cohen's κ、per-class F1。

**Trace ≠ Evaluation**：只有被 instrumented 才有 trace；trace 本身不是评估，dashboard 也不是 grader 有效性的证据。

### 9.9 LLM-as-a-Judge 与校准

**LLM-as-a-Judge 五要素**：Criteria（标准）、Input、Output、Reference（可选）、Judge execution → Score + explanation。

**写 evaluator 的原则**：先用代表性案例 pilot；要求简短证据；选有意义的 scale；处理证据不足；分离评估标准；在 held-out 集上测 judge–human 一致性。冗长的解释不等于判断正确。

**已知偏差**：self-preference（Panickssery et al. 2024，模型偏好自己的输出）；position 与 verbosity 偏差（Zheng et al. 2023，MT-Bench / Chatbot Arena）；G-Eval（Liu et al. 2023）。共五类失败模式：Position / Verbosity / Self-preference / Score compression / Instruction interference。控制：位置敏感时做 **A–B 与 B–A 双向测试**；不要对类别型判决取数值平均。

**评估器与人工标签的一致性**：

$$\kappa = \frac{p_o-p_e}{1-p_e}$$

其中 $p_o$ 是观察一致率，$p_e$ 是随机期望一致率。相关 ≠ 一致：打分 [1,2,3] 与 [2,3,4] 完全正相关，但每项差 1 分；$p_e=1$ 时 κ 无定义。

其他数字：WebVoyager 的 GPT-4V 裁判与人工 85.3% 一致；AgentRewardBench 有 1,302 条专家标注轨迹。

### 9.10 六种打分流程与评估工作流

| 方法 | 谁来产生 | 典型用途 | 主要成本 |
| :--- | :--- | :--- | :--- |
| UI / API | 评审者或外部系统 | 抽查 spot checks | 人工时间 |
| Annotation queues | 被指派的评审者 | reference labels | 人工时间、校准 |
| User feedback | 终端用户 | 满意度 | 选择偏差、含义模糊 |
| Code evaluators | Python / TS 代码 | exact match、JSON validity、regex、引用 ID 存在、工具调用检查 | 沙箱算力 |
| Decision models | 类型化问题 | 分类 / 有序评分 | token 与延迟 |
| LLM-as-a-Judge | 书面 rubric | 语义 / 开放标准 | token 与延迟 |

- **Code evaluator 的运行限制**：仅标准库、无网络、**2 秒**、**256 KB**；
- **Decision models**：Choice（分类）/ Score（期望等级 0–L−1）/ Yes-no（P(true)∈[0,1]）；可配 1–50 问、2–255 选项、2–10 等级；输出不自动校准；
- **User feedback**：显式 vs 隐式（copy / edit / retry / abandon 是上下文相关的代理）；风险：选择偏差、重复提交、含义模糊。

**Offline 实验 vs Online 评估**：

| | Offline（实验） | Online（在线评估） |
| :--- | :--- | :--- |
| 数据 | 精选输入 + 可选 reference | 生产观察 + 用户反馈 |
| 问题 | 变更相对 baseline 好不好 | 哪里成功、哪里失败 |
| 评分 | item-level + run-level | 规则触发 + 人工复核 |
| 工具 | datasets / experiments / CI | tracing / Score Analytics / dashboards |

两者都用 Score；要可比，criteria、evaluator 与数据群体必须对齐。offline / online 指**数据来源**，不是 judge 是否联网。

**闭环**：OBSERVE → EVALUATE → IMPROVE；“生产中的失败变成数据集条目，实验验证修复后再上线，在线评估确认”。

4 步工程闭环：Build & experiment → Deploy → Trace & monitor → Evaluate & improve。

**九步工作流**：Define metrics → Instrument → Curate cases → Review labels → Build evaluators → Run experiments → Compare and gate → Deploy carefully → Monitor → 回到第 3 步。

### 9.11 受控比较与常见陷阱

受控比较：固定数据集快照、版本化 evaluator、选 reviewed baseline、检查配对案例；**“Missing results are not evidence of success”**——缺结果不能当作成功；均值差为正 ≠ 统计显著。

**六条严格评估设计原则**：匹配环境与声明；验证 grader；评估先验暴露；指定完整系统；报告不确定性与资源；发布可复现的 artifacts（AI Agents That Matter）。

**常见陷阱**：

- Langfuse 六条：Metrics without decisions / Unvalidated judges / Changing score meaning / Coverage gaps / Uncontrolled cost / Online–offline mismatch；
- Agent Evaluation 五条：Narrow task coverage / Single-trial reporting / Unvalidated judge / Unreported resources / Success-only analysis。

### 9.12 失效分析：MAST 与 Workflows vs. Agents

**MAST 多 Agent 失败分类**：14 种失败模式、3 组，基于 150 条多 agent 轨迹：

1. **Specification & system design**：任务规格违背、角色违背、重复步骤、上下文丢失、未识别停止条件；
2. **Inter-agent misalignment**：对话重置、错失澄清、任务跑偏、隐瞒信息、忽视输入、推理—行动不一致；
3. **Task verification**：过早结束、缺失或不完整的验证、错误的验证。

**Workflows vs. Agents**（Anthropic Building Effective Agents, Dec 2024）：workflow 是预定义代码路径协调模型与工具；agent 是动态选择行动与工具。五种模式：Prompt chaining / Routing / Parallelization / Orchestrator–workers / Evaluator–optimizer。“产品内自带的 grader 是系统的一部分；独立的 held-out 评估仍然需要。”

### 9.13 安全评估

- **SafeArena**：250 个有害任务，GPT-4o 完成了其中 34.7%；要区分 refusal / attempted execution / harmful completion；
- **AgentHarm**：110 个目标 / 11 个类别；
- **AgentDojo**：Task Utility（TU）与 Attack Success Rate（ASR）；攻击面来自检索文档、邮件、日历、工具响应。低 ASR 可能只是系统普遍拒绝；报告须写明分母、攻击预算与威胁模型。

### 9.14 Langfuse 平台一览

- 开源（MIT）、可自托管、与模型 / 框架无关；OpenTelemetry 原生；2023 年柏林成立，YC W23，2026 年 1 月被 ClickHouse 收购；
- 四大能力：Observability & Tracing；Evaluations（LLM-as-a-Judge、code evaluators、human annotation、user feedback）；Prompt Management（版本 + labels 灰度）；Datasets & Experiments（CI 回归）；
- Agent graph view、tool-call analytics、long-trace debugging（10 万+ observation）、100+ 集成。

---

## 常见考点

1. **Agent 的四类组件？** Memory、Tools、Planning、Action。
2. **Model + Harness 的含义？** 模型负责智能，Harness 提供完整运行与工程能力。
3. **三级自动化？** Assisted、Augmented、Autonomous。
4. **Function Calling 五步？** 提问、选函数、执行、回传结果、最终回答。
5. **串行、并行、PTC 的区别？** 模型往返、上下文压力、延迟与适用场景。
6. **PTC 的优势与风险？** 减少往返与上下文；需要沙箱、权限、审计和失败隔离。
7. **为什么 Agent 大部分是软件工程？** 认证、工具、编排、记忆、可观测、数据和基础设施决定可靠性。
8. **AI HCI 的核心问题？** 控制、信任、可解释性、伦理与不确定性。
9. **美航案例说明什么？** 自动补全、反馈与撤销设计缺失会造成严重后果。
10. **18 条准则如何分组？** 初始、交互中、出错时、长期。
11. **AI 评估有哪些方式？** 分析式、真实用户、专家、受控研究。
12. **为什么信任不是越大越好？** 需要校准到系统真实能力。
13. **pass@k 与 passᵏ 的区别与公式？** $1-(1-p)^k$ 与 $p^k$；$p=0.8$ 时 pass⁴ = 40.96%；基准的 passᵏ 是 $p_i^k$ 的平均。
14. **Langfuse 的数据模型？** Trace（根）→ Observation（10 种类型）→ Score；Score 有 4 种 dataType、3 种 source。
15. **10 种 Observation 类型？** AGENT、CHAIN、SPAN、EVENT、GENERATION、RETRIEVER、TOOL、EMBEDDING、EVALUATOR、GUARDRAIL。
16. **LLM-as-a-Judge 如何校准？** 用人工标签算 Cohen's κ = (pₒ − pₑ)/(1 − pₑ)，做 A–B / B–A 位置测试，警惕 position、verbosity、self-preference 等偏差。
17. **Agent 评估的六大挑战？** 长任务链、随机性、结果验证、评估器误差、资源约束、安全与滥用。
18. **Agent 评估的对象是什么？** 完整系统（模型 + scaffold + 工具 + 预算），不是裸模型。
19. **早期基准的人机差距数字？** WebArena 14.41% vs 78.24%；OSWorld 12.24% vs 72.36%；GAIA ≈15% vs ≈92%。
20. **SWE-bench 的判分机制？** FAIL_TO_PASS 必须通过 + PASS_TO_PASS 必须保持通过；2,294 题 / 12 个 Python 仓库。
21. **METR 50% time horizon 是什么？** 50% 成功率时对应的人类任务时长（不是 agent 运行时间），约 7 个月翻倍。
22. **MAST 的三组失败模式？** Specification & system design；Inter-agent misalignment；Task verification（共 14 种）。
23. **六种打分流程？** UI/API、Annotation queues、User feedback、Code evaluators、Decision models、LLM-as-a-Judge。
24. **哪些常见评估陷阱？** Metrics without decisions、Unvalidated judges、Coverage gaps、Single-trial reporting、Unreported resources、Success-only analysis 等。
25. **AgentDojo 的两个指标？** Task Utility（TU）与 Attack Success Rate（ASR）。

## 关键词索引

`Agent` `Model + Harness` `Memory` `Tools` `Planning` `Action` `Supervisor` `Worker` `ReAct` `多 Agent` `Assisted AI` `Augmented AI` `Autonomous AI` `Function Calling` `Tool Call` `JSON` `并行调用` `PTC` `沙箱` `运行时` `可观测` `评估` `控制` `信任校准` `可解释性` `伦理` `幻觉` `自动补全` `撤销` `DATA INTELLIGENCE UX VALUE` `18 条交互准则` `scaffold` `Agentic workflow` `pass@k` `passᵏ` `Trace` `Observation` `Score` `AGENT` `GENERATION` `RETRIEVER` `TOOL` `EVALUATOR` `GUARDRAIL` `LLM-as-a-Judge` `Cohen's κ` `WebArena` `OSWorld` `SWE-bench` `METR time horizon` `MAST` `AgentDojo` `TU` `ASR` `MAST` `offline evaluation` `online evaluation` `annotation queue` `code evaluator` `decision model`
