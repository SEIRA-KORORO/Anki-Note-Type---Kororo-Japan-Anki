<img width="959" height="422" alt="image" src="https://github.com/user-attachments/assets/34037a66-6c3c-4524-b0b8-2a90b3957f98" /># Kororo Japan V.2: note type Anki untuk sentence mining

Note type **Minimal Nihongo** untuk Anki, dibuat untuk belajar bahasa Jepang lewat *sentence mining*: kamu menemukan kata di anime, drama, atau novel, lalu menyimpannya sebagai kartu lengkap dengan kalimat, suara, dan foto dari sumbernya.

Tema yang disertakan hanya satu: **Aizome** (biru indigo, bermotif asanoha). Semua teks tutorial memakai bahasa Indonesia.

![Sisi depan kartu](<img width="1918" height="757" alt="image" src="https://github.com/user-attachments/assets/2895753b-32be-4bec-b63b-f8a92e7df459" />
)

![Sisi belakang kartu, kotak subtitle disembunyikan](<img width="1918" height="757" alt="image" src="https://github.com/user-attachments/assets/ddd9d1aa-2bbd-4326-ad09-2de9a4cd277d" />
)

> Gambar di atas memakai ilustrasi buatan sendiri sebagai pengganti foto kalimat. Di kartu aslimu, bagian itu berisi tangkapan layar dari sumber yang kamu mining.

## Isi kartu

**Depan**
- Kartu bergaya karuta: bingkai seigaiha, kertas washi, kata besar dengan furigana.
- Stempel **読** untuk menyalakan atau mematikan furigana, dan stempel **文** untuk mengintip kalimat contoh.
- Kartu miring mengikuti kursor, riak air saat diklik.

**Belakang**
- **Glosarium** ala slide: tiap kamus Yomitan jadi satu halaman, lengkap dengan label jenis kata dan chip level JLPT.
- **Foto kalimat** dengan kotak subtitle kecil: halaman 1 kalimat Jepang, halaman 2 terjemahan dan sumber. Geser atau klik untuk pindah halaman. Tombol **字** di pojok foto menyembunyikan atau menampilkan kotak subtitle.
- **Terjemahan kalimat** samar sampai diklik, supaya kamu menebak dulu.
- Baris **Misc info** (雑) berisi tombol-tombol popup:

| Tombol | Isi |
|---|---|
| 頻 | Frekuensi kata (peringkat) |
| 活 | Tabel konjugasi |
| 類反 | Sinonim dan antonim |
| 絵 | Visual dari kamus bergambar |
| 部 | Bushu (radikal), komponen kanji, cara baca, contoh kosakata, urutan goresan |
| 似 | Kembaran kata: kata yang gampang tertukar |
| 敬 | Versi formal: keigo, bahasa sopan, bahasa santai |
| 注 | Catatan penulis |

- Pitch accent tampil di bawahnya kalau field `Note` terisi dari kamus pitch Yomitan.

![Popup Bushu & Radikal](<img width="521" height="338" alt="image" src="https://github.com/user-attachments/assets/27d7cc60-6ea9-4da3-b049-eb0e1a16fa0e" />
)

> Contoh popup 部 sebelum `_kanji-bunkai.js` dan font urutan goresan dipasang: bagian Komponen, Cara baca, dan Contoh kosakata menampilkan "tidak ada di kamus" sampai file itu dibuat ([docs/FILE-DATA.md](docs/FILE-DATA.md)).

## Mulai cepat

1. **Pasang Anki** dan unduh repo ini (tombol hijau *Code → Download ZIP*, lalu ekstrak).
2. **Buat note type** `Minimal Nihongo` dan tempel isi `note-type/`. Langkahnya ada di [docs/INSTALASI.md](docs/INSTALASI.md).
3. **Salin file data** dari folder `media/` ke folder `collection.media` milik Anki. Penjelasan tiap file ada di [docs/FILE-DATA.md](docs/FILE-DATA.md).
4. **Buat file data kanji dari kamusmu sendiri** dengan alat di `tools/`, lalu salin juga ke `collection.media`. Langkahnya ada di [docs/FILE-DATA.md](docs/FILE-DATA.md).
5. **Sambungkan Yomitan ke Anki** supaya kartu terisi otomatis. Lihat [docs/YOMITAN-ANKI.md](docs/YOMITAN-ANKI.md).
6. **Mulai mining.** Alur kerja lengkap dengan asbplayer atau mpvacious ada di [docs/MINING.md](docs/MINING.md).

Kalau ada yang tidak tampil sebagaimana mestinya, buka [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Isi repo

```
kororo-japan-anki/
├── README.md
├── LICENSE.md                      ringkasan lisensi dan kredit
├── CHANGELOG.md
├── note-type/
│   ├── Front-Template.html         tempel ke tab "Front Template"
│   ├── Back-Template.html          tempel ke tab "Back Template"
│   └── Styling-Aizome.css          tempel ke tab "Styling"
├── media/                          salin ke collection.media
│   ├── _kanji-bushu.js             214 radikal Kangxi, nama Indonesia
│   ├── _kanji-arti-id.js           arti 1.839 kanji dalam bahasa Indonesia
│   ├── _kembaran-n3.js             Kembaran kata (ditulis tangan, N3)
│   ├── _formal-n3.js               Versi formal (ditulis tangan, N3)
│   ├── _formal-inti.js             Versi formal, padanan inti N5-N3
│   └── README.md
├── tools/                          dibuka di browser, berjalan di komputermu
│   ├── Buat-Data-Kanji.html        membuat _kanji-bunkai.js
│   └── Buat-Data-Mirip.html        membuat _kamus-mirip.js dan _formal-otomatis.js
├── addons/
│   ├── Audio-Kalimat-Tanpa-Autoplay.ankiaddon
│   └── audio-kalimat-tanpa-autoplay/   kode sumbernya
└── docs/
    ├── INSTALASI.md                pasang note type dan file data
    ├── YOMITAN-ANKI.md             Yomitan, kamus, AnkiConnect, pemetaan field
    ├── FILE-DATA.md                tiap file data: fungsi, cara membuat, cara mengubah
    ├── MINING.md                   alur sentence mining
    ├── FITUR-DAN-CARA-KERJA.md     pembahasan fitur dan cara mengatur
    ├── ADDON-AUTOPLAY.md           add-on audio kalimat tanpa autoplay
    ├── TROUBLESHOOTING.md
    ├── TAUTAN.md                   semua tautan
    └── img/
```

## Yang tidak ikut di repo ini

| Apa | Kenapa | Cara mendapatkannya |
|---|---|---|
| Kamus Yomitan (Jitendex, JPDB, KANJIDIC, dll.) | Ukurannya besar dan punya lisensi sendiri | [docs/YOMITAN-ANKI.md](docs/YOMITAN-ANKI.md) |
| `_kanji-bunkai.js` | Dibuat dari kamus yang kamu unduh sendiri | Alat `tools/Buat-Data-Kanji.html` |
| `_kamus-mirip.js`, `_formal-otomatis.js` | Opsional, dibuat dari kamusmu | Alat `tools/Buat-Data-Mirip.html` |
| Font `_KanjiStrokeOrders.ttf` (± 18 MB) | Dibuat pihak lain, hanya untuk urutan goresan | [docs/FILE-DATA.md](docs/FILE-DATA.md) |
| Deck berisi foto dan suara dari anime atau drama | Bahan berhak cipta | Kamu buat sendiri lewat [docs/MINING.md](docs/MINING.md) |

Kartu tetap bisa dipakai tanpa file-file opsional di atas. Bagian yang datanya belum ada hanya menampilkan petunjuk singkat di popupnya.

## Catatan yang perlu kamu tahu

- **Arti kanji bahasa Indonesia ditulis dengan bantuan AI.** Isi `_kanji-arti-id.js` belum diperiksa oleh penutur atau pengajar bahasa Jepang. Anggap sebagai bahan awal dan koreksi kalau ada yang janggal (formatnya dijelaskan di [docs/FILE-DATA.md](docs/FILE-DATA.md)).
- **Dikembangkan untuk Anki desktop (Windows).** Tampilannya sudah diuji di browser, tetapi AnkiDroid dan AnkiMobile belum diuji.
- **Add-on audio** hanya jalan di Anki desktop versi 2.1.45 ke atas, dan hanya dites dengan simulasi, belum di semua versi Anki. Penjelasan dan jalan keluarnya ada di [docs/ADDON-AUTOPLAY.md](docs/ADDON-AUTOPLAY.md).
- Nama field harus sama persis dengan yang tertera di [docs/INSTALASI.md](docs/INSTALASI.md), termasuk huruf besar dan kecilnya. Salah satu huruf saja, field itu tidak akan tampil.

## Kredit dan lisensi

- **Pembuat deck:** Xiella - Xionkokoro - Anzu
- **Pembuat style:** Xiella - Xionkokoro
- **Mining sentence:** Anzu
- **Nama proyek:** Kororo Japan V.2
- **Modul:** Sentence Mining Project, Modul Universitas Diponegoro (open akses untuk semua orang)

Lisensi: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). **Tidak untuk diperjualbelikan.** Ringkasannya ada di [LICENSE.md](LICENSE.md). Kotak *Credit Info* di sisi belakang kartu menampilkan kredit yang sama dan sebaiknya tidak dihapus.

Alat dan sumber pihak ketiga (Anki, Yomitan, AnkiConnect, kamus, asbplayer, mpvacious, font) punya lisensi masing-masing. Daftar tautannya ada di [docs/TAUTAN.md](docs/TAUTAN.md).
