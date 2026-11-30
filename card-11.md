# 證據卡 11：如何安全、有效地使用 AI Agents？ / Evidence Card 11

- **主張 (Claim)**：
  安全且負責任地駕馭 AI Agent，需要「多層次安全防護欄（Layered Guardrails）」、透明化思維歷程、在隔離沙盒中測試、並在「重試失敗超限」或「執行敏感不可逆之高風險行動（金錢交易、刪除）」時強制啟動人工介入（Human-in-the-Loop）與推論軌跡校正。
- **來源 ID (Source ID)**：
  [S01] OpenAI (2025), [S02] Anthropic (2024), [S03] Yao et al. / ReAct (ICLR 2023), [S04] Google Cloud (2026)
- **原始文件頁碼或章節 (Original Page/Section)**：
  - [S01] `Guardrails (Seven types)` (p. 24–27), `Plan for human intervention (Triggers)` (p. 31)
  - [S02] `Agents (Sandbox)` (p. 10), `Summary (Transparency)` (p. 11–12), `Coding agents (Human Review)` (p. 13)
  - [S03] `A.3 Human-in-the-loop behavior correction (Thought editing)` (p. 14–15)
  - [S04] `Challenges with using AI agents (High ethical stakes)` (p. 7)
- **對應 Wiki 文章 (Corresponding Wiki Article)**：
  [wiki/05-safety-guardrails-and-human-oversight.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/05-safety-guardrails-and-human-oversight.md)
- **初學者解釋 (Beginner-Friendly Explanation)**：
  把 Agent 當成聰明但需要監管的實習生：
  - **設安檢門（防護欄）**：進出都有檢查（過濾敏感個資、阻擋駭客詐騙提示詞）。
  - **透明攤開（Transparency）**：實習生要把他的思考筆記公開給你看，發現想法偏了隨時用紅筆改一句（Thought Editing）。
  - **重大決策主管雙簽（人工介入）**：只要牽涉花大錢、簽約或刪檔，必須等你親手按「同意」才能執行。
- **適用限制 (Applicability & Limitations)**：
  人工介入過於頻繁會降低自動化效率；防護欄過於嚴苛可能誤殺正常業務請求，需要在安全性與使用者體驗之間取得工程平衡。
