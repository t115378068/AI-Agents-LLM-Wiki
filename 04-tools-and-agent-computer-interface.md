# 工具使用與代理電腦介面 / Tool Use and Agent-Computer Interface (ACI)

> **知識領域**：工具設計、擴充機制與介面哲學 (Tools, MCP & ACI)  
> **來源依據**：[S01] OpenAI (2025, p. 9–12), [S02] Anthropic (2024, p. 4, 13–14), [S05] Microsoft Learn (2026, p. 1–2)  
> **適用對象**：完全沒有 AI 背景的初學者 (Beginners with zero AI background)

---

## 1. 為什麼工具是 Agent 的關鍵？ (Why Tools Matter)

純語言模型雖然掌握海量知識，但它生活在一個「封閉的文字沙盒」中——它不知道此時此刻外面的即時天氣、無法連上銀行的後台確認餘額，也不能替你發出一封真正的電子郵件。

**工具（Tools）** 就是 Agent 連接真實世界的橋樑與感官 [S01, p. 9; S02, p. 3–4]。透過工具，Agent 能夠將文字意圖化為實質行動。

---

## 2. OpenAI 的工具三大類型劃分 (OpenAI's Three Types of Tools) [S01, p. 9]

OpenAI 在實務建置中，將 Agent 所需的工具歸納為三種主要類別：

| 工具類型 (Type) | 功能描述 (Description) | 生活與工作實例 (Examples) |
|---|---|---|
| **資料型工具 (Data Tools)** | 讓 Agent 檢索執行工作所需的背景知識與最新資訊。 | 查詢即時商品庫存、讀取 PDF 契約內容、搜尋最新網路新聞。 |
| **行動型工具 (Action Tools)** | 讓 Agent 與外部系統互動，產生實質變更與操作。 | 在 CRM 系統中建立新客戶資料、向用戶發送簡訊、退款授權。 |
| **編排型工具 (Orchestration Tools)** | 將「其他 Agent」包裝成工具，由主 Agent 視需要呼叫。 | 總管呼叫西文翻譯代理、理賠調查代理。 |

> **針對沒有 API 的老舊系統 (Legacy Systems)**：  
> 若企業系統過於古老、沒有現成 API 接口，OpenAI 與 Anthropic 皆指出，Agent 可以採用**電腦操作模型（Computer-Use Models）**，像真人一樣直接透過螢幕視覺與滑鼠鍵盤操作軟體介面 [S01, p. 9; S02, p. 11]。

---

## 3. Anthropic 的 ACI 哲學：代理電腦介面 (Agent-Computer Interface) [S02, p. 13–14]

在軟體工程中，工程師花費無數心力設計 **人機介面（HCI, Human-Computer Interface）**，以讓人類使用者直覺操作軟體。Anthropic 提出了一個劃時代的觀念：**我們必須像重視 HCI 一樣，認真為 AI 打造專屬的「代理電腦介面」（ACI, Agent-Computer Interface）**！

### ACI 設計的核心原則 (Core Principles of ACI) [S02, p. 13–14]

1. **換位思考 (Put yourself in the model's shoes)**：
   - 如果人類初級工程師只看你的工具名稱與參數說明會感到困惑，那麼 AI 模型也一定會困惑。
   - 務必提供清晰的工具文件（Docstring）、具體的範例（Examples）與嚴謹的邊界定義。
2. **防呆設計 (Poka-yoke your tools)**：
   - 借用日本豐田生產方式的「防呆（Poka-yoke）」哲學：在工具設計層面預先消除讓 AI 犯錯的可能性。
   - **實務案例**：Anthropic 在訓練 SWE-bench 程式代理時發現，AI 使用相對路徑（Relative Filepaths）時容易混淆目錄位置；他們將工具強制改為「必須傳入絕對路徑（Absolute Filepaths）」，AI 犯錯率立刻大幅降低。
3. **消除無謂的格式負擔 (Avoid formatting overhead)**：
   - 例如在處理程式碼修改時，若要求 AI 精確計算行數變化（Git chunk headers），容易耗盡模型的思考能力；反之，使用全檔替換或簡潔結構，能讓 AI 發揮最佳表現。
4. **保留足夠的「思考標記」空間 (Tokens to Think)**：
   - 讓模型在下筆執行工具呼叫之前，有足夠的推論 token 來進行逐步構思。

### 開放生態：模型上下文協定 (Model Context Protocol, MCP) [S02, p. 4]
為了讓不同的工具、資料來源與模型之間不再需要針對每個平台撰寫客製化接口，Anthropic 推出了開放協定 **MCP**。它提供統一的通訊標準，讓開發者寫一次工具就能在支援 MCP 的各種 Agent 系統中無縫取用。

---

## 4. 指令配置最佳實踐 (Configuring Instructions) [S01, p. 11–12]

有了工具，還需要高品質的指令（Instructions / System Prompts）來教導 Agent 如何正確使用：
- **善用既有 SOP**：直接利用公司內部的既有客服手冊、營運規章轉化為 Agent 指令 [S01, p. 11]。
- **將複雜步驟拆小**：把龐大的任務拆成清晰的小步驟，減少模型在理解時的模糊地帶。
- **捕捉邊緣情境 (Edge Cases)**：在指令中預想異常狀況（例如使用者提供不完整資訊、或者輸入不可預期的要求時），明確指定條件分支 [S01, p. 11]。
- **使用先進推理模型協助撰寫**：可使用如 OpenAI o1 / o3-mini 模型將長篇文檔自動轉換為結構化的 Agent 規則清單 [S01, p. 12]。

---

## 5. 工具建置門檻的演進：從程式代碼到低代碼 (Code-First SDK vs Low-Code App Maker) [S05, p. 1]

對於完全沒有程式背景的初學者而言，編寫 Python 程式碼呼叫 API 可能仍有技術門檻。Microsoft Learn 在其教材中揭示了工具與代理建置的新典範 [S05, p. 1]：
- **程式碼優先 (Code-First Developer)**：OpenAI 的 Agents SDK 與 Anthropic 的 API 適合軟體工程師以程式碼自訂高度客製化的工具函式 [S01, p. 7; S02, p. 2–3]。
- **低代碼應用建置者 (Low-Code App Maker)**：透過 **Microsoft Copilot Studio** 等圖形化工具平台，初學者與非技術同仁（App Maker）無需編寫繁複代碼，就能以視覺化拖拉方式為 Agent 連接內部知識庫、配置動作按鈕與設計交談流程，實現「零門檻建置代理 (Prerequisites: None)」的普及化 [S05, p. 1]。

---

## 6. 引用來源清單 (Citations & Sources)
- **[S01] OpenAI** (2025). *A practical guide to building agents*.  
  - 章節：`Defining tools` (p. 9–10)  
  - 章節：`Configuring instructions` (p. 11–12)  
  - 原始連結：https://platform.openai.com/docs
- **[S02] Anthropic** (2024-12-19). *Building effective agents*.  
  - 章節：`Building block: The augmented LLM` (p. 3–4)  
  - 章節：`Appendix 2: Prompt engineering your tools` (p. 13–14)  
  - 原始連結：https://www.anthropic.com/research/building-effective-agents
- **[S05] Microsoft Learn** (2026). *Introduction to developing AI agents*.  
  - 標籤與角色：`Beginner, Developer, App Maker, Microsoft Copilot Studio, Microsoft 365 Copilot` (p. 1)  
  - 章節：`AI agent components` (p. 1), `Learning objectives` (p. 1)  
  - 原始連結：https://learn.microsoft.com/en-us/training/modules/introduction-develop-ai-agents/
