# draiagent 統一署名與授權規範 v1.0.0

**標準版本**：v1.0.0  
**生效日期**：2026-09-22  
**維護者**：AI Coach 益力康陳董 | CGM Coach 血糖教練  
**時代標語**：2026 AI to Agent

---

## 概述

本規範為 draiagent 組織下的所有公開 repositories 建立統一的品牌署名、授權聲明與版本管理標準。

**核心原則**：
- 🎯 品牌身份統一
- 📋 授權清晰明確
- 🕐 時代標語貫穿
- 🔄 便於維護升級

---

## 統一署名

### 標準署名格式
```
CGM Coach 血糖教練 × AI Coach 益力康陳董
```

### 時代標語
```
2026 AI to Agent
```

### 完整簽名示例
```
CGM Coach 血糖教練 × AI Coach 益力康陳董 | 2026 AI to Agent
```

---

## 三分類授權模型

### 📚 Category A：知識內容類（15 個 Repos）

**定義**：教學課程、方法論、框架文檔、知識庫

**授權**：CC BY-SA 4.0 國際授權條款

**代表 Repos**：
- ai-to-agent-knowledge-management-method
- ai-to-agent-agency-course-zh-TW
- ai-to-agent-memory
- brainswitch-english-method-coach
- 等 11 個

**簽名模板**：

```markdown
---

## 關於本專案

**署名**：CGM Coach 血糖教練 × AI Coach 益力康陳董  
**版本**：v1.0.0  
**授權**：CC BY-SA 4.0

2026 AI to Agent
```

**LICENSE 檔案內容**：

```
Creative Commons Attribution-ShareAlike 4.0 International Public License

署名：CGM Coach 血糖教練 × AI Coach 益力康陳董 | 2026 AI to Agent

本專案採用 CC BY-SA 4.0 國際授權條款。您可自由分享、改作和商業使用，
但需保留原作者署名並採用相同授權條款分享衍生作品。

詳見：https://creativecommons.org/licenses/by-sa/4.0/deed.zh_TW
```

---

### 🔧 Category B：程式工具類（34 個 Repos）

**定義**：軟體工具、CLI、SDK、框架、MCP Server

**授權**：MIT License

**代表 Repos**：
- Visual-Agent-Design
- VAD-8A
- funasr-zh-tw-mcp
- AI-IP-Shield
- 等 30 個

**簽名模板**：

```markdown
---

## License

MIT License © 2026 AI Coach 益力康陳董 | CGM Coach 血糖教練

**Maintainers**: CGM Coach 血糖教練 × AI Coach 益力康陳董  
**Version**: v1.0.0

2026 AI to Agent
```

**LICENSE 檔案內容**：

```
MIT License

Copyright (c) 2026 AI Coach 益力康陳董, CGM Coach 血糖教練

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

Maintained by: CGM Coach 血糖教練 × AI Coach 益力康陳董 | 2026 AI to Agent
```

---

### 🏆 Category C：品牌 IP 類（1 個 Repo）

**定義**：商標、品牌框架、設計資產、未商業化框架

**授權**：保留所有權利

**代表 Repos**：
- cgm-coach-4pillar-nutrition-ip

**簽名模板**：

```markdown
---

## 權利與使用說明

品牌署名：CGM Coach 血糖教練 × AI Coach 益力康陳董。

本儲存庫未提供開源授權。就相關權利人依法享有的權利，
未經同意不授予商業使用、改作、再散布或品牌授權。
公開可閱覽不表示授予商標使用權。

2026 AI to Agent
```

**RIGHTS.md 檔案**：見 cgm-coach-4pillar-nutrition-ip/RIGHTS.md

---

## 必需檔案清單

### 每個 Repo 必須包含

- ✅ **README.md**
  - 尾部包含統一署名區段
  - 包含時代標語「2026 AI to Agent」
  
- ✅ **LICENSE** 或 **RIGHTS.md**
  - 知識類：CC BY-SA 4.0 LICENSE
  - 工具類：MIT LICENSE
  - 品牌類：RIGHTS.md
  
- ✅ **CHANGELOG.md**
  - 記錄版本與發佈日期
  - 頂部包含當前版本條目
  
- ✅ **Git Commits**
  - 包含完整的 Co-Authored-By 署名行

---

## Git Commit 規範

### 署名行格式

```
Co-Authored-By: CGM Coach 血糖教練 <cgm-coach@aiagent.tw>
Co-Authored-By: AI Coach 益力康陳董 <dr.aiagent@gmail.com>
```

### 完整 Commit 示例

```
docs: unified signature and licensing (v1.0.0)

Update README with standardized signature and version information.
Confirm LICENSE file compliance.

Co-Authored-By: CGM Coach 血糖教練 <cgm-coach@aiagent.tw>
Co-Authored-By: AI Coach 益力康陳董 <dr.aiagent@gmail.com>
```

---

## 實施檢查清單

### 新 Repo 建立時

- [ ] 1. 確定分類（知識/工具/品牌）
- [ ] 2. 複製相應的簽名模板到 README.md
- [ ] 3. 複製相應的 LICENSE 檔案
- [ ] 4. 建立初始 CHANGELOG.md
- [ ] 5. 第一次 commit 包含署名行
- [ ] 6. 驗證簽名格式正確

### 版本更新時

- [ ] 1. 更新 CHANGELOG.md 頂部新版本條目
- [ ] 2. 檢查 README.md 簽名仍完整
- [ ] 3. 驗證時代標語「2026 AI to Agent」存在
- [ ] 4. Commit 訊息包含署名行

### 定期維護（每月）

- [ ] 1. 驗證所有 repos 簽名完整
- [ ] 2. 檢查 LICENSE 檔案存在且格式正確
- [ ] 3. 檢查新增 repos 是否遵循本規範
- [ ] 4. 記錄任何偏差並修正

---

## 常見變體處理

### 官網 Repos（如 easy-cure-website）

特殊簽名：

```markdown
## 關於本網站

益力康生物科技有限公司官方網站

**組織**：EASY CURE BioTechnology | 益力康生物科技有限公司  
**官網**：www.easycure.com.tw  

**核心團隊**：
- AI Coach 益力康陳董
- CGM Coach 血糖教練

**版本**：v1.0.0  
**維護者**：CGM Coach 血糖教練 × AI Coach 益力康陳董  

2026 AI to Agent
```

### 多語言 Repos

簽名可提供雙語版本：

```markdown
---

## About | 關於本專案

**Signature | 署名**：CGM Coach 血糖教練 × AI Coach 益力康陳董  
**Version | 版本**：v1.0.0  
**License | 授權**：CC BY-SA 4.0 | MIT  
**Era | 時代**：2026 AI to Agent
```

---

## 驗證工具

### 快速驗證命令

```bash
# 檢查簽名
grep "CGM Coach 血糖教練 × AI Coach 益力康陳董" README.md

# 檢查 LICENSE
[ -f LICENSE ] && echo "✅ LICENSE exists"

# 檢查 CHANGELOG
grep "\[v" CHANGELOG.md

# 檢查時代標語
grep -r "2026 AI to Agent" README.md CHANGELOG.md
```

### 批量驗證腳本

見本規範同目錄的 `verification-tools/` 資料夾

---

## 規範版本歷史

| 版本 | 日期 | 主要內容 |
|------|------|--------|
| v1.0.0 | 2026-09-22 | 初始規範，涵蓋 50 repos 統一署名 |

---

## 相關文檔

- `COMPLETION_REPORT_v1.0.0.md` — 實施完成報告
- `MAINTENANCE_PLAN_v1.0.0.md` — 長期維護計畫
- `draiagent_unified_signature_guide_v1.0.0.md` — 詳細實施指南

---

## 聯絡與反饋

**規範制定與維護**：
- Email：dr.aiagent@gmail.com
- GitHub：draiagent organization

**反饋與改進建議**：
- GitHub Issues（該主倉庫）
- 季度審查會議

---

**© 2026 AI Coach 益力康陳董 | CGM Coach 血糖教練**  
**2026 AI to Agent**
