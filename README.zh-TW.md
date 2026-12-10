# user-walkthrough：新手與老手各走一遍（Claude Code skill）

[![License: MIT](https://img.shields.io/badge/License-MIT-0066FF.svg)](./LICENSE)

> **叫 AI 寫測試之前，先叫它當一次使用者。**
> 一個 Claude Code skill：派兩個代理實際打開瀏覽器操作，新手只拿網址，老手對照你的規格。· [English](./README.md)

---

## 為什麼要用

讀程式碼寫出來的測試，驗的是「程式碼說它會做的事」。
實際去點，才會撞到彈窗擋住送出鈕、最急的排在最後、手機上看不到某個欄位這類問題。

這個 skill 會讓 Claude：

1. **派一個新手**：給情境、網址和 3 到 5 個任務，不准看原始碼和規格，只看畫面，桌機手機都走一遍。
2. **派一個老手**：拿你的規格，檢查角色權限、狀態流程、計算和邊界情況。
3. **自己先驗證最嚴重的幾條**，才告訴你，免得把某個代理的誤會變成你的待辦。
4. **給你一張分好級的表**：值得修、寫進說明就好、之後再說。什麼才算對，由你決定。

它不會改你的程式，只找問題、交報告。

## 安裝

需要 [Claude Code](https://claude.com/claude-code)、Node.js，以及在你要測的專案裡裝好 Playwright：

```bash
git clone https://github.com/wuning/user-walkthrough ~/.claude/skills/user-walkthrough
cd 你的專案
npm i -D playwright
npx playwright install chromium
```

只想在某個專案用，就改 clone 到那個專案的 `.claude/skills/user-walkthrough`。更新用 `git pull`。

## 怎麼用

在 Claude Code 裡說：

- 「新手老手走一遍 http://localhost:5173」
- 「用新手視角走一遍這個原型，找易用性問題」

附上網址、你的使用者是誰，有規格就一起給。截圖和一次性腳本會放在專案的 `tmp/walkthrough-<日期>/`。

## 許願與回報問題

這是我自己做的小專案，每一則 issue 我都會看。

- **想要新功能？** [來許願](https://github.com/wuning/user-walkthrough/issues/new?template=feature_request.yml)：說說你當時想做什麼。
- **遇到問題？** [回報 bug](https://github.com/wuning/user-walkthrough/issues/new?template=bug_report.yml)，附上 Claude Code 版本和你在測什麼。

用中文或英文寫都可以。

## 出處

概念來自 Cab（CabLate）的文章〈[叫 AI 寫測試之前，先叫它當一次使用者](https://cablate.com/articles/ai-explore-before-writing-e2e-tests)〉。本 skill 是獨立實作，並在實際的原型審查中修正過。

## 其他小工具

- [Aerie](https://github.com/wuning/aerie)：Eagle 素材庫的手機檢視器。
- [Homing](https://github.com/wuning/homing)：檔案拖到 Mac 桌面的圖示上，AI 幫你改名或歸檔到對的資料夾。

## 授權

[MIT](./LICENSE)。Copyright (c) 2026 Evelyn Wu。
