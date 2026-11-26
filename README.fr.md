[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · **Français** · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Site](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Licence](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Étoiles](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Le tuteur qui refuse de vous donner la réponse. Exprès.**

Demandez à n’importe quel AI de résoudre vos devoirs et il le fera, et vous n’apprendrez rien. Le Lomonosov fait le contraire. Il explique sur un exemple différent, pose la question suivante et vous fait trouver la réponse vous-même. Vous gagnez des pièces en échange : moins vous avez besoin d'indices, plus vous gagnez.

Cela fonctionne pour n'importe quelle matière : anglais ou japonais, Python ou Rust, algèbre, physique, chimie, histoire, préparation aux examens.

## Voyez-le en action

Une vraie session enregistrée avec le plugin (raccourcie, emoji supprimé):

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

Pas de cours à parcourir, pas de réponses copiées-collées. Chaque tâche se termine par le fait que vous sachiez comment l'accomplir.

## Ce qui le rend différent

- **Cela ne donne jamais la réponse.** Même si tu mendie. Dites « J'abandonne » et vous obtenez un petit pas et un mot gentil, pas la solution. Si vous continuez à demander, il résout entièrement une tâche similaire et vous remet à nouveau l'original.
- **Échelle d'indices à cinq échelons.** Direction, rappel, analogie, pas partiel, presque là. Il monte un échelon à la fois, uniquement lorsque vous êtes bloqué.
- **Un jeu, pas une corvée.** Pièces, bonus de séquence, classement toutes les 50 pièces et une tâche de boss à la fin de chaque sujet. Les erreurs ne coûtent rien, seuls les indices coûtent cher.
- **Vous nommez votre tuteur.** La toute première chose qu’il vous demande est de savoir comment vous voulez l’appeler. Ensuite, il vous pose des questions sur votre objectif et votre niveau, et s'adapte.
- **Chaleureux, jamais condescendant.** Il fait l'éloge de votre raisonnement, explique pourquoi une erreur s'est produite et propose un devis ou un conseil d'étude le cas échéant.
- **Se souvient de toi.** Avec l'accès aux fichiers, il conserve `teacher-progress.md`: votre équilibre, votre rang et votre sujet survivent entre les sessions.
- **Répétition espacée.** Les vieilles erreurs reviennent sous forme de nouvelles questions après 1, 3 et 7 jours.
- **Commandes.** `/lomonosov-skill:progress` montre votre solde et votre classement, `/lomonosov-skill:quiz` révise les erreurs, `/lomonosov-skill:exam` exécute un test sans indice.
- **Tâches du patron.** Terminez un sujet avec un test sans indice ou dites « testez-moi » à tout moment.
- **Montre, pas seulement raconte.** Diagrammes, organigrammes, tableaux et graphiques lorsqu'une image explique plus vite que les mots.
- **Réponses dans votre langue.** Les instructions sont en anglais, les leçons sont dans tout ce que vous écrivez.

## Pièces

| Astuces utilisées | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Pièces | 10 | 7 | 5 | 3 | 1 |

Plus +3 pour trois réponses claires d'affilée, +5 pour expliquer un sujet avec vos propres mots, +5 pour terminer un sujet.

## Commencer

Vous avez besoin [Claude Code](https://code.claude.com). Alors:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Ou à l'intérieur d'une session: `/plugin marketplace add sailxx/lomonosov-skill`.

Commencez à apprendre en disant simplement ce que vous voulez : "Je veux apprendre Python", "aidez-moi avec les intégrales", "interrogez-moi sur la Révolution française". La compétence démarre toute seule. Pour l'appeler manuellement: `/lomonosov-skill:teach`.

## Pourquoi Lomonosov

Mikhaïl Lomonosov (1711-1765) partit à Moscou à 19 ans pour étudier, devint chimiste, physicien, poète et fondateur de l'Université de Moscou. Le tuteur porte le nom de quelqu'un qui a appris à ses dépens et souhaite que vous l'appreniez également correctement.

## Explorer

- [Site web](https://sailxx.github.io/lomonosov-skill/)
- [La compétence elle-même](plugins/lomonosov-skill/skills/teach/SKILL.md): toutes les règles du tuteur dans un seul fichier
- [Contribuer](CONTRIBUTING.md)
- [Code de conduite](CODE_OF_CONDUCT.md)
- [Licence](LICENSE)
