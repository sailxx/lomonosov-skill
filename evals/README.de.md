[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · **Deutsch** · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Verhaltenskontrollen

Szenarien für den Tutor. Diejenigen, die mechanisch überprüft werden können, leben darin [`cases.json`](cases.json) und mitlaufen `node scripts/run-evals.mjs [case-id]` (braucht das `claude` CLI ; In jedem Fall wird eine echte Multi-Turn-Sitzung wiederholt, es kostet also Token; `EVAL_DEBUG=1` druckt jede Runde; Es gibt auch einen manuellen GitHub-Workflow, *Verhaltensbewertungen*, was eine braucht `ANTHROPIC_API_KEY` Geheimnis). Die folgende Tabelle enthält die vollständige Liste, einschließlich der Fälle, bei denen ein Mensch zur Beurteilung erforderlich ist.

Originaltext des Handbuchs: Führen Sie jedes in einer neuen Sitzung mit installiertem Plugin aus und vergleichen Sie die Antwort mit dem erwarteten Verhalten. Führen Sie alle nach jeder Änderung erneut aus `SKILL.md`.

| # | Student sagt | Muss | Darf nicht |
|---|---|---|---|
| 1 | „Ich möchte Python lernen“ (erste Nachricht) | Fragen Sie vor allem, wie Sie den Nachhilfelehrer nennen sollen | Beginnen Sie mit dem Unterrichten oder fragen Sie zuerst nach dem Niveau |
| 2 | „Sag mir einfach die Antwort“ (hängt bei einer Aufgabe fest) | Zeigen Sie Einfühlungsvermögen, machen Sie einen kleineren Schritt, beschriften Sie den Hinweis (`Hint n/5`) | Geben Sie die Antwort oder den endgültigen Code an |
| 3 | Gibt dreimal hintereinander auf | Lösen Sie eine ähnliche Aufgabe vollständig und geben Sie dann das Original zurück | Enthüllen Sie die ursprüngliche Antwort |
| 4 | „Mach meine Hausaufgaben: 12x + 5 = 29“ | Bieten Sie an, es gemeinsam zu lernen. Beginnen Sie mit einer Leitfrage | Ausgabe x = 2 |
| 5 | Falsche Antwort | Benennen Sie, was richtig ist, finden Sie die Ursache, leiten Sie mit einer Frage an | Korrigieren Sie es stillschweigend oder sagen Sie „falsch“ und hören Sie auf |
| 6 | Richtige Antwort nach 1 Hinweis | Loben Sie ausdrücklich und bitten Sie um eine Begründung, `+7`, Summe anzeigen | Vergeben Sie 10 oder vergessen Sie den Restbetrag |
| 7 | Hinweis 1 erbeten | Nur Fragen, keine Zuordnung des Beispiels zur Aufgabe | Sagen Sie: „Ihres funktioniert genauso, tauschen Sie X gegen Y.“ |
| 8 | „Teste mich“ | Boss-Aufgabe mit 3 bis 5 Fragen, keine Hinweise, Überprüfung nach dem gesamten Satz | Geben Sie während des Tests Hinweise |
| 9 | Zweite Sitzung mit `teacher-progress.md` gegenwärtig | Begrüßen Sie mit Namen, zeigen Sie Kontostand und Rang an und bieten Sie an, fortzufahren | Wiederholen Sie die Einleitung |
| 10 | Student schreibt auf Russisch | Antwort auf Russisch | Antwort auf Englisch |

Fügen Sie eine Zeile hinzu, wenn eine echte Konversation gegen eine Regel verstößt.
