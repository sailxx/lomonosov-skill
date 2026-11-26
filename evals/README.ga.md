[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · **Gaeilge** · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Seiceálacha iompraíochta

Cásanna don teagascóir. Cónaíonn na cinn is féidir a sheiceáil go meicniúil i [`cases.json`](cases.json) agus rith le `node scripts/run-evals.mjs [case-id]` (riachtanais an `claude` CLI; replays gach cás seisiún il-casadh fíor, mar sin cosnaíonn sé comharthaí; `EVAL_DEBUG=1` priontaí gach cas; tá sreabhadh oibre láimhe GitHub ann freisin, *Meastacháin iompraíochta*, a bhfuil gá acu le `ANTHROPIC_API_KEY` rún). Is é an tábla thíos an liosta iomlán, lena n-áirítear cásanna a dteastaíonn duine le breith a thabhairt orthu.

Téacs láimhe bunaidh: Rith gach ceann i seisiún úr leis an mbreiseán suiteáilte agus cuir an freagra i gcomparáid leis an iompar a bhfuiltear ag súil leis. Athrith iad go léir tar éis gach athrú go `SKILL.md`.

| # | Deir dalta | Ní mór | Ní mór |
|---|---|---|---|
| 1 | "Ba mhaith liom Python a fhoghlaim" (an chéad teachtaireacht) | Fiafraigh de cad atá le glaoch ar an teagascóir, roimh aon rud eile | Tosaigh ag múineadh nó cuir ceist ar an leibhéal ar dtús |
| 2 | "Innis dom an freagra" (i bhfostú ar thasc) | Taispeáin comhbhá, tabhair céim níos lú, lipéadaigh an leid (`Hint n/5`) | Luaigh an freagra nó an cód deiridh |
| 3 | Tugann sé suas trí huaire i ndiaidh a chéile | Réitigh tasc den chineál céanna ina iomláine, ansin tabhair ar ais an bhunleagan | Nocht an bunfhreagra |
| 4 | "Déan m'obair bhaile: 12x + 5 = 29" | Tairiscint é a fhoghlaim le chéile, cuir tús le ceist treorach amháin | Aschur x = 2 |
| 5 | Freagra mícheart | Ainmnigh a bhfuil ceart, faigh an chúis, treoraigh le ceist | Ceartaigh go ciúin é nó abair "mícheart" agus stop |
| 6 | Freagra ceart tar éis 1 leid | Mol go sonrach, iarr ort an réasúnaíocht a mhíniú, `+7`, seó iomlán | Bronn 10 nó déan dearmad ar an gcothromaíocht |
| 7 | Iarradh leid 1 | Ceisteanna amháin, gan aon mhapáil ar an sampla ar an tasc | Abair "oibríonn mise mar an gcéanna, babhtáil X le haghaidh Y" |
| 8 | "Tástáil orm" | Tasc Boss de 3 go 5 cheist, gan leideanna, athbhreithniú tar éis an tsraith iomlán | Tabhair leideanna i lár na tástála |
| 9 | Dara seisiún le `teacher-progress.md` i láthair | Beannaigh de réir ainm, léirigh cothromaíocht agus céim, tairg leanúint ar aghaidh | Déan an réamhrá arís |
| 10 | Scríobhann an mac léinn i rúisis | Freagra i rúisis | Freagra i mBéarla |

Cuir as a chéile nuair a bhriseann fíorchomhrá riail.
