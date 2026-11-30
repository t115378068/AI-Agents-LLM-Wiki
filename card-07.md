# 證據卡 07：生活案例：AI 學習與研究助手（教學示意案例） / Evidence Card 07

- **主張 (Claim)**：
  在文獻研讀與多跳事實查核中，AI Agent 能模仿人類研究員的檢索思維，結合 ReAct 機制進行「搜尋 $\rightarrow$ 閱讀觀察 $\rightarrow$ 提取新線索 $\rightarrow$ 二次檢索」，有效解決傳統 LLM 憑空捏造論文與事實的幻覺問題。
- **來源 ID (Source ID)**：
  [S02] Anthropic (2024), [S03] Yao et al. / ReAct (ICLR 2023), 參照 Wiki 06 綜合教學範例
- **原始文件頁碼或章節 (Original Page/Section)**：
  - [S02] `Workflow: Evaluator-optimizer` (p. 8–9)
  - [S03] `3 Knowledge-Intensive Reasoning Tasks (HotpotQA/Fever & Wikipedia API)` (p. 4–6, 14)
  - `wiki/06-use-cases-and-adoption-criteria.md` (第 3 節第 (2) 小節)
- **對應 Wiki 文章 (Corresponding Wiki Article)**：
  [wiki/06-use-cases-and-adoption-criteria.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/06-use-cases-and-adoption-criteria.md), [wiki/03-orchestration-and-workflow-patterns.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/03-orchestration-and-workflow-patterns.md)
- **初學者解釋 (Beginner-Friendly Explanation)**：
  【注意：本情境為教學示意案例，底層基於 ReAct 在 HotpotQA 之多跳檢索實測原理】  
  想像你需要研究一個複雜的歷史或科技問題。一般 AI 可能會硬擠出看似煞有介事的答案（實為幻覺）；而 AI 研究助手會：
  1. 思考：「要證明這個論點，我需要先查文獻 A。」（Thought）
  2. 呼叫文獻資料庫 API 檢索（Action）。
  3. 發現文章中提到另一個關鍵人物 B（Observation）。
  4. 再次思考：「那我必須進一步檢索 B 的研究成果。」（Thought $\rightarrow$ Action）
  5. 最後將所有結論逐條附上來源章節標註。
- **適用限制 (Applicability & Limitations)**：
  **本情境為基於 HotpotQA 多跳檢索原理之教學示意**；若外部資料庫缺少資訊或檢索詞過於冷門，Agent 推論可能受到干擾或判定資訊不足（NOT ENOUGH INFO）。
