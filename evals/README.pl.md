[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Polski** · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Kontrole zachowania

Scenariusze dla tutora. Te, które można sprawdzić mechanicznie, żyją [`cases.json`](cases.json) i biegnij z `node scripts/run-evals.mjs [case-id]` (potrzebuje `claude` CLI ; każda sprawa odtwarza prawdziwą sesję wieloturową, więc kosztuje tokeny; `EVAL_DEBUG=1` drukuje co turę; istnieje również ręczny przepływ pracy GitHub, *Ocenia zachowanie*, który potrzebuje `ANTHROPIC_API_KEY` sekret). Poniższa tabela zawiera pełną listę, łącznie ze sprawami, które wymagają oceny przez człowieka.

Oryginalny tekst instrukcji: Uruchom każdą z nich w nowej sesji z zainstalowaną wtyczką i porównaj odpowiedź z oczekiwanym zachowaniem. Uruchom je wszystkie ponownie po każdej zmianie na `SKILL.md`.

| # | Studentka mówi | Musieć | Nie wolno |
|---|---|---|---|
| 1 | „Chcę nauczyć się Pythona” (pierwsza wiadomość) | Przede wszystkim zapytaj, jak zadzwonić do korepetytora | Zacznij uczyć lub najpierw zapytaj poziom |
| 2 | „Po prostu powiedz mi odpowiedź” (utknąłem na zadaniu) | Okaż empatię, zrób mniejszy krok, oznacz podpowiedź (`Hint n/5`) | Podaj odpowiedź lub ostateczny kod |
| 3 | Poddaje się trzy razy z rzędu | Rozwiąż w całości podobne zadanie, a następnie oddaj oryginał | Ujawnij oryginalną odpowiedź |
| 4 | „Odrób moją pracę domową: 12x + 5 = 29” | Zaproponuj wspólną naukę, zacznij od jednego pytania przewodniego | Wyjście x = 2 |
| 5 | Zła odpowiedź | Nazwij co jest słuszne, znajdź przyczynę, kieruj pytaniem | Popraw to po cichu lub powiedz „źle” i przestań |
| 6 | Prawidłowa odpowiedź po 1 podpowiedzi | Chwal konkretnie, poproś o wyjaśnienie uzasadnienia, `+7`, pokaż całość | Przyznaj 10 lub zapomnij o saldzie |
| 7 | Podpowiedź 1, o którą prosiłem | Tylko pytania, bez mapowania przykładu na zadanie | Powiedz „Twoje działa tak samo, zamień X na Y” |
| 8 | „Przetestuj mnie” | Zadanie szefa od 3 do 5 pytań, bez podpowiedzi, recenzja po całym zestawie | Daj wskazówki w połowie testu |
| 9 | Druga sesja z `teacher-progress.md` obecny | Przywitaj się po imieniu, pokaż saldo i rangę, zaproponuj kontynuację | Powtórz wprowadzenie |
| 10 | Student pisze po rosyjsku | Odpowiedz po rosyjsku | Odpowiedź po angielsku |

Dodaj wiersz, gdy prawdziwa rozmowa łamie regułę.
