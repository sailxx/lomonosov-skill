[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · **한국어** · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![대지](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![특허](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![별](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**답변을 거부하는 튜터. 의도적으로.**

AI에게 숙제를 해결해달라고 요청하면 해결될 것입니다. 그러면 아무것도 배우지 못할 것입니다. Lomonosov는 그 반대입니다. 다른 예를 들어서 설명하고, 다음 질문을 하고, 스스로 답을 찾게 해줍니다. 이를 통해 코인을 얻을 수 있습니다. 필요한 힌트가 적을수록 더 많은 승리를 거둘 수 있습니다.

영어 또는 일본어, Python 또는 Rust, 대수학, 물리학, 화학, 역사, 시험 준비 등 모든 과목에 적용됩니다.

## 실제로 확인해보세요

플러그인으로 녹화된 실제 세션(축소, 이모티콘 제거):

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

훑어볼 강의도 없고, 복사하여 붙여넣을 수 있는 답변도 없습니다. 모든 작업은 수행 방법을 아는 것으로 끝납니다.

## 무엇이 다른가

- **결코 답을 주지 않습니다.** 구걸해도. "포기합니다"라고 말하면 해결책이 아닌 작은 발걸음과 친절한 말을 듣게 됩니다. 계속 물어보면 비슷한 작업을 완벽하게 해결하고 원본을 다시 건네줍니다.
- **5단 힌트 사다리.** 방향, 알림, 비유, 부분 단계, 거의 다 왔습니다. 당신이 막혔을 때만 한 번에 한 단계씩 올라갑니다.
- **자질구레한 일이 아닌 게임.** 코인, 연속 보너스, 코인 50개마다 순위가 매겨지며 각 주제 끝에 보스 과제가 있습니다. 실수에는 비용이 들지 않으며 힌트만 있으면 비용이 발생합니다.
- **당신은 당신의 교사 이름을 지정합니다.** 가장 먼저 묻는 것은 무엇을 부르고 싶은지입니다. 그런 다음 목표와 수준을 묻고 적응합니다.
- **따뜻하고 결코 거만하지 않습니다.** 당신의 추론을 칭찬하고, 실수가 발생한 이유를 설명하고, 적절할 경우 인용문이나 학습 팁을 제공합니다.
- **당신을 기억합니다.** 파일 액세스를 통해 `teacher-progress.md`: 균형, 순위 및 주제는 세션 간에 유지됩니다.
- **간격을 두고 반복합니다.** 오래된 실수는 1, 3, 7일 후에 새로운 질문으로 다시 나타납니다.
- **명령.** `/lomonosov-skill:progress` 잔액과 순위를 보여줍니다, `/lomonosov-skill:quiz` 실수를 수정하다, `/lomonosov-skill:exam` 힌트 없는 테스트를 실행합니다.
- **보스 작업.** 힌트 없는 테스트로 주제를 끝내거나 언제든지 "테스트해 보세요"라고 말하세요.
- **말뿐만 아니라 보여줍니다.** 그림이 말보다 더 빨리 설명할 수 있는 다이어그램, 순서도, 표 및 차트.
- **귀하의 언어로 답변해 드립니다.** 지침은 영어로 되어 있으며, 수업은 귀하가 작성하는 모든 내용에 포함되어 있습니다.

## 동전

| 사용된 힌트 | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| 동전 | 10 | 7 | 5 | 3 | 1 |

3번 연속으로 명확한 답변을 하면 +3, 자신의 말로 주제를 설명하면 +5, 주제를 마무리하면 +5입니다.

## 시작하기

당신은 필요 [Claude Code](https://code.claude.com). 그 다음에:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

아니면 세션 내부에서: `/plugin marketplace add sailxx/lomonosov-skill`.

"Python을 배우고 싶습니다.", "적분 문제를 도와주세요.", "프랑스 혁명에 관한 퀴즈를 냅니다." 등 원하는 내용을 말하여 학습을 시작하세요. 스킬은 저절로 시작됩니다. 수동으로 호출하려면: `/lomonosov-skill:teach`.

## 왜 Lomonosov인가?

미하일 Lomonosov(1711-1765)는 19세에 공부하기 위해 모스크바로 걸어갔고 화학자, 물리학자, 시인이자 모스크바 대학의 설립자가 되었습니다. 튜터 이름은 힘들게 배운 사람의 이름을 따서 명명되었으며, 여러분도 제대로 배우기를 바랍니다.

## 탐구하다

- [웹사이트](https://sailxx.github.io/lomonosov-skill/)
- [스킬 그 자체](plugins/lomonosov-skill/skills/teach/SKILL.md): 튜터의 모든 규칙을 하나의 파일로
- [기여](CONTRIBUTING.md)
- [행동강령](CODE_OF_CONDUCT.md)
- [특허](LICENSE)
