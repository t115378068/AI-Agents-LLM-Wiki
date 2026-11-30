# 證據卡 05：AI Agent 的運作機制與 ReAct 認知迴圈 / Evidence Card 05

- **主張 (Claim)**：
  AI Agent 的運作本質為「思考 (Thought) $\rightarrow$ 行動 (Action) $\rightarrow$ 觀察 (Observation)」的循環迴圈（Agent Loop）。透過將語言思考納入行動空間（$\hat{\mathcal{A}} = \mathcal{A} \cup \mathcal{L}$），Agent 以推論引導工具操作，以環境觀察消弭模型內部幻覺，並在達成目標或觸發終止條件時退出。
- **來源 ID (Source ID)**：
  [S01] OpenAI (2025), [S02] Anthropic (2024), [S03] Yao et al. / ReAct (ICLR 2023)
- **原始文件頁碼或章節 (Original Page/Section)**：
  - [S01] `Single-agent systems (while loop & exit conditions)` (p. 14–15)
  - [S02] `Agents (Environment feedback loop)` (p. 9–10)
  - [S03] `1 Introduction` (p. 1–2), `2 ReAct: Synergizing Reasoning + Acting` (p. 3), `3.3 Results` (p. 5–6)
- **對應 Wiki 文章 (Corresponding Wiki Article)**：
  [wiki/02-core-components-and-architecture.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/02-core-components-and-architecture.md), [wiki/03-orchestration-and-workflow-patterns.md](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/wiki/03-orchestration-and-workflow-patterns.md)
- **初學者解釋 (Beginner-Friendly Explanation)**：
  Agent 解決問題不像傳統軟體一次跑到底，而是像人在廚房做菜：先看一眼食材並思考「我要先切洋蔥」（Thought），動手切洋蔥（Action），切完發現眼睛熏得流淚或少一根蔥（Observation），再根據當前情況思考下一步「先拿毛巾或改用紅蔥頭」（Thought）... 步步為營直到出菜。
- **適用限制 (Applicability & Limitations)**：
  必須強制設置最大輪次上限（Max Turns/Steps）與健全的退出條件；否則當外部環境反饋無效或遭遇死胡同時，Agent 容易陷入重複相同動作的死循環（Repetitive Loop）。
