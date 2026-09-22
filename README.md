# AI to Agent 長期記憶架構

**AI Coach 益力康陳董 | 2026 AI to Agent**

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](MEMORY.md)
[![Status](https://img.shields.io/badge/status-%E9%95%B7%E6%9C%9F%E8%A8%98%E6%86%B6%E6%96%87%E4%BB%B6-brightgreen.svg)](memory/handoffs/latest.md)
[![Lang](https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-orange.svg)](#)

版本：1.0.0｜日期：2026-08-27

從 [MEMORY.md](MEMORY.md) 開始，再讀 [最新交接](memory/handoffs/latest.md)。

此文件包落實「一核心＋六大記憶域＋四層記憶生命週期＋VAD／VAC／Agent 能力閉環」。使用者可把它交給不同模型讀取，接續具體任務。

## 目錄

| 路徑 | 用途 |
| --- | --- |
| MEMORY.md | 品牌、原則、索引與模型路由 |
| memory/identity.md | M1 身分與偏好 |
| memory/projects/ | M2 專案狀態 |
| memory/decisions/ | M3 決策與取代關係 |
| memory/knowledge/ | M4 穩定知識 |
| memory/capabilities/ | M5 能力記憶入口 |
| memory/experiences/ | M6 執行經驗 |
| memory/handoffs/ | L2 接手 Context |
| archive/raw/ | L0 已取得原話與範圍 |
| archive/sessions/ | L1 工作紀錄 |
| vad/ | VAD 草稿、驗證與淘汰區 |
| vac/ | VAC 規格、測試與版本區 |
| capabilities/registry.yaml | 按企業任務管理的唯一能力登錄 |
| capabilities/skills/、playbooks/、agents/、workflows/ | 後續能力實作位置，目前留空 |

## 跨模型交接指令

「先讀 MEMORY.md 與 memory/handoffs/latest.md，按本次任務讀相關記憶域。沿用已確認決策；不把計畫當完成、不把模板當已驗證能力。有衝突或關鍵缺口先問。」

不同模型並不會因為文件存在就自動載入；需在所在平台提供檔案或接上已授權的檢索流程。本次沒有建立自動同步服務，也沒有寫入 ChatGPT 帳號層系統記憶。

## 驗證範圍

本包檢查文字編碼、必要目錄、內部檔案連結、YAML 可讀性及封裝一致性。這不等於企業 Agent 的執行成效驗證；能力登錄保持空白。

## 🎯 draiagent 統一署名與規範 (v1.0.0)

**[2026-09-22 更新]** 本倉庫現已納入 draiagent 組織級統一署名規範框架。

### 相關文檔

所有 50 個 draiagent repositories 已完成統一署名與授權合規。相關文檔已發佈在本倉庫：

| 文檔 | 描述 |
|------|------|
| **[SIGNATURE_COMPLIANCE_STANDARD_v1.0.0.md](SIGNATURE_COMPLIANCE_STANDARD_v1.0.0.md)** | 官方規範標準：三分類授權模型（CC BY-SA / MIT / All Rights）與統一品牌署名 |
| **[MAINTENANCE_PLAN_v1.0.0.md](MAINTENANCE_PLAN_v1.0.0.md)** | 長期維護計畫：月度驗證、季度審查、年度審計，含自動化檢查程序 |
| **[COMPLETION_REPORT_v1.0.0.md](COMPLETION_REPORT_v1.0.0.md)** | 實施完成報告：Phase 1 + Phase 2，50/50 驗證（100% 完成）|

### 統一簽名

**品牌署名**：CGM Coach 血糖教練 × AI Coach 益力康陳董  
**時代標語**：2026 AI to Agent

### 實施狀態

✅ 50/50 Repositories 統一署名完成  
✅ 簽名一致性驗證通過（100%）  
✅ 授權合規性確認（100%）  
✅ 完整規範文檔已發佈

---

## 發布狀態

2026-08-27 以 public 發布至 <https://github.com/draiagent/ai-to-agent-memory>。
2026-09-22 新增 draiagent 統一規範文檔（v1.0.0）。

發布前確認：個人品牌與專案資訊沿用既有公開 repo 範圍；L0 原話節錄為使用者本人訊息；套件內無金鑰、憑證或第三方機密。日後若新增第三方資料或授權素材，仍須逐次審查後才提交。

## 授權

© 2026 益力康陳董（AI Coach 益力康陳董 | 2026 AI to Agent）。

本文件包採 [Creative Commons Attribution-NonCommercial 4.0 International（CC BY-NC 4.0）](LICENSE) 授權：可自由分享與改作，須標示來源，且**不得用於商業用途**。完整條款見 [LICENSE](LICENSE)，摘要見 <https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hant>。

`archive/raw/` 的原話節錄為使用者本人訊息，一併適用上述授權。此授權涵蓋文件內容，不授予品牌名稱、Logo 或本人肖像等識別性資產的使用權。
