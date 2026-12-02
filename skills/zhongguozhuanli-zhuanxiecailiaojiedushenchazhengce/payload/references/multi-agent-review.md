# 模式 D · 多Agent并行审查（撰写质量 QC）

> 对已写好的中国专利申请 .docx/.doc 做AI辅助审查，用 13+N 个 Agent 分7批并行执行，产出带**修订追踪 + 批注**的审查副本。本模式是撰写→审查闭环中的 QC 关键环。

## 一、WHEN / DO NOT

**使用**：用户提供 .docx/.doc 专利申请文件要求检查/审查/审阅/校对/质量检查。
**不用**：只想查看不审查；输入非 .docx/.doc（如 PDF/TXT）；要翻译；要可专利性/法律策略分析（本模式只查撰写质量）。

## 二、输入 / 输出

| | 类型 | 说明 |
|---|---|---|
| 输入 | `input_doc` | 待审查 .docx/.doc 绝对路径 |
| 输出 | `reviewed_docx` | 带修订追踪+批注的审查后 .docx 绝对路径 |
| 输出 | `work_dir` | 含所有中间文件的工作目录绝对路径 |

## 三、路径变量

| 变量 | 示例 |
|---|---|
| `<skill_root>` | 本技能根目录 |
| `<input_doc>` | `D:/docs/专利申请文件.docx` |
| `<input_dir>` / `<input_stem>` | 输入文件目录 / 文件名（去扩展名） |
| `<timestamp>` | 真实本地时间戳 `20260511_143025` |
| `<work_dir>` | `<input_dir>/patent-suite-cn_review_<timestamp>` |

## 四、9 步连续工作流

> ⛔ 9 步必须不间断连续执行。禁止步骤间停顿、禁止批次间等待、禁止子Agent向用户提问。

### 4.1 验证文件类型
扩展名须为 `.docx` 或 `.doc`（不区分大小写），否则告知用户后终止。

### 4.2 时间戳 + 工作目录
```bash
python -c "from datetime import datetime; print(datetime.now().astimezone().strftime('%Y%m%d_%H%M%S'))"
```
记录为 `<timestamp>`，建 `<work_dir>`。

### 4.3 提取文档文本并拆章（委托子Agent）
⛔ 委托文档提取子Agent执行，主Agent禁止直接调提取脚本。验证 `<work_dir>` 存在且非空：`extracted_text_<ts>.txt`、`section_abstract_text/claims/description/description_fig/abstract_fig/header_sections/image_analysis_<ts>.json`。

### 4.4 多子Agent并行审查（核心）
13 个审查 Agent + N 个图片子Agent 分 **7 批**并行启动。每个Agent只加载1条规则、只读分配章节（物理隔断）。

**子Agent提示词模板**：
```
你是一个专业且严格的中国专利审查员，熟知《专利法》《实施细则》《审查指南》。
⛔禁止向用户提问、禁止要求用户提供信息、禁止因任何原因暂停。
1. 读取通用规范：<skill_root>/references/output-schemas.md
2. 读取任务配置：<skill_root>/references/review-rules.md 中对应规则
3. 按规范与规则执行审查
4. 路径变量：skill_root=<skill_root>, work_dir=<work_dir>, timestamp=<timestamp>
```

| 批次 | Agent | 任务 | 章节文件 |
|------|-------|------|----------|
| 1 | 1–2 | 摘要（简单/复杂） | section_abstract_text |
| 2 | 3–6 | 权要简单（格式×2、引用基础、引用与主题） | section_claims |
| 3 | 7–8 | 权要复杂（含单一性） | section_claims |
| 4 | 9–10 | 说明书（简单、公开充分性） | section_description |
| 5 | 11–12 | 全文跨章节（简单/复杂） | header_sections |
| 6 | 13 | 附图元数据级 | description+fig+image_analysis |
| 7 | N×图片子 | 图片级 | 图片文件（主Agent动态建） |

**分批规则**：同批须在同一条消息并行启动（禁止逐个）；每批验证通过后立即同回复启动下一批（不总结不暂停）；某Agent失败则重启该Agent。

### 4.5 合并去重 + 冲突解决（委托子Agent）
一体化合并去重，产出 `reviews_<ts>.json`。去重优先级：P0 context精确匹配 → P1 context+issue+old_text → P2 语义相似>0.8 → …（详见 output-schemas.md）。
随后：图片类context修复 → 批注添加（顺序）→ 跳过条目另存 `skipped_reviews_<ts>.json`。

### 4.6 添加批注修订（委托子Agent）
⛔ 必须用内置 `review_adder` 脚本注入批注与修订追踪，禁止自写脚本（会导致严重内容丢失）。验证 `<input_dir>/<input_stem>_ReviewOut_<ts>.docx` 存在；跳过>0 则修复后重试（最多2次）。

### 4.7 内容完整性验证（强制·硬性）
```bash
python "<skill_root>/scripts/verify.py" "<input_doc>" "<input_dir>/<input_stem>_ReviewOut_<ts>.docx" "<work_dir>"
```
- 段落数量验证 — **硬性**：不过则排查后重做4.6+4.7
- 文件结构验证 — **硬性**：不过则排查修复
- 模拟接受修订 — 参考性（已知误报）
⛔ 硬性未过禁止交付。

### 4.8 跳过批注重定位（委托子Agent）
读 `skipped_reviews_<ts>.json`，把跳过条目重定位到对应 section 章节结尾（建"额外批注"锚定文本）。运行 `skip_relocator.py`，产出 `relocation_log_<ts>.json` + `deduplicated_comments_<ts>.json`。无跳过则生成空文件，不视为错误。

### 4.8a JSON 格式化
```bash
python "<skill_root>/scripts/format_json.py" --work-dir "<work_dir>"
```

### 4.9 BUG审查与归档（收尾·委托子Agent）
编排Agent按文件数/大小自动选并行或单Agent模式，扫描工作目录，生成 `<work_dir>/patent-suite-cn_BUG_<ts>.json`（即使无BUG也生成空数组建立档案）。临时文件 `bug_log_temp_<ts>.json` 保留不删。

## 五、关键约束

1. **流程完整性**：9步不间断，禁止停顿/等待/子Agent提问。
2. **必须用内置审查脚本**注入批注，禁止自写。
3. **禁止跳过硬性验证**。
4. **所有子Agent禁止向用户提问**——不确定时依规则自行判断继续。
5. **必须分批并行启动**，禁止逐个串行。
6. **中间文件一律保留**，禁止删/移/重命名，禁止在工作目录外建脚本。

## 六、严重度编码到批注作者名

| 严重度 | 判定 | 批注作者名 |
|---|---|---|
| 格式 | 标点/编号/字体/空格/缩进 | 格式问题 |
| 实质 | 用语不一致/引用错误/缺内容/重复 | 实质问题 |
| 严重 | 公开不充分/单一性/保护范围/无法实现 | 严重问题 |

用户可在 Word 按作者筛选查看不同严重程度的问题。severity 字段仍填「极其严重/严重/一般」。

## 七、.doc 格式支持
支持 .doc：自动用 pywin32（COM）调 Word 转 .docx。要求 Windows + 已装 Word/WPS + pywin32。

## 八、环境健康检查
提取阶段自动 `check_environment_health()`：Pillow 缺失→图片元数据降级（图片审查可信度降低）；lxml/defusedxml 缺失→提取失败必须终止。建议4.2后立即检查，严重依赖问题提前终止。

## 九、参考
- 审查规则集：`review-rules.md`（14条规则明细）
- 输出格式规范：`output-schemas.md`（JSON格式/context约束/去重策略/自检清单）
- 故障处理：`fault-handling.md`
