# 記憶系統：不忘指南

> 第 4 層：不忘 — 讓知識在 session 之間正確流動

---

## 記憶系統架構

```
~/.claude/projects/<專案路徑>/memory/
├── MEMORY.md              ← 索引檔（< 200 行）
├── today.md               ← 今日日誌（每日清空）
├── lessons.md             ← 錯題本（踩坑紀錄）
├── projects.md            ← 專案狀態
├── environment.md         ← 環境 / 部署資訊
├── judgment-cases.md      ← 灰色地帶判斷案例
└── <主題>.md              ← 依需要新增
```

---

## MEMORY.md 規則

- 只放**索引**，不放內容
- 每行格式：`- [標題](檔案.md) — 一句話說明`
- 每行 < 150 字元
- 總行數 < 200 行（超過會被截斷，失去導覽功能）

---

## SSOT 原則（Single Source of Truth）

每種資訊只住一個地方，違反 = 遲早不同步。

| 資訊類型 | 唯一歸屬 | 禁止寫到 |
|---------|---------|---------|
| 今日進度 | `today.md` | 其他記憶檔、claude-mem |
| 技術踩坑 / 教訓 | `lessons.md` | `today.md`、CLAUDE.md 註解 |
| 判斷案例（灰色地帶）| `judgment-cases.md` | `lessons.md`（踩坑 ≠ 判斷）|
| 專案戰略狀態 | `projects.md` | `today.md`（today = 當日進度）|
| 環境 / SSH / 部署 | `environment.md` | CLAUDE.md |
| 待辦事項 | Linear + GSD todos | memory 檔案（待辦不是記憶）|
| 工作流規則 | CLAUDE.md → `rules/` | memory 檔案（規則不是記憶）|
| Skill 開發紀錄 | 各 Skill 的 `SKILL.md` | memory 檔案 |

---

## 各記憶檔說明

### today.md — 今日日誌
- 格式：`- 做了什麼（一行摘要）`
- Session 開始時讀取，日期不對就清空
- 任務完成 / git commit 時追加一行
- 只記當天，不累積歷史

### lessons.md — 錯題本
格式：
```
## [日期] 問題標題
- 問題：
- 根因：
- 解法：
- 教訓：
- 來源：（日期 + 事件）
```
超過 30KB → 精簡舊條目。

### judgment-cases.md — 判斷案例
格式：
```
## 情境描述
- 選項 A（差）：
- 選項 B（好）：
- 為什麼 B 好：
- 通則：
```

---

## 自動化觸發規則

| 觸發時機 | 動作 |
|---------|------|
| Session 開始 | 讀取 `today.md`，日期不對就清空 |
| 任務完成 / git commit | 追加一行到 `today.md` |
| Session 結束 | 備份到 GitHub（`/備份` Skill）|
| 踩坑 / 解決 bug | 主動問用戶是否寫入 `lessons.md` |
| 灰色地帶判斷 | 寫 draft → 確認 → 存 `judgment-cases.md` |
| Context 耗盡警告（35%）| 列出重要事項 → 問是否記錄 |

---

## 搭配工具

| 工具 | 用途 | 使用頻率 |
|------|------|---------|
| `claude-mem` plugin | 跨日搜尋記憶 | 按需（不常駐）|
| `/存記憶` Skill | 跨 session 存檔 | Session 結束時 |
| `/備份` Skill | 推記憶到 GitHub | 重要更新後 |
| `/讀取` Skill | 把記憶載入當前對話 | 新 Session 接手時 |
| `/搜尋記憶` Skill | 關鍵字搜尋記憶檔案 | 找歷史資訊時 |

---

## 記憶系統健康指標

| 指標 | 健康值 | 警示 |
|------|--------|------|
| MEMORY.md 行數 | < 200 行 | 超過 → 合併或刪除舊條目 |
| lessons.md 大小 | < 30KB | 超過 → 精簡舊條目 |
| today.md 日期 | 等於今天 | 不對 → 清空重寫 |
| 同一資訊出現次數 | 只有 1 處 | 多處 → 保留 SSOT，刪其他 |

---

## 常見錯誤

```
❌ 把待辦事項寫進 lessons.md
❌ 把技術踩坑寫進 today.md
❌ MEMORY.md 超過 200 行
❌ 同一件事寫在兩個記憶檔

✅ 寫之前先查 SSOT 表
✅ MEMORY.md 只放索引
✅ 踩坑 → lessons.md
✅ 進度 → today.md
```
