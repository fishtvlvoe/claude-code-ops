# Token 最佳化：省錢指南

> 第 1 層：省錢 — 理解 Claude Code 的隱藏成本結構

---

## Auto Mode 分類器（隱藏成本）

每次呼叫 Edit / Write / Bash / MCP 工具時，Claude Code 暗中多發一次 API 呼叫給「分類器 LLM」：

- 分類器**繼承主對話模型**（Max + Opus = Opus 分類器）
- 每個 session 額外多付 **15–28% token**
- 使用者看不到這筆費用，但它確實發生

---

## 不觸發分類器的白名單工具（免費）

以下工具**不觸發**分類器，盡量優先使用：

```
Read, Grep, Glob, LSP, ToolSearch,
TodoWrite, TaskCreate, TaskGet, TaskUpdate, TaskList, TaskStop, TaskOutput,
AskUserQuestion, EnterPlanMode, ExitPlanMode
```

---

## 一定觸發分類器（付費，能免則免）

| 工具類型 | 說明 |
|---------|------|
| `Bash` | 執行任何 shell 指令 |
| `Edit` / `Write` | 修改或寫入檔案 |
| `WebFetch` | 抓取網頁內容 |
| `Agent` spawn | 開子代理 |
| MCP 工具 | Playwright、Telegram、Kimi、Linear、Pencil |
| `Skill` | 呼叫 Skill |
| `CronCreate` / `CronDelete` | 排程操作 |

---

## 工具替換對照表

| 不要用 | 改用 | 理由 |
|--------|------|------|
| `Bash(cat file)` | `Read` | 免費 |
| `Bash(grep pattern)` | `Grep` | 免費 |
| `Bash(find / ls)` | `Glob` | 免費 |
| `Bash(head/tail)` | `Read`（limit/offset 參數）| 免費 |
| Playwright 看網頁內容 | `WebFetch` 或 `agent-browser` | 少一次 MCP 分類器 |
| claude-mem MCP 搜已知路徑 | 直接 `Read` 記憶檔案 | 免費 |

---

## Prompt Cache 機制

### 費率
- Cache **write**：比標準 input 貴 **25%**
- Cache **read**：比標準 input 便宜 **90%**
- Max / Pro 訂閱者 TTL = **1 小時**

### 什麼能命中快取？
| 內容類型 | 能否快取 | 說明 |
|---------|---------|------|
| 系統提示（CLAUDE.md + 工具 schema）| ✅ 能 | 穩定，命中率高 |
| 對話歷史 | ❌ 不能 | 每輪都變，無法快取 |
| 圖片內容 | ❌ 不能 | 動態輸入 |

---

## Cache 殺手（避免）

以下行為會讓快取**失效**，導致重新付 write 費用：

1. **Close & Resume session** → 重建全部快取
2. **MCP server 斷線重連** → 工具排序變動，Cache key 改變
3. **Auto-compact 觸發**（~163k token）→ 對話截斷，快取失效
4. **CLAUDE.md 頻繁修改** → 系統提示改變
5. **每天第一次使用** → `currentDate` 注入改變系統提示

---

## settings.json 權限白名單

將常用路徑加入白名單，讓 Edit / Write 操作跳過分類器：

```json
{
  "permissions": {
    "allow": [
      "Read(/Users/你的路徑/**)",
      "Edit(/Users/你的路徑/skills/**)",
      "Write(/Users/你的路徑/skills/**)"
    ]
  }
}
```

> 加入白名單的路徑，Edit / Write 不再觸發 Opus 分類器，省下每次的隱藏費用。

---

## 實戰口訣

```
讀 → Read（不用 Bash cat）
搜 → Grep（不用 Bash grep）
找 → Glob（不用 Bash find）
改 → Edit（加白名單後免費）
其他 → 問自己「能不能不用 Bash？」
```
