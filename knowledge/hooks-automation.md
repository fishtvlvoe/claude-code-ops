# Hooks 自動化

> 第 7 層｜自動：讓系統自己做事，不靠 Claude 記得

---

## Hooks 是什麼

settings.json 裡的 Shell 指令，在特定事件觸發時自動執行。

**特點：**
- 零 token 成本（不經過 Claude）
- 由 harness 層直接執行
- 可用 matcher 過濾特定工具

---

## 建議 Hooks 配置

### SessionStart（開始時）

```json
{
  "matcher": "",
  "hooks": [{
    "type": "command",
    "command": "node ~/.claude/scripts/hooks/session-start.js"
  }]
}
```

用途：載入記憶、檢查更新、注入上下文

---

### SessionEnd（結束時）

```json
{
  "matcher": "",
  "hooks": [{
    "type": "command",
    "command": "bash ~/.claude/scripts/hooks/memory-github-sync.sh"
  }]
}
```

用途：備份記憶到 GitHub、清理暫存

---

### PreToolUse（工具執行前）

**攔截危險 git 操作：**

```json
{
  "matcher": "Bash",
  "hooks": [{
    "type": "command",
    "command": "node ~/.claude/scripts/hooks/pre-push-check.js"
  }]
}
```

用途：攔截危險 git 操作（force push、reset --hard）

**防止寫入敏感檔案：**

```json
{
  "matcher": "Edit|Write",
  "hooks": [{
    "type": "command",
    "command": "node ~/.claude/scripts/hooks/write-guard.js"
  }]
}
```

用途：防止寫入敏感檔案（.env、credentials）

---

### PreCompact（壓縮前）

```json
{
  "matcher": "",
  "hooks": [{
    "type": "command",
    "command": "node ~/.claude/scripts/hooks/pre-compact.js"
  }]
}
```

用途：壓縮前保存重要資訊

---

## 可用事件完整列表

| 事件 | 觸發時機 |
|------|---------|
| SessionStart | Session 開始 |
| SessionEnd | Session 結束 |
| UserPromptSubmit | 用戶送出訊息 |
| PreCompact | Context 壓縮前 |
| PreToolUse | 工具執行前（可加 matcher 過濾） |
| PostToolUse | 工具執行後 |
| Stop | AI 回應完成後 |
| PostToolUseFailure | 工具失敗後 |
| PermissionRequest | 權限請求時 |

---

## Hook 撰寫原則

- 純 Shell / Node 腳本，不呼叫 Claude
- 快速執行（< 10 秒）
- 失敗不阻塞主流程（exit 0）
- matcher 用 `|` 分隔多個工具名

---

## 常見應用場景

| 場景 | 事件 | 做什麼 |
|------|------|--------|
| 記憶備份 | SessionEnd | push 到 GitHub |
| 安全防護 | PreToolUse(Bash) | 攔截危險 git 指令 |
| 檔案保護 | PreToolUse(Edit/Write) | 檢查是否為敏感檔案 |
| 上下文注入 | SessionStart | 載入 today.md、lessons.md |
| 壓縮前備份 | PreCompact | 保存當前重要狀態 |

---

## 設定位置

```
~/.claude/settings.json          ← 全域 hooks（所有專案）
專案/.claude/settings.json       ← 專案層 hooks（僅該專案）
```

使用 `/update-config` Skill 修改設定，避免手動編輯 JSON。
