# 安全防護欄、風險管理與人工介入 / Guardrails, Risk Management, and Human Oversight

> **知識領域**：安全性、防護架構、倫理挑戰與人機協同 (Safety, Guardrails & Human Oversight)  
> **來源依據**：[S01] OpenAI (2025, p. 24–31), [S02] Anthropic (2024, p. 4, 10–13), [S03] Yao et al. / ReAct (ICLR 2023, p. 4, 14–15), [S04] Google Cloud (2026, p. 7)  
> **適用對象**：完全沒有 AI 背景的初學者 (Beginners with zero AI background)

---

## 1. 為什麼 AI Agent 需要嚴密的防護？ (Why Agents Need Guardrails)

當 AI 只是用文字陪我們聊天時，就算回答偶爾出錯，頂多是提供錯誤資訊；但當 AI Agent 擁有連上真實世界系統、查詢個人資料、甚至刷卡付費的**行動工具**時，一旦失控或被惡意引導，就可能帶來嚴重的隱私外洩或財務損失 [S01, p. 24; S02, p. 10]。

此外，自主 Agent 在多步驟運作中容易發生 **「複合性錯誤 (Compounding Errors)」** [S02, p. 10]——只要第一步推論偏差，後續每一個工具呼叫都可能錯上加錯。

因此，構建多層次的**安全防護欄（Guardrails）**與**人工介入機制（Human Intervention）**，是讓 AI Agent 安全可靠運行的根本基石。

---

## 2. OpenAI 的多層防禦架構 (OpenAI's Layered Defense Architecture) [S01, p. 24–27]

單一的安全檢查很難擋住所有風險。OpenAI 強調應該採用「多層次防禦機制 (Layered Defense Mechanism)」，將不同特性的過濾器串接在一起 [S01, p. 25]：

```
                    使用者輸入 / User Input
                              |
                              v
    +-------------------------------------------------------+
    | 1. 規則式防護 (Rules-Based)                           |
    |    - 字數長度限制 (Length Limit)                      |
    |    - 黑名單 (Blacklist)                               |
    |    - 正則表達式 (Regex / SQL Injection 阻擋)          |
    +-------------------------------------------------------+
                              | (通過)
                              v
    +-------------------------------------------------------+
    | 2. 內容審查 API (Moderation API)                     |
    |    - 仇恨言論、暴力、騷擾內容快速攔截                 |
    +-------------------------------------------------------+
                              | (通過)
                              v
    +-------------------------------------------------------+
    | 3. LLM 專用分類模型 (Specialized LLM Classifiers)     |
    |    - 越獄與提示詞注入防禦 (Safety Classifier)         |
    |    - 離題檢測 (Relevance Classifier)                  |
    |    - 幻覺與關聯性檢驗                                 |
    +-------------------------------------------------------+
                              | (安全放行 / is_safe = True)
                              v
                  執行 Agent 工具呼叫與工作流
```

### 七種關鍵防護機制 (Seven Critical Guardrails) [S01, p. 26–27]

1. **關聯性分類器 (Relevance Classifier)**：攔截不相關的離題請求（例如在銀行客服問：「帝國大廈有多高？」）。
2. **安全性分類器 (Safety Classifier)**：辨識「越獄（Jailbreaks）」與「提示詞注入（Prompt Injections）」攻擊（例如使用者企圖誘騙 Agent 說出內部系統指令）。
3. **個資過濾器 (PII Filter)**：審查模型輸出，防止身分證號、信用卡號、地址等個人可識別資訊（PII）意外洩漏。
4. **內容審查 (Moderation)**：偵測暴力、仇恨與不當內容。
5. **工具安全分級 (Tool Safeguards)**：根據「唯讀 vs 寫入」、「可逆性（Reversibility）」及「財務影響」，將工具劃分為低、中、高風險等級。高風險工具執行前必須觸發額外檢驗或暫停等待人類核准。
6. **規則型過濾 (Rules-based Protections)**：使用硬性規則阻擋已知威脅或惡意代碼注入。
7. **產出驗證 (Output Validation)**：在內容回傳給使用者前，檢查語氣是否符合品牌形象與政策規範。

### 樂觀執行與絆網機制 (Optimistic Execution with Tripwires) [S01, p. 28–31]
OpenAI 提出「樂觀執行（Optimistic Execution）」概念：為了降低延遲，主 Agent 可以先行啟動推論，同時安全防護欄在背景並行運作；一旦防護欄偵測到違規（例如使用者透露退訂退款風險、或觸發安全邊界），立刻觸發「絆網例外（Tripwire Exception）」，中斷原本流程並轉入特定應對程序。

---

## 3. 人工介入的新型態：推論軌跡校正 (Thought Editing in ReAct) [S03, p. 4, 14–15]

傳統的自動化程式如果出錯，只能停機並請工程師重寫代碼或重新訓練模型；但 ReAct 展現了一種全新的人機協作範式：**「推論軌跡動態校正（Human-in-the-loop Thought Editing）」** [S03, p. 14–15]。

### 運作原理 (How Thought Editing Works)
在 ReAct 的「思考 $\rightarrow$ 行動 $\rightarrow$ 觀察」軌跡中，人類可以即時監看 Agent 當前的內部思考（Thought）。如果發現 Agent 出現了幻覺或擬定了偏離目標的子計畫，人類**不需要修改神經網路參數，只需要像修改文件一樣直接編輯那一句「思考」**，Agent 就會立刻依據新思考調整後續的所有行動，大幅降低人機協同的校正成本 [S03, p. 14–15]！

---

## 4. 人工介入機制的關鍵門檻 (Triggers for Human Intervention) [S01, p. 31; S02, p. 11, 13]

OpenAI 與 Anthropic 指出兩大必須強制移交人類的情境 [S01, p. 31]：
1. **超過失敗閾值 (Exceeding Failure Thresholds)**：連續多次嘗試失敗、工具持續拋出異常、無法理解使用者意圖時，停止並轉接真人。
2. **高風險或不可逆行動 (High-Risk Actions)**：涉及退款撥款、撤銷帳號、公開發布代碼等重大決策時，必須獲得人類主管確認。

---

## 5. Google Cloud 提出的核心局限與倫理挑戰 (Challenges with Using AI Agents) [S04, p. 7]

除了技術層面的安全防護，Google Cloud 特別提醒開發者注意目前 AI Agent 難以跨越的四項本質挑戰 [S04, p. 7]：

1. **深度同理心與高情商任務 (Deep Empathy & Emotional Intelligence)**：
   - Agent 缺乏真正的人性共情能力，在面對心理諮商、社會救助、衝突斡旋等需要捕捉「話外之音」與細膩情緒的場景時容易失靈。
2. **高道德與法律責任場景 (High Ethical Stakes)**：
   - Agent 缺乏內在的道德羅盤（Moral Compass）。涉及司法審判、重大醫療診療決策或執法執勤等具備重大倫理爭議的情境，絕不能單靠資料驅動的 Agent 擅自決斷。
3. **不可預期的複雜物理環境 (Unpredictable Physical Environments)**：
   - 具身智能（Embodied AI）在面對如外科手術、高空建築施工或即時災難搜救時，微小的運動感知誤差可能造成無法挽回的災害。
4. **龐大的運算與基礎設施成本 (Resource-Intensive)**：
   - 多輪長上下文的 Agent 推論耗費龐大運算資源，中小企業導入時必須嚴格評估投資報酬率（ROI）。

---

## 6. 引用來源清單 (Citations & Sources)
- **[S01] OpenAI** (2025). *A practical guide to building agents*.  
  - 章節：`Guardrails` (p. 24–25), `Types of guardrails` (p. 26–27), `Building guardrails` (p. 27–30), `Plan for human intervention` (p. 31)  
  - 原始連結：https://platform.openai.com/docs
- **[S02] Anthropic** (2024-12-19). *Building effective agents*.  
  - 章節：`Agents (Compounding errors & Sandboxing)` (p. 10), `Summary (Transparency)` (p. 11–12), `Coding agents (Human Review)` (p. 13)  
  - 原始連結：https://www.anthropic.com/research/building-effective-agents
- **[S03] Shunyu Yao et al.** (ICLR 2023). *ReAct: Synergizing Reasoning and Acting in Language Models*.  
  - 章節：`2 ReAct: Synergizing Reasoning + Acting (Controllable)` (p. 4), `A.3 Human-in-the-loop Behavior Correction on ALFWorld` (p. 14–15)  
  - 原始連結：https://arxiv.org/abs/2210.03629
- **[S04] Google Cloud** (2026). *What are AI agents? Definition, examples, and types*.  
  - 章節：`Challenges with using AI agents (Empathy, Ethics, Physical, Resources)` (p. 7)  
  - 原始連結：https://cloud.google.com/discover/what-are-ai-agents
