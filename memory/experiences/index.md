# M6｜Experience Memory

更新：2026-08-27

本次尚無企業任務的執行基準、成功率、延遲或成本測試資料。文件結構檢查不等於 VAD／VAC／Agent 能力驗收。

每次實際執行新增一筆 Experience：

| 欄位 | 內容 |
| --- | --- |
| run_id／date | 可追溯的執行識別與時間 |
| capability_id／version | 實際使用的能力及版本 |
| model／implementation | 模型、工具、依賴版本與設定 |
| input_ref／output_ref | 輸入與輸出的保存位置 |
| acceptance／result | 驗收標準與通過、失敗或中止結果 |
| cost／latency | 量測值及計算範圍；未量測寫 null |
| failure／repair | 失敗原因、修正方式、重測結果 |
| human_feedback | 人工觀察及覆核者；未知不填造 |
| source／evidence_ref | 可重新檢查的證據 |
| next_update | 是否修改 VAD、VAC 或能力版本 |

不要只記成功；也保留失敗樣本、例外條件與回退方式。模型間比較須用可比的任務、資料、規則與成本範圍。
