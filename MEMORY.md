# MEMORY.md

> **AI Coach 益力康陳董 | 2026 AI to Agent**

版本：1.0.0｜建立日期：2026-08-27｜狀態：長期記憶文件已建立；非自動記憶服務

Repository：<https://github.com/draiagent/ai-to-agent-memory>（2026-08-27 首次以 public 發布；僅為文件與版本載體，未附帶自動記憶或執行服務）

## 0. 用途與讀取順序

這是企業 AI to Agent 的長期戰略記憶入口與總索引，供人、模型與 Agent 接手工作。先讀本檔，再依任務讀取相關記憶域與最新交接；不要把所有歷史塞入每次 Context。

**記憶不是為了記住過去，而是讓下一個 Agent 不必重新學習。**

來源：[本次確認與原話](archive/raw/2026-08-27-confirmed-excerpts.md)。此版本依使用者提供的規劃建立；未宣稱讀取完整歷史、查驗 GitHub 現況或安裝自動化服務。

## 1. North Star｜最高指導原則

品牌主軸固定為 **AI Coach 益力康陳董 | 2026 AI to Agent**。

所有 Memory、Skill、Agent、Playbook、GitHub、課程、工具與架構 Update，均環繞 **VAD → VAC → AI to Agent** 的持續升級。

每次更新都問：這是否讓企業**增效、提速、降低學習曲線、降低出錯與返工成本**？不以新增工具數量當作成果。

**核心主張（兩句）：**

> VAD 讓需求、資料與流程被看見；VAC 讓成功方法被保存；專業 Agent 負責執行；Verify 確保正確；Reuse 讓企業能力持續複利。
>
> 模型會換、工具會換、Agent 會換；企業真正不能換掉的，是自己的 Know-how。

## 2. Eagle Vision｜站在巨人肩膀上的開源老鷹視野

承接大模型與開源生態的進步，善用 GitHub、MCP、Plugin、Extension、API、Skill、Agent 與社群能力，不重造所有底層。

**水漲船高、山高見遠：建立能持續吸收下一代 AI 紅利的企業能力架構。**

分層視角——上層一直換，底層持續累積：

```
大模型持續升級   Claude / GPT / Gemini / ...   ↑ 一直換
工具持續升級      Figma / Flint / Mermaid / ...  ↑ 一直換
Agent 持續升級                                   ↑ 一直換
════════════════════════════════════════════════
企業能力治理層  VAD → VAC → VERIFY → REUSE → KNOW-HOW   ← 持續累積、不換
════════════════════════════════════════════════
```

商業價值不在押注哪個巨人最後贏，而在設計一套架構，讓每一代更強的巨人都能替企業工作。

「AI 越進步，企業越快速、越精準、越省錢」是設計方向與待驗證目標，並非每次模型更新必然同時達成的保證。模型替換須做相同任務的回歸測試，納入整合、推理、人工覆核與返工成本；不合格則保留原版或回退。

## 3. Enterprise Value｜企業價值

| 核心價值 | 建議量測方式 |
| --- | --- |
| 增效 | 每人每小時驗收合格產出 |
| 提速 | 任務端到端完成時間，含等待與修正 |
| 降低學習曲線 | 新人首次獨立完成合格任務所需時間 |
| 降低出錯／返工成本 | 錯誤率、返工工時及實際費用 |

輔助指標：準確度、每件合格產出的總成本、能力重用率、規模化容量、ROI。先記錄基準、樣本、測試條件與驗收門檻，再比較升級效果；沒有量測不得編造改善比例。

## 4. VAD｜Visual Agent Design

VAD 是人與 AI／Agent 之間的視覺化需求介面，把模糊工作轉為**看得懂、做得到、可驗收**的任務。

流程：需求 → 視覺化 → 拆解 → 執行 → 測試 → 修正 → 驗證。

模型路由原則：

- 已知任務與一般 VAD 視覺化，優先採符合驗收要求的低階模型／Agent。
- 未知任務才優先使用高階模型探索；低階模型驗收失敗或能力不足時，也可升級。
- 找到成功路徑後固化 VAC，再驗證低階 Agent 是否可穩定重用。
- 高風險任務保留人工審查；高階模型不能取代權限、法遵與專業覆核。

## 5. VAC｜經驗證、可重用的 Agent 能力規格

本版沿用前稿的工作名稱 **Validated Agent Capability**；此為本方法論用語，不宣稱為產業標準。正式英文命名若有新決策，需保留修訂紀錄。

VAC 固化經 VAD 探索、測試、修正後的成功方法與驗收標準，不能只是一段 Prompt。

必備欄位：Goal、Input、Context、Visual Requirement、Workflow、Tools、Model Requirement、Output、Acceptance Criteria、Failure Conditions、Cost、Version、Test Evidence，以及來源、權限與回退方式。

VAC 可作為 Skill、Playbook、Agent、Workflow 的規格；實作可使用 MCP、API、Plugin、Extension 或 GitHub 套件。**規格、包裝形式、介接協定與來源不可混為一談。**

## 6. AI to Agent｜可執行與可交接的能力

Chat → Work → VAD → VAC → Agent，是從對話到可執行能力的教學路徑；Skill 與 A2A 依任務需要採用，不強制每項任務都有多 Agent。

Agent 依目標讀取 Context、Knowledge 與 Skill，使用授權 Tools，執行 Workflow，驗收 Output，回寫 Experience。外部寄信、行事曆、發布或其他副作用行為，仍需符合當次授權。

## 7. Six Memory Domains｜六大記憶域

**Memory = Identity + Project + Decision + Knowledge + Capability + Experience**

| 記憶域 | 保存內容 | 入口 |
| --- | --- | --- |
| M1 Identity | 角色、品牌、公開教學定位、溝通偏好 | [identity.md](memory/identity.md) |
| M2 Project | 目標、狀態、版本、來源、下一步 | [專案索引](memory/projects/index.md) |
| M3 Decision | 決策、原因、日期、影響、取代關係 | [決策紀錄](memory/decisions/2026-08-27-memory-constitution.md) |
| M4 Knowledge | 穩定方法論與可重用知識 | [架構知識](memory/knowledge/architecture.md) |
| M5 Capability | 企業已建立或待驗證的能力及其實作 | [能力記憶](memory/capabilities/index.md) |
| M6 Experience | 實際成功、失敗、成本、時間、修正證據 | [經驗記憶](memory/experiences/index.md) |

## 8. Memory Lifecycle｜四層生命週期

原則：**Lossless Capture → Lossy Distillation → Recoverable Context**。

| 層級 | 功能 | 本版入口 |
| --- | --- | --- |
| L0 Raw Archive | 保存實際取得的原始資料與來源範圍 | [本次原話節錄](archive/raw/2026-08-27-confirmed-excerpts.md) |
| L1 Session Record | 整理單次工作內容與缺口 | [工作紀錄](archive/sessions/2026-08-27.md) |
| L2 Handoff | 下一個 Agent 所需的最小充分 Context | [交接文件](memory/handoffs/latest.md) |
| L3 Canonical Knowledge | 經確認的穩定知識與決策 | [知識](memory/knowledge/architecture.md)、[決策](memory/decisions/2026-08-27-memory-constitution.md) |

四層代表資料處理階段，六域代表內容分類；兩者是不同維度。摘要保留來源指標；只取得節錄時必須標記不完整，不得宣稱已完成全歷史無損備份。

## 9. Capability Repository｜企業能力倉庫

依 **Business Task → Capability → Implementation → Source／Version → Evidence** 管理，而非單按 Plugin、Extension 或 GitHub 分堆。

主索引：[capabilities/registry.yaml](capabilities/registry.yaml)。記憶域只指向這份登錄，避免多份能力狀態互相矛盾。

會議追蹤案例涵蓋：讀取會議、辨識專案、整理紀錄、擷取決策、擷取待辦、確認 Owner、寫入 Notion、建立 Calendar Deadline、寄送 Follow-up Email、三天後檢查狀態。此處是架構案例，**不是已接通或已排程的能力**。

## 10. Update Protocol｜升級驗收

納入新模型、工具或能力前，回答：

1. 解決什麼企業問題？
2. 改善哪個 VAD？
3. 形成或升級哪個 VAC？
4. 如何改善 Agent 執行？
5. 是否更快、更準或更省？有什麼取捨與證據？
6. 是否值得納入能力倉庫？誰負責維護與回退？

更新不得跳過來源、授權、版本與驗收。沒有明確價值或證據，先留在候選區，不因熱門而升級為正式能力。

## 11. VAD → VAC → Agent 學習閉環

企業任務 → 讀取既有能力 → VAD → 執行／測試／修正 → 驗證通過 → VAC → 能力登錄 → Agent 重用 → 成效與 Experience → VAD／VAC 更新。

未知任務或既有能力不足時加入高階模型探索；失敗回到修正，不直接發布正式 VAC。模板與實施規範見 [VAD](vad/README.md)、[VAC](vac/README.md)。

## 12. Model Independence｜模型可替換

長期保留 Context、Knowledge、VAD、VAC、Skill、Capability、Decision、Experience 與 Evaluation，將模型視為可替換的智慧層。

模型可換，企業能力應留下；但不同平台的工具介面、權限、Context 容量與輸出行為不同，移轉仍須調整與重新驗收，不保證零成本相容。

## 13. Manufacturing Owner Perspective｜製造業經營者視角

公開教學立足製造業經營者的同理心，把 AI 翻譯成**人力、成本、交期、品質、良率、錯誤、學習曲線與 ROI**。

核心提問：它能替企業改善什麼？以實際經營需求建立長期能力，不只示範工具。「唯一」等排他性定位若無證據，不作為客觀事實發布。

## 14. Eagle Principle｜看遠、飛快、站穩

- **看得更遠：VAD**——看懂企業需求、趨勢與架構。
- **飛得更快：AI to Agent**——讓已驗證能力自動執行與必要協作。
- **站得更穩：VAC + Memory + Capability Repository**——保存方法、證據、交接與回退，降低人員或工具更動的衝擊。

> **站在 AI 巨人的肩膀上，用 VAD 看得更遠，用 VAC 站得更穩，讓 Agent 飛得更快。**

## 15. 記憶寫入、衝突與誠實界線

操作規範見 [記憶治理](memory/governance.md)。每筆長期記憶要有來源、狀態、日期、適用範圍與取代關係；使用者決策與實測結果分開保存。

不得把提案寫成已完成，把歷史摘要寫成目前已驗證，把文件已保存寫成所有模型已自動載入。未知事項先標記；影響範圍、權限或重大取捨時由使用者決定。

本套文件提供持久化與交接，**未建立跨模型自動同步、排程、資料庫、MCP 記憶服務或 ChatGPT 系統記憶寫入**。後續 Session 須實際讀取本檔及相關記憶，才能依此接續。

**AI Coach 益力康陳董 | 2026 AI to Agent**
