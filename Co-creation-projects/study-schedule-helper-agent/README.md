# 📚 学习任务规划助手 · Study Schedule Helper Agent

> **终极愿景**：无论用户投入什么学习资料，系统都能自动构建知识图谱，结合用户情况，生成 **1:1 专属学习规划**，并在学习过程中持续自适应调整。
>
> **V1 起点**：以 **移动开发知识学习** 为第一个落地场景，跑通全流程，验证核心链路。

---

## 🗺️ Roadmap

```
                        ┌─────────────────────────────────────────┐
                        │           🌟 终极形态 (V4+)             │
                        │   任意学习资料 → 自动初始化 → 1:1规划    │
                        │   通用知识图谱引擎 · 跨领域自适应        │
                        └─────────────────────────────────────────┘
                                          ▲
                                          │
                        ┌─────────────────┴───────────────────────┐
                        │           🚀 V3  泛学科覆盖              │
                        │   公考行测 · K12 · 考研 · 考证 · 语言   │
                        │   多领域知识库模板 · 社区贡献生态        │
                        └─────────────────────────────────────────┘
                                          ▲
                                          │
                        ┌─────────────────┴───────────────────────┐
                        │           🔧 V2  技术领域扩展            │
                        │   前端 · 后端 · AI · 数据科学 · DevOps  │
                        │   验证图谱框架的跨技术栈通用能力          │
                        └─────────────────────────────────────────┘
                                          ▲
                                          │
                        ┌─────────────────┴───────────────────────┐
                        │     📱 V1  移动开发知识学习 Agent        │
                        │    当前阶段 · 第一个落地场景             │
                        │    Android / iOS / 跨平台 学习路径规划   │
                        └─────────────────────────────────────────┘
```

| 版本 | 范围 | 核心目标 |
|------|------|----------|
| **📱 V1** | 移动开发知识学习 | 跑通"资料→图谱→问卷→画像→计划"全流程，验证核心链路 |
| **🔧 V2** | 技术领域扩展 | 将框架推广到前端、后端、AI 等技术方向，验证通用性 |
| **🚀 V3** | 泛学科覆盖 | 进入公考、K12、考研、考证等非技术领域 |
| **🌟 V4+** | 终极形态 | 用户投任意资料 → 自动初始化 → 1:1 自适应规划 |

---

## 📱 V1 — 移动开发知识学习 Agent

### 解决什么问题

想学移动开发的人常遇到：

- 🤔 "Android 和 iOS 先学哪个？Flutter 要不要学？"
- 📚 "网上一堆教程，Java、Kotlin、Swift、Jetpack Compose……从哪开始？"
- ⏳ "我有 3 个月时间，每天 2 小时，能学到什么程度？"
- 🔄 "学了几天发现前置知识不够，又回头补基础，计划全乱"

**本 Agent 做的事**：你把想学的移动开发方向告诉它，它基于知识图谱帮你排出一条"不绕路"的学习路径。

### 核心链路

```
  ┌──────────────────┐
  │  移动开发知识库    │  内置的移动开发知识图谱（可自定义扩展）
  │  (内置图谱模板)    │
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │  📝 用户学情问卷   │  基于图谱自动生成诊断问卷
  │     (AUQ)         │  摸底用户在每个知识节点的当前水平
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │   用户画像建模     │  目标 / 可用时间 / 问卷结果 → 能力模型
  │                   │  每个知识节点标注：已掌握 / 薄弱 / 未接触
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │   学习路径规划     │  图谱拓扑排序 + 画像能力缺口 → 跳过已掌握
  │                   │  聚焦薄弱环节，生成精准任务序列
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │  📅 每日学习计划   │
  │  Week1: 补Kotlin  │
  │  Week2: Compose   │
  │  ...              │
  └──────────────────┘
```

---

## 🧠 Agent 核心设计

> 本项目不仅是"一个学习规划工具"，更是一次 **Agent 工程实践**。以下从 Agent 范式、Loop 可视化、自定义工具、上下文管理、模型评测、外部能力调用、能力暴露、动态注册、沙箱隔离九个维度展开。

---

### 1. Agent 范式：Plan-then-Execute + ReAct 混合驱动

本 Agent 采用 **"先规划、后执行、途中反思"** 的混合范式：

```
┌─────────────────────────────────────────────────────────────┐
│  阶段一：Plan（规划）                                        │
│  Agent 拿到用户目标后，先不急于行动，而是制定顶层计划：       │
│                                                             │
│  User: "我想3个月转行Android开发，每天2小时"                  │
│                                                             │
│  Agent 内部 Plan:                                           │
│  Step 1 → 加载移动开发知识图谱                                │
│  Step 2 → 生成 AUQ 问卷，诊断用户当前水平                     │
│  Step 3 → 将问卷结果映射到图谱，构建能力画像                  │
│  Step 4 → 拓扑排序 + 能力缺口分析 → 生成周计划               │
│  Step 5 → 拆解为每日任务，按日期输出                          │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  阶段二：Execute（执行）— ReAct Loop                         │
│  每个 Step 内部走 Thought → Action → Observation 循环        │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Thought:  用户想学Android，需要先知道他的基础。       │   │
│  │            图谱已加载，下一步应该生成问卷。            │   │
│  │                                                       │   │
│  │  Action:   call generate_auq(graph=mobile_dev)       │   │
│  │                                                       │   │
│  │  Observation:  已生成18道诊断题，覆盖6个模块。         │   │
│  │                问卷已就绪，等待用户作答。              │   │
│  │                                                       │   │
│  │  Thought:  问卷生成完毕，需要引导用户作答。             │   │
│  │            进入交互模式，逐题呈现……                    │   │
│  │                                                       │   │
│  │  Action:   call conduct_assessment(mode=interactive) │   │
│  │                                                       │   │
│  │  Observation:  用户已完成18题。编程基础0.85，         │   │
│  │                Android核心0.45，UI开发0.20……         │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  阶段三：Reflect（反思 & 调整）                               │
│  全部 Step 执行完毕后，Agent 自我检查：                       │
│                                                             │
│  ✓ 图谱是否加载成功？                    → 是，34节点52边     │
│  ✓ 问卷是否覆盖所有一级模块？            → 是，6/6           │
│  ✓ 规划是否满足时间约束（12周×2h/天）？   → 是，每周约10h     │
│  ✓ 是否存在前置依赖冲突？                → 已检查，无冲突     │
│  ⚠ 网络模块任务偏密集，建议拆分          → 调整为 Week7-8     │
│                                                             │
│  → 自检通过，输出最终计划。                                   │
└─────────────────────────────────────────────────────────────┘
```

**范式选型理由**：

| 范式 | 适用场景 | 本项目中的应用 |
|------|----------|----------------|
| **ReAct** | 需要与环境频繁交互、逐步推理 | AUQ 交互作答、动态调整任务 |
| **Plan-and-Solve** | 复杂多步骤任务，需全局视野 | 整体"图谱→问卷→画像→计划"顶层编排 |
| **Reflection** | 需要自我纠错的质量敏感场景 | 计划输出前的自检，防止依赖冲突 |

---

### 2. Agent Loop 可视化

以下是本 Agent 完成一次完整规划请求的 **ReAct Loop 追踪**：

```
═══════════════════════════════════════════════════════════════════
🔁 Agent Loop Trace  |  Session: plan_20250717_001
═══════════════════════════════════════════════════════════════════

Round 1 ─────────────────────────────────────────────────────────
  💭 Thought: 用户输入了学习目标，需要先加载知识图谱。移动开发
              图谱模板已内置，直接加载。
  🔧 Action:  load_graph(template="mobile_dev")
  👁️  Observation:  图谱加载完成。
    - 节点数: 34（6个一级模块，28个子知识点）
    - 边数: 52（全部为前置依赖关系）
    - DAG校验: ✓ 无环

Round 2 ─────────────────────────────────────────────────────────
  💭 Thought: 图谱就绪。现在需要诊断用户当前水平。应基于图谱
              的6个一级模块生成AUQ问卷，题型混合自评+选择+开放。
  🔧 Action:  generate_auq(graph=current_graph, modules=6,
                           question_per_module=3)
  👁️  Observation:  问卷生成完毕。
    - 总题数: 18
    - 题型分布: 自评6 / 选择8 / 开放4
    - 预估用时: 15分钟

Round 3 ─────────────────────────────────────────────────────────
  💭 Thought: 问卷已生成，现在启动交互式作答流程。
  🔧 Action:  conduct_assessment(mode="interactive", qid="Q1")
  👁️  Observation:  Q1 → 用户选择 "能用Java/Kotlin写OOP代码"
    → 编程基础.OOP 节点得分: 0.75

  ... (Q2~Q18 逐题交互，每轮一个 Thought-Action-Observation) ...

Round 21 ────────────────────────────────────────────────────────
  💭 Thought: 全部18题作答完成。需要将得分映射到图谱节点，
              构建用户能力画像。
  🔧 Action:  build_profile(auq_results=responses, graph=graph)
  👁️  Observation:  画像构建完成。
    🔵 已掌握(≥0.8): 编程基础(0.85) ── 6个节点可跳过
    🟡 薄弱(0.3~0.6): Android核心(0.45), 网络数据(0.35)
    🔴 严重薄弱(<0.3): UI开发(0.20), 架构模式(0.10), 性能优化(0.05)

Round 22 ────────────────────────────────────────────────────────
  💭 Thought: 画像完成。现在进行拓扑排序+能力缺口分析。
              编程基础已掌握→从图谱中标记为"跳过"。
              从Android核心开始，按拓扑序推进。
  🔧 Action:  generate_plan(graph=graph, profile=profile,
                           weeks=12, hours_per_day=2)
  👁️  Observation:  初步计划生成。
    12周计划，覆盖28个需学习节点（6个已跳过）。
    每周平均学习量: ~2.3个知识点。

Round 23 ────────────────────────────────────────────────────────
  💭 Thought: 计划生成完毕。进入Reflection自检阶段。
              检查：时间约束、前置依赖、任务密度。
  🔧 Action:  reflect_and_refine(plan=draft_plan)
  👁️  Observation:  自检结果:
    ✓ 所有前置依赖满足
    ✓ 每周学习量 ≤ 10h
    ⚠ Week7 网络+数据任务偏密(3节点)，建议拆分到 Week7-8
    → 已自动调整。

Round 24 ────────────────────────────────────────────────────────
  💭 Thought: 最优计划已生成。打印输出。
  🔧 Action:  format_and_output(plan=final_plan)
  👁️  Observation:  Done. 用户收到12周学习计划。

═══════════════════════════════════════════════════════════════════
✅ 总轮次: 24  |  用户交互轮次: 18 (AUQ作答)  |  Agent自主轮次: 6
⏱️ 总耗时: ~3.2s (不含用户作答时间)
🧠 LLM调用: 7次 (plan×1, auq_gen×1, auq_score×2, plan_gen×2, reflect×1)
═══════════════════════════════════════════════════════════════════
```

> 💡 上述 Loop Trace 可通过 `planner.enable_trace(mode="verbose")` 实时输出到终端或导出为 JSON，便于调试与教学演示。

---

### 3. 自定义工具 (Custom Tools)

Agent 的能力边界由其 **工具集** 决定。以下是为本 Agent 注册的自定义工具：

```python
# Agent 工具注册清单
AGENT_TOOLS = [
    # ── 知识图谱工具 ──
    {
        "name": "load_graph",
        "description": "加载知识图谱模板。参数: template_name (内置模板名) 或 source_path (自定义资料路径)",
        "returns": "图谱对象 (NetworkX DAG) + 摘要统计",
    },
    {
        "name": "query_graph",
        "description": "查询图谱。支持: get_predecessors(节点) / get_successors(节点) / get_root_nodes() / topological_sort()",
        "returns": "节点列表或路径",
    },
    {
        "name": "extract_knowledge",
        "description": "从用户上传的资料中自动抽取知识点与关系。调用LLM进行结构化抽取。参数: source_text/file_path",
        "returns": "抽取到的知识点列表 + 关系三元组列表",
    },

    # ── AUQ 问卷工具 ──
    {
        "name": "generate_auq",
        "description": "基于图谱节点自动生成诊断问卷。参数: graph, modules (可选, 指定模块), question_per_module",
        "returns": "问卷对象 (题目列表，每题含类型/题干/选项/答案/关联知识节点)",
    },
    {
        "name": "conduct_assessment",
        "description": "启动交互式或文件导入式问卷作答。参数: mode (interactive|file), 可选 qid 逐题作答",
        "returns": "作答记录 (每题用户答案+得分)",
    },
    {
        "name": "score_open_question",
        "description": "用LLM评判开放题作答。参数: question, user_answer, reference_criteria",
        "returns": "得分(0~1) + 评语",
    },

    # ── 画像与规划工具 ──
    {
        "name": "build_profile",
        "description": "将问卷得分映射到图谱节点，构建用户能力画像。参数: auq_results, graph",
        "returns": "画像对象 (节点→掌握度映射 + 能力雷达图数据)",
    },
    {
        "name": "generate_plan",
        "description": "基于图谱+画像+时间约束生成学习计划。参数: graph, profile, weeks, hours_per_day, preference",
        "returns": "周计划对象 (每周任务列表 + 预计耗时 + 难度标注)",
    },
    {
        "name": "reflect_and_refine",
        "description": "对生成的计划进行自检与优化。检查项: 前置依赖冲突、时间约束、任务密度、遗忘曲线嵌入",
        "returns": "优化后的计划 + 自检报告",
    },

    # ── 输出工具 ──
    {
        "name": "format_and_output",
        "description": "格式化输出。参数: plan, format (text|json|markdown)",
        "returns": "格式化后的计划文本 / 文件路径",
    },
]
```

**工具设计原则**：

| 原则 | 说明 |
|------|------|
| **单一职责** | 每个工具只做一件事（如 `generate_auq` 只生成问卷，不负责判分） |
| **明确输入输出** | 每个工具的签名清晰，Agent 可准确判断何时调用 |
| **可观测** | 每个工具返回结构化结果，便于 Agent 在下一轮 Thought 中引用 |
| **可替换** | 图谱存储从 NetworkX 换成 Neo4j 只需重写工具内部实现，Agent 编排逻辑不变 |

---

### 4. 上下文管理 (Context Management)

本 Agent 在一次规划会话中需维护多种上下文，如何高效管理是核心挑战：

```
┌─────────────────────────────────────────────────────────────────┐
│                     Agent 上下文分层架构                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Layer 1: System Prompt（系统指令 · 不变）                       │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ "你是一个学习规划助手Agent。你的职责是：                    │ │
│  │  1. 加载知识图谱   2. 诊断用户水平   3. 生成学习计划       │ │
│  │  4. 自检计划质量   5. 格式化输出                           │ │
│  │  可用工具: load_graph, generate_auq, ... (详见工具清单)"   │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  Layer 2: 会话状态（Session State · 随会话变化）                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ graph_status:   { nodes: 34, edges: 52, loaded: true }    │ │
│  │ auq_status:     { generated: true, completed: true,       │ │
│  │                   total_q: 18, answered: 18 }              │ │
│  │ profile_status: { built: true, mastered: 6, weak: 22 }    │ │
│  │ plan_status:    { generated: true, weeks: 12,             │ │
│  │                   refined: true }                          │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  Layer 3: 工作记忆（Working Memory · 滑动窗口）                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ 保留最近 N 轮 Thought-Action-Observation 完整记录          │ │
│  │ 超出窗口的历史轮次 → 自动摘要压缩                           │ │
│  │                                                             │ │
│  │ [轮次21] Thought: 全部18题完成... → Action: build_profile  │ │
│  │ [轮次22] Thought: 画像完成...    → Action: generate_plan   │ │
│  │ [轮次23] Thought: 计划生成...    → Action: reflect         │ │
│  │ [轮次24] Thought: 最优计划...    → Action: format_output   │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  Layer 4: 持久化状态（Persistent State · 跨会话）                │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ 用户画像:     data/user_profiles/user_001.json            │ │
│  │ 知识图谱:     study_helper/templates/mobile_dev.json      │ │
│  │ 历史计划:     data/learning_plans/plan_20250717.json      │ │
│  │ AUQ记录:     data/auq_results/auq_20250717.json           │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**上下文管理策略**：

| 策略 | 解决的问题 | 实现方式 |
|------|-----------|----------|
| **分层架构** | 将不变指令、会话状态、对话历史、持久化数据分离，避免一条超长 Prompt | 四层上下文，Agent 按需引用 |
| **滑动窗口 + 摘要** | 长会话中 Token 爆炸 | 工作记忆保留最近 8 轮，超出部分用 LLM 压缩为摘要 |
| **结构化状态** | Agent 需要快速了解"当前进展到哪一步" | `SessionState` 对象维护关键状态标识，每轮自动注入 |
| **懒加载** | 大规模图谱不能全塞进 Prompt | 图谱节点按需查询（`query_graph` 工具），只返回相关子图 |
| **跨会话恢复** | 用户中断后重新进入，不丢失上下文 | 所有状态持久化到 JSON，新会话自动从 Layer 4 恢复 |

---

### 5. 模型评测 (Evaluation)

> 规划质量决定了用户是"跟着学"还是"弃坑"。我们建立了一套多维评测体系，持续量化 Agent 产出质量。

#### 评测维度

```
                  ┌──────────────┐
                  │   规划质量    │
                  │   评测体系    │
                  └──────┬───────┘
           ┌─────────────┼─────────────┐
           ▼             ▼             ▼
   ┌───────────┐ ┌───────────┐ ┌───────────┐
   │ 结构正确性 │ │ 内容合理性 │ │ 用户感知   │
   │ (自动)    │ │ (自动+LLM) │ │ (人工/问卷) │
   └─────┬─────┘ └─────┬─────┘ └─────┬─────┘
    ┌────┼────┐    ┌────┼────┐        │
    ▼    ▼    ▼    ▼    ▼    ▼        ▼
  无环  依赖 覆盖 难度 时间 任务   满意度 NPS
  校验  满足 完整 阶梯 约束 粒度   评分   值
```

#### 评测指标详解

**A. 结构正确性（100% 自动化）**

| 指标 | 检测方法 | 目标 |
|------|----------|------|
| **DAG 无环校验** | `nx.is_directed_acyclic_graph()` | 100% 通过 |
| **前置依赖满足** | 遍历计划中的每个任务，检查其依赖节点的任务是否排在前面 | 100% 通过 |
| **知识点覆盖率** | `计划覆盖的节点数 / 图谱总节点数 - 已跳过节点数` | ≥ 95% |
| **无重复安排** | 同一知识点不应在计划中出现两次（回顾任务除外，回顾需显式标注） | 0 重复 |

**B. 内容合理性（自动化 + LLM-as-Judge）**

| 指标 | 检测方法 | 目标 |
|------|----------|------|
| **难度阶梯** | 检查相邻任务的知识点难度是否递增，不出现"先难后易"的倒挂 | ≤ 1 处倒挂/计划 |
| **时间约束** | `sum(每周任务预计时长) ≤ available_hours_per_day * 5` | 100% 满足 |
| **任务粒度** | 单任务预计时长应在 30min~90min 之间，避免过碎或过重 | ≥ 90% 合规 |
| **LLM 评分** | 用 GPT-4 对计划整体"合理性"打分(1~5)，含详细评语 | 平均 ≥ 4.0 |

**C. 用户感知（人工 / 问卷反馈）**

| 指标 | 收集方式 | 目标 |
|------|----------|------|
| **满意度评分** | 计划输出后弹出 1~5 星评价 | 平均 ≥ 4.0 |
| **NPS（净推荐值）** | "你有多大可能向朋友推荐这个学习计划？"(0~10) | ≥ 30 |
| **实际完成率** | 跟踪用户是否按计划完成每日任务 | ≥ 60%（学习场景合理值） |

#### 评测执行

```python
from study_helper.evaluation import PlanEvaluator

evaluator = PlanEvaluator()

# 生成一批测试用例（不同画像 × 不同目标）
test_cases = [
    {"profile": "零基础_12周_2h/天", "target": "Android初级"},
    {"profile": "有Java基础_8周_3h/天", "target": "Android中级"},
    {"profile": "有编程基础_6周_1h/天", "target": "Flutter入门"},
    # ... 更多组合
]

# 批量评测
report = evaluator.run_benchmark(
    planner=planner,
    test_cases=test_cases,
    metrics=["structural", "rationality", "llm_judge"]
)

print(report.summary())
```

**预期输出：**

```
═══════════════════════════════════════════════
📊 模型评测报告  |  N=12 个测试用例
═══════════════════════════════════════════════

结构正确性 ──────────────────────────────────
  DAG无环通过率:        12/12  ✅ 100%
  前置依赖满足率:        12/12  ✅ 100%
  知识点覆盖率:          11/12  ✅ 91.7% (均值 97.2%)
  无重复安排:            12/12  ✅ 100%

内容合理性 ──────────────────────────────────
  难度阶梯倒挂:           1/12  ⚠️ (1处，已定位到用例#7)
  时间约束满足率:        12/12  ✅ 100%
  任务粒度合规率:         11/12  ✅ 91.7%
  LLM合理性评分(均值):    4.2/5  ✅

用户感知 ────────────────────────────────────
  满意度均值:             4.3/5  ✅
  NPS:                    35     ✅

────────────────────────────────────────────
综合评级: ✅ A (优秀)
待改进项: 用例#7 后端转Android场景存在1处
         难度倒挂，建议优化跨方向迁移的判断逻辑
═══════════════════════════════════════════════
```

---

### 6. 调用外部能力 (Consuming External Capabilities)

> Agent 不是孤岛。它需要"伸手"调用外部系统来增强自身能力边界。

本 Agent 在运行过程中，通过 **CLI 桥接层** 调用外部工具与服务：

```
┌─────────────────────────────────────────────────────────────────┐
│                   Agent 调用外部能力全景                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────┐     CLI 调用       ┌──────────────────────┐      │
│   │          │ ──── subprocess ──→│  PDF 解析服务         │      │
│   │          │     / MCP          │  (Marker / PyMuPDF)   │      │
│   │          │                    └──────────────────────┘      │
│   │          │                                                   │
│   │  Study   │     CLI 调用       ┌──────────────────────┐      │
│   │ Schedule │ ──── subprocess ──→│  题目搜索引擎         │      │
│   │  Agent   │     / MCP          │  (LeetCode / 牛客 CLI)│      │
│   │          │                    └──────────────────────┘      │
│   │          │                                                   │
│   │          │     API 调用       ┌──────────────────────┐      │
│   │          │ ──── HTTP ────────→│  外部 LLM 评测        │      │
│   │          │                    │  (DeepSeek / Qwen)    │      │
│   │          │                    └──────────────────────┘      │
│   │          │                                                   │
│   │          │     CLI 调用       ┌──────────────────────┐      │
│   │          │ ──── subprocess ──→│  通知推送服务         │      │
│   │          │     / MCP          │  (ntfy / Bark / 邮件) │      │
│   │          │                    └──────────────────────┘      │
│   └──────────┘                                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 外部能力注册清单

```python
# Agent 可调用的外部 CLI / MCP 工具
EXTERNAL_CAPABILITIES = [
    # ── 文档解析 ──
    {
        "name": "parse_document",
        "type": "cli",
        "command": "marker {input_path} --output_dir {output_dir} --format markdown",
        "description": "将 PDF/PPT/Word 等学习资料解析为 Markdown 文本，供知识抽取使用",
        "input_schema": {"input_path": "str", "output_dir": "str"},
        "output_schema": {"markdown_files": "list[str]", "page_count": "int"},
    },
    {
        "name": "extract_text_fast",
        "type": "cli",
        "command": "python -m study_helper.extractors.pdf_extractor --file {path} --mode fast",
        "description": "轻量级 PDF 文本提取（PyMuPDF），适用于简单排版的资料",
    },

    # ── 题库检索 ──
    {
        "name": "search_exercises",
        "type": "cli",
        "command": "leetcode-cli search --topic {topic} --difficulty {difficulty} --limit {n}",
        "description": "从 LeetCode/牛客网检索与当前知识点匹配的编程练习题",
        "input_schema": {"topic": "str", "difficulty": "str", "n": "int"},
        "output_schema": {"problems": "list[dict]", "total_count": "int"},
    },

    # ── 外部 LLM 评测 ──
    {
        "name": "llm_judge",
        "type": "mcp",
        "server": "llm_judge_server",
        "tool": "score_plan",
        "description": "调用外部 LLM (DeepSeek/Qwen) 对规划结果进行独立评分",
        "input_schema": {"plan_json": "str", "criteria": "list[str]"},
        "output_schema": {"score": "float", "feedback": "str"},
    },

    # ── 通知推送 ──
    {
        "name": "send_reminder",
        "type": "cli",
        "command": "ntfy publish {topic} \"📚 今日学习任务: {task_summary}\"",
        "description": "通过 ntfy/Bark/邮件 向用户推送每日学习提醒",
        "input_schema": {"topic": "str", "task_summary": "str", "channel": "str"},
    },

    # ── 外部知识源 ──
    {
        "name": "fetch_docs",
        "type": "cli",
        "command": "python -m study_helper.fetchers.android_docs --query {query}",
        "description": "从 Android 官方文档/社区检索最新资料，补充知识图谱",
    },
]
```

#### 调用模式

| 模式 | 适用场景 | 优点 | 示例 |
|------|----------|------|------|
| **subprocess CLI** | 调用本地安装的二进制工具 | 零耦合，失败隔离 | `marker` 解析PDF |
| **MCP (Model Context Protocol)** | 调用标准化工具服务 | 统一协议，自动发现 | LLM 评测服务 |
| **HTTP API** | 调用远程 SaaS 服务 | 跨网络，无环境依赖 | 通知推送 |
| **Python import** | 调用同项目内其他模块 | 最低开销 | 内部工具复用 |

---

### 7. 暴露自身能力 (Exposing as CLI / MCP Server)

> Agent 不仅能"调用别人"，也能"被别人调用"。通过标准化的 CLI 接口和 MCP Server，本 Agent 的核心能力可以嵌入到更大的工作流中。

```
┌─────────────────────────────────────────────────────────────────┐
│              对外暴露 · 本 Agent 作为下游可调用服务                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   外部调用方                                                     │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│   │ 前端 Web  │  │ CI/CD    │  │ 其他     │  │ 定时任务  │       │
│   │ 界面      │  │ Pipeline │  │ Agent    │  │ Cron     │       │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘       │
│        │             │             │             │              │
│        └─────────────┼─────────────┼─────────────┘              │
│                      │             │                            │
│              ┌───────┴──────┬──────┴────────┐                   │
│              ▼              ▼               ▼                   │
│        ┌──────────┐  ┌──────────┐  ┌──────────────┐            │
│        │ CLI 接口  │  │ HTTP API │  │ MCP Server   │            │
│        │ (stdlib)  │  │ (FastAPI)│  │ (标准协议)    │            │
│        └────┬──────┘  └────┬─────┘  └──────┬───────┘            │
│             │              │               │                    │
│             └──────────────┼───────────────┘                    │
│                            ▼                                    │
│               ┌────────────────────────┐                        │
│               │  Study Schedule Agent  │                        │
│               │  核心能力模块           │                        │
│               └────────────────────────┘                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### CLI 接口一览

```bash
# ============================================
# 学习规划助手 CLI · 对外暴露的命令
# ============================================

# 1. 生成学习计划（最常用）
study-helper plan \
  --template mobile_dev \
  --profile user_001.json \
  --weeks 12 \
  --hours-per-day 2 \
  --output plan.json \
  --format json

# 2. 基于图谱生成 AUQ 问卷
study-helper auq generate \
  --template mobile_dev \
  --modules "Android核心,UI开发,架构模式" \
  --questions-per-module 5 \
  --output auq_20250717.json

# 3. 提交 AUQ 作答并生成画像
study-helper auq submit \
  --responses auq_response.json \
  --output profile.json

# 4. 知识图谱查询
study-helper graph query \
  --template mobile_dev \
  --action "get_predecessors" \
  --node "Jetpack Compose"

# 5. 知识图谱可视化导出
study-helper graph visualize \
  --template mobile_dev \
  --profile user_001.json \    # 可选：叠加用户能力热力图
  --output graph.png

# 6. 计划质量评测
study-helper evaluate \
  --plan plan.json \
  --graph mobile_dev \
  --output eval_report.json

# 7. 从资料中抽取知识图谱
study-helper graph extract \
  --source ./my_notes/ \
  --output custom_graph.json \
  --merge-with mobile_dev      # 可选：合并到现有图谱

# 8. 启动 MCP Server 模式
study-helper serve --mode mcp --port 9100
```

#### 嵌入到外部工作流示例

**场景 A：CI/CD 中自动生成学习路径**

```yaml
# .github/workflows/generate_learning_path.yml
name: 为新入职同学生成 Android 学习路径
on:
  issues:
    types: [opened]

jobs:
  generate-plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: 安装学习规划助手
        run: pip install study-schedule-helper

      - name: 根据 Issue 中的画像生成计划
        run: |
          study-helper plan \
            --template mobile_dev \
            --profile-from-issue ${{ github.event.issue.number }} \
            --output plan.md \
            --format markdown

      - name: 回复 Issue
        uses: actions/github-script@v7
        with:
          script: |
            const plan = require('fs').readFileSync('plan.md', 'utf8');
            github.rest.issues.createComment({
              ...context.repo,
              issue_number: context.issue.number,
              body: plan
            });
```

**场景 B：作为其他 Agent 的下游工具**

```python
# 外部 Agent 通过 MCP 协议调用本 Agent
# 例如：一个"职业规划 Agent"可以调用本 Agent 生成技能学习路径

from mcp_client import MCPClient

# 连接本 Agent 的 MCP Server
client = MCPClient("http://localhost:9100/mcp")

# 获取可用工具列表
tools = client.list_tools()
# → ["generate_plan", "generate_auq", "query_graph", "evaluate_plan"]

# 调用：为用户生成 Android 学习计划
result = client.call_tool(
    tool="generate_plan",
    arguments={
        "template": "mobile_dev",
        "profile": {
            "target": "Android 初级工程师",
            "available_hours_per_day": 2,
            "total_weeks": 12,
            "current_level": {"编程基础": 0.3, "Android": 0.0}
        }
    }
)
print(result["plan"])  # → 完整的 12 周学习计划
```

**场景 C：定时任务 → 每日学习提醒**

```bash
# crontab: 每天早上 8:00 推送今日学习任务
0 8 * * * study-helper daily-task \
  --user-id user_001 \
  --notify-via ntfy \
  --topic "study-reminder-user001"
```

#### 三种暴露模式对比

| 模式 | 协议 | 适用场景 | 复杂度 |
|------|------|----------|--------|
| **CLI** | `subprocess` stdin/stdout | CI/CD Pipeline、Shell 脚本集成、定时任务 | ⭐ 低 |
| **HTTP API** | REST / JSON | Web 前端调用、跨语言客户端、微服务架构 | ⭐⭐ 中 |
| **MCP Server** | Model Context Protocol | 被其他 LLM Agent 作为工具调用，自动发现与注册 | ⭐⭐⭐ 高 |

> 💡 三种模式共享同一套核心逻辑，只是暴露层不同。Agent 内部能力不变，通过不同的"外壳"适配不同调用方。

---

### 8. Skill 与 MCP 动态注册 (Dynamic Skill & MCP Registration)

> 一个真正可扩展的 Agent，它的能力不是"写死"在代码里的，而是可以通过配置文件和插件机制 **在运行时动态发现、加载、卸载**。

本 Agent 设计了一套 **Skill 插件体系** 与 **MCP 动态注册** 机制，让外部开发者无需修改核心代码即可扩展 Agent 能力。

#### Skill 插件注册流程

```
                    ┌─────────────────────┐
                    │   Skill 市场         │
                    │  (社区 / 官方)       │
                    │                     │
                    │  · ios_skill        │
                    │  · flutter_skill    │
                    │  · gaokao_skill     │
                    │  · ielts_skill      │
                    │  · ...              │
                    └──────────┬──────────┘
                               │
                          pip install / git clone
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                     Skill 动态注册核心流程                     │
│                                                              │
│  Step 1: 安装 Skill 包                                       │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ $ pip install study-helper-skill-flutter               │ │
│  │   或                                                    │ │
│  │ $ study-helper skill install flutter                   │ │
│  └────────────────────────────────────────────────────────┘ │
│                          │                                   │
│                          ▼                                   │
│  Step 2: Agent 启动时自动发现                                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ ① 扫描 skills/ 目录下的所有 skill 配置文件              │ │
│  │ ② 解析 skill.yaml / skill.json 获取元数据               │ │
│  │ ③ 校验依赖（图谱版本 / Python版本 / 外部工具）           │ │
│  │ ④ 动态 import skill 模块，注册到 Agent 工具集            │ │
│  └────────────────────────────────────────────────────────┘ │
│                          │                                   │
│                          ▼                                   │
│  Step 3: Agent 运行时可用                                    │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ Agent 调用: generate_plan(template="flutter_dev")      │ │
│  │ → 自动路由到 flutter_skill 的图谱模板和专属工具          │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Skill 包结构规范

每个 Skill 是一个标准 Python 包，遵循统一规范：

```
study-helper-skill-flutter/         # Skill 包根目录
├── skill.yaml                       # Skill 元数据（必填）
├── setup.py / pyproject.toml       # Python 包元数据
├── flutter_skill/
│   ├── __init__.py                  # Skill 入口
│   └── manifest.py                  # 向 Agent 注册工具/图谱/问卷
├── templates/
│   └── flutter_dev.json             # 知识图谱模板
├── tools/
│   ├── flutter_doc_fetcher.py       # 自定义工具：Flutter文档检索
│   └── dart_analyzer.py             # 自定义工具：Dart代码分析
├── auq/
│   └── flutter_questions.json       # 预置诊断题库
└── prompts/
    └── flutter_plan_prompts.py      # 领域专属 Prompt
```

#### skill.yaml 示例

```yaml
# skill.yaml —— Skill 元数据（Agent 启动时解析此文件）
name: flutter
version: 0.1.0
display_name: "Flutter 跨平台开发 Skill"
description: "为学习规划助手提供 Flutter/Dart 知识图谱与专属工具"
author: "community"

# 能力声明
provides:
  knowledge_graph:              # 提供知识图谱模板
    template: flutter_dev
    node_count: 48
    file: templates/flutter_dev.json

  custom_tools:                 # 提供自定义工具
    - name: fetch_flutter_docs
      file: tools/flutter_doc_fetcher.py
      schema: {query: str, version: str}
    - name: analyze_dart_code
      file: tools/dart_analyzer.py
      schema: {code: str}

  auq_bank:                     # 提供预置问卷
    file: auq/flutter_questions.json
    question_count: 24

# 依赖声明
requires:
  study_helper: ">=0.1.0"      # 核心框架版本
  python: ">=3.10"
  external_tools:                # 依赖的外部CLI工具
    - name: flutter
      check_cmd: "flutter --version"
      install_hint: "https://docs.flutter.dev/get-started/install"

# MCP 声明
mcp:
  exposes:                       # 此 Skill 对外暴露的 MCP 能力
    - tool: analyze_dart_code
    - resource: flutter://docs/{query}
```

#### MCP 动态注册

Agent 不仅调用外部 MCP Server，自身也通过 **MCP 动态注册** 让外部 Agent 发现和使用：

```
┌──────────────────────────────────────────────────────────────────┐
│                      MCP 动态注册架构                             │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Agent 启动                                                      │
│       │                                                          │
│       ├──→ ① 扫描已安装 Skill 的 mcp.exposes 声明                │
│       │       flutter_skill → [analyze_dart_code, flutter://docs]│
│       │       ios_skill     → [swift_lint, ios://patterns]       │
│       │                                                          │
│       ├──→ ② 扫描扩展目录 ~/.study-helper/mcp_servers.json       │
│       │       { "servers": [{ "name": "leetcode", "url": "..." }]}│
│       │                                                          │
│       ├──→ ③ 合并且去重，构建最终的 MCP Capability List          │
│       │                                                          │
│       └──→ ④ 启动 MCP Server，广播 capabilities 列表            │
│              外部 Agent 连接后自动获取所有可用工具                │
│                                                                  │
│   外部 Agent 视角（连接后自动发现）：                              │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │ tools/list →                                              │  │
│   │   [                                                       │  │
│   │     {name: "generate_plan",   source: "core"},            │  │
│   │     {name: "generate_auq",    source: "core"},            │  │
│   │     {name: "query_graph",     source: "core"},            │  │
│   │     {name: "fetch_flutter_docs", source: "skill:flutter"},│  │
│   │     {name: "analyze_dart_code",  source: "skill:flutter"},│  │
│   │     {name: "search_leetcode",    source: "mcp:leetcode"}, │  │
│   │     ...                                                   │  │
│   │   ]                                                       │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

#### 动态注册方式对比

| 方式 | 注册对象 | 触发时机 | 适用场景 |
|------|----------|----------|----------|
| **Skill 包安装** | 知识图谱 + 专属工具 + AUQ题库 + Prompt | Agent 启动时自动扫描 | 扩展新学科领域（如 Flutter、公考） |
| **MCP Server 配置** | 外部工具/数据源 | 运行时热加载，无需重启 | 接入新的外部服务（如新的题库API） |
| **本地插件目录** | 用户自定义 Python 脚本 | Agent 启动时扫描 `plugins/` | 个人定制化需求 |
| **远程注册中心** | 社区发布的 Skill/MCP | 定时同步或手动拉取 | 发现社区贡献的新能力 |

---

### 9. 沙箱隔离 (Sandbox Isolation)

> Agent 在执行外部命令时，必须在安全的隔离环境中运行——防止恶意代码注入、限制资源消耗、隔离文件系统访问。

本 Agent 采用 **多层沙箱体系**，根据任务风险等级自动选择合适的隔离策略：

#### 沙箱分层架构

```
┌────────────────────────────────────────────────────────────────────┐
│                       沙箱隔离分层架构                               │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│   用户请求                                                          │
│      │                                                             │
│      ▼                                                             │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  Layer 0: 安全网关 (Always On)                                │ │
│  │  · 输入净化: 对所有用户输入做 XSS/注入过滤                      │ │
│  │  · 命令白名单: 只允许执行预注册的 CLI 命令                      │ │
│  │  · 参数校验: 参数类型/范围/长度校验，拒绝可疑模式                │ │
│  └──────────────────────────┬───────────────────────────────────┘ │
│                             │                                      │
│              ┌──────────────┼──────────────┐                       │
│              ▼              ▼              ▼                       │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐               │
│  │ 低风险任务    │ │ 中风险任务    │ │ 高风险任务    │               │
│  │ (内部工具)    │ │ (CLI调用)     │ │ (用户上传     │               │
│  │              │ │              │ │  代码执行)    │               │
│  │ 直接调用     │ │ 进程级沙箱    │ │ 容器级沙箱    │               │
│  └──────────────┘ └──────────────┘ └──────────────┘               │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

#### 沙箱等级详解

**Level 1 — 进程级沙箱（默认）**

适用于：内部工具调用、已知安全的 CLI 命令（如 `marker`、`leetcode-cli`）

```python
from study_helper.sandbox import ProcessSandbox

sandbox = ProcessSandbox(
    # ── 资源限制 ──
    max_cpu_time=30,        # CPU 时间上限 30s
    max_memory_mb=512,      # 内存上限 512MB
    max_disk_mb=100,        # 磁盘写入上限 100MB
    max_processes=5,        # 最大子进程数

    # ── 文件系统隔离 ──
    allowed_read_paths=[    # 只允许读取这些目录
        "/tmp/study-helper",
        "./data/",
    ],
    allowed_write_paths=[   # 只允许写入这些目录
        "/tmp/study-helper/output",
    ],
    deny_network=False,     # 此等级允许网络

    # ── 超时与重试 ──
    timeout_seconds=60,
    max_retries=1,
)

result = sandbox.run("marker input.pdf --output output_dir/")
```

**Level 2 — 容器级沙箱（高风险任务）**

适用于：用户上传的自定义代码执行、未知来源的 Skill 初始化、LLM 生成的代码验证

```python
from study_helper.sandbox import ContainerSandbox

sandbox = ContainerSandbox(
    # ── Docker 隔离 ──
    image="study-helper-sandbox:latest",  # 预构建的只读镜像
    network="none",                       # 完全断网
    read_only_rootfs=True,                # 根文件系统只读

    # ── 资源限制 ──
    cpu_limit="0.5",           # 最多使用 0.5 个 CPU 核心
    memory_limit="256m",       # 内存上限 256MB
    disk_limit="50m",          # 临时磁盘 50MB

    # ── 安全策略 ──
    no_new_privileges=True,    # 禁止提权
    seccomp_profile="default", # seccomp 系统调用过滤
    cap_drop=["ALL"],          # 剥离所有 Linux capabilities

    # ── 生命周期 ──
    timeout_seconds=30,
    auto_remove=True,          # 执行完毕立即销毁容器
)

result = sandbox.run("python -c '...'", env={"PYTHONPATH": "/sandbox"})
```

#### 安全威胁模型与防御矩阵

```
┌─────────────────────────────────────────────────────────────────────┐
│                        威胁模型 × 防御措施                            │
├──────────────┬──────────┬──────────┬──────────┬─────────────────────┤
│ 威胁          │ Layer 0  │ Level 1  │ Level 2  │ 说明                │
│              │ 安全网关  │ 进程沙箱  │ 容器沙箱  │                     │
├──────────────┼──────────┼──────────┼──────────┼─────────────────────┤
│ 命令注入      │   ✅     │   ✅     │   ✅     │ 参数白名单+转义      │
│ 文件越权读取  │   ✅     │   ✅     │   ✅     │ allowed_read_paths   │
│ 文件篡改      │   ✅     │   ✅     │   ✅     │ 只读挂载+write限制   │
│ 网络外连      │   —      │   ✅     │   ✅     │ deny_network/none    │
│ CPU 耗尽      │   —      │   ✅     │   ✅     │ cpu_limit/cpu_quota  │
│ 内存耗尽      │   —      │   ✅     │   ✅     │ memory_limit         │
│ 磁盘写满      │   —      │   ✅     │   ✅     │ disk_limit           │
│ 权限提升      │   —      │   —      │   ✅     │ no_new_privileges    │
│ 系统调用利用  │   —      │   —      │   ✅     │ seccomp_profile      │
│ 容器逃逸      │   —      │   —      │   ✅     │ rootless + gVisor    │
│ 侧信道攻击    │   —      │   —      │   ⚠️     │ (非V1优先级)         │
└──────────────┴──────────┴──────────┴──────────┴─────────────────────┘
```

#### 沙箱策略自动选择

```python
# Agent 内部根据任务类型自动选择沙箱等级
SANDBOX_POLICY = {
    # 内部工具 —— 无需沙箱（同进程调用 Python 函数）
    "load_graph":              {"level": 0, "reason": "纯内存操作"},
    "query_graph":             {"level": 0, "reason": "纯内存操作"},
    "build_profile":           {"level": 0, "reason": "纯内存操作"},

    # 受信任的 CLI 工具 —— 进程级沙箱
    "parse_document":          {"level": 1, "reason": "调用外部CLI，需限制资源"},
    "search_exercises":        {"level": 1, "reason": "调用外部CLI，需限制资源"},
    "fetch_docs":              {"level": 1, "reason": "调用外部CLI，需限制资源"},

    # 用户上传代码 / LLM 生成代码 —— 容器级沙箱
    "execute_user_code":       {"level": 2, "reason": "执行不可信代码"},
    "execute_llm_code":        {"level": 2, "reason": "执行 LLM 生成代码"},
    "init_untrusted_skill":    {"level": 2, "reason": "初始化未经验证的 Skill"},

    # 网络推送 —— 进程级沙箱
    "send_reminder":           {"level": 1, "reason": "网络调用，限制连接"},
}
```

---

## 📝 用户学情问卷（AUQ · Assessment & User Questionnaire）

> 没有诊断的规划是"盲人摸象"。AUQ 是整个系统的 **"摸底"环节**——在生成学习计划之前，先搞清楚用户"会什么、不会什么、卡在哪"。

### 为什么需要 AUQ

| 没有 AUQ | 有 AUQ |
|----------|--------|
| 默认用户"零基础"，从第一个节点开始学 | 识别用户已有知识，**跳过已掌握节点** |
| 所有用户拿到同一份计划 | 同一图谱 + 不同问卷结果 = **不同学习路径** |
| 用户学了几天发现"这我都会"→ 放弃 | 计划从"能力边界"开始，**保持心流** |
| 无法量化进步 | 问卷可周期性重测，**对比成长曲线** |

### AUQ 工作流

```
  知识图谱 (DAG)
       │
       ▼
┌─────────────────────────────────────────────────┐
│  Step 1  自动生成问卷                            │
│  遍历图谱的每个根节点 → 一级子节点，               │
│  为每个知识模块生成 3~5 道诊断题                  │
│                                                  │
│  题型：                                          │
│  · 自评题："你对 Kotlin 协程的熟悉程度？"         │
│           □ 没听过  □ 了解概念  □ 能写Demo      │
│                      □ 项目中使用过  □ 精通       │
│  · 概念题："以下哪项描述了 MVVM 中 ViewModel      │
│            的职责？"（单选）                       │
│  · 情境题："给定一个网络请求场景，你会如何         │
│            组织代码？"（开放题，LLM 评判）          │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│  Step 2  用户作答                                │
│  用户逐题回答 → 每题产生一个得分(0.0~1.0)         │
│  自评题：直接映射分数                             │
│  选择题：对/错 → 1.0 / 0.0                       │
│  开放题：LLM 评判 → 综合给分 + 评语               │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│  Step 3  能力映射                                │
│  将每道题的得分映射回图谱的知识节点                │
│  每个节点得到一个掌握度评分：                      │
│    0.0 ~ 0.3  🔴 未接触 / 严重薄弱               │
│    0.3 ~ 0.6  🟡 了解概念 / 需要强化             │
│    0.6 ~ 0.8  🟢 基本掌握 / 可快速过             │
│    0.8 ~ 1.0  🔵 熟练 / 可跳过                   │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│  Step 4  图谱染色 → 画像                          │
│  将掌握度标注到图谱节点上，形成"能力热力图"        │
│  输入用户画像模块，指导任务生成                    │
└─────────────────────────────────────────────────┘
```

### 问卷示例（移动开发场景）

```
═══════════════════════════════════════════════════
📝  移动开发能力诊断问卷
    共 18 题 · 预计 15 分钟
═══════════════════════════════════════════════════

【模块一：编程基础】

Q1. 你对面向对象编程（OOP）的熟悉程度？
    [ ] 没接触过
    [ ] 了解封装/继承/多态的概念
    [ ] 能用 Java/Kotlin 写 OOP 代码
    [ ] 在实际项目中应用过设计模式

Q2. 以下 Kotlin 代码的输出是？
    val list = listOf(1, 2, 3, 4, 5)
    println(list.filter { it % 2 == 0 }.map { it * 2 })
    [A] [2, 4]       [B] [4, 8]
    [C] [1, 3, 5]    [D] 编译错误

Q3. 请简要描述：Kotlin 的 data class 与 Java 的 POJO
    有什么区别？各适用于什么场景？（开放题）
    _____________________________________________

【模块二：Android 核心】

Q4. 你对 Activity 生命周期的掌握程度？
    [ ] 完全不了解
    [ ] 知道 onCreate / onDestroy
    [ ] 能说出完整的生命周期回调顺序
    [ ] 能处理横竖屏切换等配置变更场景

Q5. 以下哪个不是 Android 的四大组件？
    [A] Activity      [B] Fragment
    [C] Service       [D] ContentProvider

... (共18题，覆盖图谱的6个一级模块)
```

### 问卷结果 → 能力雷达图

```
    用户能力模型（问卷自动生成）

        编程基础 🔵 0.85 ──── 已掌握，建议跳过
              ╱    ╲
   Android核心🟡0.45    UI开发🔴0.20
            ╱              ╲
    网络数据🟡0.35      架构模式🔴0.10
              ╲          ╱
             性能优化🔴0.05

  → 规划结论：
    跳过"编程基础"模块（已掌握）
    从"Android核心"开始，重点攻坚"UI开发"和"架构模式"
    预计 8 周可达标（比零基础用户节省 4 周）
```

---

### MVP 架构（极简版）

| 组件 | 选型 | 说明 |
|------|------|------|
| 知识图谱 | **NetworkX** | 内存图，DAG 拓扑排序开箱即用 |
| 图谱数据 | **JSON 模板** | 内置移动开发知识图谱模板文件 |
| 学情问卷 | **图谱驱动的问卷引擎** | 根据图谱节点自动生成诊断题，LLM 辅助判分 |
| 规划引擎 | **单 Agent + LLM** | 一个 Agent 编排全流程 |
| 持久化 | **JSON 文件** | 图谱、问卷、画像、计划存为 JSON |
| 运行方式 | **CLI / Jupyter Notebook** | 命令行交互 or Notebook 演示 |

### 内置的知识图谱模板（示例）

```
移动开发
├── 📱 Android 方向
│   ├── 编程基础
│   │   ├── Java 基础 （语法、OOP、集合、异常）
│   │   └── Kotlin 基础 （语法、协程、扩展函数）
│   ├── Android 核心
│   │   ├── 四大组件 （Activity → Service → Broadcast → ContentProvider）
│   │   ├── UI 开发 （XML布局 → Jetpack Compose）
│   │   ├── 网络与数据 （Retrofit → Room → DataStore）
│   │   └── 架构模式 （MVC → MVP → MVVM → MVI）
│   └── 进阶
│       ├── 性能优化
│       ├── 组件化/插件化
│       └── NDK / Flutter 混合开发
│
├── 🍎 iOS 方向
│   ├── Swift 基础
│   ├── UIKit → SwiftUI
│   └── ...
│
└── 🔄 跨平台方向
    ├── Flutter（Dart → Widget → 状态管理）
    └── React Native（JS → 组件 → 原生桥接）
```

> 图谱中每个节点标注了 **前置依赖关系**（如实线箭头），确保不会出现"还没学 Java 就去写 Android"的情况。

### 快速开始

```bash
git clone https://github.com/datawhalechina/hello-agents.git
cd hello-agents/Co-creation-projects/study-schedule-helper-agent

pip install -r requirements.txt
cp .env.example .env   # 填入 LLM_API_KEY

python main.py          # CLI 交互模式
# 或 jupyter lab → 打开 main.ipynb
```

### 使用示例（含 AUQ 完整流程）

```python
from study_helper import StudyPlanner

planner = StudyPlanner()

# ============ 可选：开启 Loop 可视化追踪 ============
planner.enable_trace(mode="verbose")  # 实时输出 Thought → Action → Observation
# planner.enable_trace(mode="json", output="trace.json")  # 或导出为JSON

# ============ Step 1：加载知识图谱 ============
planner.load_graph_template("mobile_dev")

# ============ Step 2：用户学情问卷 ============
# 基于图谱自动生成问卷
questionnaire = planner.generate_questionnaire()
planner.print_questionnaire(questionnaire)
# 输出 18 道诊断题，覆盖图谱的 6 个一级模块

# 用户作答（可交互式逐题作答，或导入作答文件）
responses = planner.conduct_assessment(
    mode="interactive"     # 交互式逐题作答
    # mode="file"          # 或从 JSON 文件导入作答
)

# 问卷结果映射到图谱节点，生成能力模型
profile = planner.build_profile_from_auq(responses)
planner.print_radar(profile)
# 输出：
#   编程基础    🔵 0.85  已掌握 → 跳过
#   Android核心 🟡 0.45  薄弱   → 重学
#   UI开发      🔴 0.20  严重薄弱 → 重点关注
#   网络与数据   🟡 0.35  薄弱   → 强化
#   架构模式    🔴 0.10  未接触  → 从头学
#   性能优化    🔴 0.05  未接触  → 暂缓（非当前阶段核心）

# ============ Step 3：补充目标信息 ============
planner.set_goal(
    target="Android 初级开发工程师",
    available_hours_per_day=2,
    total_weeks=12,
    preference="Kotlin 路线"
)

# ============ Step 4：生成个性化学习计划 ============
plan = planner.generate_plan()
planner.print_plan(plan)

# ============ 可选：运行质量评测 ============
# 对本次生成的计划进行自动评测
evaluation = planner.evaluate_plan(plan)
planner.print_evaluation(evaluation)
# 输出：
#   DAG无环: ✅ | 依赖满足: ✅ | 覆盖率: 100%
#   时间约束: ✅ | 难度阶梯: ✅ | LLM评分: 4.3/5
```

---

## 📁 项目结构（规划）

```
study-schedule-helper-agent/
├── README.md
├── main.py                    # CLI 入口
├── main.ipynb                 # Jupyter 交互演示
├── study_helper/
│   ├── __init__.py
│   ├── planner.py             # 核心规划器（主 Agent · ReAct Loop）
│   ├── tools/                 # 自定义工具集
│   │   ├── __init__.py
│   │   ├── graph_tools.py     #   知识图谱工具 (load/query/extract)
│   │   ├── auq_tools.py       #   问卷工具 (generate/conduct/score)
│   │   ├── profile_tools.py   #   画像工具 (build/update)
│   │   └── plan_tools.py      #   规划工具 (generate/reflect/output)
│   ├── context/               # 上下文管理
│   │   ├── __init__.py
│   │   ├── session_state.py   #   会话状态管理 (Layer 2)
│   │   ├── working_memory.py  #   工作记忆 · 滑动窗口 (Layer 3)
│   │   └── persistence.py     #   持久化读写 (Layer 4)
│   ├── evaluation/            # 模型评测
│   │   ├── __init__.py
│   │   ├── evaluator.py       #   评测主控
│   │   ├── metrics_structural.py  # 结构正确性指标
│   │   ├── metrics_rationality.py # 内容合理性指标
│   │   └── llm_judge.py       #   LLM-as-Judge 评判
│   ├── external/              # 外部能力调用（⤴ 调用外部）
│   │   ├── __init__.py
│   │   ├── cli_bridge.py      #   subprocess CLI 桥接层
│   │   ├── mcp_client.py      #   MCP 客户端
│   │   └── adapters/          #   外部工具适配器
│   │       ├── doc_parser.py  #     文档解析适配器
│   │       ├── exercise.py    #     题库检索适配器
│   │       └── notify.py      #     通知推送适配器
│   ├── server/                # 对外暴露能力（⤵ 被调用）
│   │   ├── __init__.py
│   │   ├── cli.py             #   CLI 命令注册（click/argparse）
│   │   ├── api.py             #   HTTP API（FastAPI）
│   │   └── mcp_server.py      #   MCP Server（暴露工具给其他Agent）
│   ├── skill/                 # Skill 动态注册系统
│   │   ├── __init__.py
│   │   ├── registry.py        #   Skill 扫描/加载/卸载
│   │   ├── manifest.py        #   skill.yaml 解析与校验
│   │   ├── mcp_registry.py    #   MCP 动态注册与发现
│   │   └── market.py          #   远程 Skill 市场客户端
│   ├── sandbox/               # 沙箱隔离
│   │   ├── __init__.py
│   │   ├── gateway.py         #   安全网关 (Layer 0 · 输入净化)
│   │   ├── process_sandbox.py #   进程级沙箱 (Level 1)
│   │   ├── container_sandbox.py # 容器级沙箱 (Level 2 · Docker)
│   │   ├── policy.py          #   沙箱策略自动选择
│   │   └── seccomp_profiles/  #   seccomp 过滤规则
│   ├── knowledge_graph.py     # 图谱核心（NetworkX 封装）
│   ├── templates/             # 内置知识图谱模板
│   │   └── mobile_dev.json    #   移动开发图谱 V1
│   ├── auq.py                 # 学情问卷引擎（AUQ）
│   ├── auq_generator.py       #   图谱→问卷自动生成
│   ├── auq_scorer.py          #   问卷作答评分与能力映射
│   ├── user_profile.py        # 用户画像建模
│   ├── task_scheduler.py      # 任务调度引擎
│   └── prompts/               # LLM Prompt 模板
│       ├── system_prompt.py   #   System Prompt (Layer 1)
│       ├── auq_prompts.py     #   问卷生成 & LLM评判 Prompt
│       └── plan_prompts.py    #   规划生成 Prompt
├── data/                      # 用户数据
│   ├── user_profiles/         #   用户画像 JSON
│   ├── auq_results/           #   问卷作答记录
│   ├── learning_plans/        #   生成的计划 JSON
│   └── traces/                #   Agent Loop 追踪日志
├── tests/
│   ├── test_auq.py
│   ├── test_planner.py
│   ├── test_evaluation.py
│   └── ...
└── requirements.txt
```

---

## 🤝 贡献

欢迎一切形式的贡献！特别需要：

- 🗺️ **图谱模板贡献**：为移动开发图谱补充更多节点和关系（iOS / Flutter / RN 方向）
- 📝 **AUQ 题库贡献**：为知识节点贡献诊断题目（自评题 / 选择题 / 情境题）
- 🔧 **V2 技术领域图谱**：前端、后端、AI 等方向的知识图谱模板
- 🐛 **代码 & 测试 & 文档**

## 📄 许可证

MIT License

## 🙏 致谢

[Datawhale](https://github.com/datawhalechina) × [Hello-Agents](https://github.com/datawhalechina/hello-agents)
