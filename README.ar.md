[English](README.md) · **العربية** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![موقع](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![رخصة](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![النجوم](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**المعلم الذي يرفض أن يعطيك الجواب. عن قصد.**

اطلب من أي AI حل واجبك المنزلي وسيقوم بذلك، ولن تتعلم شيئًا. Lomonosov يفعل العكس. فهو يشرح بمثال مختلف، ويطرح السؤال التالي، ويجعلك تجد الإجابة بنفسك. تكسب عملات معدنية مقابل ذلك: كلما قل عدد التلميحات التي تحتاجها، كلما فزت أكثر.

إنه مناسب لأي موضوع: الإنجليزية أو اليابانية، أو Python أو Rust، أو الجبر، أو الفيزياء، أو الكيمياء، أو التاريخ، أو الإعداد للامتحان.

## شاهده على أرض الواقع

جلسة حقيقية مسجلة باستخدام البرنامج المساعد (مختصرة، تمت إزالة الرموز التعبيرية):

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

لا توجد محاضرات لتصفحها، ولا نسخ ولصق إجابات. تنتهي كل مهمة بمعرفة كيفية القيام بها.

## ما الذي يجعلها مختلفة

- **لا يعطي الجواب أبدا.** حتى لو توسلت. قل "أنا أستسلم" وستحصل على خطوة أصغر وكلمة طيبة، وليس الحل. إذا واصلت السؤال، فإنه يحل مهمة مماثلة بالكامل ويسلمك النسخة الأصلية مرة أخرى.
- **سلم تلميح من خمس درجات.** الاتجاه، والتذكير، والتشبيه، والخطوة الجزئية، تكاد تكون موجودة. إنه يتسلق درجة واحدة في كل مرة، فقط عندما تكون عالقًا.
- **لعبة وليست عملاً روتينيًا.** العملات المعدنية والمكافآت المتتالية تصنف كل 50 قطعة نقدية ومهمة رئيس في نهاية كل موضوع. الأخطاء لا تكلف شيئا، فقط التلميحات تفعل.
- **قمت بتسمية معلمك.** أول شيء يسألك هو ماذا تريد أن تسميه. ثم يسألك عن هدفك ومستواك، ويتكيف.
- **دافئة، لا تتنازل أبدًا.** إنه يشيد بمنطقك، ويشرح سبب حدوث الخطأ، ويقدم اقتباسًا أو نصيحة دراسية عندما يكون ذلك مناسبًا.
- **يتذكرك.** مع الوصول إلى الملف فإنه يحتفظ `teacher-progress.md`: يبقى رصيدك ورتبتك وموضوعك بين الجلسات.
- **التكرار المتباعد.** تعود الأخطاء القديمة كأسئلة جديدة بعد يوم و3 و7 أيام.
- **الأوامر.** `/lomonosov-skill:progress` يظهر رصيدك ورتبتك, `/lomonosov-skill:quiz` يراجع الأخطاء, `/lomonosov-skill:exam` يجري اختبارًا خاليًا من التلميحات.
- **مهام رئيسه.** قم بإنهاء الموضوع باختبار خالٍ من التلميحات، أو قل "اختبرني" في أي وقت.
- **يظهر، لا يحكي فقط.** المخططات والمخططات الانسيابية والجداول والرسوم البيانية عندما تشرح الصورة بشكل أسرع من الكلمات.
- **الردود بلغتك.** التعليمات باللغة الإنجليزية، والدروس في كل ما تكتبه.

## عملات معدنية

| التلميحات المستخدمة | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| عملات معدنية | 10 | 7 | 5 | 3 | 1 |

بالإضافة إلى +3 لثلاث إجابات واضحة متتالية، +5 لشرح موضوع ما بكلماتك الخاصة، +5 لإنهاء الموضوع.

## ابدأ

تحتاج [Claude Code](https://code.claude.com). ثم:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

أو داخل الجلسة: `/plugin marketplace add sailxx/lomonosov-skill`.

ابدأ التعلم بمجرد قول ما تريد: "أريد أن أتعلم بايثون"، "ساعدني في التكاملات"، "أختبرني في الثورة الفرنسية". تبدأ المهارة من تلقاء نفسها. لنسميها يدويا: `/lomonosov-skill:teach`.

## لماذا Lomonosov

ذهب ميخائيل Lomonosov (1711-1765) إلى موسكو وهو في التاسعة عشرة من عمره للدراسة، وأصبح كيميائيًا وفيزيائيًا وشاعرًا ومؤسس جامعة موسكو. تم تسمية المعلم على اسم شخص تعلم بالطريقة الصعبة، ويريدك أن تتعلمه بشكل صحيح أيضًا.

## يستكشف

- [موقع إلكتروني](https://sailxx.github.io/lomonosov-skill/)
- [المهارة نفسها](plugins/lomonosov-skill/skills/teach/SKILL.md): كل قواعد المعلم في ملف واحد
- [المساهمة](CONTRIBUTING.md)
- [مدونة لقواعد السلوك](CODE_OF_CONDUCT.md)
- [رخصة](LICENSE)
