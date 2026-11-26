[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · **日本語** · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![サイト](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![ライセンス](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![星](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**答えを教えてくれない家庭教師。わざとです。**

AI に宿題を解決するように依頼すると、解決されますが、何も学ぶことはできません。 Lomonosovはその逆です。別の例で説明し、次の質問をし、自分で答えを見つけさせます。それによってコインを獲得できます。必要なヒントが少ないほど、より多くの勝ちが得られます。

英語でも日本語でも、PythonでもRustでも、代数、物理学、化学、歴史、試験対策など、どんな科目にも使えます。

## 実際の動作を確認してください

プラグインを使用して記録された実際のセッション (短縮され、絵文字は削除されています):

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

流し読みする講義やコピー＆ペーストの回答はありません。すべてのタスクは、その方法を知ることで終わります。

## 何が違うのか

- **それは決して答えを与えません。** 懇願しても。 「あきらめます」と言うと、解決策ではなく、小さな一歩と優しい言葉が得られます。質問し続けると、同様のタスクを完全に解決し、元のタスクを再度渡します。
- **5段のヒントラダー。** 方向性、リマインダー、アナロジー、部分的なステップ、ほぼそこにあります。行き詰まった場合にのみ、一度に 1 段ずつ登ります。
- **雑用ではなく、ゲームです。** コイン、連続ボーナス、コイン 50 枚ごとのランク、および各トピックの最後にあるボス タスク。間違いには何のコストもかかりません。ヒントだけが役に立ちます。
- **あなたは家庭教師の名前を言います。** 最初に尋ねられるのは、それを何と呼びたいかです。次に、あなたの目標とレベルを尋ねて、適応します。
- **温かく、決して見下したりしない。** あなたの推論を賞賛し、間違いが起こった理由を説明し、適切な場合は引用や研究のヒントを提供します。
- **あなたを覚えています。** ファイルアクセスにより保持されます `teacher-progress.md`: 残高、ランク、トピックはセッション間でも存続します。
- **間隔をあけて繰り返します。** 昔の間違いは、1 日、3 日、7 日後に新鮮な質問として戻ってきます。
- **コマンド。** `/lomonosov-skill:progress` 残高とランクを表示します, `/lomonosov-skill:quiz` 間違いを修正します, `/lomonosov-skill:exam` ヒントなしのテストを実行します。
- **ボスのタスク。** ヒントなしのテストでトピックを終了するか、いつでも「テストしてください」と言いましょう。
- **伝えるだけではなく、見せる。** 図、フローチャート、表、チャートは、言葉よりも絵の方が早く説明できます。
- **あなたの言語で返信します。** 説明書は英語で、レッスンはあなたが書くものです。

## コイン

| 使用したヒント | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| コイン | 10 | 7 | 5 | 3 | 1 |

3 回連続できれいな回答をすると +3、自分の言葉でトピックを説明すると +5、トピックを終了すると +5 を加えます。

## 始めましょう

必要です [Claude Code](https://code.claude.com)。それから:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

またはセッション内で: `/plugin marketplace add sailxx/lomonosov-skill`.

「Python を学びたい」、「積分を手伝って」、「フランス革命についてクイズを出して」など、希望することを言うだけで学習を開始できます。スキルは自動的に開始されます。手動で呼び出すには: `/lomonosov-skill:teach`.

## なぜLomonosovなのか

ミハイル Lomonosov (1711-1765) は 19 歳でモスクワまで歩いて学び、化学者、物理学者、詩人となり、モスクワ大学の創設者になりました。家庭教師は、苦労して学んだ人の名前が付けられており、あなたにも正しく学んでほしいと願っています。

## 探検する

- [Webサイト](https://sailxx.github.io/lomonosov-skill/)
- [スキルそのもの](plugins/lomonosov-skill/skills/teach/SKILL.md): 家庭教師のすべてのルールを 1 つのファイルにまとめた
- [貢献する](CONTRIBUTING.md)
- [行動規範](CODE_OF_CONDUCT.md)
- [ライセンス](LICENSE)
