[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **Čeština** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![místo](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Licence](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![hvězdy](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Učitel, který vám odmítá dát odpověď. Záměrně.**

Požádejte kteroukoli AI, aby vyřešila váš domácí úkol a ono to udělá, a nic se nenaučíte. Lomonosov dělá opak. Vysvětlí to na jiném příkladu, položí další otázku a přiměje vás, abyste našli odpověď sami. Vyděláváte za to mince: čím méně tipů potřebujete, tím více vyhrajete.

Funguje pro jakýkoli předmět: angličtina nebo japonština, Python nebo Rust, algebra, fyzika, chemie, historie, příprava na zkoušky.

## Podívejte se na to v akci

Skutečná relace zaznamenaná pomocí pluginu (zkrácená, emotikony odstraněny):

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

Žádné přednášky k přelétání, žádné kopírování a vkládání odpovědí. Každý úkol končí tím, že víte, jak na to.

## Čím se liší

- **Nikdy nedává odpověď.** I když prosíš. Řekněte „vzdávám se“ a dostanete menší krok a laskavé slovo, nikoli řešení. Pokud se budete ptát dál, vyřeší podobný úkol v plném rozsahu a předá vám znovu originál.
- **Pětistupňový nápovědní žebřík.** Směr, připomínka, analogie, dílčí krok, téměř tam. Stoupá o jednu příčku po druhé, pouze když jste zaseknutí.
- **Hra, ne fuška.** Mince, bonusy, hodnocení každých 50 mincí a úkol šéfa na konci každého tématu. Chyby nic nestojí, jen narážky.
- **Jmenujete svého učitele.** Úplně první věc, na kterou se ptá, je, jak tomu chcete říkat. Poté se zeptá na váš cíl a úroveň a přizpůsobí se.
- **Teplý, nikdy blahosklonný.** Pochválí vaši úvahu, vysvětlí, proč se stala chyba, a když se to hodí, nabídne citát nebo tip na studium.
- **Pamatuje si vás.** S přístupem k souboru to zachovává `teacher-progress.md`: vaše rovnováha, hodnost a téma přežívají mezi relacemi.
- **Rozložené opakování.** Staré chyby se vrátí jako nové otázky po 1, 3 a 7 dnech.
- **Příkazy.** `/lomonosov-skill:progress` ukazuje vaši rovnováhu a hodnost, `/lomonosov-skill:quiz` reviduje chyby, `/lomonosov-skill:exam` spustí test bez nápovědy.
- **Šéfové úkoly.** Ukončete téma testem bez nápovědy nebo kdykoli řekněte „otestujte mě“.
- **Ukazuje, nejen vypráví.** Diagramy, vývojové diagramy, tabulky a grafy, když obrázek vysvětluje rychleji než slova.
- **Odpovědi ve vašem jazyce.** Pokyny jsou v angličtině, lekce jsou v čemkoli, co napíšete.

## mince

| Použité rady | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| mince | 10 | 7 | 5 | 3 | 1 |

Plus +3 za tři čisté odpovědi za sebou, +5 za vysvětlení tématu vlastními slovy, +5 za dokončení tématu.

## Začněte

Potřebujete [Claude Code](https://code.claude.com). Pak:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Nebo v rámci relace: `/plugin marketplace add sailxx/lomonosov-skill`.

Začněte se učit tím, že řeknete, co chcete: „Chci se naučit Python“, „Pomozte mi s integrály“, „Kvíz mě o francouzské revoluci“. Dovednost začíná sama od sebe. Chcete-li to zavolat ručně: `/lomonosov-skill:teach`.

## Proč Lomonosov

Michail Lomonosov (1711-1765) šel v 19 letech do Moskvy studovat, stal se chemikem, fyzikem, básníkem a zakladatelem Moskevské univerzity. Lektor je pojmenován po někom, kdo se učil těžce, a chce, abyste se to také pořádně naučili.

## Prozkoumat

- [webové stránky](https://sailxx.github.io/lomonosov-skill/)
- [Sama dovednost](plugins/lomonosov-skill/skills/teach/SKILL.md): každé pravidlo tutora v jednom souboru
- [Přispívání](CONTRIBUTING.md)
- [Kodex chování](CODE_OF_CONDUCT.md)
- [Licence](LICENSE)
