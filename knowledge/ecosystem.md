# 生態系統設定：能跑指南

> 第 3 層：能跑 — MCP、Plugin、Skill 的精簡配置原則

---

## 核心原則

> 只裝需要的，不裝「以防萬一」的。
> 每多一個 MCP → Cache 失效風險增加 → 隱藏成本上升。

---

## 推薦 MCP 配置

### 核心（建議安裝）

| MCP | 用途 | 安裝方式 |
|-----|------|---------|
| `kimi-code` | 大範圍程式碼分析 | `npm install -g kimi-mcp-server` |

### 按需（用到再開）

| MCP | 用途 | 何時啟用 |
|-----|------|---------|
| `Playwright` | 瀏覽器自動化 | 需要操控瀏覽器時 |
| `Linear` | 專案管理 | 用 Linear 做 issue 追蹤時 |
| `Pencil` | UI 設計 | 做介面設計時 |
| `Telegram` | 訊息通知 | 需要 Telegram 整合時 |

### 不建議常駐

- 不常用的 MCP 全部在 `settings.json` 設 `disabled: true`
- 需要時再開，用完再關
- **原因**：每多一個 MCP 連線，Cache key 就變長，快取失效機率增加

---

## 推薦 Plugin 配置

| Plugin | 用途 | 建議 |
|--------|------|------|
| `php-lsp` | PHP 語言伺服器 | 寫 PHP 時開 |
| `telegram` | Telegram 整合 | 需要時開 |
| `codex` | Codex CLI 交叉驗證 | 關鍵邏輯時用 |
| `claude-mem` | 跨日記憶搜尋 | 安裝但不常駐 |

不用的 plugin 全部設 `false`。

---

## 推薦 Skills 生態

### 建立與管理
- 用 `/ssc`（Super Skills Creator）建立和管理 Skills
- 所有 Skill 加 `disable-model-invocation: true`（不用不載入）

### 使用時機分類

| 工具類型 | 用於 | 存放位置 |
|---------|------|---------|
| **Skill** | 互動式工作流、需要用戶確認的流程 | `~/.claude/skills/` |
| **Agent** | 獨立執行的專家任務、複雜分析 | `~/.claude/agents/` |
| **Hook** | 事件觸發的自動化（SessionStart/End）| `settings.json` |

### 關鍵 Skills 清單
| Skill | 用途 |
|-------|------|
| `/gsd:plan-phase` | 規劃新階段 |
| `/gsd:execute-phase` | 執行階段計畫 |
| `/gsd:verify-work` | 驗收成果 |
| `/sla:develop` | 正式開發流程 |
| `/存記憶` | 跨 session 記憶存檔 |
| `/健檢` | 系統快速健康檢查 |

---

## settings.json 關鍵設定

```json
{
  "language": "zh-TW",
  "env": {
    "ENABLE_LSP_TOOL": "1"
  },
  "permissions": {
    "allow": [
      "Read(/Users/你的路徑/**)",
      "Edit(/Users/你的路徑/skills/**)",
      "Write(/Users/你的路徑/skills/**)"
    ]
  }
}
```

### MCP 停用範例
```json
{
  "mcpServers": {
    "playwright": {
      "disabled": true
    },
    "linear-server": {
      "disabled": true
    }
  }
}
```

---

## 常見配置問題

| 問題 | 根因 | 解法 |
|------|------|------|
| Cache 一直失效 | MCP 太多，排序不穩定 | 停用非常駐 MCP |
| Session 變慢 | Plugin 太多，啟動開銷大 | 只留常用 Plugin |
| 工具找不到 | Skill 未安裝或 disabled | 用 `/ssc` 檢查 |
| 子代理繼承 Opus | Agent 沒指定 model | 明確加 `model="sonnet"` |

---

## 生態系健康檢查清單

```
□ MCP 數量 ≤ 3 個常駐
□ 不用的 Plugin 已設 false
□ 所有 Skill 有 disable-model-invocation: true
□ settings.json 有語言設定（zh-TW）
□ 常用路徑已加入 permissions.allow
□ 子代理都有指定 model 參數
```
