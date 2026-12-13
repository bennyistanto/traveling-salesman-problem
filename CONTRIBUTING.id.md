# Berkontribusi

Terima kasih atas bantuan Anda. Koreksi, bab baru, dan terjemahan sangat diterima, dalam bahasa Indonesia
atau bahasa Inggris. English: [CONTRIBUTING.md](CONTRIBUTING.md).

Untuk perbaikan kecil (salah ketik, tautan rusak), sunting file langsung di GitHub dan buka pull request.
Untuk perubahan yang lebih besar, buka issue terlebih dahulu agar pekerjaan yang sama tidak dikerjakan dua kali.

## Persiapan

```bash
git clone https://github.com/osgeoid/traveling-salesman-problem.git
cd traveling-salesman-problem
conda env create -f environment.yml
conda activate tsp
python tools/site.py preview
```

Anda juga memerlukan [Quarto](https://quarto.org/docs/get-started/) 1.11 atau lebih baru di PATH. `preview`
membuka situs di peramban dan memuatnya ulang setiap kali Anda menyimpan file.

## Menulis atau mengubah sebuah bab

- Mulai bab baru dengan `python tools/new_chapter.py NN nama "Judul" --lang id` (tanpa `--lang id` untuk
  bahasa Inggris, `--qmd` untuk halaman tanpa kode). Bab itu ditambahkan ke `tutorial.yml`; sunting
  `summary`-nya di sana.
- Ikuti susunan dan gaya penulisan di
  [Writing a chapter](https://osgeo.id/tutorial-template/en/02-writing-a-chapter.html) pada templat: front matter dengan `glance`, tujuan
  pembelajaran, bagian bernomor, "Lihat dulu sebelum lanjut" setelah keluaran, checkpoint di akhir,
  pemecahan masalah, dan bagian selanjutnya.
- **Ukur atau kutip.** Setiap angka dan fakta berasal dari keluaran sel di bab yang sama atau dari baris
  `ledger.md`, dirujuk dalam teks sebagai "ledger L1". Tambahkan barisnya dulu, baru kalimatnya.
- Beri setiap gambar teks alternatif: baris `#| fig-alt: "..."` di awal sel yang menggambarnya.
- Ilustrasi berupa berkas SVG di `assets/figures/`, ditempatkan dalam teks sebagai `<figure class="drawing">` dengan teks `alt`
  dan keterangan. Jangan menaruh kata di dalam gambar, agar kedua bahasa dapat memakai berkas yang sama.
- Sebelum melakukan commit notebook, mulai ulang kernel dan jalankan semua sel, agar keluaran yang
  tersimpan lengkap dan berurutan. Jangan masukkan data ke repositori, kecuali file kecil di `sample-data/`.

## Memperbaiki atau melanjutkan terjemahan

Bab berbahasa Indonesia di `id/` dibuat oleh skrip, jadi jangan menyuntingnya langsung. Teksnya ada di `i18n/id/chNN.yml`,
di samping teks Inggrisnya di `i18n/en/chNN.yml`; istilah yang disepakati ada di [`i18n/glossary.md`](i18n/glossary.md).

1. Ubah teks bahasa Indonesia di `i18n/id/chNN.yml`.
2. `python tools/i18n.py build NN` menulis babnya. Kode dan keluaran disalin dari notebook bahasa Inggris.
3. `python tools/translations.py` menunjukkan apakah setiap terjemahan mutakhir.

Jika teks Inggrisnya berubah, perintah build berhenti dan menyebutkan entri yang perlu diterjemahkan lagi. Selengkapnya:
[`i18n/README.md`](i18n/README.md).

Bab baru yang belum memiliki terjemahan juga dapat dimulai dengan `python tools/translations.py start id/NN-nama`, disunting
sebagai notebook, dicatat dengan `python tools/translations.py stamp id/NN-nama`, lalu dipindahkan ke `i18n/` dengan
`python tools/i18n.py export NN`.

## Sebelum membuka pull request

```bash
python tools/site.py render
```

Perintah ini menyiapkan halaman yang dibuat otomatis, memeriksa ukuran notebook, merender situs, dan
memeriksanya. Hasil akhirnya harus `check_site: ok`. Pemeriksaan yang sama berjalan di GitHub untuk setiap
pull request.

## File yang tidak perlu Anda sunting

`tools/prepare.py` menulis file-file berikut sebelum setiap render, dan file-file itu tidak di-commit:
`_nav.yml`, `_translation-status.json`, `en/_chapters.md`, `id/_chapters.md`, `en/untranslated/`,
`id/untranslated/`, `en/sources.qmd`, `id/sources.qmd`. Sunting `tutorial.yml` dan `ledger.md` saja.
