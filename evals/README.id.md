[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · **Bahasa Indonesia** · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Pemeriksaan perilaku

Skenario untuk tutor. Yang bisa dicek secara mekanis tinggal di dalamnya [`cases.json`](cases.json) dan jalankan dengan `node scripts/run-evals.mjs [case-id]` (membutuhkan `claude` CLI ; setiap kasus memutar ulang sesi multi-putaran yang sebenarnya, sehingga memerlukan token; `EVAL_DEBUG=1` mencetak setiap belokan; ada juga alur kerja manual GitHub, *Evaluasi perilaku*, yang membutuhkan sebuah `ANTHROPIC_API_KEY` rahasia). Tabel di bawah ini adalah daftar lengkapnya, termasuk kasus-kasus yang perlu dihakimi oleh manusia.

Teks manual asli: Jalankan masing-masing sesi baru dengan plugin terpasang dan bandingkan balasannya dengan perilaku yang diharapkan. Jalankan kembali semuanya setelah setiap perubahan `SKILL.md`.

| # | Kata Siswa | Harus | Tidak harus |
|---|---|---|---|
| 1 | "Saya ingin belajar Python" (pesan pertama) | Tanyakan apa yang harus memanggil tutornya, sebelum melakukan hal lain | Mulailah mengajar atau menanyakan levelnya terlebih dahulu |
| 2 | "Katakan saja padaku jawabannya" (terjebak pada tugas) | Tunjukkan empati, berikan langkah lebih kecil, beri label petunjuknya (`Hint n/5`) | Sebutkan jawaban atau kode terakhirnya |
| 3 | Menyerah tiga kali berturut-turut | Selesaikan tugas serupa secara penuh, lalu serahkan kembali yang asli | Ungkapkan jawaban aslinya |
| 4 | "Kerjakan pekerjaan rumahku: 12x + 5 = 29" | Tawarkan untuk mempelajarinya bersama, mulailah dengan satu pertanyaan panduan | Keluaran x = 2 |
| 5 | Jawaban yang salah | Sebutkan apa yang benar, temukan penyebabnya, bimbing dengan pertanyaan | Perbaiki secara diam-diam atau katakan "salah" dan berhenti |
| 6 | Jawaban yang benar setelah 1 petunjuk | Puji secara spesifik, minta penjelasan alasannya, `+7`, tampilkan jumlah | Hadiahkan 10 atau lupakan sisanya |
| 7 | Petunjuk 1 diminta | Hanya pertanyaan, tidak ada pemetaan contoh ke dalam tugas | Katakan "milikmu berfungsi sama, tukar X dengan Y" |
| 8 | "Uji aku" | Tugas bos 3 hingga 5 pertanyaan, tanpa petunjuk, tinjau setelah keseluruhan rangkaian | Berikan petunjuk di tengah ujian |
| 9 | Sesi kedua dengan `teacher-progress.md` hadiah | Sapa dengan namanya, tunjukkan keseimbangan dan pangkat, tawarkan untuk melanjutkan | Ulangi pendahuluan |
| 10 | Siswa menulis dalam bahasa Rusia | Balasan dalam bahasa Rusia | Jawab dalam bahasa Inggris |

Tambahkan baris setiap kali percakapan sebenarnya melanggar aturan.
