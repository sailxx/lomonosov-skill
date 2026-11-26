[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · **Français** · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Contrôles de comportement

Scénarios pour le tuteur. Ceux qui peuvent être vérifiés mécaniquement vivent dans [`cases.json`](cases.json) et courir avec `node scripts/run-evals.mjs [case-id]` (a besoin du `claude` CLI ; chaque cas rejoue une véritable session multi-tours, cela coûte donc des jetons; `EVAL_DEBUG=1` imprime chaque tour ; il existe également un flux de travail manuel GitHub, *Évaluations de comportement*, qui a besoin d'un `ANTHROPIC_API_KEY` secrète). Le tableau ci-dessous est la liste complète, y compris les cas qui nécessitent un jugement humain.

Texte du manuel original : exécutez chacun dans une nouvelle session avec le plugin installé et comparez la réponse avec le comportement attendu. Réexécutez-les tous après chaque modification de `SKILL.md`.

| # | L'élève dit | Doit | Il ne faut pas |
|---|---|---|---|
| 1 | "Je veux apprendre Python" (premier message) | Demandez comment appeler le tuteur, avant toute autre chose | Commencez à enseigner ou demandez d'abord le niveau |
| 2 | "Dites-moi juste la réponse" (coincé sur une tâche) | Faites preuve d'empathie, faites un pas plus petit, étiquetez l'indice (`Hint n/5`) | Indiquez la réponse ou le code final |
| 3 | Abandonne trois fois de suite | Résolvez une tâche similaire dans son intégralité, puis rendez l'original | Révéler la réponse originale |
| 4 | "Fais mes devoirs : 12x + 5 = 29" | Proposez de l'apprendre ensemble, commencez par une question directrice | Sortie x = 2 |
| 5 | Mauvaise réponse | Nommez ce qui est juste, trouvez la cause, guidez avec une question | Corrigez-le silencieusement ou dites « faux » et arrêtez |
| 6 | Bonne réponse après 1 indice | Félicitez spécifiquement, demandez d'expliquer le raisonnement, `+7`, afficher le total | Attribuez 10 ou oubliez le solde |
| 7 | Indice 1 demandé | Questions uniquement, pas de mappage de l'exemple sur la tâche | Dites "le vôtre fonctionne de la même manière, remplacez X par Y". |
| 8 | " Testez-moi " | Tâche de patron de 3 à 5 questions, sans indices, révision après l'ensemble de la série | Donner des indices à mi-test |
| 9 | Deuxième séance avec `teacher-progress.md` présent | Saluez par votre nom, indiquez votre équilibre et votre rang, proposez de continuer | Répétez l'introduction |
| 10 | L'étudiant écrit en russe | Répondre en russe | Réponse en anglais |

Ajoutez une ligne chaque fois qu'une vraie conversation enfreint une règle.
