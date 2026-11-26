[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · **Bahasa Indonesia** · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Lokasi](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Lisensi](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Bintang](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Tutor yang menolak memberi Anda jawabannya. Sengaja.**

Mintalah AI untuk menyelesaikan pekerjaan rumah Anda dan itu akan terjadi, dan Anda tidak akan belajar apa pun. Lomonosov melakukan yang sebaliknya. Ini menjelaskan dengan contoh yang berbeda, menanyakan pertanyaan berikutnya, dan membuat Anda menemukan jawabannya sendiri. Anda mendapatkan koin untuk itu: semakin sedikit petunjuk yang Anda perlukan, semakin banyak Anda menang.

Ini berfungsi untuk mata pelajaran apa pun: Bahasa Inggris atau Jepang, Python atau Rust, aljabar, fisika, kimia, sejarah, persiapan ujian.

## Lihat aksinya

Sesi nyata direkam dengan plugin (dipersingkat, emoji dihapus):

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

Tidak ada kuliah untuk dibaca sekilas, tidak ada jawaban salin-tempel. Setiap tugas berakhir dengan Anda mengetahui cara melakukannya.

## Apa yang membuatnya berbeda

- **Itu tidak pernah memberikan jawabannya.** Bahkan jika kamu memohon. Katakan "Saya menyerah" dan Anda akan mendapatkan langkah yang lebih kecil dan kata-kata yang baik, bukan solusinya. Jika Anda terus bertanya, itu menyelesaikan tugas serupa secara penuh dan memberikan Anda yang asli lagi.
- **Tangga petunjuk lima anak tangga.** Arahan, pengingat, analogi, langkah parsial, hampir sampai. Ia menaiki satu anak tangga pada satu waktu, hanya ketika Anda terjebak.
- **Sebuah permainan, bukan tugas.** Koin, bonus beruntun, peringkat setiap 50 koin, dan tugas bos di akhir setiap topik. Kesalahan tidak memerlukan biaya apa pun, yang ada hanyalah petunjuk.
- **Anda menyebutkan nama tutor Anda.** Hal pertama yang ditanyakannya adalah Anda ingin menyebutnya apa. Kemudian ia menanyakan tentang tujuan dan level Anda, dan beradaptasi.
- **Hangat, tidak pernah merendahkan.** Ini memuji alasan Anda, menjelaskan mengapa kesalahan terjadi, dan menawarkan kutipan atau tip belajar jika cocok.
- **Mengingatmu.** Dengan akses file, itu tetap ada `teacher-progress.md`: keseimbangan, peringkat, dan topik Anda bertahan di antara sesi.
- **Pengulangan spasi.** Kesalahan lama muncul kembali sebagai pertanyaan baru setelah 1, 3 dan 7 hari.
- **Perintah.** `/lomonosov-skill:progress` menunjukkan saldo dan peringkat Anda, `/lomonosov-skill:quiz` merevisi kesalahan, `/lomonosov-skill:exam` menjalankan tes tanpa petunjuk.
- **tugas bos.** Akhiri topik dengan tes tanpa petunjuk, atau ucapkan "uji saya" kapan saja.
- **Menunjukkan, tidak hanya menceritakan.** Diagram, diagram alur, tabel, dan bagan ketika gambar menjelaskan lebih cepat daripada kata-kata.
- **Balasan dalam bahasa Anda.** Instruksinya dalam bahasa Inggris, pelajarannya ada dalam apa pun yang Anda tulis.

## Koin

| Petunjuk digunakan | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| Koin | 10 | 7 | 5 | 3 | 1 |

Ditambah +3 untuk tiga jawaban bersih berturut-turut, +5 untuk menjelaskan topik dengan kata-kata Anda sendiri, +5 untuk menyelesaikan suatu topik.

## Mulailah

Anda membutuhkan [Claude Code](https://code.claude.com). Kemudian:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Atau di dalam sesi: `/plugin marketplace add sailxx/lomonosov-skill`.

Mulailah belajar hanya dengan mengatakan apa yang Anda inginkan: "Saya ingin belajar Python", "bantu saya dengan integral", "kuis saya tentang Revolusi Perancis". Keterampilan itu dimulai dengan sendirinya. Untuk memanggilnya secara manual: `/lomonosov-skill:teach`.

## Mengapa Lomonosov

Mikhail Lomonosov (1711-1765) berangkat ke Moskow pada usia 19 tahun untuk belajar, menjadi ahli kimia, fisikawan, penyair, dan pendiri Universitas Moskow. Nama tutornya diambil dari nama seseorang yang belajar dengan susah payah, dan ingin Anda mempelajarinya dengan benar juga.

## Mengeksplorasi

- [Situs web](https://sailxx.github.io/lomonosov-skill/)
- [Keterampilan itu sendiri](plugins/lomonosov-skill/skills/teach/SKILL.md): setiap aturan tutor dalam satu file
- [Berkontribusi](CONTRIBUTING.md)
- [Kode etik](CODE_OF_CONDUCT.md)
- [Lisensi](LICENSE)
