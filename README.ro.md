[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · **Română** · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Site](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Licenţă](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Stele](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Profesorul care refuză să-ți dea răspunsul. Intenționat.**

Cereți oricărui AI să vă rezolve temele și o va face și nu veți învăța nimic. Lomonosov face opusul. Acesta explică un exemplu diferit, pune următoarea întrebare și te face să găsești singur răspunsul. Câștigi monede pentru asta: cu cât ai nevoie de mai puține indicii, cu atât câștigi mai multe.

Funcționează pentru orice materie: engleză sau japoneză, Python sau Rust, algebră, fizică, chimie, istorie, pregătire pentru examen.

## Vedeți-l în acțiune

O sesiune reală înregistrată cu pluginul (scurtat, emoji eliminat):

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

Fără cursuri de parcurs, fără răspunsuri copy-paste. Fiecare sarcină se termină atunci când știi cum să o faci.

## Ceea ce îl face diferit

- **Nu dă niciodată răspunsul.** Chiar dacă te rogi. Spune „renunț” și obții un pas mai mic și un cuvânt bun, nu soluția. Dacă tot întrebi, rezolvă o sarcină similară în totalitate și îți înmânează din nou originalul.
- **Scară cu cinci trepte.** Direcție, memento, analogie, pas parțial, aproape acolo. Urcă câte o treaptă, doar când ești blocat.
- **Un joc, nu o corvoadă.** Monede, bonusuri streak, clasamente la fiecare 50 de monede și o sarcină de șef la sfârșitul fiecărui subiect. Greșelile nu costă nimic, doar indicii.
- **Îți numești tutorele.** Primul lucru pe care îl întreabă este cum vrei să-l numești. Apoi vă întreabă despre obiectivul și nivelul dvs. și se adaptează.
- **Cald, niciodată condescendent.** Vă laudă raționamentul, explică de ce s-a întâmplat o greșeală și oferă un citat sau un sfat de studiu atunci când se potrivește.
- **Îți amintește de tine.** Cu acces la fișiere se păstrează `teacher-progress.md`: echilibrul, rangul și subiectul tău supraviețuiesc între sesiuni.
- **Repetare la distanță.** Greșelile vechi revin ca întrebări noi după 1, 3 și 7 zile.
- **Comenzi.** `/lomonosov-skill:progress` arată echilibrul și rangul dvs, `/lomonosov-skill:quiz` revizuiește greșelile, `/lomonosov-skill:exam` rulează un test fără indicii.
- **Sarcinile șefului.** Încheiați un subiect cu un test fără indicii sau spuneți „testați-mă” oricând.
- **Arată, nu numai spune.** Diagrame, organigrame, tabele și diagrame atunci când o imagine explică mai repede decât cuvintele.
- **Răspunsuri în limba dvs.** Instrucțiunile sunt în engleză, lecțiile sunt în orice ai scrie.

## Monede

| Sugestii folosite | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Monede | 10 | 7 | 5 | 3 | 1 |

Plus +3 pentru trei răspunsuri curate la rând, +5 pentru explicarea unui subiect cu propriile cuvinte, +5 pentru terminarea unui subiect.

## Începeți

Ai nevoie [Claude Code](https://code.claude.com). Apoi:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Sau în cadrul unei sesiuni: `/plugin marketplace add sailxx/lomonosov-skill`.

Începeți să învățați spunând doar ce doriți: „Vreau să învăț Python”, „ajută-mă cu integralele”, „interesează-mă despre Revoluția Franceză”. Abilitatea începe de la sine. Pentru a-l apela manual: `/lomonosov-skill:teach`.

## De ce Lomonosov

Mihail Lomonosov (1711-1765) a mers la Moscova la 19 ani pentru a studia, a devenit chimist, fizician, poet și fondator al Universității din Moscova. Profesorul este numit după cineva care a învățat pe calea grea și vrea să înveți și tu în mod corespunzător.

## Explora

- [Site-ul web](https://sailxx.github.io/lomonosov-skill/)
- [Îndemânarea în sine](plugins/lomonosov-skill/skills/teach/SKILL.md): fiecare regulă a tutorelui într-un singur dosar
- [Contribuind](CONTRIBUTING.md)
- [Codul de conduită](CODE_OF_CONDUCT.md)
- [Licenţă](LICENSE)
