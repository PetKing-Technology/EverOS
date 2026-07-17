# AIDD Agent 平台如何使用 EverOS 记忆层

本文说明如何向团队、客户或合作方解释 EverOS 在 AIDD agent 平台中的作用，以及哪些内容应该存、哪些不应该存、是否需要打 tag。

## 一句话说明

EverOS 是 AIDD agent 平台的长期记忆层。它把用户对话、项目上下文、文件解析结果、agent 执行轨迹和团队知识沉淀为可读 Markdown，并同步 SQLite 与 LanceDB 索引，让 agent 可以跨会话、跨项目、跨任务检索和复用上下文。

它不是简单的聊天记录库，也不是单纯的向量数据库。EverOS 更像是一个 local-first 的 memory runtime：

- Markdown 是 source of truth，便于审计、编辑、diff 和版本管理。
- SQLite 保存系统状态、buffer、队列和结构化索引。
- LanceDB 提供语义检索与混合检索。
- Cascade watcher 会把 Markdown 的变化同步回索引。

## 在 AIDD 平台中的位置

推荐把 EverOS 放在 agent 执行链路的上下文层：

```text
用户 / 项目 / 文件输入
  ↓
AIDD Gateway / Orchestrator
  ↓
先查 EverOS：客户记忆 + 项目上下文 + agent 经验 + 全局知识
  ↓
组装 prompt / tool context
  ↓
Agent 执行任务
  ↓
把关键过程、结论、偏好、失败经验写回 EverOS
  ↓
任务结束 flush，沉淀长期记忆
```

Agent 开始任务前调用 search；任务过程中调用 add；任务结束调用 flush。

## 基本调用方式

默认服务地址：

```bash
BASE=http://127.0.0.1:18003
```

### 写入记忆

```bash
POST /api/v1/memory/add
```

示例：

```json
{
  "session_id": "run_20260714_001",
  "app_id": "aidd",
  "project_id": "project_abc",
  "messages": [
    {
      "sender_id": "customer_123",
      "role": "user",
      "timestamp": 1784016000000,
      "content": "这个项目优先考虑低 hERG 风险，宁愿牺牲一点 potency。"
    }
  ]
}
```

### 结束时沉淀记忆

```bash
POST /api/v1/memory/flush
```

示例：

```json
{
  "session_id": "run_20260714_001",
  "app_id": "aidd",
  "project_id": "project_abc"
}
```

### 检索客户 / 项目记忆

```bash
POST /api/v1/memory/search
```

示例：

```json
{
  "user_id": "customer_123",
  "app_id": "aidd",
  "project_id": "project_abc",
  "query": "这个客户对 ADMET 风险和候选物筛选有什么偏好？",
  "method": "hybrid",
  "top_k": 5,
  "include_profile": true
}
```

### 检索 agent 经验

```json
{
  "agent_id": "docking_agent",
  "app_id": "aidd",
  "project_id": "global",
  "query": "AutoDock Vina docking 失败时以前怎么处理？",
  "method": "hybrid",
  "top_k": 5
}
```

## 推荐 ID 设计

每次调用都尽量带上清晰的 scope。

| 字段 | 推荐值 | 说明 |
|---|---|---|
| `app_id` | `aidd` | 表示来自 AIDD 平台 |
| `project_id` | 项目 ID | 客户项目、内部项目、全局项目 |
| `user_id` | 客户 ID / 研究员 ID | 用户记忆 owner |
| `agent_id` | agent 名称 | agent 经验 owner |
| `session_id` | 对话 ID / run ID | 一次任务或一段对话 |

示例：

```text
app_id      = aidd
project_id  = project_btk_2026_q3
user_id     = customer_acme_lab
agent_id    = docking_agent
session_id  = docking_run_20260714_001
```

## 存储分层

AIDD 平台里建议把信息分成四层：

| 层级 | 存在哪里 | 典型 owner | 说明 |
|---|---|---|---|
| 客户记忆 | Memory | `user_id + project_id` | 某个客户、研究员、项目的长期上下文 |
| Agent 经验 | Memory | `agent_id + project_id` | 某个 agent 执行任务后的经验沉淀 |
| 项目上下文 | Memory / Knowledge | `project_id` | 项目目标、约束、阶段性结论 |
| 全局知识 | Knowledge Wiki | `project_id=global` 或默认 scope | SOP、方法学、平台文档、FAQ |

## 客户记忆应该存什么

客户记忆回答的是：这个客户是谁、在这个项目里偏好什么、以前说过什么、做过什么决定。

建议存：

| 类别 | 例子 |
|---|---|
| 客户偏好 | 偏好保守方案；要求强可解释性；报告需要英文 |
| 项目约束 | 不接受高 hERG 风险；预算有限；只考虑可购买分子 |
| 业务目标 | 希望做 hit discovery；优先找到新 scaffold |
| 科学判断 | 客户认为某个靶点构象更可信 |
| 历史决策 | 为什么排除某批化合物；为什么选择某个 docking 参数 |
| 沟通上下文 | 上次讨论停在 ADMET triage；下次要看 TOP 20 分子 |
| 文件摘要 | 客户上传 PPT、PDF、Excel 后抽取出的关键结论 |

示例：

```text
客户表示该项目宁愿牺牲部分 potency，也要优先降低 hERG 风险。
```

这类内容应该存，因为它会影响后续推荐、筛选、报告和解释。

## 项目上下文应该存什么

项目上下文回答的是：这个项目现在处于什么阶段、目标是什么、有哪些数据和约束。

建议存：

| 类别 | 例子 |
|---|---|
| 项目目标 | BTK inhibitor lead optimization |
| 阶段状态 | 已完成 docking，下一步做 ADMET 排序 |
| 输入资产 | 使用 PDB 结构、分子库、assay 数据来源 |
| 关键结论 | 某 scaffold 虽 potency 好但 solubility 风险高 |
| 失败路径 | 某个蛋白构象 docking 结果不稳定 |
| 待办事项 | 下次补充 MD simulation 或合成可行性评估 |

项目级内容可以写入 memory，也可以整理成 Knowledge 文档。判断标准：

| 情况 | 推荐位置 |
|---|---|
| 临时讨论、阶段性判断、项目偏好 | Memory |
| 稳定文档、正式报告、项目 SOP、完整实验总结 | Knowledge Wiki |

## Agent 经验应该存什么

Agent 经验回答的是：这个 agent 过去怎么解决问题、哪些路径有效、哪些路径失败。

建议存：

| 类别 | 例子 |
|---|---|
| 成功案例 | docking_agent 成功处理金属离子配位体系 |
| 失败经验 | 某类 PDB 缺失残基导致 docking 失败 |
| 工具经验 | RDKit 读入某些 SDF 需要 sanitize=False |
| 参数经验 | Vina exhaustiveness 提高后结果更稳定 |
| 可复用流程 | 如何从 SMILES 清洗到 3D conformer 再 docking |
| 质量判断 | 哪些 docking score 不可信，需要人工复核 |

示例：

```text
docking_agent 发现该类靶点在 docking 前必须保留关键水分子，否则 top pose 会系统性偏移。
```

这类内容应该存为 agent memory，因为它能让同一个 agent 下次做同类任务时更稳。

## 全局知识应该存什么

全局知识回答的是：平台长期认可的规则、流程、方法和说明是什么。

建议放到 Knowledge Wiki：

| 类别 | 例子 |
|---|---|
| SOP | docking SOP、ADMET SOP、QSAR SOP、MD SOP |
| 方法学 | 药物发现流程、评分函数解释、ADMET 风险解释 |
| 平台文档 | 每个 agent 的能力、输入输出、限制 |
| 工具说明 | 内部工具 API、参数含义、错误处理 |
| 报告模板 | 客户交付报告结构、字段标准 |
| FAQ | 客户常问问题、销售/交付标准回答 |

Knowledge Wiki 适合稳定、可复用、需要多人共享的内容。

## 不应该存什么

长期记忆不是垃圾桶。以下内容默认不要存：

| 类型 | 原因 | 推荐处理 |
|---|---|---|
| API key、密码、token | 高风险秘密 | 只放 secret manager |
| 未脱敏个人敏感信息 | 合规风险 | 脱敏后再存 |
| 大型原始分子库 | 体积大，检索价值低 | 存数据库/对象存储，EverOS 存摘要和引用 |
| 原始日志 | 噪声大 | 只存关键错误和结论 |
| 临时 debug 输出 | 生命周期短 | 不入长期记忆 |
| 重复内容 | 污染检索 | 合并或跳过 |
| 未确认的猜测 | 容易误导后续 agent | 标记为 hypothesis 或不存 |
| 法务不允许保存的客户文件 | 合规风险 | 不落盘或按协议删除 |
| 可从业务系统实时查询的数据 | 容易过期 | 存引用，不复制 |

## 判断是否要存的清单

写入前问 8 个问题：

| 问题 | 如果答案是“是” |
|---|---|
| 以后会影响推荐、筛选、解释或报告吗？ | 倾向存 |
| 它表达了客户偏好或项目约束吗？ | 应该存 |
| 它是一次明确决策或决策理由吗？ | 应该存 |
| 它能帮助 agent 下次少犯错吗？ | 应该存 |
| 它是稳定 SOP 或平台知识吗？ | 存 Knowledge |
| 它只是临时日志或中间输出吗？ | 不存 |
| 它含有密钥、隐私、敏感合规信息吗？ | 不存或脱敏 |
| 它能从其他系统可靠查到最新值吗？ | 存引用，不复制 |

简化规则：

```text
会影响未来行为的，存。
只解释当前过程的，谨慎存。
纯噪声、秘密、临时中间结果，不存。
稳定公共知识，存 Knowledge。
客户/项目/agent 的历史经验，存 Memory。
```

## 是否需要修改 EverOS 的 prompt？

结论：需要，但不要一开始就大改。先在 AIDD 平台层做“写入策略”和“过滤策略”，再根据实际效果小步调整 EverOS prompt。

EverOS 当前有两层会影响“存什么”：

| 层级 | 作用 | 建议 |
|---|---|---|
| AIDD 平台策略层 | 在调用 `/memory/add` 前决定哪些内容送给 EverOS | 第一优先级，最容易控制 |
| EverOS extraction prompt | 决定 LLM 如何从送入的内容里抽取 episode、fact、profile、agent case 等 | 第二优先级，小步改 |

也就是说，不应该把所有判断都交给 EverOS prompt。更稳的方式是：

```text
AIDD 平台先过滤和标注
  ↓
EverOS prompt 再按 AIDD 规则抽取长期记忆
```

### 什么时候不需要改 prompt？

以下情况通常不需要改 EverOS prompt，只需要在 AIDD 平台调用时控制写入内容：

| 情况 | 做法 |
|---|---|
| 不想存工具 stdout | AIDD 平台不要调用 `/memory/add` 写入 stdout |
| 不想存原始大表格 | 只写摘要和文件引用 |
| 不想存敏感字段 | AIDD 平台先脱敏 |
| 想区分客户/项目/agent | 用 `user_id`、`agent_id`、`project_id`、`session_id` |
| 想加业务 tag | 在内容里附结构化 tag，或在上层系统保存 tag |

### 什么时候应该改 prompt？

以下情况建议改 EverOS prompt：

| 情况 | 原因 |
|---|---|
| EverOS 抽取了太多无用细节 | 需要让 extractor 更保守 |
| EverOS 漏掉客户偏好、项目约束、关键决策 | 需要强调 AIDD 领域关键信号 |
| 需要固定输出风格 | 例如要求 episode 总结包含 decision / rationale / next step |
| 需要明确不抽取某些内容 | 例如不要把未确认 hypothesis 当作事实 |
| 需要让 agent case 更像可复用经验 | 强调 failure mode、fix、tool setting、lesson learned |

### 当前 EverOS 可覆盖的 prompt

当前项目里已经接入的 PromptSlot 主要有两个：

| PromptSlot | 文件 | 影响 |
|---|---|---|
| `boundary_detection` | `src/everos/config/prompt_slots/boundary_detection.yaml` | 什么时候认为一段 session 可以切成记忆 |
| `episode_extract` | `src/everos/config/prompt_slots/episode_extract.yaml` | 如何从对话中抽取 user episode |

默认它们都是：

```yaml
enabled: false
template: ""
```

这表示使用 everalgo 内置默认 prompt。

> 注意：`docs/prompt_slots.md` 里说明，app-level overlay 和 runtime override 仍是 pending。当前最稳妥做法是改 package 内置 prompt slot 文件，或者在代码层扩展 PromptLoader 的 overlay 机制后再放到 `.everos/prompt_slots/`。

### AIDD 推荐 prompt 修改方向

#### 1. Boundary detection

目标：不要太早抽取，也不要把一个长任务一直留在 buffer。

AIDD 场景里可以强调这些边界：

| 边界信号 | 例子 |
|---|---|
| 用户明确结束一轮需求 | “先这样，下一步生成报告” |
| agent 完成一个工具链 run | docking 完成、ADMET 排序完成、报告生成完成 |
| 出现明确决策 | “这批 molecule 先排除” |
| 文件解析完成 | PDF/PPT/Excel 已总结完 |
| 任务目标切换 | 从 docking 切到 synthesis planning |

#### 2. Episode extraction

目标：让用户记忆更像“未来会用到的上下文”，而不是流水账。

AIDD prompt 应强调优先抽取：

| 优先级 | 内容 |
|---|---|
| 高 | 客户偏好、项目约束、关键决策、下一步计划 |
| 高 | 科学判断和理由，例如为什么接受/拒绝某 scaffold |
| 中 | 文件摘要、实验结论、模型结果解释 |
| 低 | 普通寒暄、临时 debug、无决策价值的中间输出 |
| 禁止 | 密钥、隐私、未脱敏敏感信息 |

可以在 prompt 里加入类似规则：

```text
For AIDD projects, prioritize durable memory that changes future behavior:
customer preferences, project constraints, scientific decisions, rationale,
accepted/rejected hypotheses, next actions, and reusable lessons.

Do not preserve raw logs, secrets, credentials, one-off debug output,
large raw tables, or unconfirmed speculation as facts.

If a statement is uncertain, label it as hypothesis rather than fact.
```

### 是否要为“存不存”单独做一个 prompt？

建议 AIDD 平台侧做一个轻量的 memory-gating prompt，但不要放在 EverOS 内部第一版实现里。

推荐流程：

```text
原始 agent 事件
  ↓
AIDD memory gate 判断：store / summarize / skip / human_review
  ↓
store 或 summarize 的内容调用 EverOS /memory/add
  ↓
EverOS extraction prompt 负责生成长期记忆
```

memory gate 可以输出：

```json
{
  "action": "store",
  "target": "memory",
  "memory_type": "project_constraint",
  "domain": "admet",
  "sensitivity": "customer_confidential",
  "confidence": "confirmed",
  "summary": "客户要求该项目优先降低 hERG 风险，宁愿牺牲部分 potency。"
}
```

动作定义：

| action | 含义 |
|---|---|
| `store` | 直接写入 EverOS |
| `summarize` | 先压缩成摘要再写入 |
| `skip` | 不写入 |
| `human_review` | 需要人工确认后再写入 |

### Prompt 修改的验证方法

不要只凭感觉改 prompt。每次改完要用固定样例测试。

建议准备 20-50 条 AIDD memory benchmark：

| 样例类型 | 期望 |
|---|---|
| 客户明确偏好 | 必须存 |
| 项目硬约束 | 必须存 |
| 未确认猜测 | 标为 hypothesis 或不存 |
| API key / token | 必须不存 |
| 原始工具日志 | 不存或只存错误摘要 |
| Agent 修复了工具错误 | 存 agent lesson |
| SOP 文档 | 存 Knowledge，不存 customer memory |

验证指标：

| 指标 | 说明 |
|---|---|
| precision | 存下来的内容里有多少是真的长期有用 |
| recall | 应该存的内容有没有漏掉 |
| sensitivity leak rate | 是否误存敏感信息 |
| retrieval usefulness | 下次 search 是否能召回有用上下文 |
| duplication rate | 是否重复写入同一事实 |

### 推荐落地顺序

第一阶段：

1. 不改 EverOS prompt。
2. AIDD 平台先做 hard filter：secret、隐私、原始日志、大文件不送入。
3. 所有写入内容带清楚的 `user_id`、`agent_id`、`project_id`、`session_id`。
4. 在 content 里附简短 tag，例如 `memory_type=project_constraint; domain=admet`。

第二阶段：

1. 增加 AIDD memory gate。
2. 输出 `store / summarize / skip / human_review`。
3. 对大文件和工具结果先摘要再写入。

第三阶段：

1. 根据真实误存/漏存案例调整 `episode_extract`。
2. 如果 session 切分不合理，再调整 `boundary_detection`。
3. 建立固定 benchmark，每次 prompt 改动后回归测试。

## 是否需要打 tag？

建议打 tag，但不要一开始设计得过复杂。

EverOS 的 HTTP memory API 当前主要靠 `user_id`、`agent_id`、`app_id`、`project_id`、`session_id` 做强隔离和检索过滤。业务 tag 可以放在消息内容、metadata/extras、Knowledge category、topic label 或上层 AIDD 平台自己的记录里。

推荐做两类 tag：

1. 路由 tag：决定这条信息属于谁、哪个项目、哪个 agent。
2. 语义 tag：帮助后续搜索、治理、审计。

## 推荐 tag 体系

### Scope tags

这些优先用 EverOS 原生字段表达：

| tag | EverOS 字段 |
|---|---|
| 应用 | `app_id` |
| 项目 | `project_id` |
| 用户/客户 | `user_id` |
| agent | `agent_id` |
| 会话/run | `session_id` |

### Business tags

建议业务侧统一一批标签：

| tag | 示例 |
|---|---|
| `memory_type` | `customer_preference`, `project_constraint`, `decision`, `agent_lesson` |
| `domain` | `docking`, `admet`, `qsar`, `md`, `synthesis`, `biology` |
| `asset_type` | `conversation`, `pdf`, `ppt`, `excel`, `image`, `sdf`, `report` |
| `confidence` | `confirmed`, `hypothesis`, `low_confidence` |
| `sensitivity` | `public`, `internal`, `customer_confidential`, `restricted` |
| `lifecycle` | `active`, `deprecated`, `superseded` |
| `decision_status` | `proposed`, `accepted`, `rejected` |

### Knowledge tags

Knowledge Wiki 可以使用：

| tag | 示例 |
|---|---|
| `category_id` | `aidd_sop`, `platform_docs`, `methodology`, `faq` |
| `topic_label` | `docking`, `admet`, `reporting`, `tool_usage` |
| `source_type` | `file`, `url`, `manual`, `generated_summary` |

## Tag 不要怎么设计

不要把 tag 设计成无限增长的自由文本。

不推荐：

```text
urgent_very_important_client_said_maybe
good_result
bad
misc
test123
```

推荐：

```text
memory_type=project_constraint
domain=admet
sensitivity=customer_confidential
confidence=confirmed
decision_status=accepted
```

## 写入策略

### 自动写入

适合自动写入的内容：

| 内容 | 策略 |
|---|---|
| 用户明确表达的偏好 | 自动写入 |
| 项目硬约束 | 自动写入 |
| 明确的任务结论 | 自动写入 |
| agent 执行失败和修复方式 | 自动写入 |
| 文件解析摘要 | 自动写入摘要，不一定存全文 |

### 需要人工确认

适合人工确认后写入：

| 内容 | 原因 |
|---|---|
| 影响项目方向的关键科学判断 | 防止误存 LLM 猜测 |
| 客户未明确确认的偏好 | 防止误解客户 |
| 合规敏感内容 | 需要权限和脱敏 |
| 全局 SOP 更新 | 影响所有 agent |

### 不写入

| 内容 | 原因 |
|---|---|
| 临时工具 stdout | 噪声 |
| 大量原始 docking pose | 数据体积大 |
| 大量 molecule property table | 应放数据库 |
| token、密码、私钥 | 安全风险 |

## AIDD 平台推荐工作流

### 任务开始

1. 根据用户和项目构造 scope。
2. 搜索客户记忆。
3. 搜索项目上下文。
4. 搜索 agent 经验。
5. 搜索全局 Knowledge。
6. 把结果压缩后放进 agent prompt。

示例：

```json
{
  "user_id": "customer_123",
  "app_id": "aidd",
  "project_id": "project_abc",
  "query": "客户偏好、项目约束、最近的筛选决策",
  "method": "hybrid",
  "top_k": 8,
  "include_profile": true
}
```

### 任务执行中

写入重要事件：

```json
{
  "session_id": "run_001",
  "app_id": "aidd",
  "project_id": "project_abc",
  "messages": [
    {
      "sender_id": "docking_agent",
      "role": "assistant",
      "timestamp": 1784016000000,
      "content": "本次 docking 发现 PDB 6XYZ 缺少关键水分子，补回后 top pose 更稳定。tag: domain=docking; memory_type=agent_lesson; confidence=confirmed"
    }
  ]
}
```

### 任务结束

调用 flush：

```json
{
  "session_id": "run_001",
  "app_id": "aidd",
  "project_id": "project_abc"
}
```

然后必要时把正式报告或 SOP 上传到 Knowledge。

## 和 SkillOpt 联用

如果 AIDD 平台后续要和 SkillOpt 联用，EverOS 不只是“记忆库”，还可以作为 SkillOpt 的数据输入层。

推荐分工：

| 系统 | 负责什么 |
|---|---|
| EverOS | 记录 agent 任务过程、客户上下文、成功/失败案例、工具调用经验、最终结论 |
| SkillOpt | 从这些记录里学习和优化 agent skill、workflow、tool policy、prompt strategy |

换句话说：EverOS 负责把真实任务经验沉淀下来，SkillOpt 负责从经验里优化 agent 的行为策略。

### SkillOpt 需要哪些数据

为了让 SkillOpt 有足够高质量的输入，AIDD agent 写入 EverOS 时不要只写“成功了/失败了”，而要尽量保留任务结构。

建议为每次 agent run 沉淀这些字段：

| 字段 | 说明 | 示例 |
|---|---|---|
| `task_goal` | 任务目标 | 对 500 个分子做 docking + ADMET 初筛 |
| `input_context` | 输入摘要 | 靶点 BTK，PDB 结构 6XYZ，客户要求低 hERG 风险 |
| `workflow_steps` | 执行步骤 | 清洗 SDF、生成 3D、docking、ADMET 排序 |
| `tools_used` | 使用工具 | RDKit, Vina, ADMET predictor |
| `tool_params` | 关键参数 | exhaustiveness=16, pH=7.4 |
| `observations` | 重要观察 | scaffold A docking 好但 solubility 差 |
| `decision_points` | 关键决策 | 排除 hERG 高风险分子 |
| `failure_modes` | 失败原因 | PDB 缺失残基导致 docking box 偏移 |
| `fixes` | 修复方法 | 补残基、重新定义 binding pocket |
| `output_summary` | 输出结果摘要 | TOP 20 分子和风险解释 |
| `quality_score` | 质量评分 | 0.82 |
| `human_feedback` | 人类反馈 | 客户接受 ADMET 优先排序策略 |
| `reusable_lesson` | 可复用经验 | 该类靶点 docking 前应检查关键水分子 |

这些字段既可以自然语言写入 EverOS，也可以在内容里附一段结构化 JSON，方便后续导出给 SkillOpt。

### 推荐写入格式

对 SkillOpt 友好的写入内容可以长这样：

```json
{
  "session_id": "docking_run_20260714_001",
  "app_id": "aidd",
  "project_id": "project_btk_2026_q3",
  "messages": [
    {
      "sender_id": "docking_agent",
      "role": "assistant",
      "timestamp": 1784016000000,
      "content": "SkillOpt record: task_goal=BTK docking and ADMET triage; tools_used=RDKit,Vina,ADMET predictor; decision=exclude high hERG risk compounds; failure_mode=PDB missing key water caused unstable pose; fix=restore key water and rerun docking; quality_score=0.82; reusable_lesson=for this target family, validate conserved water before docking; tags: memory_type=agent_lesson; domain=docking; confidence=confirmed; skillopt_candidate=true"
    }
  ]
}
```

如果上层 AIDD 平台支持 metadata，建议同时保存更标准的结构：

```json
{
  "skillopt_candidate": true,
  "task_goal": "BTK docking and ADMET triage",
  "domain": "docking",
  "tools_used": ["RDKit", "Vina", "ADMET predictor"],
  "workflow_steps": ["clean_sdf", "generate_3d", "dock", "rank_by_admet"],
  "failure_modes": ["missing conserved water caused unstable pose"],
  "fixes": ["restore conserved water", "rerun docking"],
  "quality_score": 0.82,
  "human_feedback": "accepted",
  "reusable_lesson": "validate conserved water before docking for this target family"
}
```

### 哪些内容适合给 SkillOpt

适合进入 SkillOpt 的内容：

| 类型 | 原因 |
|---|---|
| 成功完成的任务轨迹 | 可学习有效 workflow |
| 失败后修复成功的案例 | 对优化最有价值 |
| 人类给过好评/差评的输出 | 可作为偏好信号 |
| 参数选择和效果对比 | 可优化 tool policy |
| 重复出现的错误 | 可生成 guardrail 或 precheck skill |
| 客户接受/拒绝某种策略 | 可优化决策风格 |

不适合直接给 SkillOpt 的内容：

| 类型 | 原因 |
|---|---|
| 含客户敏感数据的原文 | 需要脱敏或只保留特征 |
| 未确认的 LLM 猜测 | 会污染优化目标 |
| 大量原始分子表 | 应先摘要或抽特征 |
| 单次偶然失败且无结论 | 训练价值低 |
| 密钥、账号、内部地址 | 安全风险 |

### SkillOpt 数据标签

如果考虑 SkillOpt，下列 tag 建议从第一天就加：

| tag | 值 | 作用 |
|---|---|---|
| `skillopt_candidate` | `true/false` | 是否可进入 SkillOpt 数据池 |
| `task_type` | `docking`, `admet`, `qsar`, `md`, `synthesis` | 区分优化任务类型 |
| `outcome` | `success`, `partial_success`, `failure` | 任务结果 |
| `feedback` | `accepted`, `rejected`, `needs_review` | 人类反馈 |
| `quality_score` | `0.0-1.0` | 质量信号 |
| `failure_mode` | 受控词表 | 失败类型 |
| `tool_chain` | 工具列表 | 优化 workflow |
| `reusable` | `true/false` | 是否可沉淀成 skill |

示例：

```text
tags: skillopt_candidate=true; task_type=docking; outcome=partial_success; feedback=accepted; quality_score=0.82; reusable=true
```

### EverOS 到 SkillOpt 的数据流

推荐数据流：

```text
AIDD agent run
  ↓
EverOS /memory/add 写入过程、决策、结果、tag
  ↓
EverOS /memory/flush 沉淀为 episode / agent_case / agent_skill
  ↓
定期 search/get 导出 skillopt_candidate=true 的记录
  ↓
清洗、脱敏、去重、评分
  ↓
生成 SkillOpt training/evaluation dataset
  ↓
SkillOpt 优化 prompt、workflow、tool policy、skill
  ↓
更新 AIDD agent / Knowledge / EverOS prompt
```

### SkillOpt 数据集建议格式

导出给 SkillOpt 时，建议整理成统一 JSONL：

```json
{
  "id": "docking_run_20260714_001",
  "app_id": "aidd",
  "project_id": "project_btk_2026_q3",
  "agent_id": "docking_agent",
  "task_type": "docking",
  "task_goal": "BTK docking and ADMET triage",
  "input_summary": "BTK target, 500 compounds, low hERG preferred",
  "workflow_steps": ["clean_sdf", "generate_3d", "dock", "rank_by_admet"],
  "tools_used": ["RDKit", "Vina", "ADMET predictor"],
  "decision_points": ["exclude high hERG risk compounds"],
  "failure_modes": ["missing conserved water caused unstable pose"],
  "fixes": ["restore conserved water and rerun docking"],
  "output_summary": "Top 20 candidates selected with ADMET risk notes",
  "quality_score": 0.82,
  "human_feedback": "accepted",
  "reusable_lesson": "Validate conserved water before docking for this target family",
  "sensitivity": "customer_confidential",
  "redaction_status": "redacted"
}
```

### 是否为了 SkillOpt 修改 prompt？

建议改，但应该更偏向“结构化经验抽取”，而不是简单多存内容。

如果要支持 SkillOpt，EverOS prompt 应额外强调：

```text
When the conversation contains an agent task run, extract reusable optimization signals:
- task goal
- input constraints
- workflow steps
- tools and key parameters
- failure modes
- fixes attempted
- final outcome
- quality signal or human feedback
- reusable lesson for future runs

Do not include raw sensitive data, secrets, or large raw tables.
Prefer concise structured summaries suitable for downstream skill optimization.
```

最推荐的落地方式仍然是：AIDD 平台先做 memory gate，明确标记 `skillopt_candidate=true`，EverOS prompt 再负责把这类内容抽成高质量 agent case / skill。

## 对客户/合作方的解释话术

可以这样说：

```text
我们把 AIDD agent 的长期上下文分为三类：客户记忆、agent 经验和全局知识。

客户记忆记录某个客户或项目的偏好、约束、历史决策和文件摘要，让 agent 下次不会从零开始。

Agent 经验记录每个 agent 在执行任务时学到的成功路径、失败原因和可复用流程，让 agent 能跨任务积累能力。

全局知识存放 SOP、平台文档、方法学、FAQ 和交付标准，是所有 agent 可共享的知识库。

调用上，agent 开始前先 search 相关上下文；任务过程中 add 关键消息、文件摘要和执行结论；任务结束 flush 成长期记忆。这样 AIDD 平台不是单轮问答，而是一个能持续学习项目背景和执行经验的 agent 系统。
```

## 最小落地建议

第一阶段不要设计太复杂。建议先落地：

1. 所有 agent 调用都带 `app_id=aidd`、`project_id`、`session_id`。
2. 客户相关内容带 `user_id`。
3. Agent 经验带 `agent_id`。
4. 稳定 SOP 和文档进 Knowledge。
5. 只维护 5 个基础 tag：`memory_type`、`domain`、`confidence`、`sensitivity`、`lifecycle`。
6. 大文件存对象存储或业务数据库，EverOS 存摘要和引用。
7. 密钥、隐私、未确认猜测默认不入长期记忆。

