# 故障处理与容错（模式 D 为主）

## 一、已知错误与防护

| 错误 | 严重 | 影响 | 修复 |
|------|------|------|------|
| Agent输出空数组 | Critical | 审查维度缺失 | output_validator 升级为ERROR级，单次重试 |
| 零段落章节(摘要附图)检测失败 | Critical | 摘要附图批注100%失败 | 加载 header_sections 元数据按序号推断位置 |
| 图片子Agent空输出 | Major | 图片质量检查缺失 | Pillow预检（部分修复） |
| 去重不完整(context相同未去重) | Major | 冗余意见残留 | 新增 context 精确匹配(P0) |
| Pillow缺失无预警 | Minor | 图片元数据降级 | 环境健康检查 |

## 二、环境健康检查（提取前）
`check_environment_health()` 输出各依赖状态：
- Pillow缺失 → 图片元数据降级为文件大小+格式
- lxml/defusedxml缺失 → 提取完全失败必须终止
建议获取时间戳后立即检查，严重依赖问题提前终止。

## 三、故障处理表

| 故障 | 处理 |
|------|------|
| 终端DLL初始化失败(退出码-1073741510) | 立即停重试(最多3次)，记录状态，报告并提供手动恢复命令 |
| 脚本超时/无响应 | 检查输入完整性，新终端重试 |
| JSON解析失败 | 读取跳过JSON，修复语法(中文引号/未转义双引号/括号匹配)，重跑 |
| 批注大量跳过(成功率<80%) | 分析跳过原因(context verbatim/修订冲突/occurrence失效)，按优先级修复重试(最多2次) |
| 验证失败 | 排查replace日志，修复后重做4.6+4.7(最多5次) |
| 跳过重定位失败 | 检查skipped_reviews格式与章节识别，重试4.8(最多2次)；仍失败保留原跳过条目供用户手查 |

## 四、代码同步管理
多文件逻辑副本，修改时同步：
- `_find_section_boundaries()` / `_detect_section()` / `_get_para_text()` 在 review_adder 与 skip_relocator 中同步，保持版本标记一致。

## 五、模式 A 常见故障
- mermaid 渲染失败：stderr 出现 `MERMAID:` 前缀以退出码为准；无浏览器先降级 Markdown（mermaid 围栏保留），补齐浏览器后重跑。
- 公式 OMML 失败出现 `omml_text_fallback`：用户回「是」后才装 matplotlib 重跑 `--math-render`。

## 六、模式 E 故障
- 向量超时/失败：回退标签检索，展示 retrieval_mode，继续出草稿。
- PDF 抽取：优先 `pdf_text.py`（pymupdf），禁止让用户手贴文本。

## 七、Windows 终端
脚本设 stdout/stderr 为 UTF-8，子进程带 `PYTHONUTF8=1`。以退出码和机读前缀为准；stderr 有中文或 NativeCommandError 不等于失败。勿先 chcp 65001；勿用 2>&1 把 JSON 混进错误流。
