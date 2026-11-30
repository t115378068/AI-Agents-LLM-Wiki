# 證據卡 04：AI Agent 的核心組件 / Evidence Card 04

- **主張 (Claim)**：
  AI Agent 的架構由四大支柱組成：提供推理決策的「模型大腦 (Model)」、規範行為人設的「指令手冊 (Instructions / Persona)」、連接外部世界的「行動感官 (Tools)」，以及串聯上下文與過往經驗的「記憶系統 (Memory)」。
- **來源 ID (Source ID)**：
  [S01] OpenAI (2025), [S02] Anthropic (2024), [S04] Google Cloud (2026)
- **原始文件頁碼或章節 (Original Page/Section)**：
  - [S01] `Agent design foundations` (p. 7)
  - [S02] `Building block: The augmented LLM` (p. 3–4)
  - [S04] `How do AI agents work? (Persona, Memory, Tools, Model)` (p. 4–5)
- **對應 Wiki 文章 (Corresponding Wiki Article)**：
  [wiki/02-core-components-and-architecture.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/02-core-components-and-architecture.md), [wiki/04-tools-and-agent-computer-interface.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/04-tools-and-agent-computer-interface.md)
- **初學者解釋 (Beginner-Friendly Explanation)**：
  把 Agent 當成一位專業特助：
  - **Model（大腦）**：高智商的推理神經中樞。
  - **Instructions / Persona（守則）**：公司的員工手冊與崗位角色設定。
  - **Tools（雙手與感官）**：電腦、資料庫查詢帳號、傳送簡訊的電話系統。
  - **Memory（記憶）**：隨身便條貼（短期）、公司歷史專案檔案（長期與情節）。
- **適用限制 (Applicability & Limitations)**：
  工具若定義不清或功能過度重疊會導致「工具過載（Tool Overload）」；記憶過度膨脹亦會干擾模型對核心指令的注意力。
