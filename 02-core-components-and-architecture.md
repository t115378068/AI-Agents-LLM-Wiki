# AI Agent 核心組件與架構基石 / Core Components and Architectural Building Blocks

> **知識領域**：系統組件與運作架構 (Components & Architecture)  
> **來源依據**：[S01] OpenAI (2025, p. 7–8, 14–15), [S02] Anthropic (2024, p. 3–4, 9–10), [S03] Yao et al. / ReAct (ICLR 2023, p. 2–3), [S04] Google Cloud (2026, p. 2, 4–5)  
> **適用對象**：完全沒有 AI 背景的初學者 (Beginners with zero AI background)

---

## 1. 核心組件：組成一個 AI Agent 的基本要素 (Foundational Components)

如果把 AI Agent 比喻成一個「聰明的現代專業人士」，它具體由哪些關鍵部分構成？各機構在組件拆解上展現出從實作到認知架構的多重視角：

### (1) OpenAI 的三大基本基石 (OpenAI's Three Core Components) [S01, p. 7]
1. **模型 (Model)**：擔任 Agent 的「大腦」，負責核心的推理與決策（Reasoning & Decision-making）。
2. **工具 (Tools)**：擔任 Agent 的「雙手雙腳與感官」，是讓 Agent 存取外部 API 或執行動作的接口。
3. **指令 (Instructions)**：擔任 Agent 的「工作守則」，明確定義角色設定、決策邏輯與安全邊界。

### (2) Anthropic 的擴增積木 (Anthropic's Augmented LLM) [S02, p. 3–4]
將純 LLM 透過三項擴增轉化為具備代理能力的基石：
- **檢索 (Retrieval)**：即時查詢外部知識庫。
- **工具 (Tools)**：呼叫運算環境、執行程式碼。
- **記憶 (Memory)**：維護與篩選對話上下文。

### (3) Google Cloud 的全方位認知架構 (Google Cloud's Persona, Memory, Tools & Model) [S04, p. 4–5]
Google Cloud 進一步將組件擴充為具備擬人化特質的四大面向：
1. **角色人設 (Persona)**：定義 Agent 的角色職責、個性、語氣與溝通風格（Communication Style），確保其行為符合被指派的崗位期待 [S04, p. 4]。
2. **記憶系統 (Memory)**：Google 特別將 Agent 的記憶精細劃分為四大層次 [S04, p. 5]：
   - **短期記憶 (Short-term Memory)**：負責當前即時對話或單一任務步驟的上下文。
   - **長期記憶 (Long-term Memory)**：保存歷史對話紀錄、使用者的個人偏好與歷史數據。
   - **情節記憶 (Episodic Memory)**：記錄 Agent 過去解決問題的特定「經歷與事件」，讓 Agent 能從過去成功或失敗的經驗中學習。
   - **共識記憶 (Consensus Memory)**：在多代理協作中，多個 Agent 之間彼此共享的公共知識庫與狀態同步。
3. **工具系統 (Tools)**：分為物理型、圖形化介面（GUI）以及程式碼 API 型工具，並著重於「工具學習（Tool Learning）」，讓 Agent 理解工具的邊界與使用時機 [S04, p. 5]。
4. **基底模型 (Model)**：作為思考與推論核心的多模態大型基礎模型 [S04, p. 1, 5]。

---

## 2. ReAct 的認知擴增：將「語言思考」納入行動空間 (The ReAct Augmented Action Space) [S03, p. 2–3]

在學術理論上，ReAct (Reasoning + Acting) 論文提出了一個革命性的數學與架構觀念：

在傳統強化學習或自動化中，Agent 只能在環境中採取「實體行動」：$\mathcal{A}$。  
但 ReAct 提出將 Agent 的行動空間擴增為：
$$\hat{\mathcal{A}} = \mathcal{A} \cup \mathcal{L}$$
其中 $\mathcal{L}$ 是**「語言空間（Space of Language）」** [S03, p. 3]。

- **行動 ($a_t \in \mathcal{A}$)**：直接影響外部環境（例如：呼叫搜尋 API、點擊購買按鈕），並接收來自環境的「觀察反饋 ($o_t \in \mathcal{O}$)」。
- **思考 / 推論軌跡 ($\hat{a}_t \in \mathcal{L}$)**：它**不會改變外部環境**，但能為 Agent 內部梳理脈絡，將當前思考更新到內部記憶上下文：$c_{t+1} = (c_t, \hat{a}_t)$。
- **思考的具體用途 [S03, p. 3]**：
  1. 拆解大目標並生成子步驟（Goal Decomposition）。
  2. 注入常識判斷（Commonsense Reasoning）。
  3. 從環境回傳的雜亂資訊中提取關鍵事實（Information Extraction）。
  4. 追蹤工作進度並處理異常突發狀況（Exception Handling）。

---

## 3. 運作流程：Agent 的循環執行迴圈 (The Operational Loop)

與傳統程式的直線單向執行不同，所有現代 AI Agent 均圍繞著「思考 $\rightarrow$ 行動 $\rightarrow$ 觀察」的循環迴圈運作 [S01, p. 14–15; S02, p. 9–10; S03, p. 3; S04, p. 2]：

```
                    +---------------------------+
                    |  使用者目標 / User Goal    |
                    +---------------------------+
                                  |
                                  v
           +---------> [ 1. 推論與思考 / Thought ] <---------+
           |           (ReAct 語言空間運算 / 制定計畫)        |
           |                      |                          |
           |                      v                          |
           |           [ 2. 採取行動 / Action ]               |
           |           (呼叫工具 / API / 提出查詢)            |
           |                      |                          |
           |                      v                          |
           |           [ 3. 環境觀察 / Observation ]          |
           |           (工具回傳結果 / 感知狀態變化)          |
           |                      |                          |
           |                      v                          |
           +----- (任務未完成 / 出錯調整) 判斷是否達成目標     |
                                  |                          |
                            (自主自我修正)--------------------+
                                  |
                             (任務完成)
                                  v
                    +---------------------------+
                    | 交付最終成果 / Final Output|
                    +---------------------------+
```

### 終止條件：何時停止迴圈？ (Exit Conditions) [S01, p. 14–15; S02, p. 10; S03, p. 4]
1. **成功終止**：模型呼叫代表完成的特定出口工具（如 `finish[answer]`）或直接輸出最終文字結論 [S01, p. 15; S03, p. 4]。
2. **次數安全上限 (Max Turns/Steps)**：為防無限死循環造成運算浪費，設定強制步數限制（如 ReAct 在問答任務設定 5–7 步上限）[S01, p. 14; S03, p. 5]。
3. **錯誤與安全中斷**：遇到不可恢復之錯誤或安全防護欄跳脫（Tripwires），主動中止並轉交人類 [S01, p. 4, 31]。

---

## 4. 模型選擇與認知能力演進 (Model Strategy & Capabilities)

1. **基礎能力分工**：
   - 簡單的意圖路由或資訊萃取：交由輕量、低成本模型（如 GPT-4o-mini, Claude Haiku）[S01, p. 8; S02, p. 6]。
   - 深入推論、複雜規劃與多模態資料解讀：由具備強推理能力或多模態大模型主導（如 OpenAI o1, Google Gemini, Anthropic Claude Sonnet）[S01, p. 8, 12; S04, p. 1, 10]。
2. **六大演進能力 [S04, p. 2]**：Google Cloud 總結，一個成熟的 Agent 隨著時間已從最基礎的「推論 (Reasoning)」與「行動 (Acting)」演進出「觀察 (Observing)」、「規劃 (Planning)」、「協作 (Collaborating)」與「自我修正 (Self-refining)」。

---

## 5. 引用來源清單 (Citations & Sources)
- **[S01] OpenAI** (2025). *A practical guide to building agents*.  
  - 章節：`Agent design foundations` (p. 7), `Selecting your models` (p. 8), `Single-agent systems` (p. 14–15)  
  - 原始連結：https://platform.openai.com/docs
- **[S02] Anthropic** (2024-12-19). *Building effective agents*.  
  - 章節：`Building block: The augmented LLM` (p. 3–4), `Agents` (p. 9–10)  
  - 原始連結：https://www.anthropic.com/research/building-effective-agents
- **[S03] Shunyu Yao et al.** (ICLR 2023). *ReAct: Synergizing Reasoning and Acting in Language Models*.  
  - 章節：`2 ReAct: Synergizing Reasoning + Acting` (p. 2–3), `3.1 Setup (Action Space)` (p. 4), `3.2 Combining Internal and External Knowledge` (p. 5)  
  - 原始連結：https://arxiv.org/abs/2210.03629
- **[S04] Google Cloud** (2026). *What are AI agents? Definition, examples, and types*.  
  - 章節：`Key features of an AI agent` (p. 2), `How do AI agents work? (Persona, Memory, Tools, Model)` (p. 4–5)  
  - 原始連結：https://cloud.google.com/discover/what-are-ai-agents
