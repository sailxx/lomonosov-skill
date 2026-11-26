[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Polski** · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Strona](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Licencja](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Gwiazdy](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Nauczyciel, który nie chce udzielić Ci odpowiedzi. Celowo.**

Poproś dowolnego AI o rozwiązanie Twojej pracy domowej, a tak się stanie, a ty niczego się nie nauczysz. Lomonosov działa odwrotnie. Wyjaśnia na innym przykładzie, zadaje kolejne pytanie i sprawia, że ​​sam znajdziesz odpowiedź. Zarabiasz za to monety: im mniej wskazówek potrzebujesz, tym więcej wygrywasz.

Działa z każdym przedmiotem: angielskim lub japońskim, Pythonem lub Rustem, algebrą, fizyką, chemią, historią, przygotowaniem do egzaminu.

## Zobacz to w akcji

Prawdziwa sesja nagrana za pomocą wtyczki (skrócona, usunięta emoji):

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

Żadnych wykładów do przeglądania, żadnych odpowiedzi typu „kopiuj i wklej”. Każde zadanie kończy się tym, że wiesz, jak je wykonać.

## Co sprawia, że ​​jest inaczej

- **Nigdy nie daje odpowiedzi.** Nawet jeśli będziesz błagać. Powiedz „poddaję się”, a otrzymasz mniejszy krok i miłe słowo, a nie rozwiązanie. Jeśli będziesz o to pytać, rozwiąże to w pełni podobne zadanie i ponownie wręczy ci oryginał.
- **Drabina podpowiedzi pięciostopniowa.** Kierunek, przypomnienie, analogia, częściowy krok, prawie gotowe. Wspina się po szczeblach na raz, tylko wtedy, gdy utkniesz.
- **Gra, a nie obowiązek.** Monety, premie za serię, rankingi co 50 monet i zadanie bossa na końcu każdego tematu. Błędy nic nie kosztują, liczą się tylko wskazówki.
- **Podaj imię swojego nauczyciela.** Pierwszą rzeczą, o którą pyta, jest to, jak chcesz to nazwać. Następnie pyta o Twój cel i poziom, po czym dostosowuje się.
- **Ciepły, nigdy protekcjonalny.** Pochwala Twoje rozumowanie, wyjaśnia, dlaczego wydarzył się błąd, i oferuje cytat lub wskazówkę do nauki, jeśli pasuje.
- **Pamięta cię.** Dzięki dostępowi do plików zachowuje `teacher-progress.md`: Twoje saldo, ranga i temat przetrwają pomiędzy sesjami.
- **Powtarzanie w odstępach.** Stare błędy wracają w postaci nowych pytań po 1, 3 i 7 dniach.
- **Polecenia.** `/lomonosov-skill:progress` pokazuje saldo i rangę, `/lomonosov-skill:quiz` poprawia błędy, `/lomonosov-skill:exam` przeprowadza test bez podpowiedzi.
- **Zadania szefa.** Zakończ temat testem bez podpowiedzi lub w dowolnym momencie powiedz „przetestuj mnie”.
- **Pokazuje, a nie tylko opowiada.** Diagramy, schematy blokowe, tabele i wykresy, gdy obraz wyjaśnia szybciej niż słowa.
- **Odpowiedzi w Twoim języku.** Instrukcje są w języku angielskim, lekcje są w dowolnej formie, którą napiszesz.

## Monety

| Wykorzystane wskazówki | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Monety | 10 | 7 | 5 | 3 | 1 |

Plus +3 za trzy poprawne odpowiedzi z rzędu, +5 za wyjaśnienie tematu własnymi słowami, +5 za dokończenie tematu.

## Zacznij

Potrzebujesz [Claude Code](https://code.claude.com). Następnie:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Lub w sesji: `/plugin marketplace add sailxx/lomonosov-skill`.

Rozpocznij naukę, mówiąc po prostu, co chcesz: „Chcę nauczyć się Pythona”, „pomóż mi z całkami”, „przepytaj mnie o rewolucję francuską”. Umiejętność zaczyna się sama. Aby wywołać to ręcznie: `/lomonosov-skill:teach`.

## Dlaczego Lomonosov

Michaił Lomonosov (1711-1765) w wieku 19 lat wyjechał do Moskwy na studia, został chemikiem, fizykiem, poetą i założycielem Uniwersytetu Moskiewskiego. Korepetytor został nazwany na cześć osoby, która uczyła się na własnej skórze i chce, abyś Ty także nauczył się tego prawidłowo.

## Badać

- [Strona internetowa](https://sailxx.github.io/lomonosov-skill/)
- [Sama umiejętność](plugins/lomonosov-skill/skills/teach/SKILL.md): każda reguła tutora w jednym pliku
- [Wkład](CONTRIBUTING.md)
- [Kodeks postępowania](CODE_OF_CONDUCT.md)
- [Licencja](LICENSE)
