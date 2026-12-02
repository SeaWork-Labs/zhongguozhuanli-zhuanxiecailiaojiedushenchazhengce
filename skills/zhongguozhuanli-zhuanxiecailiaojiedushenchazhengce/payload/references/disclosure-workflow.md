# 模式 A · 交底书撰写（发明/实用新型/外观）

> 从技术材料提炼发明点，经查新、成稿、迭代，产出符合中国专利局要求的交底书 .md + .docx。三种专利类型分模板，未指定默认发明。

## 一、专利类型判定

| 类型 | 典型场景 | 触发示例 |
|------|----------|----------|
| **发明** | 方法/系统/算法流程 | 「按发明写交底」/ 项目路径 |
| **实用新型** | 形状、构造、连接与装配 | 「实用新型」/「一种…装置/结构」 |
| **外观设计** | 外形、图案、色彩或其结合 | 「外观设计」/「设计说明/六视图」 |

未显式指定默认**发明**；材料偏结构/外观时在汇总或预览阶段**反问**切换。

## 二、8 步主流程

### Step 1 · 边界与类型
默认发明；可反问实用/外观。

### Step 2 · 项目扫描
按优先级读文档/代码；.docx/.pptx 先转 Markdown 再扫。可选扫描 .step/.stp 与原生 CAD（**默认不解析**，遇 STEP 成文不中断，交底落盘后再问是否开启）。CAD 投影只当材料不入文。

### Step 3–4 · 挖点（分类型文件，勿混用）
- **发明**：算法/交互/架构/系统集成创新点，2–4 个核心点。
- **实用/外观**：先填 `structure_schema`/`appearance_schema`，写 `figure_plan.yaml` 排序入文图（含 relevance/quality/relates_to）。

### 线稿规划（必做，不问用户）
填表后先规划再出图。已有合格线稿则入文；否则图生图/文生图。
- **外观线稿**：实拍+线稿都入 md 与 Word；CAD 不当线稿入文。
- **实用结构线稿**：件号对齐 parts；推荐 overlay（大模型定位锚点→SVG 精确叠标）→ 叠标后读图核对（最多2轮，禁止自创件号）。

### Step 5 · 查新
优先国知局（epub.cnipa.gov.cn）`cnipa_epub_search.py --type`（与案件类型一致）；abstract 必用；异常或无果降级 WebSearch。著录写入第一章。

### Step 6 · 摘要预览
可跳过；此处可类型反问。

### Step 7 · 成文（用对应类型模板）
⛔ 禁止用发明模板写实用/外观。
- **发明**：用 mermaid 框图；含公式先写 `formula_plan`（范式∈references/formulas），可算数值例，禁装饰音。
- **实用/外观**：按 figure_plan 嵌结构图或视图；外观 md+docx 须同时嵌实拍与线稿。

详见对应 `templates/invention-template.md` / `utility-model-template.md` / `design-template.md`。

### Step 8 · 内部自检
逻辑与公式自检（不写入正文，禁止正文出现「自检清单」章节）。见 `templates/disclosure-checklist.md`。

### 交付末尾
若 CAD 扫描为 ask_enable_step_parse，落盘后再反问是否开启 STEP 解析；hint_export_step 则提示导出。未得「是」禁止装依赖。

## 三、迭代模式（已有交底补材料/纠错）

- **补材料/扩展**：iteration_context → merger → 新时间戳稿（实用/外观改图或主题须同步 figure_plan）
- **纠错**：iteration_context → correction_handler → 新时间戳稿

## 四、交付命名
`{案件名}_{YYYYMMDDHHmmss}.md` 与同名 `.docx`。

## 五、与模式 D 的衔接
撰写产出的 .docx 可直接喂入模式 D 做撰写质量审查；D 的批注反馈回本模式迭代修订，形成撰写→审查→修订闭环（见 `workflow-chain.md`）。
