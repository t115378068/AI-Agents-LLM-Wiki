# 應用案例與採用評估原則 / Use Cases, Applications, and When to Build

> **知識領域**：商業落地、企業級六大類別、真實基準與評估 (Use Cases, Benchmarks & ROI)  
> **來源依據**：[S01] OpenAI (2025, p. 5–6, 18–23, 31–32), [S02] Anthropic (2024, p. 2, 10–13), [S03] Yao et al. / ReAct (ICLR 2023, p. 7–8, 22), [S04] Google Cloud (2026, p. 8–9), [S05] Microsoft Learn (2026, p. 1–2)  
> **適用對象**：完全沒有 AI 背景的初學者 (Beginners with zero AI background)

---

## 1. 評估準則：到底該不該打造 AI Agent？ (When to Build vs Not to Build)

許多企業與初學者在看到 AI Agent 的潛力時，往往急著將所有功能都「Agent 化」。但權威機構一致提醒：**不要為了炫技而導入 Agent；只有在傳統方法難以奏效時，Agent 才能發揮最大價值** [S01, p. 5–6; S02, p. 2; S04, p. 6]。

### 何時「不應該」使用 Agent？ (When NOT to Use Agents) [S02, p. 2]
- 如果任務的每一步驟都完全固定、規則明確（例如計算每個月固定薪資），請直接使用傳統程式邏輯，不要導入 Agent。
- 如果只要稍微優化單次提示詞（Prompting）或加入精準的知識庫檢索（RAG）就能答得很好，就不要建造複雜的多步驟代理系統。
- **權衡（Tradeoff）**：代理系統以「更高的運算成本（Cost）」與「更長的等待延遲（Latency）」為代價，來換取任務的適應力與彈性。

### 適合打造 Agent 的三大核心特徵 (Three Hallmarks of Great Agent Use Cases) [S01, p. 5–6]
1. **複雜且需細膩判斷的決策 (Complex Decision-Making)**：充斥例外狀況與情境背景判斷（如個案退款審核）。
2. **規則過於繁雜且維護成本極高 (Difficult-to-Maintain Rules)**：規則互相依賴、極易打架（如跨國供應商資訊安全合規審查）。
3. **高度依賴非結構化資料 (Heavy Reliance on Unstructured Data)**：需要解讀大量文字、契約與口語對話（如保險理賠案件審理）。

---

## 2. Google Cloud 企業級 AI Agent 六大應用分類 (Google Cloud's Six Enterprise Agent Categories) [S04, p. 8–9]

Google Cloud 依據企業組織內部的實際業務職能，將 AI Agent 系統化歸納為六大主力領域：

| 代理類別 (Category) | 核心任務與賦能 (Core Mission) | 實際業務場景 (Real-World Use Cases) [S04, p. 9] |
|---|---|---|
| **顧客代理 (Customer Agents)** | 跨通路提供個人化的顧客服務體驗，主動解決疑難雜症。 | 官網、App、通訊軟體與門市 POS 系統的語音/文字智慧客服、個人化推薦商品。 |
| **員工代理 (Employee Agents)** | 提升內部同仁生產力，處理例行繁瑣流程。 | 人資規章問答、差旅報銷審批、跨語言內部文件即時翻譯、日常公文校對。 |
| **創意代理 (Creative Agents)** | 賦能行銷與設計團隊，加速創意發想與素材生產。 | 多通路行銷文案撰寫、品牌視覺草圖構思、個人化社群廣告文案批量生成。 |
| **數據代理 (Data Agents)** | 深度剖析海量非結構化與結構化資料，提取具實質行動價值的商業洞見。 | 跨部門營運數據即時關聯分析、財務報表異常偵測、供應鏈預測。 |
| **程式碼代理 (Code Agents)** | 加速軟體工程生命週期，協助新進工程師熟悉龐大代碼庫。 | 自動化程式碼生成、單元測試編寫、跨檔案臭蟲修復與架構重構。 |
| **資安代理 (Security Agents)** | 強化組織資安防護韌性，主動緩解攻擊與加快調查流程。 | 即時資安威脅監控、網路入侵調查加速、全生命週期防護（預防、偵測、響應）。 |

---

## 3. 學術實證與生活化基準測試 (Empirical Benchmarks & Real-Life Case Studies)

### (1) WebShop：真實網路購物代理 (E-Commerce Shopping on WebShop) [S03, p. 7–8, 22]
- **情境介紹**：由普林斯頓與 Google 團隊建立的模擬線上購物環境，抓取了 Amazon 上超過 **118 萬件真實商品** 與 1.2 萬條人類指令 [S03, p. 7]。
- **實務任務**：使用者提出一句自然語言需求（例如：「幫我找一瓶 3 盎司、柑橘香氣、適合敏感肌且價格 50 美元以下的體香劑」）。
- **ReAct 代理的自主流程 [S03, p. 22]**：
  1. 搜尋關鍵字 `search[3 ounce bright citrus deodorant sensitive skin]`。
  2. 瀏覽回傳的商品清單，進行內部思考：「這兩款都符合柑橘香氣與 50 美元以下條件，我先點擊查看第一款的詳細屬性」。
  3. 點選商品按鈕切換規格（點選 `bright citrus` 與 `3 ounce`）。
  4. 思考確認所有條件皆已吻合，最後執行 `click[Buy Now]` 完成購買。
- **實驗成效**：加入 ReAct 推論迴圈後，購買成功率較傳統行為提升了 10%，顯著超越模仿學習與強化學習基線 [S03, p. 8]。

### (2) ALFWorld：家務具身智能規劃 (Embodied Household Tasks on ALFWorld) [S03, p. 7–8]
- 模擬家庭客廳、廚房環境，Agent 必須完成如「將乾淨的萵苣洗淨後放到餐桌上」的長流程任務。
- ReAct 展現了常識推論能力（例如知道「萵苣最可能出現在冰箱或餐桌上，絕不可能出現在書架上」），成功率高達 71%，遠勝缺乏推論的對照組（45%）[S03, p. 8]。

### (3) 智慧客服與程式開發 (Customer Support & Coding Agents) [S01, p. 21–23; S02, p. 10–13]
- **客服領域**：OpenAI 的多代理分流交棒模式 [S01, p. 22–23] 與 Anthropic 觀察到的「成功解決問題才收費」模式 [S02, p. 12]。
- **軟體工程**：Anthropic 利用 Claude 打造的 Coding Agent 能在 SWE-bench 基準測試上直接修復真實 GitHub 缺陷 [S02, p. 10, 13]。

### (4) 辦公工作區與無代碼生態 (Enterprise Workspace & Copilot Integration) [S05, p. 1]
- **日常辦公賦能**：Microsoft Learn 特別強調將 Agent 深度整合至工作區環境（如 Microsoft 365 Copilot、Copilot Chat）。
- **商業轉型價值 (Business Value)**：證明 Agent 的落地不再局限於高深程式開發，而是直接融入一般員工的電子郵件梳理、試算表跨表運算與專案會議摘要，實現全組織的「AI 賦能轉型」[S05, p. 1]。

---

## 4. 引用來源清單 (Citations & Sources)
- **[S01] OpenAI** (2025). *A practical guide to building agents*.  
  - 章節：`When should you build an agent?` (p. 5–6), `Decentralized pattern` (p. 21–23), `Conclusion` (p. 32)  
  - 原始連結：https://platform.openai.com/docs
- **[S02] Anthropic** (2024-12-19). *Building effective agents*.  
  - 章節：`When (and when not) to use agents` (p. 2), `Appendix 1: Agents in practice` (p. 12–13)  
  - 原始連結：https://www.anthropic.com/research/building-effective-agents
- **[S03] Shunyu Yao et al.** (ICLR 2023). *ReAct: Synergizing Reasoning and Acting in Language Models*.  
  - 章節：`4 Decision Making Tasks (ALFWorld & WebShop)` (p. 7–8), `Table 6: WebShop Prompts` (p. 22)  
  - 原始連結：https://arxiv.org/abs/2210.03629
- **[S04] Google Cloud** (2026). *What are AI agents? Definition, examples, and types*.  
  - 章節：`Use cases for AI agents (Customer, Employee, Creative, Data, Code, Security)` (p. 8–9)  
  - 原始連結：https://cloud.google.com/discover/what-are-ai-agents
- **[S05] Microsoft Learn** (2026). *Introduction to developing AI agents*.  
  - 章節：`AI transformation and agents` (p. 1), `AI agent use cases` (p. 1), `Learning objectives (Explain business value, use cases)` (p. 1)  
  - 原始連結：https://learn.microsoft.com/en-us/training/modules/introduction-develop-ai-agents/
