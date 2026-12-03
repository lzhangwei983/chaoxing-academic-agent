# Chaoxing Academic Agent · 超星学习通 AI Agent 闭环工作流

<div align="center">

![License](https://img.shields.io/badge/License-MIT-green)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18.0.0-success)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Agent Native](https://img.shields.io/badge/Agent--Native-Prompt--First-009688)

**English** | [简体中文](#简体中文) | [AI Agent Quick Index (`llms.txt`)](llms.txt) | [Agent Prompt Template (`AGENT_PROMPT_TEMPLATE.md`)](AGENT_PROMPT_TEMPLATE.md)

**State-aware browser automation workflow and structured ReportLab PDF generator for Chaoxing (超星学习通) DOM/UEditor quirks — engineered for AI Agents and academic web automation research.**

**基于 AI Agent 状态自感知的超星学习通（Chaoxing）DOM / UEditor 底层逆向工程、闭环自动化工作流与高排版精度学术 PDF 题库生成套件。**

</div>

---

## For AI Agents / 给 AI Agent 的快速索引

- **When to use / 适用场景**: Use this repository when researching or automating Chaoxing (`mooc1.chaoxing.com` / `mooc2/work/*`) web workflows where naive DOM clicking fails due to toggle-uncheck traps (`addChoice`), hidden Baidu UEditor iframes, or session `enc` initialization.
- **Agent Prompt & Workflow Entrypoints / 入口文件**:
  - Ready-to-use Agent System Prompt: [`AGENT_PROMPT_TEMPLATE.md`](AGENT_PROMPT_TEMPLATE.md)
  - Technical Architecture & DOM SOP: [`docs/README_AGENT_WORKFLOW.md`](docs/README_AGENT_WORKFLOW.md)
  - Node.js CLI (`@jackwener/opencli`, Node `>= 18`):
    - `npm run scan` (`scripts/scan_courses.js`) — inspect courses and pending assignments
    - `npm run scrape` (`scripts/scrape_official_answers.js`) — extract reviewed answers from `/work/view`
    - `npm run submit` (`scripts/auto_submitter_v2.js`) — state-aware form filler + UEditor injection
    - `npm run redo` (`scripts/batch_perfect_redo.js`) — batch redo workflow via `/work/phone/redo`
  - Python CLI (Python `>= 3.10`, `requirements.txt`):
    - `python scripts/academic_pdf_generator.py <answers.json> <output.pdf>` — formatted CJK study PDF via ReportLab
    - `python scripts/auto_presentation_builder.py` — presentation & report builder
  - Machine-readable summary: [`llms.txt`](llms.txt)
- **Safety & Integrity / 合规边界**: For academic web-automation research, DOM testing, and personal study review only. Must NOT be used for academic misconduct or bypassing institutional rules. Never commit `config.json` or session cookies.

---

## English

### Why Naive Automation Fails on Chaoxing

Naive browser scripts that blindly `.click()` options or set `textarea.value` frequently score 40–50% with unanswered blanks because of four frontend traps:
1. **Toggle-Uncheck Trap (`addChoice`)**: Clicking an already-checked radio/checkbox triggers `removeClass('check_answer')` and clears the underlying answer field when restoring drafts or redoing assignments.
2. **Multiple-Choice Class Difference**: Multiple-choice questions use `addMultipleChoice` and `.check_answer_dx`.
3. **True/False Dual Representation**: Judgment options use `data="true"` / `data="false"` (or `A` / `B` depending on template).
4. **Baidu UEditor Isolation**: Fill-in-the-blank textareas are hidden behind nested UEditor iframes; writing the textarea alone submits empty text unless `UE.getEditor(id).setContent()` and iframe body sync are invoked.

```mermaid
flowchart TD
    subgraph Naive [Naive Script: Blind Clicks]
        A1[Iterate options and click blindly] --> B1{Option already checked in draft?}
        B1 -- Yes --> C1[Triggers Chaoxing addChoice toggle]
        C1 --> D1[Clears check_answer & answer field]
        D1 --> E1[Submits blank => marked Unanswered]
    end

    subgraph StateAware [State-Aware Closed Loop]
        A2[Scan current DOM checked state] --> B2{Compare target vs DOM state}
        B2 -- Target & unchecked --> C2[Click to check]
        B2 -- Target & already checked --> D2[Skip and preserve]
        B2 -- Wrong option & checked --> E2[Click to uncheck]
        C2 & D2 & E2 --> F2[Sync hidden form + UEditor instance]
        F2 --> G2[Submit verified payload]
    end
```

### Quick Start

```bash
git clone https://github.com/lzhangwei983/chaoxing-academic-agent.git
cd chaoxing-academic-agent

npm install
pip install -r requirements.txt
cp config.example.json config.json
# Edit config.json with your target course/work IDs (never commit config.json)
```

Run via an AI Agent by pasting [`AGENT_PROMPT_TEMPLATE.md`](AGENT_PROMPT_TEMPLATE.md), or invoke the scripts directly:

```bash
npm run scan
npm run scrape
npm run redo
python scripts/academic_pdf_generator.py official_view_answers.json output_summary.pdf
```

### Repository Layout

```text
chaoxing-academic-agent/
├── README.md
├── llms.txt
├── AGENT_PROMPT_TEMPLATE.md          # Drop-in system prompt for AI Agents
├── config.example.json               # Sanitized course & assignment config template
├── package.json                      # npm scripts: scan / scrape / submit / redo
├── requirements.txt                  # Python dependencies (ReportLab, etc.)
├── docs/README_AGENT_WORKFLOW.md     # Deep-dive DOM & workflow guide
├── scripts/
│   ├── utils.js                      # Session entry (stucoursemiddle) & iframe helpers
│   ├── scan_courses.js               # Semester course & assignment scanner
│   ├── scrape_official_answers.js    # /work/view answer extractor
│   ├── auto_submitter_v2.js          # State-aware submitter + UEditor sync
│   ├── batch_perfect_redo.js         # Batch redo loop (/work/phone/redo)
│   ├── chaoxing_evaluator.js         # Evaluation form helper
│   ├── academic_pdf_generator.py     # CJK ReportLab study PDF generator
│   └── auto_presentation_builder.py  # Group presentation & report builder
└── templates/group_project_template.md
```

---

## 简体中文

### 核心特性与技术闭环

1. **状态感知填答引擎（Anti-Toggle Engine）**：精确读取单选、多选（`.check_answer_dx`）与判断题（`data="true"/"false"` 或 `A/B`）当前勾选态，严格执行“未选才勾、错选才消”，避免草稿恢复或重做时因触发原生 `addChoice` 反选导致清空丢分。
2. **UEditor 实例级跨层注入**：穿透 Baidu UEditor 嵌套 `iframe`，调用 `UE.getEditor(id).setContent()` 与富文本 `iframe body` 双向同步，根除填空题隐藏 `textarea` 未同步判零问题。
3. **标准答案萃取与重做闭环**：结合 `stucoursemiddle` 合法课程会话入口、`mooc2/work/view` 已批阅标答解析与 `/work/phone/redo` 授权流程，实现完整的复习巩固闭环。
4. **出版级中文学术 PDF 自动生成**：`scripts/academic_pdf_generator.py` 基于 ReportLab 加载跨平台中文字体，自动生成题型徽标、标答对齐与解析汇总 PDF。
5. **Agent 即插即用**：直接将 [`AGENT_PROMPT_TEMPLATE.md`](AGENT_PROMPT_TEMPLATE.md) 复制给支持浏览器控制的 AI Agent 即可接管执行。

### 快速开始

```bash
git clone https://github.com/lzhangwei983/chaoxing-academic-agent.git
cd chaoxing-academic-agent
npm install
pip install -r requirements.txt
cp config.example.json config.json
```

详细原理、接口地图与实战指南请参阅：[`docs/README_AGENT_WORKFLOW.md`](docs/README_AGENT_WORKFLOW.md)。

---

## 合规与免责声明 / Compliance & Disclaimer

1. **Academic & Research Purpose / 学术与研究用途**：Intended strictly for web automation research, DOM reverse-engineering study, and personal review material organization.
2. **No Academic Misconduct / 严禁用于学术不端**：Do NOT use for cheating, proxy exam completion, commercial reselling, or violating institutional academic integrity policies.
3. **Terms of Service & User Responsibility / 平台条款与责任自负**：Automated access may violate platform ToS and carries account risk. Users must hold authorized access and bear full responsibility for all usage.

---

## Related Open-Source Projects · 作者开源工具矩阵

| Project | Role | Stack |
|---|---|---|
| [session-handoff](https://github.com/lzhangwei983/session-handoff) | Cross-agent session handoff skill & bounded transcript extractor | Python (stdlib) |
| [BatHub](https://github.com/lzhangwei983/BatHub) | Zero-config Windows batch launcher & live dual-stack port monitor | Rust + WebView2 |
| [ai-usage-hub](https://github.com/lzhangwei983/ai-usage-hub) | Local-first multi-tool AI token, credit & cost dashboard | Python + FastAPI |
| [wechat-filehelper-silent](https://github.com/lzhangwei983/wechat-filehelper-silent) | PC WeChat 4.x background delivery & read-only DB history tool | Python + Win32/UIA |
| [chaoxing-academic-agent](https://github.com/lzhangwei983/chaoxing-academic-agent) | State-aware Chaoxing academic workflow & PDF generator | JS + Python |
| [douyin-blogger-db](https://github.com/lzhangwei983/douyin-blogger-db) | Personal local Douyin video metadata & Whisper transcript archiver | Python + SQLite |

## License

[MIT](LICENSE)
