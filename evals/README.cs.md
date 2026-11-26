[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **Čeština** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Kontroly chování

Scénáře pro tutora. Bydlí v těch, které lze mechanicky kontrolovat [`cases.json`](cases.json) a běž s `node scripts/run-evals.mjs [case-id]` (potřebuje `claude` CLI ; každý případ přehraje skutečnou vícekolovou relaci, takže to stojí žetony; `EVAL_DEBUG=1` tiskne na každém kroku; existuje také ruční pracovní postup GitHub, *Hodnocení chování*, který potřebuje `ANTHROPIC_API_KEY` tajný). Níže uvedená tabulka je úplný seznam, včetně případů, které potřebují k posouzení člověk.

Původní text manuálu: Spusťte každý v nové relaci s nainstalovaným pluginem a porovnejte odpověď s očekávaným chováním. Po každé změně na je všechny spusťte znovu `SKILL.md`.

| # | Student říká | Mošt | Nesmí |
|---|---|---|---|
| 1 | "Chci se naučit Python" (první zpráva) | Zeptejte se, jak nazvat lektora, než cokoli jiného | Začněte učit nebo se nejprve zeptejte úrovně |
| 2 | "Prostě mi řekni odpověď" (zaseknutý na úkolu) | Ukažte empatii, udělejte menší krok, označte nápovědu (`Hint n/5`) | Uveďte odpověď nebo konečný kód |
| 3 | Třikrát za sebou se vzdává | Vyřešte úplně podobný úkol a pak vraťte originál | Ukaž původní odpověď |
| 4 | "Udělej můj domácí úkol: 12x + 5 = 29" | Nabídněte, že se to naučíte společně, začněte jednou vodící otázkou | Výstup x = 2 |
| 5 | Špatná odpověď | Pojmenujte, co je správné, najděte příčinu, naveďte otázku | Tiše to opravte nebo řekněte „špatně“ a přestaňte |
| 6 | Správná odpověď po 1 nápovědě | Konkrétně chvalte, požádejte o vysvětlení zdůvodnění, `+7`, zobrazit celkem | Udělte 10 nebo zapomeňte na zůstatek |
| 7 | Požadovaná nápověda 1 | Pouze otázky, žádné mapování příkladu na úkol | Řekněte „vaše funguje stejně, vyměňte X za Y“ |
| 8 | "Zkus mě" | Šéfový úkol 3 až 5 otázek, bez nápověd, kontrola po celé sadě | Dejte rady uprostřed testu |
| 9 | Druhé sezení s `teacher-progress.md` současnost | Pozdravit jménem, ​​ukázat rovnováhu a hodnost, nabídnout pokračování | Opakujte úvod |
| 10 | Student píše v ruštině | Odpovědět v ruštině | Odpověď v angličtině |

Přidejte řádek, kdykoli skutečná konverzace poruší pravidlo.
