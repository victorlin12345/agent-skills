# Agent Skills

VS Code Copilot Agent Mode 的自訂 prompt skill 集合。

---

## prd-to-plan — PRD 分析與實作計畫產生器

### 功能

1. **讀取 PRD**：從 Confluence 或 Notion URL 抓取需求文件並解析
2. **搜尋相關程式碼**：在 workspace 及指定 GitHub repo 中找出相關實作
3. **分析流程**：分析資料流、影響範圍、依賴關係與風險點
4. **產出計畫**：生成結構化的 Markdown 實作計畫（含 task list、API 設計、測試計畫）

### 使用方式

**前置條件**：
- VS Code 1.99+
- GitHub Copilot 訂閱（支援 Agent Mode）

**步驟**：

1. 開啟 Copilot Chat（`⌃⌘I` / `Ctrl+Alt+I`）
2. 切換到 **Agent Mode**
3. 輸入 `/prd-to-plan` 或在 prompt 檔案清單中選擇 **prd-to-plan**

   > Prompt 檔案於 `.github/prompts/` 目錄下，VS Code 會自動識別

4. 依照提示提供：
   - PRD URL（必填）
   - GitHub Repo `owner/repo`（選填）

### 輸出

計畫檔案自動儲存至 `plans/[feature-name]-plan.md`，包含：

- PRD 摘要與待釐清問題
- 現有程式碼分析表格
- 分階段 Task list（含驗收條件）
- API 設計、資料模型草稿
- 風險評估與測試計畫

### 範例

```
使用者：
請分析這份 PRD 並產出計畫
PRD URL：https://your-company.atlassian.net/wiki/spaces/PROJ/pages/12345
GitHub Repo：your-org/your-repo

Copilot Agent：
[抓取 PRD → 搜尋程式碼 → 分析流程 → 建立 plans/feature-name-plan.md]
```

---

## 新增 Skill

在 `.github/skills/<skill-name>/` 目錄下新增 `.prompt.md` 檔案。

Prompt 檔案格式：

```markdown
---
mode: agent        # ask | edit | agent
description: 說明這個 skill 的用途
tools:
  - fetch
  - codebase
  - githubRepo
  - createFile
---

# Skill 名稱

[Prompt 內容...]
```
