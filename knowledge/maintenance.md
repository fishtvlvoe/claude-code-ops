# 系統維護：不胖指南

> 第 5 層：不胖 — 熵減清理，防止系統越跑越慢

---

## 核心哲學

> 不做大掃除，每天掃一點。
> 新增一個檔案前，先問「能不能不加」。
> 系統越精簡，越容易維護。

---

## ~/ .claude/ 可安全清理目錄

| 目錄 | 內容 | 建議頻率 |
|------|------|---------|
| `debug/` | 除錯日誌 | 每週 |
| `todos/` | 舊的 todo 記錄 | 每週 |
| `session-env/` | Session 環境快照 | 每週 |
| `shell-snapshots/` | Shell 快照 | 每週 |
| `file-history/` | 檔案修改歷史 | 每月 |
| `transcripts/` | 對話記錄 | 每月 |

清理方式（丟垃圾桶，不是永久刪除）：
```bash
trash ~/.claude/debug/*
trash ~/.claude/todos/*
trash ~/.claude/session-env/*
```

---

## 系統級清理

| 項目 | 指令 | 頻率 |
|------|------|------|
| npm 快取 | `npm cache clean --force` | 每月 |
| Homebrew 清理 | `brew cleanup` | 每次升級後 |
| 磁碟空間檢查 | `df -h` | 每週 |
| node_modules 孤兒 | `npx depcheck` | 每季 |

---

## 記憶檔案精簡規則

| 檔案 | 精簡觸發條件 | 動作 |
|------|------------|------|
| `lessons.md` | 超過 30KB | 精簡舊條目（保留結論，刪除過程）|
| `today.md` | 日期不是今天 | 清空重寫（不累積歷史）|
| `MEMORY.md` | 索引超過 200 行 | 合併或刪除舊條目 |
| `judgment-cases.md` | 超過 3 筆同類案例 | 提煉通則 → 升級到 CLAUDE.md rules |

---

## MCP 精簡原則

| 狀態 | 設定 |
|------|------|
| 每天都用 | 常駐（enabled）|
| 偶爾需要 | `disabled: true`，用時手動開 |
| 幾乎不用 | 從 settings.json 移除 |

原因：每多一個 MCP 連線 → Cache key 變長 → 快取失效機率增加 → 隱藏成本上升。

---

## claude-mem 空殼清理

**觸發條件：** 在子目錄發現只含 `<claude-mem-context>` 標籤的空殼 CLAUDE.md  
**動作：** 直接 trash（空殼無實際規則，浪費 context）  
**原則：** 每個專案只保留根目錄一個 CLAUDE.md，子目錄不需要

---

## 熵減清理 SOP

### 每次 Session 結束（30 秒）
```
□ 看一眼 today.md 有沒有多餘的內容
□ 有新建的臨時檔案嗎？能刪嗎？
□ 有空殼 CLAUDE.md 嗎？trash 掉
```

### 每週（5 分鐘）
```
□ trash ~/.claude/debug/
□ trash ~/.claude/todos/
□ trash ~/.claude/session-env/
□ df -h 確認磁碟空間
□ lessons.md 有沒有超過 30KB？
```

### 每月（15 分鐘）
```
□ trash ~/.claude/file-history/
□ trash ~/.claude/transcripts/
□ npm cache clean --force
□ brew cleanup
□ MEMORY.md 行數有沒有超過 200？
□ 有沒有 MCP 可以從 settings.json 移除？
□ 有沒有 Skill 三個月都沒用過？考慮刪除
```

---

## 新增前的自問清單

新增任何檔案 / MCP / Plugin / Skill 之前，先問：

```
□ 這個我真的每天都會用嗎？
□ 現有的工具能不能完成同樣的事？
□ 不加這個，最壞的情況是什麼？
□ 如果要加，加了之後什麼可以移除？
```

---

## 健康指標儀表板

| 指標 | 健康值 | 警示 |
|------|--------|------|
| 常駐 MCP 數量 | ≤ 3 個 | 超過 → 停用非核心 |
| MEMORY.md 行數 | < 200 行 | 超過 → 合併條目 |
| lessons.md 大小 | < 30KB | 超過 → 精簡 |
| ~/.claude/ 大小 | < 500MB | 超過 → 清理 transcripts |
| 啟用 Plugin 數量 | ≤ 5 個 | 超過 → 停用不常用的 |
