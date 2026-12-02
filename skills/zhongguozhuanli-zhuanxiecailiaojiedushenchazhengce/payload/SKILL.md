---
name: zhongguozhuanli-zhuanxiecailiaojiedushenchazhengce
description: 中国专利全周期助手：交底书撰写（发明/实用/外观）、软件著作权材料、专利通俗解读、多Agent并行审查（带批注副本）、审查答复RAG、政策动向嗅探，组成完整专利工作链。当用户需要写专利交底书、申请软著、读懂专利、审查专利申请文件、答复审查意见、追踪政策动向时使用。
version: "1.0.0"
user-invocable: true
argument-hint: "[可选：项目路径 / 专利号或PDF / 待审查的docx / 政策嗅探或审查答复]"
allowed-tools: Read, Write, Edit, Grep, Glob, WebSearch, Bash
---

# 中国专利全周期助手

单包模块化技能，覆盖专利从**起草 → 解读 → 审查 → 答复 → 政策跟进**的完整工作链。`SKILL.md` 只做薄路由；分步指令在 `references/` 与 `templates/`，执行前须先 `Read` 对应文件。

## 入口：模式选择菜单（首次激活必显）

**规则**：技能被激活时，若用户**未明确指定模式**（即未提供以下任一类明确意图：项目路径/技术材料、专利号或PDF、待审查的 .docx、审查意见通知书、政策/动向嗅探），**必须先向用户完整展示下方菜单并请其选择，禁止自行假定模式**。即便已提供材料但意图不清，也先展示菜单确认，再进入对应模式。

**展示方式**：优先用交互选择控件列出 6 项（A–F）；若该环境不支持控件，则以纯文本列出并请用户回复字母（A–F）或编号。菜单文本如下，可直接呈现给用户：

```
请选择要运行的模式（A–F）：
A · 交底书撰写  — 技术材料挖点→查新→成稿→迭代，产出交底 .md/.docx（发明/实用/外观）
B · 软件著作权  — 生成软著设计说明书 + 源程序/文档鉴别材料清单
C · 专利通俗解读 — 输入公开号/PDF，产出权要树白话笔记 + 知识图谱 + 入库
D · 多Agent审查 — 对已有 .docx 申请文件做 13+N Agent 并行审查，产出带批注修订副本
E · 审查答复    — 收到审查意见通知书，脱敏入库+向量检索，产出意见陈述草稿（须显式触发）
F · 政策雷达    — 嗅探国知局政策/审查动向，产出带 URL 清单（须显式触发 + 人审）
```

选定后，按下方「六模式 + 一条流水线」定位到对应 `references/` 入口执行。

## 六模式 + 一条流水线

| 模式 | 何时用 | 主入口 |
|------|--------|--------|
| **A · 交底书撰写** | 挖点 → 查新 → 成稿 → 迭代（发明/实用/外观） | `references/disclosure-workflow.md` |
| **B · 软件著作权** | 软著设计说明书 + 申请材料清单 | `references/software-copyright.md` |
| **C · 专利通俗解读** | 公开号/PDF/全文 → 通俗笔记 + 知识图谱 + 入库 | `references/patent-reading.md` |
| **D · 多Agent审查** | 已有 .docx 申请文件 → 并行审查 → 带批注修订副本 | `references/multi-agent-review.md` |
| **E · 审查答复** | 通知书 → 案例脱敏入库 → 标签+向量检索 → 答复草稿 | `references/office-action.md` |
| **F · 政策雷达** | 政策/审查动向嗅探 → 带URL清单（须人审后才改技能） | `references/policy-radar.md` |

### 工作链流水线

```
B(软著材料) ──┐
              ├─→ A(交底书撰写) ──→ C(通俗解读·可选) ──→ D(多Agent审查QC) ──→ E(审查答复·如收到OA)
              │                                                            │
              └────────────── 同源技术材料保持一致 ──────────────────────────┘
F(政策雷达) 贯穿全程，低频旁路；人审确认前不改技能正文
```

- 提供**项目路径/技术材料**且要写交底书 → 模式 A（默认发明；材料偏结构/外观时反问）
- 提供**专利号/PDF**且意图为「读懂」→ 优先模式 C，不跑 A
- 提供**已写好的 .docx 申请文件**要求审查 → 模式 D
- 收到**审查意见通知书**要答复 → 模式 E（须显式触发）
- 要**追踪国知局政策/审查动向** → 模式 F（须显式触发 + 人审）
- 要**软著申请材料** → 模式 B

## 目录约定（薄路由）

```
SKILL.md                    # 主控制·薄路由（本文档）
requirements.txt            # 合并依赖
references/                 # 各模式分步指令与规范
  workflow-chain.md         # 完整工作链总览与衔接规则
  disclosure-workflow.md    # 模式 A：交底书撰写（发明/实用/外观）
  software-copyright.md    # 模式 B：软著材料
  patent-reading.md         # 模式 C：通俗解读
  multi-agent-review.md    # 模式 D：多Agent审查QC
  office-action.md          # 模式 E：审查答复RAG
  policy-radar.md           # 模式 F：政策雷达
  review-rules.md           # 模式 D 的14条审查规则集
  output-schemas.md         # 各模式输出JSON/文档格式规范
  fault-handling.md         # 故障处理与容错
templates/
  invention-template.md     # 发明专利交底书模板
  utility-model-template.md# 实用新型交底书模板
  design-template.md        # 外观设计交底书模板
  design-spec-template.md   # 软著设计说明书模板
  disclosure-checklist.md   # 交底书自检清单
  oa-case-template.md       # 审查答复案例笔记模板
```

## 环境与约定

- **脚本判读（尤其 Windows）**：stderr 有字**不等于**失败，以**退出码 0**与机读前缀为准（`EPUB_HITS_JSON:` / `MERMAID:` / `DOCX:` / `REVIEW:` / `EMBED:`）。PowerShell 可能把 stderr 标成 `NativeCommandError`；勿因此重跑安装或降级检索。勿用 `2>&1` 把 JSON 混进错误流。
- **专利类型**：未显式指定时交底**默认发明**；材料更偏实用（形状/构造）或外观（外形/图案/色彩）时在汇总或预览阶段**反问**。
- **交底书图示**：发明用 fenced mermaid 出框图；实用新型先排 `figure_plan` 入文图（只入合格线稿）；外观先选视图（干净实拍+线稿都入文）。CAD 投影只当材料、不入文。
- **多Agent审查（模式 D）**：强约束——禁止子Agent向用户提问、必须用内置审查脚本注入批注、段落数/结构硬性验证不过禁止交付、中间文件一律保留不删。
- **人审闸门**：模式 E/F 默认关闭，须显式触发；F 清单含「观点↔信源URL」主表，未确认前不改技能正文；E 草稿须人审后递交。
- **解读 + 知识库**：强烈推荐配置 Obsidian；索引、Canvas 图谱、术语双链依赖库内呈现。无库时降级到 `outputs/reading/`。
- **路径**：所有路径使用绝对路径，`/` 作分隔符。`<skill_root>` 指本技能根目录。

## 触发条件

- **交底书撰写**：写专利、交底书、专利挖掘、查新、实用新型、外观设计；`/交底书`
- **软著**：软件著作权、软著、著作权申请、鉴别材料、申请材料清单；`/软著`
- **通俗解读**：读专利、解读、公开号/PDF 且目标为理解；`/读专利`
- **多Agent审查**：审查/审阅/校对专利申请 .docx、质量检查、批注、修订；`/审查`
- **审查答复**：审查意见、意见陈述、OA、补正通知书、案例入库；`/审查答复`
- **政策雷达**：政策嗅探、审查动向、政策雷达、自进化；`/政策雷达`（须显式触发）

## 模式映射速查

| 步骤 | 文件 | 用途 |
|------|------|------|
| 流水线总览 | `references/workflow-chain.md` | 各模式衔接与同源一致性规则 |
| A 撰写 | `references/disclosure-workflow.md` + 对应 `templates/*-template.md` | 挖点/查新/成稿/迭代 |
| B 软著 | `references/software-copyright.md` + `templates/design-spec-template.md` | 设计说明书+清单 |
| C 解读 | `references/patent-reading.md` | 权要树/术语/图谱/入库 |
| D 审查 | `references/multi-agent-review.md` + `review-rules.md` | 13+N Agent并行+批注 |
| E 答复 | `references/office-action.md` + `templates/oa-case-template.md` | 案例RAG+草稿 |
| F 政策 | `references/policy-radar.md` | 嗅探+清单（人审） |
| 输出规范 | `references/output-schemas.md` | JSON/docx格式 |
| 故障 | `references/fault-handling.md` | 容错与重试 |

## Agent 自用工作流检查清单

```
□ 激活时若未指定模式：已先展示6模式菜单并请用户选择（未自行假定）
□ 已区分模式 A/B/C/D/E/F，未混跑
□ 交底未指定类型时已默认发明；材料偏实用/外观已按需反问
□ A 已按类型用对应模板（发明/实用/外观分文件，勿混用）
□ 查新已带与案件一致的类型；国知局优先，异常降级WebSearch
□ 实用/外观已走 figure_plan（含relevance/quality）；CAD未入文
□ B 软著：已确认申请主体；设计说明书页眉/页码/每页≥30行；已出清单
□ C 解读实用/外观：已判别类型并读类型挂钩；已入库（无库降级）
□ D 审查：13+N Agent分7批并行启动（同批同消息并行）；批注用内置脚本；硬性验证通过才交付
□ D 子Agent均含「禁止向用户提问」指令
□ E/F 已显式触发；F清单含观点↔URL主表；E草稿已提示人审
□ 路径全部绝对；中间文件保留未删
```
