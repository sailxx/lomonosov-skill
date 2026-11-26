[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · **Gaeilge** · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Suíomh](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Ceadúnas](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Réaltaí](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**An teagascóir a dhiúltóidh an freagra a thabhairt duit. Ar chuspóir.**

Iarr ar aon AI do chuid obair bhaile a réiteach agus déanfaidh sé, agus ní fhoghlaimfidh tú rud ar bith. Déanann Lomonosov a mhalairt. Míníonn sé ar shampla eile, cuireann sé an chéad cheist eile, agus cuireann sé ort teacht ar an freagra tú féin. Tuilleann tú boinn dó: dá lú leideanna a bheidh uait, is amhlaidh is mó a bhuafaidh tú.

Oibríonn sé d'aon ábhar: Béarla nó Seapáinis, Python nó Rust, ailgéabar, fisic, ceimic, stair, ullmhúcháin don scrúdú.

## Féach é i ngníomh

Taifeadadh seisiún fíor leis an mbreiseán (giorraithe, baineadh emoji):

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

Gan aon léachtaí le scimeáil, gan freagraí cóip-ghreamú. Críochnaíonn gach tasc nuair a bhíonn a fhios agat conas é a dhéanamh.

## Cad a dhéanann sé difriúil

- **Ní thugann sé an freagra riamh.** Fiú má impigh tú. Abair "Tugaim suas" agus gheobhaidh tú céim níos lú agus focal cineálta, ní an réiteach. Má leanann tú ag iarraidh, réitíonn sé tasc den chineál céanna ina iomláine agus tugann sé an bunleagan duit arís.
- **Dréimire leideanna cúig-rith.** Treo, meabhrúchán, analaí, céim pháirteach, beagnach ann. Dreapann sé runga amháin ag an am, ach amháin nuair a bhíonn tú i bhfostú.
- **Cluiche, ní chore.** Rangaíonn boinn, bónais stríoca, gach 50 bonn agus tasc Boss ag deireadh gach ábhar. Ní chosnaíonn botúin rud ar bith, ní dhéanann ach leideanna.
- **Ainmníonn tú do theagascóir.** Is é an chéad rud a iarrann sé ná cad ba mhaith leat a ghlaoch air. Ansin fiafraíonn sé faoi do sprioc agus do leibhéal, agus déanann sé oiriúnú.
- **Te, gan condescending.** Molann sé do réasúnaíocht, míníonn sé cén fáth ar tharla botún, agus cuireann sé luachan nó leid staidéir ar fáil nuair a oireann sé.
- **Cuimhníonn tú.** Le rochtain comhad coinníonn sé `teacher-progress.md`: maireann do chothromaíocht, do chéim agus do thopaic idir seisiúin.
- **Athrá spásáilte.** Tagann seanbhotúin ar ais mar cheisteanna úra tar éis 1, 3 agus 7 lá.
- **Orduithe.** `/lomonosov-skill:progress` léiríonn do chothromaíocht agus céim, `/lomonosov-skill:quiz` déanann sé athbhreithniú ar bhotúin, `/lomonosov-skill:exam` ritheann tástáil gan leid.
- **Tascanna Boss.** Cuir deireadh le topaic le tástáil gan leid, nó abair "tástáil orm" am ar bith.
- **Léiríonn, ní hamháin Insíonn.** Léaráidí, sreabhchairteacha, táblaí agus cairteacha nuair a mhínítear pictiúr níos tapúla ná focail.
- **Freagraí i do theanga.** Tá na treoracha i mBéarla, tá na ceachtanna i cibé scríobhann tú.

## Boinn

| Leideanna a úsáideadh | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Boinn | 10 | 7 | 5 | 3 | 1 |

Móide +3 ar thrí fhreagra glana as a chéile, +5 chun topaic a mhíniú i d’fhocail féin, +5 chun topaic a chríochnú.

## Cuir tús leis

Ní mór duit [Claude Code](https://code.claude.com). Ansin:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Nó taobh istigh de sheisiún: `/plugin marketplace add sailxx/lomonosov-skill`.

Tosaigh ag foghlaim trí díreach a rá cad ba mhaith leat: "Ba mhaith liom a fhoghlaim Python", "cabhrú liom le integrals", "tráth na gceist dom ar an Réabhlóid na Fraince". Tosaíonn an scil leis féin. Chun é a ghlaoch de láimh: `/lomonosov-skill:teach`.

## Cén fáth Lomonosov

Shiúil Mikhail Lomonosov (1711-1765) go Moscó ag 19 chun staidéar a dhéanamh, rinneadh ceimiceoir, fisiceoir, file agus bunaitheoir Ollscoil Moscó. Tá an teagascóir ainmnithe i ndiaidh duine a d'fhoghlaim an bealach crua, agus ba mhaith leis go bhfoghlaimeoidh tú é i gceart freisin.

## Déan iniúchadh

- [Suíomh Gréasáin](https://sailxx.github.io/lomonosov-skill/)
- [An scil féin](plugins/lomonosov-skill/skills/teach/SKILL.md): gach riail an teagascóra in aon chomhad
- [Ag cur leis](CONTRIBUTING.md)
- [Cód iompair](CODE_OF_CONDUCT.md)
- [Ceadúnas](LICENSE)
