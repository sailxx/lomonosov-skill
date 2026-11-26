[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Ελληνικά** · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Τοποθεσία](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Αδεια](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![αστέρια](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Ο δάσκαλος που αρνείται να σου δώσει την απάντηση. Επίτηδες.**

Ζητήστε από οποιοδήποτε AI να λύσει την εργασία σας και θα το κάνει, και δεν θα μάθετε τίποτα. Το Lomonosov κάνει το αντίθετο. Εξηγεί σε ένα διαφορετικό παράδειγμα, θέτει την επόμενη ερώτηση και σας κάνει να βρείτε την απάντηση μόνοι σας. Κερδίζετε κέρματα για αυτό: όσο λιγότερες συμβουλές χρειάζεστε, τόσο περισσότερα κερδίζετε.

Λειτουργεί για οποιοδήποτε μάθημα: Αγγλικά ή Ιαπωνικά, Python ή Rust, άλγεβρα, φυσική, χημεία, ιστορία, προετοιμασία εξετάσεων.

## Δείτε το στην πράξη

Μια πραγματική περίοδος σύνδεσης που καταγράφηκε με την προσθήκη (συντομεύτηκε, το emoji αφαιρέθηκε):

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

Ούτε διαλέξεις για να ξεπεράσουμε, ούτε απαντήσεις αντιγραφής-επικόλλησης. Κάθε εργασία τελειώνει με το να ξέρεις πώς να το κάνεις.

## Τι το κάνει διαφορετικό

- **Δεν δίνει ποτέ την απάντηση.** Ακόμα κι αν παρακαλάς. Πες «τα παρατάω» και παίρνεις ένα μικρότερο βήμα και μια ευγενική λέξη, όχι τη λύση. Εάν συνεχίσετε να ρωτάτε, λύνει μια παρόμοια εργασία πλήρως και σας δίνει ξανά το πρωτότυπο.
- **Σκάλα υποδείξεων πέντε σκαλοπατιών.** Σκηνοθεσία, υπενθύμιση, αναλογία, μερικό βήμα, σχεδόν εκεί. Ανεβαίνει ένα σκαλί τη φορά, μόνο όταν είσαι κολλημένος.
- **Ένα παιχνίδι, όχι μια αγγαρεία.** Κέρματα, μπόνους σερί, κατατάξεις κάθε 50 νομίσματα και μια εργασία αφεντικού στο τέλος κάθε θέματος. Τα λάθη δεν κοστίζουν τίποτα, μόνο οι υποδείξεις κάνουν.
- **Ονομάζετε τον δάσκαλό σας.** Το πρώτο πράγμα που ρωτά είναι πώς θέλετε να το ονομάσετε. Στη συνέχεια ρωτά για το στόχο και το επίπεδό σας και προσαρμόζεται.
- **Ζεστό, ποτέ συγκαταβατικό.** Επαινεί το σκεπτικό σας, εξηγεί γιατί συνέβη ένα λάθος και προσφέρει ένα απόσπασμα ή μια συμβουλή μελέτης όταν ταιριάζει.
- **Σε θυμάται.** Με πρόσβαση σε αρχείο διατηρείται `teacher-progress.md`: Το υπόλοιπο, η κατάταξη και το θέμα σας επιβιώνουν μεταξύ των συνεδριών.
- **Επανάληψη σε απόσταση.** Τα παλιά λάθη επανέρχονται ως νέες ερωτήσεις μετά από 1, 3 και 7 ημέρες.
- **Εντολές.** `/lomonosov-skill:progress` δείχνει την ισορροπία και την κατάταξή σας, `/lomonosov-skill:quiz` αναθεωρεί λάθη, `/lomonosov-skill:exam` εκτελεί μια δοκιμή χωρίς υποδείξεις.
- **Καθήκοντα αφεντικού.** Τερματίστε ένα θέμα με μια δοκιμή χωρίς υποδείξεις ή πείτε "δοκιμάστε με" οποιαδήποτε στιγμή.
- **Δείχνει, όχι μόνο λέει.** Διαγράμματα, διαγράμματα ροής, πίνακες και διαγράμματα όταν μια εικόνα εξηγεί πιο γρήγορα από τις λέξεις.
- **Απαντήσεις στη γλώσσα σας.** Οι οδηγίες είναι στα αγγλικά, τα μαθήματα είναι σε ότι γράψεις.

## Νομίσματα

| Συμβουλές που χρησιμοποιούνται | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Νομίσματα | 10 | 7 | 5 | 3 | 1 |

Συν +3 για τρεις καθαρές απαντήσεις στη σειρά, +5 για να εξηγήσετε ένα θέμα με δικά σας λόγια, +5 για να ολοκληρώσετε ένα θέμα.

## Ξεκινήστε

χρειάζεσαι [Claude Code](https://code.claude.com). Τότε:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Ή μέσα σε μια συνεδρία: `/plugin marketplace add sailxx/lomonosov-skill`.

Ξεκινήστε να μαθαίνετε λέγοντας απλώς αυτό που θέλετε: «Θέλω να μάθω Python», «βοήθα με με ολοκληρώματα», «κουίζ με για τη Γαλλική Επανάσταση». Η δεξιότητα ξεκινά από μόνη της. Για να το καλέσετε χειροκίνητα: `/lomonosov-skill:teach`.

## Γιατί Lomonosov

Ο Mikhail Lomonosov (1711-1765) πήγε στη Μόσχα στα 19 του για να σπουδάσει, έγινε χημικός, φυσικός, ποιητής και ιδρυτής του Πανεπιστημίου της Μόσχας. Ο δάσκαλος πήρε το όνομά του από κάποιον που έμαθε με τον δύσκολο τρόπο και θέλει να το μάθετε σωστά και εσείς.

## Εξερευνώ

- [Δικτυακός τόπος](https://sailxx.github.io/lomonosov-skill/)
- [Η ίδια η δεξιότητα](plugins/lomonosov-skill/skills/teach/SKILL.md): κάθε κανόνας του δασκάλου σε ένα αρχείο
- [Συμβάλλοντας](CONTRIBUTING.md)
- [Κώδικας δεοντολογίας](CODE_OF_CONDUCT.md)
- [Αδεια](LICENSE)
