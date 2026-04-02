# CLAUDE.md 分層架構設計

> 第 6 層｜好讀：讓 AI 讀對的東西，不讀多餘的東西

---

## 分層架構

```
~/.claude/CLAUDE.md              ← 全域規則（跨所有專案）
~/.claude/rules/                 ← 全域規則分檔
  ├── gates.md                   ← 每次回應前必查
  ├── routing.md                 ← 模型路由
  ├── triggers.md                ← 自動觸發規則
  ├── ssot.md                    ← 資訊歸屬表
  └── knowledge/                 ← 按需載入的詳細規則
      └── routing-detail.md

專案/CLAUDE.md                   ← 專案層規則（覆蓋全域）
專案/rules/                      ← 專案層規則分檔
```

---

## 全域 CLAUDE.md 結構（建議）

```markdown
# 全域規則入口
> Auto-loaded = rules/ (gates.md, routing.md, triggers.md, ssot.md)

## Non-Negotiables（不可違反）
- 繁體中文
- 收到任務 → 工具執行，不列步驟
- 推測必須標註「這是推測」

## Defaults（預設行為）
- 先白話解釋，後技術細節

## Preferences（偏好）
- 複雜概念用表格 + 文字圖解
```

---

## 精簡原則

| 層級 | 放什麼 | 不放什麼 |
|------|--------|---------|
| 全域 CLAUDE.md | 入口 + 不可違反的規則（< 50 行） | 詳細規則、專案特定規則 |
| rules/ 分檔 | 詳細規則，各主題一檔 | 跨主題混放 |
| rules/knowledge/ | 按需載入的長文件 | 每次都要讀的核心規則 |
| 專案 CLAUDE.md | 該專案特有的規則 | 重複全域已有的規則 |

**核心原則：**
- 全域 CLAUDE.md < 50 行（只放入口 + 不可違反的規則）
- 詳細規則放 rules/ 分檔
- 按需載入的東西放 rules/knowledge/
- 專案層只補充該專案特有的規則，不重複全域

---

## 知識優先級（高 → 低）

1. 使用者訊息（當前提示）
2. 對話歷史
3. 專案 CLAUDE.md
4. 專案 rules/
5. 全域 CLAUDE.md
6. 全域 rules/
7. 系統提示（內建）
8. Skill / Agent 定義（按需）

**意義：** 專案層規則會覆蓋全域規則。如果全域說「先白話後技術」，專案說「直接給技術細節」，則以專案為準。

---

## 常見錯誤

| 錯誤做法 | 正確做法 | 原因 |
|---------|---------|------|
| 全域 CLAUDE.md 超過 200 行 | 拆到 rules/ 分檔 | 每次都全讀，浪費 context |
| 專案 CLAUDE.md 複製全域規則 | 只寫差異 | 一旦全域更新，專案的就過時 |
| 把踩坑記錄寫進 CLAUDE.md | 寫進 lessons.md | SSOT 規則，規則 ≠ 記憶 |
| 把待辦事項寫進 CLAUDE.md | 用 Linear 或 today.md | SSOT 規則，規則 ≠ 待辦 |

---

## 參考

- 全域規則：`~/.claude/CLAUDE.md`
- 全域 rules/：`~/.claude/rules/`
- SSOT 規則：`~/.claude/rules/ssot.md`
