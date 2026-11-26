[English](README.md) · [العربية](README.ar.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![地点](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![执照](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![星星](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**拒绝给你答案的导师。故意。**

要求任何 AI 来解决你的作业，它都会解决你的问题，但你什么也学不到。 Lomonosov则相反。它解释了一个不同的例子，提出了下一个问题，并让你自己找到答案。您可以为此赚取金币：您需要的提示越少，您赢得的奖金就越多。

它适用于任何科目：英语或日语、Python 或 Rust、代数、物理、化学、历史、考试准备。

## 查看实际效果

使用插件记录的真实会话（缩短，删除表情符号）:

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

无需浏览讲座，无需复制粘贴答案。每项任务都以您知道如何去做而告终。

## 是什么让它与众不同

- **它永远不会给出答案。** 即使你乞求。说“我放弃”，你会得到更小的一步和一句善意的话语，而不是解决方案。如果您继续询问，它会完整解决类似的任务，并再次将原始任务交给您。
- **五级提示梯。** 方向、提醒、类比、偏步，差不多了。仅当您被卡住时，它才会一次爬一级。
- **一个游戏，不是一件苦差事。** 金币、连胜奖励、每 50 个金币排名以及每个主题结束时的 boss 任务。错误不会产生任何代价，只有提示才会产生代价。
- **你给你的导师命名。** 它询问的第一件事就是你想称呼它什么。然后它会询问您的目标和水平，并进行调整。
- **温暖，从不卑鄙。** 它赞扬你的推理，解释错误发生的原因，并在合适的时候提供引用或学习技巧。
- **还记得你。** 通过文件访问，它保留 `teacher-progress.md`: 您的平衡、排名和主题在会话之间保留。
- **间隔重复。** 1、3 和 7 天后，旧错误会以新问题的形式出现。
- **命令。** `/lomonosov-skill:progress` 显示您的余额和排名, `/lomonosov-skill:quiz` 修正错误, `/lomonosov-skill:exam` 运行无提示测试。
- **老板任务。** 以无提示测试结束主题，或者随时说“测试我”。
- **展示，而不仅仅是讲述。** 当图片比文字解释得更快时，图表、流程图、表格和图表。
- **用您的语言回复。** 说明书是英文的，课程是你写的。

## 硬币

| 使用的提示 | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| 硬币 | 10 | 7 | 5 | 3 | 1 |

+3表示连续三个干净的答案，+5表示用自己的话解释一个主题，+5表示完成一个主题。

## 开始使用

你需要 [Claude Code](https://code.claude.com)。然后:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

或者在会话中: `/plugin marketplace add sailxx/lomonosov-skill`.

只需说出您想要的内容即可开始学习：“我想学习 Python”、“帮我做积分”、“问我关于法国大革命的问题”。这项技能是从它自己开始的。手动调用它: `/lomonosov-skill:teach`.

## 为什么选择Lomonosov

米哈伊尔·Lomonosov（1711-1765）19岁步行到莫斯科求学，成为化学家、物理学家、诗人和莫斯科大学的创始人。导师以一个经历过艰苦学习的人的名字命名，并希望你也能正确地学习。

## 探索

- [网站](https://sailxx.github.io/lomonosov-skill/)
- [技能本身](plugins/lomonosov-skill/skills/teach/SKILL.md): 导师的每条规则都在一个文件中
- [贡献](CONTRIBUTING.md)
- [行为守则](CODE_OF_CONDUCT.md)
- [执照](LICENSE)
