# Agent_siwei_choose
先修，再选——DeepSeek vs 千问的证明修复实验

**日期**：2026-12-27  
**主题**：当 LLM judge 不可靠、从零生成 p 可能接近 0 时，将问题从“从 K 个里选”转为“从 partial proof 修到完整”；比较 `deepseek-v4-pro` 与 `qwen4-max`，并检验 cross-critique 是否有增益。  
**范围**：本包是 **proof repair 小样本 pilot**（8 道 QEDBench hard-partial proof）的完整成果包；**只用 DeepSeek 与千问**；前一轮 DVC/judge 校准只在“想法起源”中作为背景叙述，不再展开。

---

## 1. 先看什么（按顺序）

1. **文章（阅读版）**：`article/先修再选_DeepSeek_vs_Qwen_证明修复_论坛文章.docx`（8 页；含图表；Word 打开）  
   同内容 Markdown：`article/先修再选_DeepSeek_vs_Qwen_证明修复_论坛文章.md`（可贴论坛/改格式）
2. **成果展示**：
   - `展示/成果展示.html`（浏览器打开，一页 dashboard；含图、表、链接）
   - `展示/成果展示.pptx`（6 页；可直接讲）
   - `展示/图1_方法流程.png`、`图2_修复前后_valid数.png`、`图3_逐题评分热力图.png`
3. **想法起源与实现方式**：`介绍/想法起源与实现方式.docx` / `.md`  
   —— 为什么从 mesh→DVC→judge 校准→repair；实验怎么实现；prompt/API/评估/失败试跑/局限。
4. **成果文件**：
   - `成果文件/数据/qedbench_repair8.jsonl`（8 题完整题目/证明/rubric/human score/comment）
   - `成果文件/结果/`（逐题表、评估 CSV、原始输出表、summary JSON）
   - `成果文件/原始输出/`（critic/direct/cross/eval 的原始 API JSON）
   - `成果文件/提示词全文.md`（critic / direct / cross / judge 四套 prompt 原文）
   - `成果文件/报告/repair_pilot_report.md`（详细报告）
   - `成果文件/脚本/`（实验、评估、分析、生成图表/文档的脚本）

---

## 2. 一句话结果

**“先修”有明显正信号；“先批评再修”没有增益，甚至可能有害。**

| 对象 | human pass≥0.9 | 原 judge valid | 修复后 judge valid | 均值分 |
|---|---:|---:|---:|---:|
| 原 proof（DeepSeek 评委） | 0/8 | 3/8 | — | 3.50 |
| 原 proof（Qwen 评委） | 0/8 | 3/8 | — | 4.625 |
| **Qwen direct（DeepSeek 评）** | — | — | **8/8** | **6.875** |
| Qwen cross（DeepSeek 评） | — | — | 7/8 | 5.750 |
| **DeepSeek direct（Qwen 评）** | — | — | **6/8** | 5.625 |
| DeepSeek cross（Qwen 评） | — | — | 6/8 | 5.625 |

- **正信号**：原 human pass 0/8、judge 3/8 valid；修复后 judge-rated 6/8–8/8。
- **负结果**：cross-critique 没有超过 direct；Qwen 8/8→7/8；DeepSeek 6/8→6/8；r7 从 7 valid→0 invalid（critique 把长题修坏）。
- **重要 caveat**：这是 **judge-rated**（LLM 互评），不是 human/形式验证；judge 偏松（原 human 0.5 的 r3 早被判 7 valid）；只有 8 题、2 个 domain、1 次运行；Qwen direct 8/8 **必须人工/形式抽检**。

---

## 3. 实验一览

- **数据**：QEDBench dev 中手工选 8 道 hard-partial：4×human 0.75 + 4×human 0.50；4 Abstract Algebra + 4 Algorithms；原 human pass 0/8，acceptable≥0.75 4/8。
- **模型**：`deepseek-v4-pro`、`qwen4-max`；**non-thinking**；temperature 0；max_tokens 8192；R0（无 gold、无 human comment）。
- **条件**：
  1. Direct repair：题目 + rubric + 原证明 → 完整证明。
  2. Cross-critique repair：另一模型先给 2–5 条缺陷（定位/原句/问题/修复方向）→ 再修完整证明。
- **评估**：cross-eval；Qwen 修复由 DeepSeek 评，DeepSeek 修复由 Qwen 评；原 proof 也由同评委打分；valid = score≥6 且无 fatal。
- **调用**：8 题 × (2 critics + 2 direct + 2 cross repair) = 48；+32 cross-eval；+16 original eval = **96 次有效调用**（DeepSeek 48、Qwen 48）。
- **成本**：DeepSeek 28.38→24.34 元（约 4 元，含失败 thinking 试跑约 2 元；有效实验约 1.85 元）；Qwen 20 元预算未精确查余额；总耗时约 20 分钟（8 并发）。**只用 DeepSeek 与千问；没有使用本地大模型做本轮生成。**
- **失败/修正**：thinking 模式多次耗尽 8192 输出预算、content 为空；及时终止后统一 non-thinking 重跑。详见 `介绍/想法起源与实现方式.md` 与 `成果文件/报告/repair_pilot_report.md`。

---

## 4. 局限（先读）

1. **只有 8 题、2 个 domain、1 次运行**；手选题；没有统计检验；不能外推。
2. **没有修复后的 human expert 标注**；judge-rated 不等于真实 pass；Qwen direct 8/8 需要抽检。
3. **cross-eval 非双盲**；同家族/评审关系；judge 偏松；r3 原 human 0.5 被判 7 valid。
4. **non-thinking**；为成本/避免空输出统一关闭；thinking 下可能不同。
5. **没有形式化验证**（无 Lean/Coq）；绝对正确性仍未知。
6. 本包仅聚焦当前 repair pilot；前一轮 DVC/judge 结果只作为“为什么转向修”的背景，未打包全部历史数据。

---

## 5. 文件树

```text
成果包_先修再选_2026-12-27/
├─ README.md                          ← 本文件
├─ article/
│  ├─ 先修再选_DeepSeek_vs_Qwen_证明修复_论坛文章.docx   ← 文章（主交付）
│  ├─ 先修再选_DeepSeek_vs_Qwen_证明修复_论坛文章.md     ← 可贴论坛的 Markdown
│  └─ 先修再选_DeepSeek_vs_Qwen_证明修复_论坛文章.pdf    ← 预览版（8 页）
├─ 展示/
│  ├─ 成果展示.html                   ← 浏览器 dashboard
│  ├─ 成果展示.pptx                   ← 6 页展示
│  ├─ 图1_方法流程.png
│  ├─ 图2_修复前后_valid数.png
│  └─ 图3_逐题评分热力图.png
├─ 介绍/
│  ├─ 想法起源与实现方式.docx
│  ├─ 想法起源与实现方式.md
│  └─ 想法起源与实现方式.pdf
├─ 复现说明.md
└─ 成果文件/
   ├─ 提示词全文.md
   ├─ 数据/qedbench_repair8.jsonl
   ├─ 结果/
   │  ├─ repair_pilot_eval.csv
   │  ├─ repair_pilot_original_eval.csv
   │  ├─ repair_pilot_outputs.csv
   │  ├─ repair_pilot_per_task.csv
   │  └─ repair_pilot_summary.json
   ├─ 原始输出/                       ← 48 个生成/审计 JSON + 32 个 eval JSON + critiques.json
   ├─ 报告/repair_pilot_report.md
   └─ 脚本/                           ← 实验/评估/分析/图表/文档生成脚本
```

---

## 6. 复现/重生成（简述）

详见 `复现说明.md`。核心：

- 环境：Python 3.12+；python-docx、python-pptx、Pillow、requests/urllib（见脚本）。
- API key：脚本从原运行环境 `D:\siwei\.secrets\{deepseek,qwen}_api_key.txt` 读取；**本包不包含 key**。复现时请改 `RUN`/key 路径或换环境变量。
- 重生成图表：`python 成果文件/脚本/build_release_assets.py`
- 重生成 DOCX/PPTX：`python 成果文件/脚本/build_docs.py`
- 重跑实验：`python 成果文件/脚本/repair_experiment.py --workers 8`（会调用 API，需预算；先读报告/复现说明）

---

## 7. 重要声明

- 这是一次 **小样本经验记录 / pilot**，不是同行评审论文，也不是证明正确性的 ground truth。
- **没有把 LLM judge 当 gold**；文章/展示中所有“valid/pass”均标注 **judge-rated**。
- 本包不含 API key、账号凭据或用户私密信息；`成果文件/原始输出` 仅含 QEDBench 公开题目/证明与模型输出。
- QEDBench 数据引用：请遵循其原仓库/论文的许可与引用要求。
