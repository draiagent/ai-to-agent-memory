# draiagent 統一署名維護計畫 v1.0.0

**生效日期**：2026-09-22  
**計畫版本**：v1.0.0  
**維護責任**：AI Coach 益力康陳董 | CGM Coach 血糖教練

---

## 目的

建立長期維護機制，確保 draiagent 組織下所有 repositories 的署名、授權、版本記錄保持一致性與合規性。

---

## 維護範圍

- **50 個現有 Repos**：已統一署名，需定期驗證
- **新增 Repos**：須在初始建立時套用本規範
- **版本更新**：重大版本發佈時檢查簽名一致性
- **授權聲明**：確保 LICENSE 與 CHANGELOG 的同步更新

---

## 預防性措施

### 1. 新 Repo 建立時

**Checklist**：
- [ ] 選擇正確的授權類型（CC BY-SA / MIT / All Rights Reserved）
- [ ] 複製相應的 README.md 簽名模板
- [ ] 複製相應的 LICENSE 檔案
- [ ] 建立 CHANGELOG.md（含初始版本條目）
- [ ] 第一次 commit 包含完整署名行

**快速命令**：
```bash
# 知識內容類 (CC BY-SA)
cat > README_SIGNATURE_TEMPLATE.md << 'EOF'

---

## 關於本專案

**署名**：CGM Coach 血糖教練 × AI Coach 益力康陳董  
**版本**：v1.0.0  
**授權**：CC BY-SA 4.0  
**時代**：2026 AI to Agent
EOF

# 工具類 (MIT)
cat > README_SIGNATURE_TEMPLATE.md << 'EOF'

---

## License

MIT License © 2026 AI Coach 益力康陳董 | CGM Coach 血糖教練

**Maintainers**: CGM Coach 血糖教練 × AI Coach 益力康陳董  
**Version**: v1.0.0  
**2026 AI to Agent**
EOF
```

### 2. 定期驗證（每月）

**第一個星期一**執行以下檢查：

```bash
#!/bin/bash
# 月度簽名檢查腳本

REPOS_DIR="$HOME/repos"
REPORT="signature_check_$(date +%Y%m%d).txt"

echo "🔍 月度簽名一致性檢查" > "$REPORT"
echo "日期：$(date)" >> "$REPORT"
echo "" >> "$REPORT"

PASS=0
FAIL=0

for repo in $(ls "$REPOS_DIR"); do
    if [ -f "$REPOS_DIR/$repo/README.md" ]; then
        if grep -q "CGM Coach 血糖教練 × AI Coach 益力康陳董" "$REPOS_DIR/$repo/README.md"; then
            ((PASS++))
            echo "✅ $repo" >> "$REPORT"
        else
            ((FAIL++))
            echo "❌ $repo — 簽名缺失" >> "$REPORT"
        fi
    fi
done

echo "" >> "$REPORT"
echo "統計：$PASS 通過，$FAIL 失敗" >> "$REPORT"
cat "$REPORT"
```

### 3. 版本更新時

**重大版本發佈（如 v1.1.0）**時：

```markdown
## [v1.1.0] - 2026-10-XX

### Changed
- [核心更新]

### Maintained by
CGM Coach 血糖教練 × AI Coach 益力康陳董 | 2026 AI to Agent
```

---

## 定期審查計畫

### 🗓️ 月度審查（每月第一個星期一）

**檢查項**：
- [ ] 所有 50 個 repos README.md 簽名完整
- [ ] LICENSE 檔案存在且格式正確
- [ ] 無新增 repos 遺漏規範
- [ ] 無簽名被意外刪除的 repos

**執行時間**：30 分鐘

**負責人**：AI Coach 益力康陳董

---

### 🗓️ 季度審查（每季第一天）

**檢查項**：
- [ ] 過去 3 個月新增 repos 數量
- [ ] 新增 repos 簽名合規率
- [ ] 版本更新情況統計
- [ ] 使用者回饋與改進建議

**執行時間**：1-2 小時

**產出物**：季度維護報告

---

### 🗓️ 年度審查（2027-01-01）

**檢查項**：
- [ ] 所有 50+ repos 簽名一致性（100%）
- [ ] 授權合規性（100%）
- [ ] 時代標語使用率（100%）
- [ ] 規範文檔更新需求

**執行時間**：4-6 小時

**產出物**：年度維護報告 + 規範文檔 v1.1.0（如需）

---

## 常見問題與解決方案

### Q1：舊 Repo 的簽名被意外刪除

**症狀**：README.md 尾部簽名區段消失

**解決步驟**：
1. 檢查 git log 找出刪除時間點
2. 恢復簽名區段（使用提供的模板）
3. 建立新 commit：`git commit -m "fix: restore signature"`
4. 驗證簽名已恢復

### Q2：LICENSE 檔案格式不對

**症狀**：LICENSE 檔案存在但內容不完整

**解決步驟**：
1. 識別授權類型（CC BY-SA 或 MIT）
2. 複製標準模板覆蓋現有 LICENSE
3. 驗證檔案編碼為 UTF-8
4. 建立新 commit：`git commit -m "fix: update LICENSE format"`

### Q3：新 Repo 遺漏簽名規範

**症狀**：新建立的 repo 沒有署名

**解決步驟**：
1. 判斷 repo 分類（知識/工具/品牌）
2. 套用相應授權與簽名模板
3. 建立/補充 CHANGELOG.md
4. 建立 amend commit 或新 commit 補充

### Q4：版本更新後簽名變動

**症狀**：某個 repo 發佈新版本後簽名格式改變

**解決步驟**：
1. 檢查 CHANGELOG.md 與 README.md 簽名區段
2. 確保時代標語「2026 AI to Agent」仍存在
3. 確認署名「CGM Coach 血糖教練 × AI Coach 益力康陳董」完整
4. 如有偏差，提交修正 commit

---

## 自動化檢查方案（CI/CD 集成）

### GitHub Actions 工作流

```yaml
name: Signature Compliance Check

on: [push, pull_request]

jobs:
  signature-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Check README Signature
        run: |
          if grep -q "CGM Coach 血糖教練 × AI Coach 益力康陳董" README.md; then
            echo "✅ README signature OK"
          else
            echo "❌ README signature missing"
            exit 1
          fi
      
      - name: Check LICENSE File
        run: |
          if [ -f LICENSE ] || [ -f RIGHTS.md ]; then
            echo "✅ LICENSE file exists"
          else
            echo "❌ LICENSE file missing"
            exit 1
          fi
      
      - name: Check Time Slogan
        run: |
          if grep -qr "2026 AI to Agent" README.md CHANGELOG.md; then
            echo "✅ Time slogan present"
          else
            echo "⚠️  Time slogan not found"
            exit 1
          fi
```

### 本地 Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "🔍 Checking signature compliance..."

# 檢查 README.md
if ! grep -q "CGM Coach 血糖教練" README.md 2>/dev/null; then
    echo "❌ README.md missing signature"
    exit 1
fi

# 檢查 LICENSE
if [ ! -f LICENSE ] && [ ! -f RIGHTS.md ]; then
    echo "❌ LICENSE file missing"
    exit 1
fi

# 檢查 CHANGELOG.md
if [ -f CHANGELOG.md ]; then
    if ! grep -q "\[v" CHANGELOG.md; then
        echo "⚠️  CHANGELOG.md has no version record"
    fi
fi

echo "✅ Signature compliance OK"
exit 0
```

安裝方法：
```bash
chmod +x .git/hooks/pre-commit
```

---

## 改進建議流程

### 發現問題時

1. **記錄**：詳細描述問題（repo 名稱、具體缺陷）
2. **分類**：判斷是簽名、授權還是版本問題
3. **修復**：套用本計畫中的解決方案
4. **回報**：更新季度審查報告中的改進項
5. **反饋**：建議規範文檔改進（如適用）

---

## 版本管理

| 版本 | 發佈日 | 主要內容 | 狀態 |
|------|--------|--------|------|
| v1.0.0 | 2026-09-22 | 初始規範與 50 repos 統一署名 | ✅ 現行 |
| v1.1.0 | TBD | 新增 CI/CD 自動檢查 | 規劃中 |
| v2.0.0 | TBD | 支援多語言簽名 | 規劃中 |

---

## 聯絡與支援

**署名規範相關問題**：
- 郵件：dr.aiagent@gmail.com
- GitHub：draiagent org

**更新與變更通知**：
- 將公佈在 draiagent 主倉庫的 ANNOUNCEMENTS.md

---

## 檢查清單範本

可複製用於月度與季度審查：

```markdown
## 月度簽名檢查 — 2026-10-XX

- [ ] README.md 簽名檢查（50/50 通過）
- [ ] LICENSE 檔案檢查（50/50 存在）
- [ ] CHANGELOG.md 檢查（50/50 有記錄）
- [ ] 新增 repos 數（___ 個）
- [ ] 新增 repos 合規率（___/___）
- [ ] 發現的問題（    列出      ）
- [ ] 改進建議（    列出      ）

**檢查人**：_______  
**檢查日期**：2026-10-XX  
**下次檢查**：2026-11-XX  
```

---

## 最終建議

1. ✅ **將本計畫文檔提交到主倉庫**
2. ✅ **設置月度提醒**（日曆事件或 cron job）
3. ✅ **啟用自動檢查**（GitHub Actions 或 pre-commit hook）
4. ✅ **建立反饋渠道**（Issues 或 Discussions）
5. ✅ **年度審查並版本更新**

---

**維護計畫版本**：v1.0.0  
**生效日期**：2026-09-22  
**下次審查**：2026-10-XX（月度）  
**下次版本更新**：2027-01-01（年度）

---

> 持續維護品牌一致性，確保每一份作品都代表 2026 AI to Agent 時代的承諾。

**計畫維護者**：CGM Coach 血糖教練 × AI Coach 益力康陳董  
**時代標語**：2026 AI to Agent 👉
