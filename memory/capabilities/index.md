# M5｜Capability Memory

**我們已經會做什麼？下一個 Agent 能否拿來做？**

能力主索引只有一份：[capabilities/registry.yaml](../../capabilities/registry.yaml)。

本次建立的是管理規格、目錄與模板。**目前沒有可宣稱已完成端到端驗證的能力登錄**；既有專案須另外讀取、測試與核對權限後才可納入。

每個能力至少保存：

`capability_id、business_task、goal、status、vad_ref、vac_ref、implementations、source、version、model_requirements、permissions、acceptance_criteria、evidence_refs、cost、latency、owner、last_verified_at、rollback`

狀態：candidate → testing → validated → deprecated。只有測試證據能支持 validated；使用者說「建立」不等於驗收通過。

工具替換不必改能力 ID；替換實作、模型或必要依賴時，更新版本並重測。
