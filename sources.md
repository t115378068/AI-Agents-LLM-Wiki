# 主題檢索來源與覆蓋率報告 / Topic Sources & Coverage Report

> **主題**：AI Agents 入門（面向完全沒有 AI 背景的初學者）  
> **關卡**：Graph 流程第 1 關（Wiki 檢索與覆蓋率檢查）  
> **知識庫基準**：僅使用 `wiki/` 目錄中已驗證之 S01–S05 內容，無外部未驗證擴充。  
> **建立日期**：2026-11-23

---

## 1. 檢索來源清單 (Retrieved Sources from Wiki)

| 來源 ID | 標題 (Title) | 機構 / 作者 | 來源類型 | 核心頁碼 / 章節 | 對應之主要 Wiki 文章 | 支援簡報核心概念 |
|---|---|---|---|---|---|---|
| **S01** | A practical guide to building agents | OpenAI (2025) | 官方技術白皮書 | p. 4–32 | `wiki/01`, `02`, `03`, `04`, `05`, `06` | 定義、三大組件、運作迴圈、Manager/交棒模式、七大防護欄、人工介入、客服案例 |
| **S02** | Building effective agents | Anthropic (2024-12-19) | 官方研究報告 | p. 1–15 | `wiki/01`, `02`, `03`, `04`, `05`, `06` | Workflows vs Agents 區隔、擴增 LLM、五大工作流模式、ACI 防呆工具設計、複合性錯誤、沙盒環境 |
| **S03** | ReAct: Synergizing Reasoning and Acting in Language Models | Yao et al. / Princeton & Google Brain (ICLR 2023) | 頂級會議論文 | p. 1–15, 22 | `wiki/01`, `02`, `03`, `05`, `06` | ReAct (Reason + Act + Observe) 認知迴圈、語言行動空間擴增、CoT 幻覺分析 (56% vs 0%)、WebShop/ALFWorld 實證、Thought Editing |
| **S04** | What are AI agents? Definition, examples, and types | Google Cloud (2026) | 官方技術專題 | p. 1–12 | `wiki/01`, `02`, `03`, `05`, `06` | 多模態基礎、Agent vs Assistant vs Bot 三方辨析、四層記憶架構、企業六大應用、四大倫理局限、A2A 協定 |
| **S05** | Introduction to developing AI agents | Microsoft Learn (2026) | 官方培訓大綱 | p. 1–2 | `wiki/01`, `04`, `06` | 零先備知識門檻、初學者/App Maker 定位、AI 賦能轉型、Copilot Studio 低代碼建置、365 Copilot 工作區整合 |

---

## 2. 需求主題覆蓋率核對矩陣 (Requirement Coverage Matrix)

依據 `requirements.md` 與 `AGENTS.md` 規範之教學要點，逐項對照 Wiki 現有證據：

| 需求教學主題 | 涵蓋狀態 | 支撐來源 ID 與章節頁碼 | 對應 Wiki 檔案 | 覆蓋結果判定與證據摘要 |
|---|---|---|---|---|
| **1. 基礎定義 (Definition)** | 完整覆蓋 | [S01] p. 4<br>[S02] p. 2<br>[S04] p. 1<br>[S05] p. 1 | `wiki/01-agent-definition-and-differences.md` | **PASS**：系統獨立代表使用者達成目標；Workflows vs Agents 區隔；多模態基礎；零門檻轉型。 |
| **2. 與 ChatGPT 差異 (vs ChatGPT)** | 完整覆蓋 | [S01] p. 4<br>[S02] p. 2<br>[S04] p. 3–4 | `wiki/01-agent-definition-and-differences.md` | **PASS**：單輪對答 vs 自主流程控制；靜態記憶 vs 即時環境工具行動；Bot vs Assistant vs Agent 光譜。 |
| **3. 核心組件 (Core Components)** | 完整覆蓋 | [S01] p. 7–9<br>[S02] p. 3–4<br>[S04] p. 4–5<br>[S05] p. 1 | `wiki/02-core-components-and-architecture.md`<br>`wiki/04-tools-and-agent-computer-interface.md` | **PASS**：Model（大腦）、Instructions（工作守則/人設）、Tools（手腳/API）、Memory（短期/長期/情節/共識）。 |
| **4. 運作流程 (Workflow / Loop)** | 完整覆蓋 | [S01] p. 14–15<br>[S02] p. 9–10<br>[S03] p. 1–6<br>[S04] p. 2 | `wiki/02-core-components-and-architecture.md`<br>`wiki/03-orchestration-and-workflow-patterns.md` | **PASS**：Thought $\rightarrow$ Action $\rightarrow$ Observation 循環；語言行動空間擴增；終止條件（Exit Conditions）。 |
| **5. 生活化案例 (Real-Life Cases)** | 完整覆蓋 | [S01] p. 4, 21–23<br>[S03] p. 4, 7–8, 22<br>[S06] Wiki 06 | `wiki/06-use-cases-and-adoption-criteria.md` | **PASS**：AI 旅遊特助（訂票比價訂房示意）、AI 研究學習助手（多跳檢索事實驗證）、WebShop/ALFWorld 真實實驗。 |
| **6. 常見工具與應用 (Tools & Apps)** | 完整覆蓋 | [S01] p. 9, 21–23<br>[S04] p. 8–9<br>[S05] p. 1 | `wiki/04-tools-and-agent-computer-interface.md`<br>`wiki/06-use-cases-and-adoption-criteria.md` | **PASS**：資料型/行動型/編排型工具；企業級六大類別（顧客/員工/創意/數據/程式/資安）；Copilot Studio。 |
| **7. 主要優點 (Key Advantages)** | 完整覆蓋 | [S01] p. 5–6<br>[S02] p. 12–13<br>[S03] p. 6–8<br>[S04] p. 6 | `wiki/06-use-cases-and-adoption-criteria.md`<br>`wiki/03-orchestration-and-workflow-patterns.md` | **PASS**：能處理例外與細膩決策、解讀非結構化資料、透過外接檢索消除幻覺 (ReAct)、自動化跨工具作業。 |
| **8. 限制與風險 (Limits & Risks)** | 完整覆蓋 | [S01] p. 24, 31<br>[S02] p. 2, 10<br>[S03] p. 6<br>[S04] p. 7 | `wiki/05-safety-guardrails-and-human-oversight.md`<br>`wiki/03-orchestration-and-workflow-patterns.md` | **PASS**：複合性錯誤、死循環、延遲與成本上升、缺乏深度同理心、高道德法律決策限制、不可預測物理環境。 |
| **9. 安全與有效使用 (Safe Usage / Oversight)** | 完整覆蓋 | [S01] p. 24–31<br>[S02] p. 10–13<br>[S03] p. 14–15<br>[S04] p. 7 | `wiki/05-safety-guardrails-and-human-oversight.md` | **PASS**：多層防禦（七大防護欄）、樂觀執行與絆網、人工介入門檻（重試超限/高風險行動）、推論動態校正。 |

---

## 3. 覆蓋率綜合檢查結論 (Conclusion of Gate 1)

- **來源總數**：5 篇已驗證文獻（S01, S02, S03, S04, S05），符合最低 5 篇規範。
- **主題覆蓋度**：9 大教學核心主題達成 **100% 覆蓋**，每一主題皆具備至少 2–4 篇權威文獻交叉印證。
- **阻礙與缺失**：無重大主題缺失，無須退回文獻匯入關卡，**正式通過關卡 1**，准予進入關卡 2（證據卡製作）。
