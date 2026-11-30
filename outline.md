# AI Agents 入門：12 頁教學簡報大綱 / 12-Slide Presentation Outline

> **課程主題**：AI Agents 入門（Introduction to AI Agents）  
> **目標受眾**：完全沒有 AI 背景的初學者 (Beginners with zero AI background)  
> **語言規範**：繁體中文為主，關鍵英文術語保留對照  
> **設計原則**：每頁專注於單一核心概念；每頁均對應已通過檢驗之實質證據卡；教學案例明確標註為示意，絕不冒充真實實驗。  
> **儲存位置**：`topics/ai-agents-intro/outline.md`

---

## 簡報大綱總覽與證據卡對應矩陣 (Outline & Evidence Matrix)

| 頁碼 | 簡報標題 (Slide Title) | 核心概念 (Core Concept) | 支撐證據卡 (Evidence Card) | 主要引用來源 (Sources) |
|:---:|---|---|:---:|---|
| **01** | AI Agents 入門：讓 AI 不只回答，還能協助完成任務 | AI 不再只是冰冷文字，而是具備行動力的數位特助；零先備門檻即可理解與應用。 | [Card 01](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-01.md) | [S01] p. 3–4, [S04] p. 1, [S05] p. 1 |
| **02** | 什麼是 AI Agent？ | Agent 是能夠代表使用者自主追求目標、獨立達成多步驟任務的智慧系統。 | [Card 02](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-02.md) | [S01] p. 4, [S02] p. 2, [S04] p. 1 |
| **03** | 一般問答模式與代理式工作流程的差異 | 單純問答模式（回答即結束）vs 代理式自主工作流（目標導向、流程控制與工具行動）。 | [Card 03](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-03.md) | [S01] p. 4, [S02] p. 2, [S04] p. 3–4 |
| **04** | AI Agent 的核心組件 | 三大基本基石：模型大腦 (Model)、指令手冊 (Instructions)、行動工具 (Tools)，並以多層記憶 (Memory) 作為進階延伸。 | [Card 04](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-04.md) | [S01] p. 7, [S02] p. 3–4, [S04] p. 4–5 |
| **05** | AI Agent 如何運作？ | 思考 $\rightarrow$ 行動 $\rightarrow$ 觀察的循環迴圈（ReAct 機制），以推論引導行動，以行動消除幻覺。 | [Card 05](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-05.md) | [S01] p. 14–15, [S02] p. 9–10, [S03] p. 1–6 |
| **06** | 生活案例：AI 旅遊規劃助手 | 【教學示意案例】展示 Agent 如何解讀模糊需求、多步驟調用票務與住宿工具，並落實預算權衡。 | [Card 06](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-06.md) | [S01] p. 4, [S04] p. 1, Wiki 06 |
| **07** | 生活案例：AI 學習與研究助手 | 【教學示意案例】展示基於 ReAct 多跳檢索原理，如何多輪查閱文獻、消除事實幻覺並追蹤出處。 | [Card 07](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-07.md) | [S02] p. 8–9, [S03] p. 4–6, 14, Wiki 06 |
| **08** | 常見 AI Agent 工具與生活化用途 | 工具三大分類（資料/行動/編排）與容易理解的生活化實例（自動查信排程、跨庫資料檢索、智慧工具交棒）。 | [Card 08](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-08.md) | [S01] p. 9, 21–23, [S04] p. 8–9, [S05] p. 1 |
| **09** | AI Agents 的主要優點 | 善於處理細膩非結構化資料、適應例外判斷、消除靜態資訊滯後與實現端到端流程自動化。 | [Card 09](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-09.md) | [S01] p. 5–6, [S02] p. 2, [S03] p. 6–8, [S04] p. 6 |
| **10** | AI Agents 的限制與風險 | 複合性錯誤連鎖反應、死循環陷阱、高昂運算開銷，以及缺乏深層人性共情與道德法律判斷力。 | [Card 10](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-10.md) | [S01] p. 24, 31, [S02] p. 2, 10, [S03] p. 6, [S04] p. 7 |
| **11** | 如何安全、有效地使用 AI Agents？ | 多層防禦防護欄、保持沙盒與透明度、重大高風險決策人工核准（HITL），以及動態推論校正。 | [Card 11](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-11.md) | [S01] p. 24–31, [S02] p. 10–13, [S03] p. 14–15, [S04] p. 7 |
| **12** | 重點回顧與參考資料 | 核心觀念總結、從簡單小處起步、人機協同之道，以及五大官方權威文獻索引。 | [Card 12](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-12.md) | 全體來源 S01–S05 整合 |

---

## 逐頁詳細規劃內容 (Slide-by-Slide Detailed Specifications)

### 第 1 頁：封面與導言 (Cover & Introduction)
- **簡報標題**：AI Agents 入門：開啟自主智慧新時代 (Introduction to AI Agents)
- **核心概念**：AI 不再只是「被動回答文字」的聊天工具，而是正在蛻變為能夠「自主執行任務」的數位特助；學習它完全零門檻。
- **主要版面要素**：
  - 副標題：零 AI 背景初學者的第一堂智慧代理指南
  - 核心導讀點：
    - 從文字生成走向任務自主達成（Task Accomplishment）。
    - 零先備知識要求（Prerequisites: None），每個人都能理解並駕馭。
    - 連接推理大腦與真實世界的橋樑。
- **對應證據卡**：[Card 01](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-01.md)（依據 S01 p. 3–4, S04 p. 1, S05 p. 1）

---

### 第 2 頁：定義剖析 (Definition)
- **簡報標題**：什麼是 AI Agent？ (What is an AI Agent?)
- **核心概念**：AI Agent 是能夠代表使用者自主追求目標、動態做決策並完成任務的軟體系統。
- **主要版面要素**：
  - 權威定義對照：
    - OpenAI 觀點：「代表您獨立完成任務的系統」[S01]。
    - Anthropic 觀點：「由模型自主動態掌控流程與工具選用」[S02]。
    - Google Cloud 觀點：「具備推理、規劃、記憶與自主適應力」[S04]。
  - 初學者比喻：傳統軟體像照本宣科的清單；Agent 像是一位懂得靈活變通的特助。
- **對應證據卡**：[Card 02](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-02.md)（依據 S01 p. 4, S02 p. 2, S04 p. 1）

---

### 第 3 頁：本質差異 (Comparison with Chatbots & Bots)
- **簡報標題**：AI Agent 與一般 ChatGPT 的差異 (How Agents Differ from Simple Chatbots)
- **核心概念**：能「說話給建議」不等於能「行動解決問題」；解析從 Bot 到 Assistant 再到 Agent 的演進光譜。
- **主要版面要素**：
  - 三方對照矩陣圖表：
    - **傳統 Bot**：被動觸發、硬寫規則、無決策力（如按鍵售票機）[S04]。
    - **ChatGPT / 助理**：被動對話、提供建議、決策全在人類（如旅遊諮詢員）[S04]。
    - **AI Agent**：主動目標導向、流程自主迴圈、調用工具採取實質行動（如私人秘書）[S01, S04]。
- **對應證據卡**：[Card 03](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-03.md)（依據 S01 p. 4, S02 p. 2, S04 p. 3–4）

---

### 第 4 頁：系統架構 (Core Components)
- **簡報標題**：AI Agent 的核心組件 (Core Components of AI Agents)
- **核心概念**：構成一個 Agent 需要四大支柱：模型大腦、指令人設、行動工具與多層記憶。
- **主要版面要素**：
  - 四大組件結構方塊：
    1. **模型 (Model)**：推理與決策的大腦（LLM）[S01, S04]。
    2. **指令與人設 (Instructions / Persona)**：崗位守則、語氣風格與行為邊界 [S01, S04]。
    3. **工具 (Tools)**：連接真實世界的感官與手腳（資料查詢、行動 API、MCP 開放協定）[S01, S02]。
    4. **記憶 (Memory)**：短期對話、長期資料、情節經驗與多代理共識記憶 [S04]。
- **對應證據卡**：[Card 04](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-04.md)（依據 S01 p. 7, S02 p. 3–4, S04 p. 4–5）

---

### 第 5 頁：運作機制 (Operational Workflow & ReAct)
- **簡報標題**：AI Agent 如何運作？ (How AI Agents Work: The ReAct Loop)
- **核心概念**：打破傳統直線執行，透過「思考 $\rightarrow$ 行動 $\rightarrow$ 觀察」循環迴圈實現自我調適。
- **主要版面要素**：
  - ReAct 循環動態流程圖：
    - **思考 (Thought)**：拆解目標、擬定下一步計畫（Reason to Act）[S03]。
    - **行動 (Action)**：調用外部工具獲取資訊或改變狀態 [S03]。
    - **觀察 (Observation)**：接收真實反饋，以環境事實徹底消弭內部幻覺（Act to Reason）[S03]。
  - 終止條件：達成目標、呼叫輸出工具、或達到安全上限退出 [S01, S03]。
- **對應證據卡**：[Card 05](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-05.md)（依據 S01 p. 14–15, S02 p. 9–10, S03 p. 1–6）

---

### 第 6 頁：生活案例 1 (Everyday Case: Travel Assistant)
- **簡報標題**：生活案例：AI 旅遊規劃助手 (Real-Life Case: AI Travel Assistant)
- **核心概念**：【教學示意案例】看 Agent 如何在預算內自主串接多個系統，完成跨平台旅遊預訂。
- **主要版面要素**：
  - 顯著標記：`[教學示意情境：說明工具調用與多步驟決策流程]`
  - 情境流程演繹：
    - 使用者指令：「幫我安排台南兩天一夜美食之旅，預算一萬元。」
    - 步驟 1：呼叫高鐵查詢工具 $\rightarrow$ 比對時刻與票價。
    - 步驟 2：呼叫飯店 API $\rightarrow$ 篩選評分高且未超標之空房。
    - 步驟 3：遇熱門房客滿 $\rightarrow$ 自主思考並觸發替代方案搜尋。
    - 步驟 4：彙整總表 $\rightarrow$ 彈出視窗請使用者點擊授權才完成刷卡扣款。
- **對應證據卡**：[Card 06](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-06.md)（依據 S01 p. 4, S04 p. 1, Wiki 06）

---

### 第 7 頁：生活案例 2 (Everyday Case: Research Assistant)
- **簡報標題**：生活案例：AI 學習與研究助手 (Real-Life Case: AI Study & Research Assistant)
- **核心概念**：【教學示意案例】看 Agent 如何透過多跳檢索層層查證，提供具備真實引註的研究報告。
- **主要版面要素**：
  - 顯著標記：`[教學示意情境：基於 ReAct 在 HotpotQA 多跳檢索實測原理]`
  - 情境流程演繹：
    - 使用者指令：「請查證兩位歷史學者是否曾任職同一研究機構？」
    - 步驟 1：檢索學者 A $\rightarrow$ 發現其參與特定跨國專案 X。
    - 步驟 2：思考產生新線索 $\rightarrow$ 接著檢索專案 X 的成員名冊。
    - 步驟 3：比對學者 B 的任職時間 $\rightarrow$ 交叉印證一致性。
    - 步驟 4：輸出結論並逐條標示檔案頁碼，避免憑空捏造。
- **對應證據卡**：[Card 07](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-07.md)（依據 S02 p. 8–9, S03 p. 4–6, 14, Wiki 06）

---

### 第 8 頁：工具與應用 (Tools & Enterprise Applications)
- **簡報標題**：常見 AI Agent 工具與應用 (Common Agent Tools & Applications)
- **核心概念**：Agent 深入企業組織的六大面向，並支援從代碼開發到低代碼拖拉的全光譜建置。
- **主要版面要素**：
  - 工具三大分類：資料型（查庫存/搜網）、行動型（發信/建檔）、編排型（呼叫子代理）[S01]。
  - 企業六大應用版圖：顧客代理、員工代理、創意代理、數據代理、程式碼代理、資安代理 [S04]。
  - 低代碼賦能：微軟 Copilot Studio 讓一般 App Maker 也能零代碼快速建置 [S05]。
- **對應證據卡**：[Card 08](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-08.md)（依據 S01 p. 9, 21–23, S04 p. 8–9, S05 p. 1）

---

### 第 9 頁：主要優點 (Key Benefits)
- **簡報標題**：AI Agents 的主要優點 (Key Benefits of AI Agents)
- **核心概念**：Agent 填補了傳統代碼無法適應彈性，以及純 LLM 容易事實脫節的雙重痛點。
- **主要版面要素**：
  - 三大核心優勢：
    1. **處理細膩非結構化資料**：看懂雜亂自然語言、例外情境（如特殊退款、保險理賠）[S01]。
    2. **擺脫死板規則維護**：像資深調查員般綜合脈絡推理，不需維護脆弱龐大的 if-else [S01]。
    3. **事實聯網與消除幻覺**：透過 ReAct 外部檢索觀察，讓產出高度忠實可信 [S03]。
- **對應證據卡**：[Card 09](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-09.md)（依據 S01 p. 5–6, S02 p. 2, S03 p. 6–8, S04 p. 6）

---

### 第 10 頁：限制與風險 (Limitations & Risks)
- **簡報標題**：AI Agents 的限制與風險 (Limitations & Risks of AI Agents)
- **核心概念**：明辨 Agent 的能力邊界：警惕連鎖反應、死循環與道德倫理死區。
- **主要版面要素**：
  - 四大客觀風險剖析：
    1. **複合性錯誤 (Compounding Errors)**：步驟越多，前一步的誤差會被後續連鎖放大 [S02]。
    2. **死循環與重試浪費**：無法識別障礙時可能反覆重複相同動作 [S03]。
    3. **缺乏深層同理心**：無法捕捉未明言的情緒，不適宜獨立從事心理諮商 [S04]。
    4. **道德與法律死區**：無內在道德羅盤，重症醫療與司法審判嚴禁放任 Agent 自主決策 [S04]。
- **對應證據卡**：[Card 10](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-10.md)（依據 S01 p. 24, 31, S02 p. 2, 10, S03 p. 6, S04 p. 7）

---

### 第 11 頁：安全與有效使用 (Safe & Effective Usage)
- **簡報標題**：如何安全、有效地使用 AI Agents？ (Safe & Effective Agent Governance)
- **核心概念**：結合多層防禦防護欄、沙盒環境、人工介入（HITL）與推論動態校正。
- **主要版面要素**：
  - 四重安全盾牌：
    1. **多層防護欄 (Guardrails)**：正則輸入限制、審查 API、防越獄與離題分類器 [S01]。
    2. **沙盒測試環境 (Sandbox)**：在隔離安全的受控環境中執行操作 [S02]。
    3. **人工介入門檻 (Human-in-the-Loop)**：重試超限或高風險不可逆行動（大額扣款）強制人類點擊同意 [S01]。
    4. **推論軌跡動態校正 (Thought Editing)**：透明公開思考，人類可直接改寫思考文字導正行為 [S03]。
- **對應證據卡**：[Card 11](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-11.md)（依據 S01 p. 24–31, S02 p. 10–13, S03 p. 14–15, S04 p. 7）

---

### 第 12 頁：重點回顧與參考資料 (Summary & References)
- **簡報標題**：重點回顧與參考資料 (Summary & Authoritative References)
- **核心概念**：總結四大認知，堅持人機協同底線，並提供權威溯源指引。
- **主要版面要素**：
  - 核心心法回顧：
    - Agent = 大腦（模型）＋ 守則（指令）＋ 感官手腳（工具）＋ 記事簿（記憶）。
    - 運作始於目標，循環於「思考 $\rightarrow$ 行動 $\rightarrow$ 觀察」，止於成功或安全出口。
    - 人機協同：人類始終是掌舵者與最終責任人。
  - 五大文獻出處清單：S01 (OpenAI 2025), S02 (Anthropic 2024), S03 (ReAct ICLR 2023), S04 (Google Cloud 2026), S05 (Microsoft Learn 2026)。
- **對應證據卡**：[Card 12](file:///C:/Users/zoeli/Desktop/AI-Agents-LLM-Wiki-Starter/topics/ai-agents-intro/cards/card-12.md)（依據 S01–S05 全體來源）
