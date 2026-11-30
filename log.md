# 匯入與變更紀錄 / Ingestion and Change Log

> **維護規範**：每次匯入採小批次（1–2 篇），詳細記錄處理內容、雙語條目生成、核對結果、索引更新以及待解決問題。

---

## 批次紀錄：B03 (第三次 Ingest)

- **處理日期**：2026-11-23
- **批次編號**：B03
- **納入來源**：
  - **S05**：`raw/05_IBM_AI_Agents.pdf` (*Introduction to developing AI agents*, Microsoft Learn, 2026)
- **文獻查核與檔案備註**：
  - 磁碟檔案名為 `05_IBM_AI_Agents.pdf`，但實際內文由頁首/頁尾及內容確認為 **微軟官方培訓課程 (Microsoft Learn)** 之 2 頁大綱文件。
  - 遵循「不可編造資訊」之鐵律，於 Wiki 索引中如實登記真實機構（Microsoft Learn）與培訓模組標題，並加註檔名差異。
- **處理內容摘要**：
  - 提取初學者與無程式背景之關鍵認知：零先備知識門檻（Prerequisites: None）、目標受眾包含初學者 (Beginner) 與應用建置者 (App Maker)。
  - 提取低代碼/無代碼生態觀點：相對於 S01/S02 之 Python SDK 程式碼優先模式，微軟提出 **Microsoft Copilot Studio** 圖形化建置平台。
  - 提取辦公工作區整合案例：將 Agent 直接嵌入日常生產力工具（Microsoft 365 Copilot, Copilot Chat），展現推動組織「AI 賦能轉型 (AI-powered transformation)」之商業價值。
  - 補充更新 3 篇既有 Wiki 條目：
    - [wiki/01-agent-definition-and-differences.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/01-agent-definition-and-differences.md)：補充微軟零門檻定義與 AI 賦能轉型。
    - [wiki/04-tools-and-agent-computer-interface.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/04-tools-and-agent-computer-interface.md)：補充低代碼 Copilot Studio 建置者典範。
    - [wiki/06-use-cases-and-adoption-criteria.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/06-use-cases-and-adoption-criteria.md)：補充企業工作區（Microsoft 365 Copilot）落地案例。
  - 同步更新 [wiki/index.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/index.md)，登錄 S05，達成全庫累積 **5 篇已驗證文獻**。
- **查核結果 (Verification Result)**：
  - **原文忠實度**：嚴格忠於 S05 原文綱要，無憑空捏造未提供之數據。
  - **觀點差異保留**：並列「代碼優先 (Code-First)」與「低代碼應用建置 (Low-Code App Maker)」之建置典範差異。
  - **可溯源性**：所有引述均附帶 [S05] 與具體頁碼（p. 1–2）。
  - **門檻達成**：知識庫已達 5 篇已驗證來源（S01–S05），正式滿足 [AGENTS.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/AGENTS.md) 之最低來源門檻。
- **待解決問題 / 下一步注意事項 (Pending Issues & Next Steps)**：
  - 目前五篇文獻已全數完成小批次驗證與匯入，Wiki 知識條目共 6 篇。
  - 下一步將進入工作流節點 2（Wiki 檢索與整理 `topics/ai-agents-intro/sources.md`）與節點 3（證據卡製作），為後續大綱審定與簡報製作奠定可查證之事實基礎。

---

## 批次紀錄：B02 (第二次 Ingest)

- **處理日期**：2026-11-23
- **批次編號**：B02
- **納入來源**：
  1. **S03**：`raw/03_ReAct.pdf` (*ReAct: Synergizing Reasoning and Acting in Language Models*, Yao et al. / Princeton & Google Brain, ICLR 2023)
  2. **S04**：`raw/04_Google_AI_Agents.pdf` (*What are AI agents? Definition, examples, and types*, Google Cloud, 2026)
- **處理內容摘要**：
  - 提取 ReAct「推論＋行動」協同迴圈、$\hat{\mathcal{A}} = \mathcal{A} \cup \mathcal{L}$、HotpotQA 實驗數據（56% vs 0% 人工標註分析）、Thought Editing。
  - 提取 Google Cloud 3 級光譜（Bot vs Assistant vs Agent）、四層記憶（短期/長期/情節/共識）、企業六大應用類別、倫理局限與 A2A 協定。
  - 擴充 Wiki 條目 01, 02, 03, 05, 06。
- **查核結果**：PASS。
- **Git Commit**：`dace1f2b8931c4ea1403a28498f017407064a304`（訊息："second ingest"）。

---

## 批次紀錄：B01 (第一次 Ingest)

- **處理日期**：2026-11-23
- **批次編號**：B01
- **納入來源**：
  1. **S01**：`raw/01_OpenAI_Agents.pdf` (*A practical guide to building agents*, OpenAI, 2025)
  2. **S02**：`raw/02_Anthropic_Agents.pdf` (*Building effective agents*, Anthropic, 2024-12-19)
- **處理內容摘要**：建立 6 篇基礎雙語 Wiki 條目。
- **查核結果**：PASS。
- **Git Commit**：`72781df3d6ea2d95f9a1a814023b05c270b4a122`（訊息："first ingest"）。
