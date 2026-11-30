# 證據卡 10：AI Agents 的限制與風險 / Evidence Card 10

- **主張 (Claim)**：
  AI Agent 並非萬能，存在著固有的架構限制與風險：包括多步驟執行中的「複合性錯誤 (Compounding Errors)」、陷入無效重試的「死循環」、運算成本與延遲劇增、缺乏真正的人性同理心，且無法涉足高道德法律責任（如司法判決、重症醫療）及不可預期的物理環境。
- **來源 ID (Source ID)**：
  [S01] OpenAI (2025), [S02] Anthropic (2024), [S03] Yao et al. / ReAct (ICLR 2023), [S04] Google Cloud (2026)
- **原始文件頁碼或章節 (Original Page/Section)**：
  - [S01] `Guardrails` (p. 24), `Plan for human intervention` (p. 31)
  - [S02] `When (and when not) to use agents` (p. 2), `Agents (Compounding errors)` (p. 10)
  - [S03] `3.3 Results (Reasoning error & repetitive loops)` (p. 6)
  - [S04] `Challenges with using AI agents (Empathy, Ethics, Physical, Resources)` (p. 7)
- **對應 Wiki 文章 (Corresponding Wiki Article)**：
  [wiki/05-safety-guardrails-and-human-oversight.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/05-safety-guardrails-and-human-oversight.md)
- **初學者解釋 (Beginner-Friendly Explanation)**：
  - **雪崩效應**：如果第一步理解錯了，後面每呼叫一次工具就會錯得更離譜（複合性錯誤）。
  - **缺乏同理心與道德底線**：AI 沒有真正的情感與良知，不能讓它單獨做心理治療或生死攸關的法律醫療裁判。
  - **成本高昂**：跑一次多輪 Agent 消耗的算力可能是一般聊天的數十倍。
- **適用限制 (Applicability & Limitations)**：
  這些限制無法僅靠加大模型參數完全根治，必須仰賴外層的硬性防護機制與嚴格的人機界限。
