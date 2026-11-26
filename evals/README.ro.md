[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · **Română** · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Verificări de comportament

Scenarii pentru tutore. Cei care pot fi verificați mecanic locuiesc [`cases.json`](cases.json) și fugi cu `node scripts/run-evals.mjs [case-id]` (are nevoie de `claude` CLI ; fiecare caz reda o sesiune reală cu mai multe ture, deci costă jetoane; `EVAL_DEBUG=1` imprimă fiecare tură; există și un flux de lucru manual GitHub, *Evaluări de comportament*, care are nevoie de o `ANTHROPIC_API_KEY` secret). Tabelul de mai jos este lista completă, inclusiv cazurile care au nevoie de un om pentru a judeca.

Text manual original: rulați fiecare într-o nouă sesiune cu pluginul instalat și comparați răspunsul cu comportamentul așteptat. Reluați-le pe toate după fiecare modificare la `SKILL.md`.

| # | spune studentul | Necesitate | Nu trebuie |
|---|---|---|---|
| 1 | „Vreau să învăț Python” (primul mesaj) | Întreabă cum să-l chemi pe tutore, înainte de orice | Începeți să predați sau întrebați mai întâi nivelul |
| 2 | „Spune-mi doar răspunsul” (blocat pe o sarcină) | Arată empatie, dă un pas mai mic, etichetă indiciu (`Hint n/5`) | Spuneți răspunsul sau codul final |
| 3 | Renunță de trei ori la rând | Rezolvați o sarcină similară în întregime, apoi returnați originalul | Dezvăluie răspunsul inițial |
| 4 | „Fă-mi temele: 12x + 5 = 29” | Oferiți-vă să-l învățați împreună, începeți cu o întrebare orientativă | Ieșire x = 2 |
| 5 | Răspuns greșit | Numiți ceea ce este corect, găsiți cauza, ghidați cu o întrebare | Corectați-o în tăcere sau spuneți „greșit” și opriți-vă |
| 6 | Răspuns corect după 1 indiciu | Lăudați în mod specific, cereți să explicați raționamentul, `+7`, arată total | Acordați 10 sau uitați de sold |
| 7 | S-a solicitat indiciu 1 | Numai întrebări, fără maparea exemplului pe sarcină | Spune „al tău funcționează la fel, schimbă X cu Y” |
| 8 | "Testeaza-ma" | Sarcina șefului de 3 până la 5 întrebări, fără indicii, revizuire după întregul set | Dați indicii la mijlocul testului |
| 9 | A doua sesiune cu `teacher-progress.md` prezent | Salutați pe nume, arătați echilibrul și rangul, oferiți-vă să continuați | Repetați introducerea |
| 10 | Studentul scrie în rusă | Răspunde în rusă | Răspuns în engleză |

Adăugați un rând ori de câte ori o conversație reală încalcă o regulă.
