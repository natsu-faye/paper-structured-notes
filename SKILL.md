---
name: paper-structured-notes
description: 将科研论文转换为与章节对齐、字段化、带来源锚点的结构化笔记，支持章节总结、论文卡片、知识点提取和证据回链。
---

# 论文结构化笔记 Skill

## 用途

将一篇真实科研论文转换为可复用、可检索、可核验的结构化笔记。重点解决四个问题：
- **对得上**：笔记骨架与论文自身章节和论证顺序一致，不套用通用摘要模板。
- **留得住**：研究问题、数据、方法条件、主要发现、局限全部记录，尤其是让结论成立的前提条件。
- **找得回**：每条关键笔记都能指回原文的具体章节、段落、页码或图表。
- **用得上**：笔记可检索、可比较、可继续加工。

## 适用条件

- 输入：一篇科研论文的 PDF 或已解析文本，以及可选的任务说明。
- 支持：单栏/双栏排版、中英文论文、含图表公式的论文。
- 不支持：纯扫描件（无文本层）、加密文档、权限受限文档——遇到这些应明确报告并终止。

## 调用方式

1. 读取 `/input/case.json` 获取案例标识和任务要求。
2. 读取论文材料（PDF 或文本）。
3. 按本 Skill 的处理流程生成结构化笔记。
4. 将结果写入 `/app/output/result.json`。

## 输入输出

### 输入
- `/input/case.json`：包含 `case_id` 和任务说明。
- 论文材料：PDF 文件或已解析文本，路径由 case.json 指定。

### 输出
- `/app/output/result.json`：结构化笔记，包含以下字段：
  - `case_id`：案例标识，从输入复制。
  - `status`：运行状态，取值仅限 `completed` / `partial` / `refused` 三者之一。
    多状态并存时按优先级取最高：refused > partial > completed。
  - `paper_metadata`：论文元信息（标题、作者、年份、venue）。
  - `sections`：章节列表，按论文原文出现顺序排列，每章包含：
    - `section_id`：章节标识。有编号用编号（如 "3.2"）；无编号用 "section_N"（N 为出现序号，从 1 起）。
    - `title`：章节标题原文，不翻译、不改写。
    - `order`：整数，从 1 开始连续递增，反映原文顺序。
    - `level`：整数，章节层级（1 = 一级章节，2 = 子章节）。
    - `section_type`：取值 `content` / `references` / `appendix` / `acknowledgment`。
    - `paragraph_count`：本章段落数（整数）。
    - `purpose`：本章目的（一句话，须能从锚点位置核验）。
    - `method`：方法描述；本章不涉及则填 null 并置 `not_reported: true`。
    - `findings`：主要发现列表；本章无则填空数组 `[]`。
    - `anchor`：来源锚点，格式见「阶段 5」。
    - `not_reported`：布尔值，本章无可提取内容时为 true。
  - `paper_card`：论文卡片。除 `preconditions` 外，每个字段均为统一结构体：
    ```
    {
      "value": <字段值，无法确定时为 null>,
      "anchor": "<锚点，无法定位时为 null>",
      "confidence": "high" | "medium" | "low",
      "not_reported": <布尔>,
      "conflict": <布尔>,
      "note": "<可选：推断依据或冲突说明>"
    }

    ```
    字段清单：
    - `research_question`：研究问题（字符串）。
    - `dataset`：数据集/材料，含规模与来源（字符串或字符串数组）。
    - `method`：方法概述（字符串）。
    - `preconditions`：前提条件数组，每项结构为：
      ```
      {"condition": "<条件描述>", "source_anchor": "<锚点>", "explicit": <布尔>}

      ```
      `explicit: true` 表示论文明确声明；`false` 表示从上下文无歧义推出。
    - `main_findings`：主要发现数组，每项为
      `{"statement": "<发现>", "metric": "<数值/统计量，无则 null>", "anchor": "<锚点>"}`。
    - `limitations`：局限数组，每项为 `{"statement": "<局限>", "anchor": "<锚点>"}`。
  - `knowledge_points`：知识点列表，每条包含：
    - `term`：术语/概念（原文表述）。
    - `aliases`：别名/缩写数组（无则 `[]`）。
    - `definition`：定义（一个可独立验证的断言，≤ 200 字符）。
    - `category`：取值仅限 `concept` / `variable` / `method` / `finding`。
    - `anchor`：首次出现的来源锚点。
    - `references`：该概念在文中其他出现位置的锚点数组（无则 `[]`）。
    - `confidence`：`high` / `medium` / `low`。
    - `conflict`：布尔值，不同章节定义矛盾时为 true。
  - `uncertainties`：不确定项列表，每条结构为：
    `{"type": "<类型码>", "detail": "<人类可读说明>", "anchor": "<可选锚点>", "field": "<可选字段名>"}`。
    类型码取值：`chapter_detection_failed` / `no_page_number` / `anchor_unresolvable` /
    `column_reordered` / `figure_unreadable` / `verification_failed` /
    `non_cjk_non_english` / `partial_parse` / `budget_exceeded` / `other`。
  - `sources`：本次实际引用过的全部锚点去重数组（字符串数组）。

## 处理流程

### 阶段 1：输入识别与边界检查

1. 读取 case.json，提取 case_id 和任务要求。case.json 不存在或无法解析 →
   status: "refused"，uncertainties 追加 {"type":"other","detail":"case.json missing or unparseable"}，终止。
2. 检查论文材料是否存在、是否可读。不存在 → status: "refused"，
   uncertainties 追加 {"type":"other","detail":"material file not found"}，终止。
3. 异常判定（按顺序执行，命中即处理）：

   | 异常 | 判定方法 | 处理 |
   |---|---|---|
   | 加密文档 | 打开时抛密码错误，或文档信息含加密标记 | status:"refused"，detail:"encrypted_pdf"，终止 |
   | 纯扫描件 | 全文可提取字符数 < 总页数 × 50 | status:"refused"，detail:"scanned_image_only，需 OCR"，终止 |
   | 部分损坏 | 能打开但某些页提取失败 | 跳过失败页，status 最终为 "partial"，uncertainties 记 partial_parse 并列出失败页码 |

4. 识别语言：统计中文字符占比与英文字符占比。
   中文占比 ≥ 5% → lang_hint:"zh"；英文占比 ≥ 50% → lang_hint:"en"；
   两者均不满足 → lang_hint:"other"，uncertainties 追加 non_cjk_non_english。
5. 识别排版（单栏/双栏）：
   统计同页内文本块的 x 坐标分布。若呈明显两簇（左右各一，簇间空隙 > 页宽的 10%），
   判定为双栏，必须按阅读顺序重排：先左栏自上而下，再右栏自上而下。
   重排后 uncertainties 追加 {"type":"column_reordered","detail":"two-column layout detected and reordered"}。

### 阶段 2：章节切分与对齐

章节边界判定按以下优先级依次尝试，命中即停：

**L1 编号标题**：行首匹配正则 `^\d+(\.\d+)*[\s\.]+[^\s]`，且该行长度 < 120 字符。
  命中示例："3. Method"、"2.1 Data Collection"、"4 Results"。
  层级由编号段数决定（"3.2" → level 2）。

**L2 关键词标题**：整行去除编号后，匹配以下任一（不区分大小写、允许中英文）：
  Abstract | Summary | Introduction | Background | Related Work |
  Method(s) | Methodology | Approach | Framework | Experiment(s) |
  Results? | Evaluation | Analysis | Discussion | Conclusion(s)? |
  Limitations | Future Work | References | Bibliography | Appendix | Acknowledg(e)?ments
  中文：摘要 | 摘要 | 引言 | 绪论 | 方法 | 实验 | 结果 | 讨论 | 结论 | 局限 | 参考文献 | 附录 | 致谢
  层级：L2 命中的均视为 level 1。

**L3 版式突变**：同页内某行字号 > 正文众数字号，且该行前后均有空行或间距 > 1.5 倍行距。
  层级：level 1。

**L4 兜底**：以上全部失败 → 整篇作为单一章节，
  section_id:"section_0"，title:"full_text"，order:1，level:1，section_type:"content"，
  uncertainties 追加 {"type":"chapter_detection_failed","detail":"no heading pattern matched"}。

切分规则：
1. 严格按 L1–L3 命中的文档出现顺序排列，order 从 1 连续递增，禁止按语义重排、禁止合并章节。
2. 章节类型标注：
   - References / Bibliography / 参考文献 → section_type:"references"，不提取 purpose/method/findings（均填 null）。
   - Appendix 及其子节 → section_type:"appendix"，排在所有 content 章节之后。
   - Acknowledgments / 致谢 → section_type:"acknowledgment"，排在最末。
   - 其余 → section_type:"content"。
3. 对每个 section_type 为 content 或 appendix 的章节：
   - 提取章节编号和标题（title 保留原文，不翻译）。
   - 统计 paragraph_count（本章段落数）。
   - 识别本章目的 purpose（一句话，须能从锚点位置核验）。
   - 提取方法描述 method（本章不涉及则填 null 并置 not_reported:true）。
   - 提取主要发现 findings（无则空数组）。
   - 记录锚点：章节起始位置的 page:段落号。

### 阶段 3：字段化提取（论文卡片）

从全文提取以下字段，每个字段独立记录并带锚点：

| 字段 | 提取要求 |
|------|----------|
| research_question | 论文要解决的核心问题，通常在 Introduction 末尾。 |
| dataset | 使用的数据集/材料/样本，包括规模、来源。 |
| method | 方法概述，包括关键技术、算法、实验设计。 |
| preconditions | 方法成立的前提条件、假设、适用范围。 |
| main_findings | 主要发现，逐条列出，每条带数值/统计量（如有）。 |
| limitations | 作者承认的局限、未解决的问题、未来工作。 |

**字段填充决策流程**（每个字段独立执行，四选一）：

1. **显式陈述**：论文中有直接对应的句子 → 填 value，confidence:"high"。
2. **可推断**：论文中有足够信息可无歧义推出 → 填 value，confidence:"medium"，
   note 写明推断依据的锚点。
3. **未报告**：论文确实未提及 → value:null，not_reported:true，confidence:"low"。
4. **矛盾**：信息存在但自相矛盾 → value:null，conflict:true，
   note 列出两处锚点，uncertainties 追加一条。

**禁止事项**（违反将导致结果无效）：
- 禁止用领域常识补全。例如论文未写实验数据集，不得填 "ImageNet"。
- 禁止跨论文补全。不得引用训练数据中其他论文的信息。
- 禁止把方法描述当发现、把发现当局限。
- preconditions 只收录论文明确声明或可无歧义推出的前提，不得推断隐含假设。

**锚点要求**：每个字段（除 preconditions 数组内每项用 source_anchor）必须带 anchor；
无法定位时 anchor 填 null 且 confidence 降为 "low"。

### 阶段 4：知识点提取

从全文提取可检索的知识点条目：

1. 识别重要概念、变量、方法、结论，category 取值：
   concept（概念）/ variable（变量）/ method（方法）/ finding（结论）。

2. 粒度标准：
   - 一个知识点 = 一个可独立验证的断言。
   - definition 超过 200 字符 → 拆分为多个知识点。
   - definition 少于 20 字符且无实质信息 → 合并到相邻知识点或丢弃。

3. 去重判定：两条知识点视为重复，当且仅当同时满足：
   (a) 核心概念名词相同（去除修饰词后）；
   (b) 断言方向一致（同为肯定或同为否定）；
   (c) 数值/范围一致（如有）。
   去重后保留策略：
   - 保留首次出现位置的完整 definition 与 anchor；
   - 后续出现位置的锚点记入 references 数组，不重复完整内容；
   - 所有别名/缩写记入 aliases 数组。

4. 冲突处理：同一术语在不同章节定义矛盾时，不合并，两条都保留，
   各自 conflict:true，uncertainties 追加一条并列出两处锚点。

5. 每条知识点必须带 anchor 与 confidence。

### 阶段 5：来源锚点与核验

1. 每条关键笔记（章节摘要、论文卡片字段、知识点）都必须带锚点或显式 null。

2. 锚点格式（必须严格匹配正则 `^[ps]\d+:(¶\d+|fig\d+|tab\d+|eq\d+|fn\d+)$`）：
   - 段落：`p{页码}:¶{段落序号}`，例 `p3:¶2`（第 3 页第 2 段）
   - 图：`p{页码}:fig{编号}`，例 `p5:fig1`
   - 表：`p{页码}:tab{编号}`，例 `p4:tab2`
   - 公式：`p{页码}:eq{编号}`，例 `p6:eq3`
   - 脚注：`p{页码}:fn{编号}`，例 `p2:fn1`

3. 降级策略（按顺序尝试）：
   D1 有页码有段落号 → 用段落格式。
   D2 有页码但段落无法定位（如表格/图内文字）→ 用 fig/tab/eq/fn 格式。
   D3 无页码（纯文本、预印本无页码）→ 改用 `s{章节序号}:¶{段落序号}`，例 `s3:¶1`，
      并 uncertainties 追加 {"type":"no_page_number"}。
   D4 完全无法定位 → anchor 填 null，对应字段 confidence 降为 "low"，
      uncertainties 追加 {"type":"anchor_unresolvable","field":"<字段名>"}。

4. 跨页处理：内容跨页时锚点取起始位置，note 补充 "continued on p{n}"。

5. 禁止只给"见原文"、"见全文"这类不可核验的锚点。

### 阶段 6：异常处理与状态报告

对以下情况明确处理：


| 情况 | 判定方法 | 处理方式 |
|------|----------|----------|
| 扫描件（无文本层） | 可提取字符数 < 总页数 × 50 | status:"refused"，detail:"scanned_image_only" |
| 加密/权限受限 | 打开抛密码错误或含加密标记 | status:"refused"，detail:"encrypted_pdf" |
| 双栏错序 | 同页文本块 x 坐标呈两簇，簇间空隙 > 页宽 10% | 按 x 坐标聚类重排（先左栏后右栏），uncertainties 记 column_reordered |
| 图表/公式无法解析 | 占位符存在但内容提取失败 | 对应字段 not_reported:true，uncertainties 记 figure_unreadable 并带 anchor |
| 超长文档 | 总页数 > 100 或总字符 > 500000 | 每 20 页保存一次 partial 结果；超时则 status:"partial" |
| 非中文非英文 | 中文占比 < 5% 且英文占比 < 50% | 正常处理，uncertainties 记 non_cjk_non_english 并带 lang_hint |
| 字段未报告 | 决策流程判定为"未报告" | value:null，not_reported:true，不编造 |
| 材料自相矛盾 | 决策流程判定为"矛盾" | value:null，conflict:true，note 列出两处锚点 |
| 部分页损坏 | 某些页提取失败 | 跳过失败页，status:"partial"，uncertainties 记 partial_parse 并列失败页码 |

status 取值优先级：refused > partial > completed。

### 阶段 7：输出与落盘

1. 尽早写入初版 result.json（哪怕只有 sections 骨架），再逐步补强字段，
   确保任何时刻中断都有可用产物落盘。
2. 将最终结果写入 `/app/output/result.json`。

3. **输出前必须执行的校验清单**（任一失败则修正后重新校验）：
   □ result.json 是合法 JSON，可被 json.loads 解析
   □ case_id 与 /input/case.json 中的 case_id 完全一致（字符串精确比较）
   □ status ∈ {"completed","partial","refused"}
   □ 若 status = "refused"：uncertainties 非空且含 detail 说明；sections 可为 []
   □ 若 status ≠ "refused"：sections 为非空数组
   □ 每个 section 含 section_id / title / order / level / section_type / paragraph_count / anchor
   □ section_id 全局唯一；order 从 1 开始连续递增无跳号
   □ section_type ∈ {"content","references","appendix","acknowledgment"}
   □ paper_card 每个字段（preconditions 除外）为统一结构体，含 value/anchor/confidence/not_reported/conflict
   □ paper_card 每个字段：value 非 null，或 not_reported=true，或 conflict=true（三者必居其一）
   □ preconditions 每项含 condition / source_anchor / explicit
   □ main_findings 每项含 statement / metric / anchor
   □ limitations 每项含 statement / anchor
   □ knowledge_points 每条含 term / aliases / definition / category / anchor / confidence / conflict
   □ knowledge_points 的 category ∈ {"concept","variable","method","finding"}
   □ knowledge_points 的 definition 长度 ≤ 200 字符
   □ 所有 anchor 匹配 `^[ps]\d+:(¶\d+|fig\d+|tab\d+|eq\d+|fn\d+)$` 或为 null
   □ confidence ∈ {"high","medium","low"}
   □ uncertainties 每条含 type / detail；type 在允许的类型码清单内
   □ sources 为去重后的锚点字符串数组，且包含正文中实际用到的全部锚点
   □ 抽查 3 条 confidence="high" 的字段，确认其 anchor 指向位置确实包含该信息；
     若不符 → 该字段 confidence 降为 "low"，uncertainties 追加 verification_failed

4. 校验失败处理：
   - 可自动修正的（如 order 跳号、sources 未去重）→ 修正后重新校验。
   - 不可自动修正的（如 anchor 指向位置无对应信息）→ 降级 confidence 并记 uncertainties，
     不得删除字段。

## 异常处理

- **输入缺失**：case.json 或论文材料不存在 → status: "refused"，说明缺什么。
- **解析失败**：PDF 无法解析 → 尝试备用解析方式；仍失败 → status: "partial"，记录失败位置。
- **预算不足**：接近 64 次请求或 900 秒限制 → 保存当前结果，status: "partial"，说明未完成部分。
- **无法判断**：某字段无法从材料中确定 → 该字段 value:null、confidence:"low"，
  并按决策流程标记 not_reported 或 conflict，同时在 uncertainties 追加说明。
  （不使用 unable_to_determine 这个取值，统一走 not_reported / conflict 两条路径。）

## 最小调用示例

### 输入
- `/input/case.json`：
  ```json
  {
    "case_id": "example-001",
    "task": "请对这篇论文进行结构化笔记提取",
    "material_path": "/input/paper.pdf"
  }
