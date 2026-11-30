# 證據卡 06：生活案例：AI 旅遊規劃助手（教學示意案例） / Evidence Card 06

- **主張 (Claim)**：
  AI Agent 能夠在具備模糊性的日常生活中，將高層次目標拆解為多步驟執行流程：自主調用即時交通與住宿 API、在預算限制下進行權衡比較，並在扣款或預訂關鍵節點觸發人工授權確認。
- **來源 ID (Source ID)**：
  [S01] OpenAI (2025), [S04] Google Cloud (2026), 參照 Wiki 06 綜合教學範例
- **原始文件頁碼或章節 (Original Page/Section)**：
  - [S01] `What is an agent? (booking reservation workflow)` (p. 4)
  - [S04] `What is an AI agent? (complete tasks on behalf of users)` (p. 1)
  - `wiki/06-use-cases-and-adoption-criteria.md` (第 3 節第 (1) 小節)
- **對應 Wiki 文章 (Corresponding Wiki Article)**：
  [wiki/06-use-cases-and-adoption-criteria.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/06-use-cases-and-adoption-criteria.md)
- **初學者解釋 (Beginner-Friendly Explanation)**：
  【注意：本情境為教學示意案例，用於展示工具串接與流程】  
  你只要對 Agent 說：「幫我規劃下週五去台南兩天一夜美食之旅，預算一萬元，交通要搭高鐵。」Agent 便會：
  1. 呼叫高鐵時刻查詢工具比對車次。
  2. 呼叫飯店訂房工具篩選評分高且符合預算之空房。
  3. 若熱門飯店滿房，自主觸發替代方案搜尋。
  4. 彙整總開銷，跳出視窗請你點擊確認後才刷卡結帳。
- **適用限制 (Applicability & Limitations)**：
  **本案例為教學情境示意**，非來源論文中封閉基準之實測數據；在真實世界落地時，強烈依賴第三方商用平台（高鐵、訂房網）所開放之 API 權限與付款安全憑證。
