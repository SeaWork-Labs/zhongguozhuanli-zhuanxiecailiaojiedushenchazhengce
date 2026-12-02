# 输出格式规范（审查模式 D 通用 + 各模式交付物）

> 审查 Agent 在执行前须先读本文档并严格遵守。本规范主用于模式 D（多Agent审查），其余模式交付物见末尾。

---

## 一、审查 Agent 核心行为约束

**1.1 禁止向用户提问**：审查子Agent禁止提问/要求信息/要求决策/暂停；不确定时依规则自行判断继续。

**1.2 文本字段禁止非法字符**：issue/suggestion/context/old_text/new_text 等禁止：
- ASCII控制字符（0x00–0x1F，除 Tab/LF/CR）
- emoji（用「[严重]」等文字标记）
- 中文引号作JSON边界
违反致 XML 解析崩溃（ExpatError）中断批注流程。

**1.3 禁止 Unicode 转义序列输出中文**：必须原始 UTF-8，禁止 `\uXXXX`。

**1.4 禁止异体字/形近字替代原文**：逐字精确复制（如「毡」≠「氃」）。

**1.5 Context 真实性硬性约束**：context 必须是文档逐字 verbatim copy（摘要附图section例外可简要描述）；禁止构造文档中不存在的代表性/概括性 context；禁止用「或/等/代表性/例如」连接多文本。批量建议选文档真实存在的2–3个具体实例各成独立意见。无法找到真实 context 时降级为 comment，context 用最接近相关文本并在 issue 说明原因。

---

## 二、审查 JSON 输出格式

```json
[
  {
    "section": "摘要|权利要求书|说明书|说明书附图|摘要附图",
    "paragraph_index": 0,
    "claim_number": null,
    "action_type": "comment|replace|delete",
    "context": "...",
    "highlight_text": "...",
    "old_text": "...",
    "new_text": "...",
    "occurrence": 1,
    "issue": "...",
    "suggestion": "...",
    "rule_id": "...",
    "severity": "极其严重|严重|一般"
  }
]
```

- 用 `json.dump(data, f, ensure_ascii=False, indent=2)`，禁止单行；单行会被 format_json 修正。
- paragraph_index：highlight_text(comment)或 old_text(replace/delete) 所在段落在该章节索引（0起），无法确定填 null。

## 三、action_type 判定
- 明确需删除/替换具体字词 → replace/delete，填 old_text/new_text
- 无法明确操作 → comment
- replace 强制检查：old_text/new_text 均非空，否则降级 comment
- old_text 只含需变化的最小片段，禁止整句

## 四、逻辑一致性
issue/suggestion/old_text/new_text 四字段须逻辑自洽；批量相似修改须逐条独立检查，禁止复制粘贴忘改。suggestion 修改方向须与 issue 诊断一致。

## 五、建议冲突避免（最高优先级）
高频争议场景须给多选项标准模板：
- **权要问题**：给 (a)(b)(c) 多方案，禁止单一绝对化建议
- **参数/数值限定**：(a)改范围值 (b)移说明书详述，禁止「删除」或「保留不变」
- **术语定义分歧**：请申请人确认含义分支
- 通用：多选项优于单选项、依据法条、comment 优先于 replace、标注决策依赖信息、避免越权代决

## 六、context / old_text 关键约束
- context 逐字复制，禁止改写/意译/添字符
- old_text 须为文档真实文本且是 context 子串或等于 context
- old_text 尽量短、只含最小片段
- **禁止跨段落、禁止含 \n**；context 禁止含 \n（docx 换行即段落分隔）
- 禁止含 HTML/XML 标签
- 跨段落问题须拆分为多条（每条只涉一段）
- **Context 长度硬性上限 200 字符**：超长先取最小片段（建议50–150）或拆分；只能长 context 描述则改 comment 并在 issue 说明

## 七、highlight_text
批注精确覆盖范围；须为 context 子串且文档真实原文；尽量短；不填则覆盖整个 context；replace/delete 时忽略。

## 八、JSON 格式安全
字符串值禁止未转义双引号（引字词用单引号）；只用英文双引号作边界。

## 九、文件操作约束
- 禁止要求用户管理中间文件
- 所有中间产物保留在 `<work_dir>`（用完即保留）
- 临时文件保留不删、不因临时文件停下
- 文件冲突直接覆盖
- 中间产物只在 `<work_dir>` 内，禁止在 `<skill_root>/scripts/` 改脚本

## 十、审查范围约束
只审分配章节，只从分配拆分文件提取文本；禁止读非分配章节。

## 十一、禁止报告非问题
内容符合规范不得作为意见输出；不得输出「格式正确无需修改」。

## 十二、自验证（输出JSON后逐项查）
- context 是否含 \n
- new_text 是否含 \n
- context 是否含 HTML/XML 标签
- section 是否与分配章节一致
- replace/delete 的 old_text 非空且是 context 子串
- comment 的 highlight_text（如有）是 context 子串
- suggestion 与 issue 方向一致
- 四字段逻辑一致
- context 精确匹配：从源文本逐字复制，标点/术语完全一致

## 十三、上下文节约
分析后立即写JSON；自验证只查关键项不重写整个JSON；上下文将耗尽时优先确保JSON已写。

## 十四、审查粒度
同类批量格式错误禁止每实例单独成条；用「代表性2–3例+1条comment概括」；适用于格式规范类，不适用于内容实质缺陷。

## 十五、极端文档矛盾
发明名称与正文跨技术领域、术语跨章不同含义、申请类型用语系统性不一致 → 最高优先级「[极其严重]」前缀，禁止试图修复，suggestion 建议用户确认。

## 十六、occurrence 字段
old_text 在 context 出现>1次时 replace/delete 必须指定 occurrence（1起整数）；高频词建议改 comment。

## 十七、职责边界与去重
严守任务配置职责边界，禁止越权；与其他Agent可能读相同段落但各自焦点不同，只报告本Agent专属问题；跨Agent问题只报本Agent部分。

## 十八、批注内容结构化
批注文本自动遵循：
```
【问题描述】{issue}
【修改建议】{suggestion}
```
⛔ Agent 的 issue/suggestion 字段禁止含「【问题描述】/【修改建议】」标签（由脚本自动加，否则重复）。权要章节批注前缀格式不变：`权利要求{X}: 【问题描述】...`。

## 十九、去重策略优先级
| P | 策略 | 匹配条件 |
|---|------|----------|
| P0 | context精确匹配 | context完全相同（同位置必去重） |
| P1 | 精确去重 | context+issue+old_text完全相同 |
| P2 | 语义去重 | old_text相同+section相同+context相似>0.8 |
| P3 | 包含关系 | … |
| P4 | Issue语义 | … |
| P5 | 跨章vs单章 | … |
| P6 | 位置邻近 | … |
| P7 | 交叉引用 | … |

---

## 各模式交付物格式

| 模式 | 交付物 |
|------|--------|
| A 交底 | `{案件名}_{ts}.md` + 同名 `.docx`；发明含 mermaid PNG |
| B 软著 | 软件设计说明书 `.docx` + 材料清单 `.md` |
| C 解读 | 通俗笔记 `.md` + `*_图谱.canvas` + 术语双链（入Obsidian库或 outputs/reading/） |
| D 审查 | `<input_stem>_ReviewOut_<ts>.docx` + `reviews_<ts>.json` + `relocation_log`/`deduplicated_comments`/BUG日志 |
| E 答复 | 意见陈述草稿 `.md` + 检索 diff（展示 retrieval_mode） |
| F 政策 | `outputs/policy/EVOL-YYYYMMDD-HHMM.md`（观点↔URL主表） |
