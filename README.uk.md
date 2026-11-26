[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · **Українська** · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Сайт](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Ліцензія](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Зірки](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Вихователь, який відмовляється давати вам відповідь. Навмисно.**

Попросіть будь-якого AI розв’язати ваше домашнє завдання, і воно зробить, а ви нічого не навчитеся. Lomonosov робить навпаки. Він пояснює на іншому прикладі, ставить наступне запитання та змушує вас самостійно знайти відповідь. Ви заробляєте за це монети: чим менше підказок вам потрібно, тим більше ви виграєте.

Він підходить для будь-якого предмету: англійська чи японська, Python чи Rust, алгебра, фізика, хімія, історія, підготовка до іспитів.

## Подивіться на це в дії

Реальна сесія, записана за допомогою плагіна (скорочено, емодзі видалено):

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

Немає лекцій для перегляду, жодних копі-вставлення відповідей. Кожне завдання закінчується тим, що ви знаєте, як його виконати.

## Чим він відрізняється

- **Воно ніколи не дає відповіді.** Навіть якщо благати. Скажи «Я здаюся», і ти отримаєш менший крок і добре слово, а не рішення. Якщо ви продовжуєте запитувати, він вирішує аналогічне завдання повністю і знову передає вам оригінал.
- **П'ятиступенева драбина-підказка.** Напрямок, нагадування, аналогія, частковий крок, майже досягнуто. Він піднімається по одній сходинці за раз, лише коли ви застрягли.
- **Гра, а не клопіт.** Монети, бонуси за серії, ранги кожні 50 монет і завдання для боса в кінці кожної теми. Помилки нічого не коштують, варті лише підказки.
- **Ви називаєте свого репетитора.** Перше, що він запитує, це те, як ви хочете його назвати. Потім він запитує про вашу мету та рівень і адаптується.
- **Теплий, ніколи не поблажливий.** Він хвалить ваші міркування, пояснює, чому сталася помилка, і пропонує цитату чи підказку для вивчення, коли це доречно.
- **Пам'ятає вас.** З доступом до файлів він зберігається `teacher-progress.md`: ваш баланс, ранг і тема зберігаються між сесіями.
- **Інтервал повторення.** Старі помилки повертаються як нові питання через 1, 3 і 7 днів.
- **Команди.** `/lomonosov-skill:progress` показує ваш баланс і ранг, `/lomonosov-skill:quiz` виправляє помилки, `/lomonosov-skill:exam` запускає тест без підказок.
- **Босові завдання.** Завершіть тему тестом без підказок або будь-коли скажіть «перевірте мене».
- **Показує, а не тільки розповідає.** Діаграми, блок-схеми, таблиці та діаграми, коли зображення пояснює швидше, ніж слова.
- **Відповіді вашою мовою.** Інструкції англійською мовою, уроки – як напишеш.

## Монети

| Використані підказки | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Монети | 10 | 7 | 5 | 3 | 1 |

Плюс +3 за три чисті відповіді поспіль, +5 за пояснення теми своїми словами, +5 за завершення теми.

## Почніть роботу

Вам потрібно [Claude Code](https://code.claude.com). Потім:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Або всередині сесії: `/plugin marketplace add sailxx/lomonosov-skill`.

Почніть навчання, просто сказавши те, що ви хочете: «Я хочу вивчити Python», «допоможи мені з інтегралами», «розпитай мене про Французьку революцію». Навички починаються самі по собі. Викликати його вручну: `/lomonosov-skill:teach`.

## Чому Lomonosov

Михайло Lomonosov (1711-1765) у 19 років приїхав до Москви вчитися, став хіміком, фізиком, поетом і засновником Московського університету. Репетитор названий на честь того, хто навчився важко і хоче, щоб ви також навчилися цьому належним чином.

## Досліджуйте

- [Веб-сайт](https://sailxx.github.io/lomonosov-skill/)
- [Сама майстерність](plugins/lomonosov-skill/skills/teach/SKILL.md): кожне правило репетитора в одному файлі
- [Сприяння](CONTRIBUTING.md)
- [Кодекс поведінки](CODE_OF_CONDUCT.md)
- [Ліцензія](LICENSE)
