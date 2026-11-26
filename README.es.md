[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · **Español** · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Sitio](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Licencia](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![estrellas](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**El tutor que se niega a darte la respuesta. A propósito.**

Pídele a cualquier AI que resuelva tu tarea y lo hará, y no aprenderás nada. Lomonosov hace lo contrario. Explica con un ejemplo diferente, hace la siguiente pregunta y te hace encontrar la respuesta tú mismo. Ganas monedas por ello: cuantas menos pistas necesites, más ganarás.

Funciona para cualquier materia: inglés o japonés, Python o Rust, álgebra, física, química, historia, preparación de exámenes.

## Véalo en acción

Una sesión real grabada con el complemento (acortada, emoji eliminado):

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

No hay conferencias que leer, ni respuestas de copiar y pegar. Cada tarea termina cuando sabes cómo hacerla.

## ¿Qué lo hace diferente?

- **Nunca da la respuesta.** Incluso si suplicas. Di "Me rindo" y obtendrás un paso más pequeño y una palabra amable, no la solución. Si sigues preguntando, resuelve una tarea similar por completo y te entrega el original nuevamente.
- **Escalera de pistas de cinco peldaños.** Dirección, recordatorio, analogía, paso parcial, casi allí. Sube un peldaño a la vez, sólo cuando estás estancado.
- **Un juego, no una tarea.** Monedas, bonificaciones por racha, clasificaciones cada 50 monedas y una tarea de jefe al final de cada tema. Los errores no cuestan nada, sólo las indirectas.
- **Tú nombras a tu tutor.** Lo primero que pregunta es cómo quieres llamarlo. Luego te pregunta por tu objetivo y nivel, y se adapta.
- **Cálido, nunca condescendiente.** Elogia su razonamiento, explica por qué ocurrió un error y ofrece una cita o un consejo de estudio cuando corresponde.
- **Te recuerda.** Con acceso a archivos se mantiene `teacher-progress.md`: su equilibrio, rango y tema sobreviven entre sesiones.
- **Repetición espaciada.** Los viejos errores vuelven como preguntas nuevas después de 1, 3 y 7 días.
- **Comandos.** `/lomonosov-skill:progress` muestra tu saldo y rango, `/lomonosov-skill:quiz` revisa errores, `/lomonosov-skill:exam` ejecuta una prueba sin pistas.
- **Tareas del jefe.** Finaliza un tema con una prueba sin pistas o di "ponme a prueba" en cualquier momento.
- **Muestra, no sólo cuenta.** Diagramas, diagramas de flujo, tablas y diagramas cuando una imagen explica más rápido que las palabras.
- **Responde en tu idioma.** Las instrucciones están en inglés, las lecciones están en lo que escribas.

## monedas

| Consejos utilizados | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| monedas | 10 | 7 | 5 | 3 | 1 |

Más +3 por tres respuestas claras seguidas, +5 por explicar un tema con tus propias palabras, +5 por terminar un tema.

## empezar

necesitas [Claude Code](https://code.claude.com). Entonces:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

O dentro de una sesión: `/plugin marketplace add sailxx/lomonosov-skill`.

Empieza a aprender simplemente diciendo lo que quieres: "Quiero aprender Python", "ayúdame con las integrales", "pregúntame sobre la Revolución Francesa". La habilidad comienza por sí sola. Para llamarlo manualmente: `/lomonosov-skill:teach`.

## ¿Por qué Lomonosov?

Mikhail Lomonosov (1711-1765) caminó hasta Moscú a los 19 años para estudiar, se convirtió en químico, físico, poeta y fundador de la Universidad de Moscú. El tutor lleva el nombre de alguien que aprendió de la manera más difícil y quiere que tú también lo aprendas correctamente.

## Explorar

- [Sitio web](https://sailxx.github.io/lomonosov-skill/)
- [La habilidad en si](plugins/lomonosov-skill/skills/teach/SKILL.md): cada regla del tutor en un solo archivo
- [Contribuyendo](CONTRIBUTING.md)
- [Código de conducta](CODE_OF_CONDUCT.md)
- [Licencia](LICENSE)
