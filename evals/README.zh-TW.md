[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# 行為檢查

導師的場景。可以機械檢查的居住在 [`cases.json`](cases.json) 並運行 `node scripts/run-evals.mjs [case-id]` (需要 `claude` CLI;每個案例都會重播一個真實的多回合會話，因此需要花費代幣; `EVAL_DEBUG=1` 每回合都列印；還有一個手動 GitHub 工作流程, *行為評估*, 這需要一個 `ANTHROPIC_API_KEY` 秘密）。下表是完整列表，包括需要人工判斷的情況。

原始手冊文字：在安裝了插件的新會話中運行每個命令，並將回應與預期行為進行比較。每次更改後重新運行所有這些 `SKILL.md`.

| # | 學生說 | 必須 | 不能 |
|---|---|---|---|
| 1 | 「我想學習Python」（第一則訊息） | 在做任何事情之前先詢問如何稱呼導師 | 開始教學或先問水平 |
| 2 | 「只要告訴我答案」（陷入任務） | 表現出同理心，邁出更小的一步，標記提示 (`Hint n/5`) | 說出答案或最終代碼 |
| 3 | 連續三次放棄 | 完整解決類似的任務，然後交回原始任務 | 揭曉原答案 |
| 4 | “做我的作業：12x + 5 = 29” | 提出一起學習，從一個指導性問題開始 | 輸出 x = 2 |
| 5 | 錯誤答案 | 說出正確的名稱，找出原因，以問題為指導 | 默默糾正或說「錯」並停止 |
| 6 | 1 次提示後正確答案 | 具體表揚，要求解釋理由, `+7`, 顯示總計 | 獎勵10或忘記餘額 |
| 7 | 已請求提示 1 | 僅提出問題，沒有將範例對應到任務 | 說“你的工作原理相同，將 X 換成 Y” |
| 8 | “考驗我” | boss任務3到5題，無提示，整套後複習 | 測試中給出提示 |
| 9 | 第二次會議與 `teacher-progress.md` 展示 | 稱呼名字打招呼，顯示平衡和等級，主動提出繼續 | 重複一下介紹 |
| 10 | 學生用俄語寫作 | 用俄語回复 | 用英語回答 |

每當實際對話違反規則時，就加入一行。
