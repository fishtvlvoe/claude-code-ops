---
name: claude-code-ops
description: "Claude Code 高效運作系統 — 用 $100 Max 方案同時跑 5-6 個對話的完整配置。涵蓋 Token 優化、模型路由、記憶系統、Hooks 自動化、定期清理。觸發詞：token 優化、省 token、Claude Code 設定、高效配置。"
disable-model-invocation: true
user-invocable: true
---

# Claude Code Ops：高效運作系統

## 設計哲學：熵減

這套系統的每一個設計都遵循一個原則：
**「每次離開的時候，比來的時候更乾淨。」**

- 這個改動讓系統變簡單了嗎？→ ✅ 做
- 這個改動「以防萬一」加了東西？→ ❌ 不做
- 能刪掉嗎？→ 先刪再說
- 同一個資訊出現在兩個地方？→ 刪一個

不做大掃除，每天掃一點。

---

## GATE：強制對焦（不可跳過）

收到任務後，第一步必須：
1. 一句話複述「我理解你要設定 ___」
2. 確認用戶的方案（Max $100 / Pro $20 / 免費）和主要用途
3. 問「方向對嗎？」→ 用戶說 OK 才往下

---

## 系統總覽（10 層架構）

| 層 | 解決什麼 | 詳細內容 |
|---|---------|---------|
| 1 | 省錢 | Read knowledge/token-optimization.md |
| 2 | 省力 | Read knowledge/model-routing.md |
| 3 | 能跑 | Read knowledge/ecosystem.md |
| 4 | 不忘 | Read knowledge/memory-system.md |
| 5 | 不胖 | Read knowledge/maintenance.md |
| 6 | 好讀 | Read knowledge/claude-md-design.md |
| 7 | 自動 | Read knowledge/hooks-automation.md |
| 8 | 不斷 | Read knowledge/context-management.md |
| 9 | 交接 | Read knowledge/session-handoff.md |
| 10 | 溝通 | Read knowledge/communication.md |

用戶不需要一次做完全部。依需求 Read 對應的 knowledge 檔案。

---

## 快速開始（建議順序）

新用戶建議按這個順序設定：

1. **Token 優化**（第 1 層）→ 立即見效，省 30-50% token
2. **模型路由**（第 2 層）→ 正確分工，Opus 不再做雜事
3. **CLAUDE.md 架構**（第 6 層）→ 分層設計，預載 token 最小化
4. **記憶系統**（第 4 層）→ 跨 Session 不斷線
5. **其餘按需設定**

---

## 完成條件

- [ ] 工具成本等級已理解（免費 vs 付費）
- [ ] 模型路由已設定（Opus 規劃 / Sonnet 實作）
- [ ] CLAUDE.md 已分層（rules/ + knowledge/）
- [ ] 記憶系統已建立（MEMORY.md + 主題檔案）
- [ ] settings.json 權限白名單已設定
- [ ] 定期清理排程已建立
