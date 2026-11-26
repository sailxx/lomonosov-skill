[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![地點](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![執照](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![星星](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**拒絕給你答案的導師。故意。**

要求任何 AI 來解決你的作業，它都會解決你的問題，但你什麼都學不到。 Lomonosov則相反。它解釋了一個不同的例子，提出了下一個問題，並讓你自己找到答案。您可以為此賺取金幣：您需要的提示越少，您贏得的獎金就越多。

它適用於任何科目：英語或日語、Python 或 Rust、代數、物理、化學、歷史、考試準備。

## 查看實際效果

使用插件記錄的真實會話（縮短，刪除表情符號）:

```text
You      I'm Vlad. I want to build a Telegram bot. Complete beginner, short tasks please.

Prof     Great, Vlad! A Telegram bot is a perfect first goal. Bots are mostly small Python
         pieces that read a message and send a reply.

         Mini goal for today: make Python say something.

         Example:
         print("Good morning")
         Python shows `Good morning`. `print` is a command, the parentheses hold what to
         show, and the quotes mark it as text.

         Task 1: Write one line of code that makes Python show the text `Hi, Vlad!`

         Type your line, and don't worry if you're unsure. A wrong try costs nothing. Total:
         0

You      I have no idea how to start

Prof     No problem, that's what hints are for.

         Hint 1/5: Look at the example again and answer these two questions:
         - Which word in the example tells Python to show something?
         - Which part of the example is the text that gets shown?

         Your task has its own text to show. What do you think changes between the example
         and your line?

         You can still earn 7 coins for solving it now.

You      Is it the one with quotes? name = Vlad

Prof     Half of that is right. Yes, the part in quotes is the text Python shows.

         `name = Vlad` is a real Python idea (storing a value), and we'll get to it soon. But
         it doesn't show anything on screen yet, so it's a different tool from the one this
         task needs.

         Two small questions:
         - In the example, which word comes before the parentheses and tells Python to *show*
         something?
         - Your text is `Hi, Vlad!`. Where does it go relative to that word and the
         parentheses?

         Try writing a line from those pieces. I'm not counting this as a hint, so you can
         still earn 7 coins.
```

無需瀏覽講座，無需複製貼上答案。每項任務都以您知道如何做而告終。

## 是什麼讓它與眾不同

- **它永遠不會給出答案。** 即使你乞求。說“我放棄”，你會得到更小的一步和一句善意的話語，而不是解決方案。如果您繼續詢問，它將完整解決類似的任務，並再次將原始任務交給您。
- **五級提示梯。** 方向、提醒、類比、偏步，差不多了。只有當您被卡住時，它才會一次爬一級。
- **一個遊戲，不是一件苦差事。** 金幣、連勝獎勵、每 50 個金幣排名以及每個主題結束時的 boss 任務。錯誤不會產生任何代價，只有提示才會產生代價。
- **你為你的導師命名。** 它詢問的第一件事就是你想稱呼它什麼。然後它會詢問您的目標和水平，並進行調整。
- **溫暖，從不卑鄙。** 它讚揚你的推理，解釋錯誤發生的原因，並在適當的時候提供引用或學習技巧。
- **還記得你。** 透過文件訪問，它保留 `teacher-progress.md`: 您的平衡、排名和主題在會話之間保留。
- **間隔重複。** 1、3 和 7 天后，舊錯誤會以新問題的形式出現。
- **命令。** `/lomonosov-skill:progress` 顯示您的餘額和排名, `/lomonosov-skill:quiz` 修正錯誤, `/lomonosov-skill:exam` 執行無提示測試。
- **老闆任務。** 以無提示測試結束主題，或隨時說「測試我」。
- **展示，而不僅僅是講述。** 當圖片比文字解釋得更快時，圖表、流程圖、表格和圖表。
- **用您的語言回覆。** 說明書是英文的，課程是你寫的。

## 硬幣

| 使用的提示 | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| 硬幣 | 10 | 7 | 5 | 3 | 1 |

+3表示連續三個乾淨的答案，+5表示用自己的話解釋一個主題，+5表示完成一個主題。

## 開始使用

你需要 [Claude Code](https://code.claude.com)。然後:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

或在會話中: `/plugin marketplace add sailxx/lomonosov-skill`.

只要說出您想要的內容即可開始學習：「我想學習 Python」、「幫我做分數」、「問我關於法國大革命的問題」。這項技能是從它自己開始的。手動調用它: `/lomonosov-skill:teach`.

## 為什麼選擇Lomonosov

米哈伊爾·Lomonosov（1711-1765）19歲步行到莫斯科求學，成為化學家、物理學家、詩人和莫斯科大學的創始人。導師以一個經歷過艱苦學習的人的名字命名，並希望你也能正確地學習。

## 探索

- [網站](https://sailxx.github.io/lomonosov-skill/)
- [技能本身](plugins/lomonosov-skill/skills/teach/SKILL.md): 導師的每條規則都在一個文件中
- [貢獻](CONTRIBUTING.md)
- [行為守則](CODE_OF_CONDUCT.md)
- [執照](LICENSE)
