[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · **Deutsch** · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Website](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Lizenz](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Sterne](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Der Tutor, der sich weigert, Ihnen die Antwort zu geben. Mit Absicht.**

Bitten Sie einen AI, Ihre Hausaufgaben zu lösen, und er wird es tun, und Sie werden nichts lernen. Lomonosov macht das Gegenteil. Es erklärt anhand eines anderen Beispiels, stellt die nächste Frage und lässt Sie die Antwort selbst finden. Dafür erhältst du Münzen: Je weniger Hinweise du brauchst, desto mehr gewinnst du.

Es funktioniert für jedes Fach: Englisch oder Japanisch, Python oder Rust, Algebra, Physik, Chemie, Geschichte, Prüfungsvorbereitung.

## Sehen Sie es in Aktion

Eine mit dem Plugin aufgezeichnete echte Sitzung (gekürzt, Emoji entfernt):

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

Keine Vorträge zum Überfliegen, keine Antworten zum Kopieren und Einfügen. Jede Aufgabe endet damit, dass Sie wissen, wie es geht.

## Was macht es anders?

- **Es gibt nie die Antwort.** Auch wenn du bettelst. Sagen Sie „Ich gebe auf“ und Sie erhalten einen kleineren Schritt und ein freundliches Wort, nicht die Lösung. Fragt man weiter, löst es eine ähnliche Aufgabe komplett und überreicht einem wieder das Original.
- **Hinweisleiter mit fünf Sprossen.** Richtung, Erinnerung, Analogie, Teilschritt, fast geschafft. Es steigt nur dann eine Sprosse nach der anderen, wenn Sie nicht weiterkommen.
- **Ein Spiel, keine lästige Pflicht.** Münzen, Streak-Boni, Ränge alle 50 Münzen und eine Boss-Aufgabe am Ende jedes Themas. Fehler kosten nichts, nur Hinweise.
- **Sie benennen Ihren Nachhilfelehrer.** Das allererste, was gefragt wird, ist, wie Sie es nennen möchten. Dann fragt es nach Ihrem Ziel und Niveau und passt sich an.
- **Herzlich, niemals herablassend.** Es lobt Ihre Argumentation, erklärt, warum ein Fehler passiert ist, und bietet bei Bedarf ein Zitat oder einen Lerntipp.
- **Erinnert sich an dich.** Bei Dateizugriff bleibt es bestehen `teacher-progress.md`: Ihr Gleichgewicht, Ihr Rang und Ihr Thema bleiben zwischen den Sitzungen bestehen.
- **Abstandswiederholung.** Alte Fehler kommen nach 1, 3 und 7 Tagen als neue Fragen zurück.
- **Befehle.** `/lomonosov-skill:progress` zeigt Ihr Guthaben und Ihren Rang an, `/lomonosov-skill:quiz` korrigiert Fehler, `/lomonosov-skill:exam` führt einen hinweisfreien Test durch.
- **Boss-Aufgaben.** Beenden Sie ein Thema mit einem Test ohne Hinweis oder sagen Sie jederzeit „Testen Sie mich“.
- **Zeigt, nicht nur erzählt.** Diagramme, Flussdiagramme, Tabellen und Diagramme, wenn ein Bild schneller erklärt als Worte.
- **Antworten in Ihrer Sprache.** Die Anweisungen sind auf Englisch, die Lektionen in dem, was Sie schreiben.

## Münzen

| Verwendete Hinweise | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Münzen | 10 | 7 | 5 | 3 | 1 |

Plus +3 für drei saubere Antworten hintereinander, +5 für die Erklärung eines Themas in eigenen Worten, +5 für den Abschluss eines Themas.

## Fangen Sie an

Du brauchst [Claude Code](https://code.claude.com). Dann:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Oder innerhalb einer Sitzung: `/plugin marketplace add sailxx/lomonosov-skill`.

Beginnen Sie mit dem Lernen, indem Sie einfach sagen, was Sie wollen: „Ich möchte Python lernen“, „Hilf mir mit Integralen“, „Befrage mich zur Französischen Revolution“. Die Fertigkeit beginnt von selbst. Um es manuell aufzurufen: `/lomonosov-skill:teach`.

## Warum Lomonosov

Mikhail Lomonosov (1711-1765) ging mit 19 Jahren zum Studium nach Moskau, wurde Chemiker, Physiker, Dichter und Gründer der Moskauer Universität. Der Nachhilfelehrer ist nach jemandem benannt, der auf die harte Tour gelernt hat, und möchte, dass Sie es auch richtig lernen.

## Erkunden

- [Webseite](https://sailxx.github.io/lomonosov-skill/)
- [Die Fähigkeit selbst](plugins/lomonosov-skill/skills/teach/SKILL.md): Jede Regel des Tutors in einer Datei
- [Mitwirken](CONTRIBUTING.md)
- [Verhaltenskodex](CODE_OF_CONDUCT.md)
- [Lizenz](LICENSE)
