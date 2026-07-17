# ⚙️ BackEnd — Agent 调度后台

> **定位**：Agent 的大脑与中枢。负责 Agent 的思考、推理、调度、工具调用、上下文管理——App 端所有"智能"都来自这里。

---

## 🎯 BackEnd 的定位

```
┌─────────────────────────────────────────┐
│  App（豆包式对话助手）                    │
│  用户聊天 → 卡片渲染 → 消息推送          │
│  只管"聊什么、怎么展示"                  │
└──────────────────┬──────────────────────┘
                   │  API 调用
                   ▼
┌─────────────────────────────────────────┐
│  BackEnd · Agent 调度后台                │
│                                         │
│  ① 接收对话 → 意图识别 → 任务拆解        │
│  ② ReAct Loop: Thought → Tool → Observe │
│  ③ 图谱推理 → 问卷生成 → 路径规划        │
│  ④ 评测自检 → 结果返回                   │
│                                         │
│  只管"怎么算、怎么推理"                  │
└─────────────────────────────────────────┘
```

**一句话**：App 把用户的一句话丢过来，BackEnd 经过 Agent 思考链，算出"该回什么、该做什么、下一步怎么走"，再把结果丢回去。

---

## 🧠 Agent 调度核心

### 一次对话的 BackEnd 全流程

```
App 发送: { "message": "我想学Android，3个月，每天2小时，有Python基础" }
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              BackEnd · Agent 调度引擎                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [IntentRouter] 意图路由                                         │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ 输入消息 → LLM分类 → "new_learning_plan"                   │ │
│  │ 提取槽位: {domain:"android", weeks:12, hours:2,            │ │
│  │            background:"python"}                            │ │
│  │ 缺失槽位: [programming_level_detail, preference]            │ │
│  └───────────────────────────────────────────────────────────┘ │
│                          │                                      │
│                          ▼                                      │
│  [Orchestrator] 编排决策                                        │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ 当前阶段: INFO_GATHERING（信息收集）                         │ │
│  │ 决策: 不急于规划，先追问缺失信息                             │ │
│  │ 生成追问: "你的Python大概什么程度？经常用OOP吗？"           │ │
│  └───────────────────────────────────────────────────────────┘ │
│                          │                                      │
│                          ▼                                      │
│  返回 App: { "reply": "你的Python大概什么程度？...",             │
│              "cards": [quick_reply_options],                    │
│              "next_action": "wait_user_response" }              │
│                                                                 │
│  ─────────── 用户回答后，进入下一轮 ───────────                   │
│                                                                 │
│  [Orchestrator]                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ 信息收集完毕 → 进入 PLANNING 阶段                           │ │
│  │                                                             │ │
│  │ Plan:                                                       │ │
│  │  Step 1 → load_graph("mobile_dev")                         │ │
│  │  Step 2 → 基于用户背景，判断可跳过哪些节点                  │ │
│  │  Step 3 → 对剩余节点生成精简AUQ（只测不确定的部分）          │ │
│  │  Step 4 → 对话式逐题诊断                                    │ │
│  │  Step 5 → 构建能力画像 → 生成计划                           │ │
│  └───────────────────────────────────────────────────────────┘ │
│                          │                                      │
│                          ▼                                      │
│  [ReAct Loop] 逐步执行                                          │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                                                            │ │
│  │ Round 1: Thought → 用户有Python基础，图谱中"编程基础"      │ │
│  │          模块大概率已掌握，标记为跳过                        │ │
│  │          Action → query_graph(action="get_module",         │ │
│  │                     node="编程基础")                        │ │
│  │          Observation → 6个子节点，建议快速诊断3个关键节点   │ │
│  │                                                            │ │
│  │ Round 2: Thought → 生成精简AUQ，跳过编程基础的自评题，     │ │
│  │          只测关键概念题                                      │ │
│  │          Action → generate_auq(modules=["Android核心",     │ │
│  │                  "UI开发","网络数据","架构模式"])            │ │
│  │          Observation → 12道诊断题已生成                     │ │
│  │                                                            │ │
│  │ Round 3~14: 逐题对话交互...                                 │ │
│  │                                                            │ │
│  │ Round 15: Thought → 诊断完成，开始规划                      │ │
│  │           Action → generate_plan(graph, profile,           │ │
│  │                      weeks=8, hours_per_day=2)             │ │
│  │           Observation → 8周计划已生成                       │ │
│  │                                                            │ │
│  │ Round 16: Thought → 自检：时间约束✅ 依赖✅ 任务密度✅      │ │
│  │           Action → reflect_and_refine(plan)                │ │
│  │           Observation → 无需调整，计划最优                  │ │
│  │                                                            │ │
│  │ Round 17: Thought → 生成富卡片回复                          │ │
│  │           Action → format_response(plan,                   │ │
│  │                      card_type="weekly_plan")              │ │
│  │           Observation → 3张卡片 + 1段总结语                │ │
│  └───────────────────────────────────────────────────────────┘ │
│                          │                                      │
│                          ▼                                      │
│  返回 App: { "reply": "诊断完成！...",                           │
│              "cards": [radar_card, plan_card, remind_card],     │
│              "session_state": { stage: "LEARNING", ... } }      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🏗️ BackEnd 模块全景

```
BackEnd/
│
├── agent/                          # ★ Agent 调度核心
│   ├── orchestrator.py             #   主控：意图路由 + 阶段决策 + 流程编排
│   ├── intent_router.py            #   意图识别（new_plan / adjust / ask / feedback）
│   ├── slot_filler.py              #   槽位提取与追问策略
│   ├── react_loop.py               #   ReAct Loop 引擎（Thought → Action → Observe）
│   ├── reflection.py               #   反思自检模块
│   └── prompts/                    #   System Prompt 分层管理
│       ├── system.py               #     顶层角色定义
│       ├── intent.py               #     意图识别 Prompt
│       ├── plan.py                 #     规划 Prompt
│       ├── auq.py                  #     问卷 Prompt
│       └── reflect.py              #     反思 Prompt
│
├── knowledge/                      # 知识图谱引擎
│   ├── graph.py                    #   NetworkX DAG 封装
│   ├── extractor.py                #   LLM 知识抽取
│   ├── query.py                    #   图谱查询 DSL
│   └── templates/                  #   内置图谱模板
│       └── mobile_dev.json
│
├── auq/                            # 学情问卷引擎
│   ├── generator.py                #   图谱 → 问卷（自适应：已知节点跳过）
│   ├── scorer.py                   #   评分（自评映射/选择对错/LLM开放评判）
│   └── mapper.py                   #   得分 → 图谱节点掌握度
│
├── profile/                        # 用户画像
│   ├── builder.py                  #   AUQ结果 → 能力模型
│   ├── updater.py                  #   学习反馈 → 动态更新画像
│   └── radar.py                    #   雷达图数据
│
├── scheduler/                      # 任务调度
│   ├── topological.py              #   拓扑排序 → 学习序列
│   ├── time_constraint.py          #   时间约束求解
│   ├── forgetting_curve.py         #   艾宾浩斯回顾节点
│   └── adaptive.py                 #   卡点自适应调整
│
├── tools/                          # Agent 工具集（注册给 ReAct Loop）
│   ├── graph_tools.py              #   load_graph / query_graph / extract_knowledge
│   ├── auq_tools.py               #   generate_auq / conduct_assessment / score
│   ├── profile_tools.py            #   build_profile
│   └── plan_tools.py              #   generate_plan / reflect / format
│
├── context/                        # 上下文管理
│   ├── session.py                  #   会话状态（跨轮对话记忆）
│   ├── memory.py                   #   工作记忆 · 滑动窗口
│   └── persistence.py              #   持久化（跨会话恢复）
│
├── skill/                          # Skill 动态注册
│   ├── registry.py                 #   扫描/加载/卸载
│   ├── manifest.py                 #   skill.yaml 解析
│   └── mcp_registry.py            #   MCP 动态发现
│
├── sandbox/                        # 沙箱隔离
│   ├── gateway.py                  #   安全网关
│   ├── process_sandbox.py          #   进程级
│   ├── container_sandbox.py        #   容器级
│   └── policy.py                   #   自动策略选择
│
├── evaluation/                     # 模型评测
│   ├── evaluator.py                #   评测主控
│   ├── metrics_*.py               #   各维度指标
│   └── llm_judge.py               #   LLM-as-Judge
│
├── external/                       # 调用外部
│   ├── cli_bridge.py              #   subprocess CLI 桥接
│   ├── mcp_client.py              #   MCP 客户端
│   └── adapters/                  #   适配器
│
├── server/                         # 对外暴露
│   ├── api.py                      #   FastAPI（给 App 调用）
│   └── mcp_server.py              #   MCP Server（给其他 Agent 调用）
│
└── data/                           # 持久化
    ├── user_profiles/
    ├── sessions/
    ├── plans/
    └── traces/                     #   Agent Loop 日志
```

---

## 🔁 Agent 状态机

BackEnd 管理用户在对话中的状态流转：

```
              ┌─────────┐
              │  IDLE   │  初始 / 无活跃会话
              └────┬────┘
                   │ 用户发起学习需求
                   ▼
         ┌─────────────────┐
         │  INFO_GATHERING  │  收集信息（目标/时间/基础/偏好）
         └────────┬────────┘
                  │ 信息齐全
                  ▼
         ┌─────────────────┐
         │   DIAGNOSING    │  AUQ 诊断中
         └────────┬────────┘
                  │ 诊断完成
                  ▼
         ┌─────────────────┐
         │    PLANNING     │  生成学习计划
         └────────┬────────┘
                  │ 计划确认
                  ▼
         ┌─────────────────┐
         │    LEARNING     │  执行中（日常打卡/提问/调整）
         └────────┬────────┘
                  │ 阶段结束 / 用户请求复测
                  ▼
         ┌─────────────────┐
         │  RE_EVALUATING  │  阶段性复测
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  PLAN_ADJUSTING │  根据复测结果调整计划
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────┐
         │    LEARNING     │  继续学习（循环）
         └─────────────────┘
```

---

## 📡 与 App 的 API 协议

```python
# App → BackEnd 只有一个核心接口：发送消息 + 接收 Agent 响应

POST /api/chat
{
  "session_id": "sess_abc123",
  "user_id": "user_001",
  "message": "我想学Android，3个月，每天2小时"
}

# BackEnd → App 响应：
{
  "reply": "好的！你之前有编程基础吗？比如Python、Java？",
  "cards": [
    {
      "type": "quick_reply",
      "options": [
        {"label": "完全零基础", "value": "none"},
        {"label": "写过Python", "value": "python"},
        {"label": "写过Java", "value": "java"},
        {"label": "有多年编程经验", "value": "senior"}
      ]
    }
  ],
  "session_state": {
    "stage": "INFO_GATHERING",
    "collected": {"target": "android", "weeks": 12, "hours": 2},
    "missing": ["programming_background", "preference"]
  }
}
```

### API 设计原则

| 原则 | 说明 |
|------|------|
| **单入口** | App 只需调 `/api/chat`，不需要知道内部模块 |
| **无状态请求** | 每次请求带上 `session_id`，BackEnd 从持久层恢复上下文 |
| **渐进式返回** | 不等到全部算完才返回——先回追问，用户答了再往下算 |
| **卡片驱动** | 回复结构包含 `cards` 数组，App 按类型渲染 |

---

## 🛡️ Agent 安全边界

```
App 请求 →
  │
  ├── ① 认证：session_id 校验 + user_id 匹配
  ├── ② 频率限制：同一会话 60次/分钟
  ├── ③ 输入净化：XSS过滤、Prompt注入检测
  ├── ④ 工具调用审计：所有 Tool Call 记录日志
  ├── ⑤ 沙箱执行：外部命令走 sandbox/ 模块
  └── ⑥ 响应过滤：敏感信息脱敏
       │
       ▼
  进入 Agent 调度引擎
```
