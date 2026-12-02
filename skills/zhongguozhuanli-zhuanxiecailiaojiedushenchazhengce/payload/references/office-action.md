# 模式 E · 审查答复辅助（案例 RAG）

> 把历史通知书与答复脱敏入库、打标签+向量检索，对新通知书起草意见陈述草稿。默认关闭，须显式触发；产出为草稿，须人审后递交。

## 一、何时用
审查意见、意见陈述、OA、补正通知书、案例入库。`/审查答复`。

## 二、工作流

1. **Read** 总则与录入：guardrails → intake。
2. **首次/改向量**：对话问清（可跳过/预设/自定义 URL+模型+Key）→ `config.py set --preset … --api-key …`（默认 selftest）→ 需重建则人确认后 `rebuild_vectors.py --confirm`。
3. **入库**：`ingest_case.py`（支持 --pdf）；笔记进 `oa/cases/history/`（或 pending/drafts）；自动刷新索引/Canvas/Bases；无向量时仍写笔记+元数据。**先脱敏再入库**。
4. **答复**：`search_cases.py --pdf …`（标签优先过滤；向量可用则 Top-K，失败/超时回退标签，展示 retrieval_mode + diff）→ 策略勾选 → 草稿 → **人审**。
5. **仅刷新库**：`refresh_vault.py`。

## 三、向量模型（可选）
- 可 `skip-vector`，中途再 enable + 重建。
- 推荐：智谱 `embedding-3`；亦支持 DashScope / MiniMax / 本地 / OpenAI。
- 向量超时则回退标签检索；标签检索始终可用。

## 四、依赖
`pip install -r tools/oa/requirements-oa.txt`。与主依赖独立。

## 五、配置与数据落盘
默认在操作系统文档目录：`{Documents}/patent-suite-cn/oa/`（`PATENT_OA_HOME` 可覆盖）。案例笔记模板见 `templates/oa-case-template.md`。

## 六、安全
案例先脱敏；向量外呼 embedding API 为可选项、须显式触发；配置用环境变量存 API Key（如 `ZHIPUAI_API_KEY`），不硬编码。草稿须人审后递交。
