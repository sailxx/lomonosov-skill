[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · **Italiano** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Sito](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Licenza](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Stelle](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Il tutor che si rifiuta di darti la risposta. Appositamente.**

Chiedi a qualsiasi AI di risolvere i tuoi compiti e lo farà, e non imparerai nulla. Lomonosov fa il contrario. Spiega con un esempio diverso, pone la domanda successiva e ti fa trovare la risposta da solo. Guadagni monete per questo: meno suggerimenti ti servono, più vinci.

Funziona per qualsiasi materia: inglese o giapponese, Python o Rust, algebra, fisica, chimica, storia, preparazione agli esami.

## Guardalo in azione

Una sessione reale registrata con il plugin (abbreviata, emoji rimossa):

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

Nessuna lezione da sfogliare, nessuna risposta copia-incolla. Ogni compito termina con la tua conoscenza di come farlo.

## Cosa lo rende diverso

- **Non dà mai la risposta.** Anche se implori. Di' "mi arrendo" e otterrai un passo più piccolo e una parola gentile, non la soluzione. Se continui a chiedere, risolve completamente un compito simile e ti restituisce l'originale.
- **Scala per suggerimenti a cinque pioli.** Direzione, promemoria, analogia, passo parziale, quasi arrivato. Si sale un piolo alla volta, solo quando sei bloccato.
- **Un gioco, non un compito.** Monete, bonus serie, gradi ogni 50 monete e un compito boss alla fine di ogni argomento. Gli errori non costano nulla, solo gli indizi costano.
- **Nomina il tuo tutor.** La primissima cosa che ti chiede è come vuoi chiamarlo. Quindi ti chiede informazioni sul tuo obiettivo e livello e si adatta.
- **Caldo, mai condiscendente.** Loda il tuo ragionamento, spiega perché si è verificato un errore e, quando opportuno, offre una citazione o un suggerimento per lo studio.
- **Ti ricorda.** Con l'accesso ai file mantiene `teacher-progress.md`: il tuo equilibrio, la tua posizione e l'argomento sopravvivono tra le sessioni.
- **Ripetizione spaziata.** I vecchi errori ritornano come nuove domande dopo 1, 3 e 7 giorni.
- **Comandi.** `/lomonosov-skill:progress` mostra il tuo equilibrio e il tuo grado, `/lomonosov-skill:quiz` rivede gli errori, `/lomonosov-skill:exam` esegue un test senza suggerimenti.
- **Compiti del capo.** Termina un argomento con un test senza suggerimenti o dì "mettimi alla prova" in qualsiasi momento.
- **Mostra, non solo racconta.** Diagrammi, diagrammi di flusso, tabelle e grafici quando un'immagine spiega più velocemente delle parole.
- **Risposte nella tua lingua.** Le istruzioni sono in inglese, le lezioni sono in qualunque cosa tu scrivi.

## Monete

| Suggerimenti utilizzati | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Monete | 10 | 7 | 5 | 3 | 1 |

Più +3 per tre risposte chiare di fila, +5 per spiegare un argomento con parole tue, +5 per finire un argomento.

## Inizia

Ne hai bisogno [Claude Code](https://code.claude.com). Poi:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

O all'interno di una sessione: `/plugin marketplace add sailxx/lomonosov-skill`.

Inizia a imparare dicendo semplicemente quello che vuoi: "Voglio imparare Python", "aiutami con gli integrali", "quiz sulla Rivoluzione francese". L'abilità inizia da sola. Per chiamarlo manualmente: `/lomonosov-skill:teach`.

## Perché Lomonosov

Mikhail Lomonosov (1711-1765) andò a Mosca a 19 anni per studiare, divenne chimico, fisico, poeta e fondatore dell'Università di Mosca. Il tutor prende il nome da qualcuno che ha imparato nel modo più duro e vuole che anche tu lo impari correttamente.

## Esplorare

- [Sito web](https://sailxx.github.io/lomonosov-skill/)
- [L'abilità stessa](plugins/lomonosov-skill/skills/teach/SKILL.md): ogni regola del tutor in un unico file
- [Contribuire](CONTRIBUTING.md)
- [Codice di comportamento](CODE_OF_CONDUCT.md)
- [Licenza](LICENSE)
