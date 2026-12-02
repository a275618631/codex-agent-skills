# 技術地圖

本文件把公開的五個 Agent Skill、驗證工具和交付方法放在同一張圖上，方便沿著證據閱讀。Skill 描述工作方法，實際檔案讀寫與外部權限仍由執行平台提供。

## 系統形狀

```text
需求與風險條件
        |
        v
preventive-repair --> workflow-automation-agent --> pr-review-agent
        |                         |                       |
        +--> portable-tool-delivery ----------------------+
                                  |
                                  v
                         output-contract（交付收據）
                                  |
                                  v
                       PowerShell validator + regression tests
```

## 技術與工具

| 層次 | 技術／工具 | Repo 證據 | 用途 |
| --- | --- | --- | --- |
| Skill 契約 | Markdown `SKILL.md` | `skills/*/SKILL.md` | 以觸發條件、邊界、驗收條件描述可重用流程 |
| 格式驗證 | PowerShell | `scripts/validate.ps1` | 檢查目錄、front matter、必要段落與常見敏感檔案模式 |
| 回歸測試 | PowerShell test script | `tests/validate.Tests.ps1` | 驗證正常 Skill、缺欄位與敏感內容等案例 |
| CI | GitHub Actions、Windows runner | `.github/workflows/validate.yml` | 在 push 與 pull request 執行格式與回歸檢查 |
| 交付紀錄 | Markdown output contract | `skills/output-contract/SKILL.md` | 固定留下修改、驗證、風險與下一步 |
| 跨機交付 | Markdown 指引 | `skills/portable-tool-delivery/`, `docs/` | 讓工具移植時保留輸入、權限、復原和驗證邊界 |

## 規劃方法

1. 先用 `preventive-repair` 確認失效原因、影響範圍和復原方式。
2. 需要自動化時，以 `workflow-automation-agent` 定義輸入、重複事件、核准點和失敗處理。
3. 跨電腦或非工程使用者交付時，補上 `portable-tool-delivery` 的環境與回復條件。
4. 變更送審前交給 `pr-review-agent` 檢查功能、回歸、安全與測試缺口。
5. 用 `output-contract` 產出可核對的收尾紀錄。
6. 由 PowerShell 驗證器和 CI 把上述契約轉成可重跑的檢查。

## 證據與公開邊界

公開內容是可重用的流程規則、合成範例和驗證器。它沒有個人憑證、特定電腦備份、登入狀態或外部服務權限。CI 的驗證結果應以當次 workflow run 為準，文件中的 Skill 數量是目前目錄中的五個項目。
