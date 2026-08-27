# M4｜Knowledge Memory

更新：2026-08-27｜範圍：本方法論內的穩定架構與定義

## 兩條主軸

| 主軸 | 問題 | 結構 |
| --- | --- | --- |
| 記憶流 | 對話如何成為可重用知識？ | L0 原始 → L1 工作紀錄 → L2 交接 → L3 穩定知識 |
| 能力倉庫 | 企業已學會什麼，下一個 Agent 如何接手？ | 企業任務 → 能力 → 實作 → 來源／版本 → 驗收證據 |

## 六域與四層不是同一分類

六域回答「記什麼」：Identity、Project、Decision、Knowledge、Capability、Experience。

四層回答「如何處理與恢復」：Raw Archive、Session Record、Handoff、Canonical Knowledge。一次決策可同時有 L0 原話、L1 摘要、L2 交接提醒及 L3 正式紀錄。

## 三個保存原則

1. **Lossless Capture**：對實際取得、允許保存的來源保留原貌；說明收集範圍，不把節錄冒稱完整對話。
2. **Lossy Distillation**：摘要可有損，但需保留關鍵決策、限制、未決問題及被略去內容的來源指標。
3. **Recoverable Context**：需要時能回查原始資料，不只重複依賴摘要。

建議元件：Capture Gateway、Knowledge Curator、Write Gate、MCP 與 Progressive Context Retrieval。這些是架構元件，非本次已部署的服務。

## 元件邊界

| 元件 | 主要責任 |
| --- | --- |
| VAD | 視覺化需求、拆解、探索與修正 |
| VAC | 固化已驗證方法、輸入輸出與驗收 |
| Skill／Playbook | 將方法包裝為可重用指引或執行程序 |
| Agent／Workflow | 在授權範圍執行、驗收、回寫經驗 |
| MCP／API | 工具或資料介接方式 |
| Plugin／Extension | 能力整合或交付形式 |
| GitHub | 程式、文件、版本與來源的其中一種載體 |
| Capability Registry | 按企業任務登錄能力、實作、版本與證據 |

來源：[MEMORY.md](../../MEMORY.md)、[決策](../decisions/2026-08-27-memory-constitution.md)。
