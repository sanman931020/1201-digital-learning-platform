# 數位學習平台開發規範文件

以 Agentic Coding 開發數位學習平台時，用來規範 agent 工程品質的三份文件，以及依規範開發的平台。

- **公開網站**：https://sanman931020.github.io/1201-digital-learning-platform/
- **原始碼**：https://github.com/sanman931020/1201-digital-learning-platform

## 三份規範文件

| 文件 | 內容 |
|---|---|
| [spec.md](spec.md) | 規格：要做出什麼（產品目標、功能規格編號、介面與技術規格、驗收情境） |
| [agent.md](agent.md) | 工作守則：怎麼做、什麼不能做（工作流程、品質守則、完成的定義、禁止事項） |
| [progress.md](progress.md) | 進程與進度：做到哪裡、下一步是什麼（里程碑、任務清單、驗收追蹤、工作日誌） |

## 平台
`platform/`：高一物理「干涉與繞射」線上互動教材。純前端、零依賴、可離線。

## 部署
推送到 `main` 後，GitHub Actions 會驗證題庫與語法，再發布到 GitHub Pages。

© 2026 吳三曼
