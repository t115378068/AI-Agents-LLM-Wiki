# Wiki 索引 / Knowledge Index

> **當前狀態**：已完成第 3 批次匯入（Batch B03: S05 已驗證納入，累積達到 5 篇已驗證文獻門檻）。  
> **維護規範**：依據 `AGENTS.md` 規範，所有知識陳述皆需附帶來源 ID、作者/機構、年份、章節頁碼與原始連結。

---

## 1. 已匯入來源清單 (Registered Sources)

| 來源 ID | 標題 (Title) | 作者 / 機構 (Author / Org) | 年份 / 日期 | 來源類型 | 原始 URL / DOI | 核心章節 / 頁碼 | 存取日期 | 驗證狀態 |
|---|---|---|---|---|---|---|---|---|
| **S01** | A practical guide to building agents | OpenAI | 2025 (未提供具體月日) | 官方技術白皮書 / 指南 | https://platform.openai.com/docs | p. 4–32 (全書共 34 頁，主要涵蓋定義、模型選擇、工具、編排模式、安全防護) | 2026-11-23 | 已驗證完整可讀 (Verified) |
| **S02** | Building effective agents | Anthropic (Erik Schluntz, Barry Zhang / Engineering) | 2024-12-19 | 官方技術部落格 / 研究報告 | https://www.anthropic.com/research/building-effective-agents | p. 1–15 (全文共 15 頁，涵蓋 Agent vs Workflow、五大工作流模式、ACI 工具設計、案例與安全) | 2026-11-23 | 已驗證完整可讀 (Verified) |
| **S03** | ReAct: Synergizing Reasoning and Acting in Language Models | Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao (Princeton University & Google Brain) | 2023-03-10 (ICLR 2023) | 頂級學術會議論文 (Conference Paper) | https://arxiv.org/abs/2210.03629 | p. 1–15 (全文共 33 頁，核心涵蓋推論與行動協同、行動空間擴增、幻覺抑制、HotpotQA/ALFWorld/WebShop 評測、Thought Editing) | 2026-11-23 | 已驗證完整可讀 (Verified) |
| **S04** | What are AI agents? Definition, examples, and types | Google Cloud | 2026-04-02 (更新日期) | 官方技術文件 / 專題指南 | https://cloud.google.com/discover/what-are-ai-agents | p. 1–12 (全文共 12 頁，涵蓋 Agent vs Assistant vs Bot 三方辨析、四層記憶架構、企業級六大類別、倫理限制、A2A 協定) | 2026-11-23 | 已驗證完整可讀 (Verified) |
| **S05** | Introduction to developing AI agents | Microsoft Learn (註：原始檔名為 `05_IBM_AI_Agents.pdf`，內文實為微軟官方培訓課程大綱) | 2026 (時間戳記 11/23/26) | 官方技術培訓課程大綱 (Training Module Overview) | https://learn.microsoft.com/en-us/training/modules/introduction-develop-ai-agents/ | p. 1–2 (全文共 2 頁，涵蓋零先備知識門檻、初學者與 App Maker 定位、AI 賦能轉型、Copilot Studio 低代碼與工作區生態) | 2026-11-23 | 已驗證完整可讀 (Verified) |

---

## 2. Wiki 知識條目索引 (Knowledge Articles)

| 條目檔案 (File) | 中文標題 (Chinese Title) | 英文標題 (English Title) | 涵蓋核心概念 (Key Concepts) | 依據來源 (Sources) | 條目狀態 |
|---|---|---|---|---|---|
| [01-agent-definition-and-differences.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/01-agent-definition-and-differences.md) | 什麼是 AI Agent 與其核心差異 | What is an AI Agent and How It Differs from Simple Chatbots | Agent 定義、與一般聊天機器人/單輪 LLM 差異、Workflow vs Agent 架構劃分、Agent vs Assistant vs Bot 三方光譜辨析、零門檻 AI 轉型 | [S01] p. 4–6<br>[S02] p. 2, 9–10<br>[S03] p. 1–3<br>[S04] p. 1–4<br>[S05] p. 1–2 | 已擴充更新 (Updated) |
| [02-core-components-and-architecture.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/02-core-components-and-architecture.md) | AI Agent 核心組件與架構基石 | Core Components and Architectural Building Blocks | OpenAI 三大組件（模型、工具、指令）、Anthropic 擴增 LLM、Google 四層記憶架構（短期/長期/情節/共識）與角色人設 (Persona)、ReAct 語言行動空間擴增 ($\hat{\mathcal{A}} = \mathcal{A} \cup \mathcal{L}$)、執行迴圈與終止條件 | [S01] p. 7–8, 14–15<br>[S02] p. 3–4, 9–10<br>[S03] p. 2–3<br>[S04] p. 2, 4–5 | 完整維護 (Active) |
| [03-orchestration-and-workflow-patterns.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/03-orchestration-and-workflow-patterns.md) | 編排模式與工作流程 | Orchestration Patterns and Workflows | ReAct (Reason + Act + Observe) 認知迴圈、CoT 幻覺分析（56% vs 0% 人工標註數據）、Anthropic 五大工作流、OpenAI 管理者與交棒模式、Google 前端夥伴與後端程序分流、A2A 協定 | [S01] p. 13–23<br>[S02] p. 4–11<br>[S03] p. 1–6<br>[S04] p. 5–6, 8, 11 | 完整維護 (Active) |
| [04-tools-and-agent-computer-interface.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/04-tools-and-agent-computer-interface.md) | 工具使用與代理電腦介面 | Tool Use and Agent-Computer Interface (ACI) | 工具三大類型（資料、行動、編排）、Computer-Use 模型、Anthropic ACI 哲學（防呆設計、思考空間、減少格式負擔）、MCP 協定、微軟 Copilot Studio 低代碼建置者典範 | [S01] p. 9–12<br>[S02] p. 4, 13–14<br>[S05] p. 1–2 | 已擴充更新 (Updated) |
| [05-safety-guardrails-and-human-oversight.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/05-safety-guardrails-and-human-oversight.md) | 安全防護欄、風險管理與人工介入 | Guardrails, Risk Management, and Human Oversight | 複合性錯誤、OpenAI 多層防禦架構（七大安全防護欄）、樂觀執行與絆網機制、ReAct 人機協同思考校正 (Thought Editing)、Google 四大倫理挑戰（同理心、道德法律、物理環境、算力資源） | [S01] p. 24–31<br>[S02] p. 4, 10–13<br>[S03] p. 4, 14–15<br>[S04] p. 7 | 完整維護 (Active) |
| [06-use-cases-and-adoption-criteria.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/06-use-cases-and-adoption-criteria.md) | 應用案例與採用評估原則 | Use Cases, Applications, and When to Build | 何時不該用 Agent、Google 企業級六大類別、WebShop 118 萬件商品購物實測、ALFWorld 居家規劃、SWE-bench 程式開發、微軟 365 Copilot 辦公工作區整合 | [S01] p. 5–6, 18–23, 31–32<br>[S02] p. 2, 10–13<br>[S03] p. 7–8, 22<br>[S04] p. 8–9<br>[S05] p. 1–2 | 已擴充更新 (Updated) |
