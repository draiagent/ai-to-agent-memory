# VAC 工作區

`registry/`：已固化能力規格。

`tests/`：測試案例與可回查證據。

`versions/`：版本差異、取代關係及回退資訊。

本版 VAC 依前稿工作名稱 Validated Agent Capability，重點在可驗證、可重用的能力規格。

## 最小模板

| 欄位 | 要求 |
| --- | --- |
| ID／Version／Status | 可追蹤版本，草案不得冒充 validated |
| Goal／Input／Context | 明確界定目標、輸入與適用條件 |
| Visual Requirement／VAD Ref | 連回驗證過的視覺需求 |
| Workflow／Tools | 實際步驟、工具與依賴版本 |
| Model Requirement | 達標所需能力與測試過的模型版本 |
| Output／Acceptance Criteria | 可判定通過或失敗的輸出標準 |
| Failure Conditions／Rollback | 失敗條件、停止與回退方式 |
| Permissions／Human Review | 權限、隱私與人工覆核點 |
| Cost／Latency | 測量範圍與實測值，無數據時為 null |
| Source／Test Evidence | 原始來源、測試輸入輸出與結果 |

驗收通過才掛到能力主登錄。每次模型、工具或流程版本改動，重跑相關測試。
