# 證據卡 03：AI Agent 與一般 ChatGPT 及傳統 Bot 的差異 / Evidence Card 03

- **主張 (Claim)**：
  一般 ChatGPT 屬於被動、單輪對答的文字顧問，傳統 Bot 僅能依循硬寫規則按鍵；而 AI Agent 具備主動目標導向（Proactive & Goal-Oriented）、能自主調用外部工具改變環境狀態、並在出錯時具備自我糾錯與動態決策權限。
- **來源 ID (Source ID)**：
  [S01] OpenAI (2025), [S02] Anthropic (2024), [S04] Google Cloud (2026)
- **原始文件頁碼或章節 (Original Page/Section)**：
  - [S01] `What is an agent?` (p. 4)
  - [S02] `What are agents?` (p. 2)
  - [S04] `What is the difference between AI agents, AI assistants, and bots?` (p. 3–4)
- **對應 Wiki 文章 (Corresponding Wiki Article)**：
  [wiki/01-agent-definition-and-differences.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/01-agent-definition-and-differences.md)
- **初學者解釋 (Beginner-Friendly Explanation)**：
  - **傳統 Bot**：大樓自動販賣機，投幣按特定鍵才吐出飲料。
  - **ChatGPT / 助理**：旅遊諮詢顧問，你問他東京怎麼玩，他口頭回答你一大篇，但訂票訂房你得自己點。
  - **AI Agent**：專業私人秘書，全權委託後，他自己去連線購票、查房、比價，把確認單交給你。
- **適用限制 (Applicability & Limitations)**：
  Agent 的主動決策與多工具呼叫需要更多運算輪次，其回應延遲（Latency）與 Token 成本均明顯高於單次聊天問答。
