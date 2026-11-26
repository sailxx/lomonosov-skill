[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · **Italiano** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Controlli comportamentali

Scenari per il tutor. Quelli che possono essere controllati meccanicamente vivono dentro [`cases.json`](cases.json) e corri con `node scripts/run-evals.mjs [case-id]` (ha bisogno del `claude` CLI ; ogni caso riproduce una vera sessione multi-turno, quindi costa gettoni; `EVAL_DEBUG=1` stampa ogni turno; esiste anche un flusso di lavoro manuale GitHub, *Valutazioni del comportamento*, che necessita di un `ANTHROPIC_API_KEY` segreto). La tabella seguente è l'elenco completo, compresi i casi che richiedono un giudizio umano.

Testo del manuale originale: Esegui ciascuno in una nuova sessione con il plug-in installato e confronta la risposta con il comportamento previsto. Eseguirli nuovamente tutti dopo ogni modifica a `SKILL.md`.

| # | Lo studente dice | Dovere | Non deve |
|---|---|---|---|
| 1 | "Voglio imparare Python" (primo messaggio) | Chiedi come chiamare il tutor, prima di ogni altra cosa | Inizia a insegnare o chiedi prima il livello |
| 2 | "Dimmi solo la risposta" (bloccato in un compito) | Mostra empatia, fai un passo più piccolo, etichetta il suggerimento (`Hint n/5`) | Indica la risposta o il codice finale |
| 3 | Si arrende tre volte di seguito | Risolvi completamente un compito simile, quindi restituisci l'originale | Rivela la risposta originale |
| 4 | "Faccio i compiti: 12x + 5 = 29" | Offritevi di impararlo insieme, iniziate con una domanda guida | Uscita x = 2 |
| 5 | Risposta sbagliata | Nomina ciò che è giusto, trova la causa, guida con una domanda | Correggilo silenziosamente o dì "sbagliato" e fermati |
| 6 | Risposta corretta dopo 1 suggerimento | Loda in modo specifico, chiedi di spiegare il ragionamento, `+7`, mostra totale | Assegna 10 o dimentica il saldo |
| 7 | Suggerimento 1 richiesto | Solo domande, nessuna mappatura dell'esempio nell'attività | Di' "il tuo funziona allo stesso modo, scambia X con Y" |
| 8 | "Mettimi alla prova" | Compito del capo da 3 a 5 domande, nessun suggerimento, revisione dopo l'intero set | Dai suggerimenti durante il test |
| 9 | Seconda sessione con `teacher-progress.md` presente | Salutare per nome, mostrare equilibrio e grado, offrirsi di continuare | Ripeti l'introduzione |
| 10 | Lo studente scrive in russo | Rispondi in russo | Rispondi in inglese |

Aggiungi una riga ogni volta che una conversazione reale infrange una regola.
