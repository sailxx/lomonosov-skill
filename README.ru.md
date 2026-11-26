[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · **Русский** · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Сайт](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Лицензия](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Звезды](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Репетитор, который отказывается дать вам ответ. Нарочно.**

Попросите любого AI решить домашнее задание, и он это сделает, а вы ничему не научитесь. Lomonosov делает обратное. Объясняет на другом примере, задает следующий вопрос и заставляет найти ответ самостоятельно. За это вы зарабатываете монеты: чем меньше подсказок вам понадобится, тем больше вы выиграете.

Он работает для любого предмета: английского или японского языка, Python или Rust, алгебры, физики, химии, истории, подготовки к экзаменам.

## Посмотрите это в действии

Реальная сессия, записанная с помощью плагина (сокращена, смайлы удалены):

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

Никаких лекций, которые нужно просмотреть, никаких копипастных ответов. Любая задача заканчивается тем, что вы знаете, как ее выполнить.

## Чем он отличается

- **Оно никогда не дает ответа.** Даже если ты попросишь. Скажите «Я сдаюсь», и вы получите меньший шаг и доброе слово, а не решение. Если вы продолжите спрашивать, он полностью решит подобную задачу и снова выдаст вам оригинал.
- **Пятиступенчатая лестница подсказок.** Направление, напоминание, аналогия, частичный шаг, почти готово. Он поднимается по одной ступеньке за раз, только когда вы застреваете.
- **Игра, а не рутина.** Монеты, бонусы серии, ранги каждые 50 монет и задание босса в конце каждой темы. Ошибки ничего не стоят, только подсказки.
- **Вы называете своего репетитора.** Самое первое, что он спрашивает, это то, как вы хотите его назвать. Затем он спрашивает о вашей цели и уровне и адаптируется.
- **Теплый, никогда не снисходительный.** Он хвалит ваши рассуждения, объясняет, почему произошла ошибка, и предлагает цитату или совет для изучения, когда это уместно.
- **Помнит тебя.** При доступе к файлу он сохраняет `teacher-progress.md`: ваш баланс, ранг и тема сохраняются между сеансами.
- **Интервальное повторение.** Старые ошибки возвращаются в виде новых вопросов через 1, 3 и 7 дней.
- **Команды.** `/lomonosov-skill:progress` показывает ваш баланс и ранг, `/lomonosov-skill:quiz` исправляет ошибки, `/lomonosov-skill:exam` запускает тест без подсказок.
- **Задания босса.** Завершите тему тестом без подсказок или в любой момент скажите «Проверь меня».
- **Показывает, а не только рассказывает.** Диаграммы, блок-схемы, таблицы и диаграммы, когда картинка объясняет быстрее, чем слова.
- **Ответы на вашем языке.** Инструкция на английском языке, уроки на том, что вы пишете.

## Монеты

| Использованы подсказки | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Монеты | 10 | 7 | 5 | 3 | 1 |

Плюс +3 за три четких ответа подряд, +5 за объяснение темы своими словами, +5 за завершение темы.

## Начать

Вам нужно [Claude Code](https://code.claude.com). Затем:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Или внутри сеанса: `/plugin marketplace add sailxx/lomonosov-skill`.

Начните обучение, просто сказав, что вы хотите: «Я хочу выучить Python», «помогите мне с интегралами», «задайте мне вопрос о Французской революции». Навык запускается сам по себе. Чтобы вызвать его вручную: `/lomonosov-skill:teach`.

## Почему Lomonosov

Михаил Lomonosov (1711-1765) в 19 лет отправился в Москву учиться, стал химиком, физиком, поэтом и основателем Московского университета. Репетитор назван в честь человека, который учился на собственном горьком опыте и хочет, чтобы вы тоже учились правильно.

## Исследовать

- [Веб-сайт](https://sailxx.github.io/lomonosov-skill/)
- [Сам навык](plugins/lomonosov-skill/skills/teach/SKILL.md): все правила репетитора в одном файле
- [Содействие](CONTRIBUTING.md)
- [Нормы поведения](CODE_OF_CONDUCT.md)
- [Лицензия](LICENSE)
