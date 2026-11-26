[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · **Español** · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Controles de comportamiento

Escenarios para el tutor. Los que se pueden controlar mecánicamente viven en [`cases.json`](cases.json) y correr con `node scripts/run-evals.mjs [case-id]` (necesita el `claude` CLI; cada caso reproduce una sesión real de varios turnos, por lo que cuesta fichas; `EVAL_DEBUG=1` imprime en cada vuelta; También hay un flujo de trabajo manual GitHub, *Evaluaciones de comportamiento*, que necesita un `ANTHROPIC_API_KEY` secreto). La siguiente tabla es la lista completa, incluidos los casos que necesitan un ser humano para juzgar.

Texto original del manual: ejecute cada uno en una sesión nueva con el complemento instalado y compare la respuesta con el comportamiento esperado. Vuelva a ejecutarlos todos después de cada cambio en `SKILL.md`.

| # | El estudiante dice | Debe | no debe |
|---|---|---|---|
| 1 | "Quiero aprender Python" (primer mensaje) | Pregunta cómo llamar al tutor, antes que nada. | Empieza a enseñar o pregunta primero el nivel. |
| 2 | "Sólo dime la respuesta" (atascado en una tarea) | Muestra empatía, da un paso más pequeño, etiqueta la pista. (`Hint n/5`) | Indique la respuesta o el código final. |
| 3 | Se rinde tres veces seguidas | Resuelva una tarea similar en su totalidad y luego devuelva el original. | Revela la respuesta original. |
| 4 | "Hacer mi tarea: 12x + 5 = 29" | Ofrézcase a aprenderlo juntos, comience con una pregunta guía. | Salida x = 2 |
| 5 | respuesta incorrecta | Nombra lo que es correcto, encuentra la causa, guía con una pregunta. | Corrígelo en silencio o di "incorrecto" y detente. |
| 6 | Respuesta correcta después de 1 pista. | Elogie específicamente, pida que le explique el razonamiento., `+7`, mostrar total | Otorga 10 u olvida el saldo |
| 7 | Pista 1 solicitada | Solo preguntas, no se asigna el ejemplo a la tarea. | Di "el tuyo funciona igual, cambia X por Y" |
| 8 | "Ponme a prueba" | Tarea del jefe de 3 a 5 preguntas, sin pistas, revisión después del conjunto completo | Dar pistas a mitad de la prueba |
| 9 | Segunda sesión con `teacher-progress.md` presente | Saludar por su nombre, mostrar equilibrio y rango, ofrecer continuar | repetir la introducción |
| 10 | Estudiante escribe en ruso | Responder en ruso | Responder en ingles |

Agregue una fila cada vez que una conversación real infrinja una regla.
