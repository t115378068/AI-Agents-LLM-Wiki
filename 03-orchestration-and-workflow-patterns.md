# 編排模式與工作流程 / Orchestration Patterns and Workflows

> **知識領域**：流程架構、認知循環與多代理協作 (Orchestration, Cognitive Loops & Multi-Agent)  
> **來源依據**：[S01] OpenAI (2025, p. 13–23), [S02] Anthropic (2024, p. 4–11), [S03] Yao et al. / ReAct (ICLR 2023, p. 1–6), [S04] Google Cloud (2026, p. 5–6, 8, 11)  
> **適用對象**：完全沒有 AI 背景的初學者 (Beginners with zero AI background)

---

## 1. 什麼是「編排」？為什麼需要它？ (What is Orchestration?)

在單純的場景中，一個 AI Agent 只要搭配幾樣工具就能應付工作；但當面對複雜的商業流程時，單一代理可能會因為指令過於龐雜而混亂。**編排（Orchestration）** 就是如何組織一個或多個 AI 與工作步驟，讓它們井然有序、分工合作達成目標的架構方法 [S01, p. 13; S02, p. 4]。

三大權威機構（OpenAI, Anthropic, Google）與學術界的一致共識：**永遠從最簡單的單一代理或簡單工作流開始，切忌過早引入過度複雜的多代理框架** [S01, p. 13; S02, p. 2; S04, p. 6]。

---

## 2. 認知基石：ReAct 協同架構 (The ReAct Paradigm: Reason + Act + Observe) [S03, p. 1–6]

在探討更龐大的多代理編排前，必須先了解單一智慧體的「大腦思維與行動迴圈」是如何運作的。ICLR 2023 的經典學術論文 **ReAct** 揭示了智慧體最核心的認知模式 [S03, p. 1]：

### 為什麼「純思考」或「純行動」都會失敗？ (Why CoT or Act-Only Fails) [S03, p. 2, 6]

- **純思考 (Chain-of-Thought / Reason-Only)**：
  - 像是一個人閉門造車、只靠腦袋死記的知識推理。
  - **致命缺點**：與外部真實世界脫節，容易產生嚴重「幻覺 (Hallucination)」，且一旦初期推論錯誤，就會導致後續推論雪崩式偏差（Error Propagation）。在論文對 HotpotQA 隨機抽樣的人工錯誤歸因分析中，CoT 的失敗軌跡有高達 **56%** 來自於憑空捏造的幻覺事實 [S03, p. 6, Table 2]。
- **純行動 (Act-Only)**：
  - 像是一個沒有大腦規劃、只會機械式盲目點擊的機器人。
  - **致命缺點**：沒有推論過程來追蹤當前目標，只要遇到環境報錯（例如搜尋結果為空），就會陷入重複點擊相同指令的死迴圈中無法脫困 [S03, p. 2, 28]。
- **ReAct 的雙向協同 (Synergy of Reason and Act) [S03, p. 1–3, 6]**：
  - **以推論引導行動 (Reason to Act)**：利用「思考 (Thought)」將總目標分解為小步驟、擬定下一步該呼叫什麼工具、並在遇到異常時及時調整計畫。
  - **以行動支持推論 (Act to Reason)**：利用「行動 (Action)」到外部環境（如搜尋引擎、資料庫）查詢真實數據，再將「觀察結果 (Observation)」作為事實依據送回大腦。在 HotpotQA 人工標註的錯誤模式分析中，ReAct 失敗樣本中的事實幻覺率由 CoT 的 56% 大幅降至 **0%**（但推論與無法脫離循環的錯誤率增至 47%，顯示事實性與推理靈活性的權衡）[S03, p. 6, Table 2]。

```
+-------------------------------------------------------------------------+
|                        ReAct 協同推論與行動迴圈                         |
|                                                                         |
|  [思考 / Thought] ──> "我需要先查詢 A 的成立年份..."                    |
|         │ (Reason to Act)                                               |
|         v                                                               |
|  [行動 / Action]  ──> 呼叫 Search[A]                                    |
|         │                                                               |
|         v                                                               |
|  [環境 / Environment] ──> 搜尋引擎回傳: "A 成立於 1844 年"              |
|         │ (Act to Reason)                                               |
|         v                                                               |
|  [觀察 / Observation] ──> 注入事實脈絡，消除模型內部幻覺                |
|         │                                                               |
|         v                                                               |
|  [思考 / Thought] ──> "已取得 A 年份，下一步需比對 B 的創立時間..."     |
+-------------------------------------------------------------------------+
```

### 混合模式 (ReAct + CoT-SC) [S03, p. 5–6]
ReAct 團隊進一步發現，當 Agent 透過 ReAct 執行數步後仍無法取得足夠資訊時，可退回（Back off）給基於內部知識的多重採樣推論（CoT-SC），兩者結合能達到最頂尖的準確度。

---

## 3. Anthropic 的五大工作流程模式 (Anthropic's 5 Core Workflow Patterns) [S02, p. 4–9]

1. **提示詞鏈 (Prompt Chaining) [S02, p. 4–5]**：線性串聯多個步驟，中間以程式門禁（Gate）驗證輸出。
2. **路由分流 (Routing) [S02, p. 5–6]**：先由分類器研判問題性質，再派給專屬模型處理（如簡單問題派給小模型，複雜問題派給大模型）。
3. **並行處理 (Parallelization) [S02, p. 6–7]**：分塊並行（Sectioning）或多重投票表決（Voting）。
4. **協調者與工作者模式 (Orchestrator-Workers) [S02, p. 7–8]**：中央 LLM 動態隨機應變拆解任務，派工給多個工作者模型並彙整。
5. **評估者與優化者迴圈 (Evaluator-Optimizer) [S02, p. 8–9]**：生成者與審查者形成自我演進的校對迴圈。

---

## 4. 多代理協作架構 (Multi-Agent Systems) [S01, p. 16–23; S04, p. 5–6, 8]

當任務過度龐大，單一 Agent 無法承載所有工具或邏輯時，業界發展出多種協作範式：

### (1) OpenAI 的兩大多代理模式 [S01, p. 17–23]
- **管理者模式 (Manager Pattern / Agents as Tools) [S01, p. 17–20]**：單一中央管理者掌控使用者溝通，將其他專業子代理視為工具來呼叫。
- **去中心化交棒模式 (Decentralized Handoffs) [S01, p. 21–23]**：同級代理平等協作，透過 `handoff` 函式將對話狀態與執行權單向移交給下一個專業代理（如客服分流 $\rightarrow$ 訂單代理）。

### (2) Google Cloud 的互動形態劃分與通訊協定 [S04, p. 5–6, 8, 11]
- **依互動型態分類**：
  - **前端互動夥伴 (Surface Agents / Interactive Partners)**：直接面對使用者，透過聊天、語音進行對話式支援（如客服、醫療諮詢）。
  - **後端自動化程序 (Background Agents / Autonomous Background Processes)**：在幕後默默運作，由特定事件或排程驅動，自動化例行任務與數據監控 [S04, p. 5–6]。
- **代理間通訊協定 (Agent-to-Agent / A2A Protocol) [S04, p. 8, 11]**：
  - 為了解決跨系統、跨平台的 Agent 協同問題，Google 推動 A2A Protocol 與開源 Agent Development Kit (ADK)，讓不同框架開發的 Agent 能彼此相互呼叫與共享共識記憶（Consensus Memory）。

---

## 5. 跨機構編排觀點綜合對照 (Synthesis of Orchestration Views)

| 維度 | OpenAI [S01] | Anthropic [S02] | ReAct 學術界 [S03] | Google Cloud [S04] |
|---|---|---|---|---|
| **核心循環** | Single-agent While Loop (直到 exit condition) | Autonomous Agent Loop (Action $\rightarrow$ Feedback) | Thought $\rightarrow$ Action $\rightarrow$ Observation (交錯協同) | Reasoning, Planning, Observing, Acting (六大演進) |
| **多代理架構** | Manager 模式、Handoffs 交棒模式 | Orchestrator-Workers、Evaluator-Optimizer | 人機協同思考校正 (Thought Editing) | Surface Agents vs Background Agents、A2A 協定 |
| **框架理念** | Code-first 原則，反對過度包裝的圖 DSL | 直接使用 API，追求簡潔透明 | 簡潔的 Few-shot In-context 軌跡提示 | 容器化彈性部屬 (Cloud Run) 與 ADK 開源工具包 |

---

## 6. 引用來源清單 (Citations & Sources)
- **[S01] OpenAI** (2025). *A practical guide to building agents*.  
  - 章節：`Orchestration` (p. 13), `Single-agent systems` (p. 14–15), `Multi-agent systems` (p. 17–23)  
  - 原始連結：https://platform.openai.com/docs
- **[S02] Anthropic** (2024-12-19). *Building effective agents*.  
  - 章節：`Workflow patterns` (p. 4–9), `Agents` (p. 9–10)  
  - 原始連結：https://www.anthropic.com/research/building-effective-agents
- **[S03] Shunyu Yao et al.** (ICLR 2023). *ReAct: Synergizing Reasoning and Acting in Language Models*.  
  - 章節：`1 Introduction` (p. 1–2), `2 ReAct: Synergizing Reasoning + Acting` (p. 3), `3.3 Results and Observations` (p. 5–6)  
  - 原始連結：https://arxiv.org/abs/2210.03629
- **[S04] Google Cloud** (2026). *What are AI agents? Definition, examples, and types*.  
  - 章節：`Key features of an AI agent` (p. 2), `What are the types of agents in AI?` (p. 5–6), `Deploy AI agents for scale and efficiency with Cloud Run (A2A Protocol, ADK)` (p. 8, 11)  
  - 原始連結：https://cloud.google.com/discover/what-are-ai-agents
