---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Terjemahan ini dibantu mesin. Rujuk [README bahasa Inggeris](README.md) sebagai sumber rujukan utama. Contoh kod dan pengecam API dikekalkan seperti asal.

Ini adalah kemahiran utama untuk semua pustaka SenangWebs. Ia tidak mengulangi butiran API. Ia membantu anda memilih pustaka yang betul, kemudian menghantar anda ke `SKILLS.md` pustaka itu sendiri, yang merupakan rujukan yang berwibawa.

<a id="how-to-use-this-skill"></a>
## Bagaimana untuk menggunakan kemahiran ini

1. **Cari pustaka.** Gunakan nama pakej (`senangwebs-*`), global (`SWM`, `SWN`, ...), prefiks atribut (`data-swm-*`), atau prefiks CSS (`swm-`). Jika anda mulakan dari satu tugas, lihat [Pilih mengikut tugas](#choose-by-task).
2. **Buka dia `SKILLS.md`** daripada [katalog](#library-catalog). Hanya mengisi kemahiran yang anda perlukan.
3. **Ikuti kemahiran itu.** Di mana ia berbeza dari [perhimpunan bersama](#shared-conventions) di bawah, pustaka `SKILLS.md` menang.

<a id="naming-scheme"></a>
## Skim penamaan

Terdapat satu pustaka untuk setiap huruf abjad, dan setiap prefiks adalah `sw` ditambah huruf pertama nama pustaka:

| Bahagian | Pola | Contoh (Modal) |
|---|---|---|
| Paket / repo | `senangwebs-<name>` | `senangwebs-modals` |
| Nama pendek / global | `SW` + huruf pertama | `SWM` |
| Atribut HTML | `data-sw<letter>-*` | `data-swm-btn` |
| Kelas CSS | `sw<letter>-*` | `.swm-overlay` |
| Acara DOM | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| File Dist | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

Pengecualian disenaraikan di bawah [Known quirks](#known-quirks).

<a id="library-catalog"></a>
## Katalog pustaka

Setiap sel **Skill** menghubungkan ke `SKILLS.md` pustaka itu di GitHub.

| Kunci | Pustaka | Entry / global | Gunakan untuk | Kemahiran |
|---|---|---|---|---|
| A | Animasi | `SWA.init()` | Menghidupkan elemen semasa mereka bergulir ke pandangan, menggunakan atribut data | [SKILLS.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | Beli | `SWB.refresh()` | Kedai WhatsApp: katalog produk, kereta, penapisan, beberapa kedai, pemeriksaan | [SKILLS.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | Chatbot | `new SWC.SenangWebsChatbot()` | Chatbot laman web yang menjawab dengan kata kunci, melalui AI yang serasi OpenRouter, atau kedua-duanya | [SKILLS.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | Dek | `new SWD()` | Presentasi slaid dari HTML, Markdown atau JSON, dengan tema, peralihan dan eksport | [SKILLS.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | Epoch | `new SWE()` | Perhitungan terbalik untuk tarikh, masa tempoh dan jam hidup | [SKILLS.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | Kerangka | `new SWF()` | Yang mudah disentuh carousel/slider dengan permainan automatik dan titik putus | [SKILLS.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | Galeri | `new SWG()` | kotak lampu imej yang boleh diakses dengan caption dan keyboard/swipe navigasi | [SKILLS.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | Kumpulan | `new SWH()` | Pengurus tab yang memuat halaman dalam iframes atas permintaan dan ingat tab terbuka | [SKILLS.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | Indeks | `new SWI()` | Senarai HTML yang boleh dicari, berpagin yang dibina dari JSON | [SKILLS.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | Jot | `SWJ.init()` | Klik untuk menyalin butang dengan copied/failed maklum balas | [SKILLS.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | Kompor | `new SWK()` | Editor pemodelan 3D yang dibina di Three.js (bentuk, transformasi, eksport ke GLTF/GLB/STL) | [SKILLS.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | Pemuatan | hanya auto-init | Skrin memuat laman penuh (spinner, pulsa atau imej) | [SKILLS.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | Modal | `SWM.createModal()` | Dialog modal dengan kandungan anda sendiri, yang ditakrifkan dalam markup atau JS | [SKILLS.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | Pengumuman | `new SWN()` | Peringatan, pengesahan dan dialog segera berdasarkan janji, toast dan barisan | [SKILLS.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | Satu | `new SWO()` | Live yang boleh dimasukkan HTML/CSS/JS editor dengan perancangan sandbox dan konsol | [SKILLS.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | Fotobooth | `new SWP()` | Editor imej pelayar dengan lapisan, mod campuran, alat dan penapis | [SKILLS.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | Kuis | `SWQ.init()` | Kuiz dengan 5 jenis soalan, 3 mod maklum balas dan penanda masa | [SKILLS.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | Roll | `new SWR()` | Pemasaran media vertikal yang boleh digulung dalam gaya Reels atau Shorts | [SKILLS.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | Cerita | `new SWS()` | Novel visual: adegan, watak dan dialog mesin ketik | [SKILLS.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | Perjalanan | `new SWT.Tour()` | 360 ° lawatan maya (A-Frame), ditambah editor visual tanpa kod | [SKILLS.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | Terbuka | `new SWU()` | Pemirsa dan editor grafik aliran JSON yang kekal selaras dengan teks mentah | [SKILLS.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | Ayat | `data-swv-player` (Komponen A-Frame) | Pengendalian pemain pihak ketiga dalam A-Frame/WebXR adegan | [SKILLS.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | Papan Putih | `SWW.init()` | Papan putih digital untuk lukisan vektor, dengan lapisan dan eksport | [SKILLS.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | Pengalaman | `new SWX()` | Permainan berasaskan grid, tutorial dan teka-teki gaya Sokoban | [SKILLS.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | Hasil | `SWY.initBarChart()` … | Jarak bar, pai dan garis tanpa ketergantungan | [SKILLS.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | Sifar | `new SWZ()` | Pelancongan yang menyoroti bahagian halaman langkah demi langkah | [SKILLS.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### Fail kemahiran tambahan

Senangwebs-tur juga mempunyai panduan agen yang lebih terperinci:

- [Ringkasan seni bina](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): bagaimana penonton (`SWT.Tour`) dan editor sesuai bersama
- [Pembuat dan konfigurasi lawatan](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md): format JSON untuk lawatan
- [Pembangunan editor](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md): cara menukar atau memperluaskan editor visual

<a id="choose-by-task"></a>
## Pilih mengikut tugas

| Awak perlu... | Penggunaan |
|---|---|
| Dialog yang menunjukkan tanda tangan atau kandungan anda sendiri | **Modal** (M) |
| `alert` / `confirm` / `prompt` penggantian, toast, atau hasil yang dijangkakan | **Pengumuman** (N) |
| Pengunggah halaman penuh yang kekal sehingga halaman dimuat | **Pemuatan** (L) |
| Elemen yang menghidupkan semasa anda bergulir | **Animasi** (A) |
| Butun salinan ke papan klip | **Jot** (J) |
| Langkah demi langkah melalui UI anda sendiri | **Sifar** (Z). Ini bukan Tour. |
| Tur panorama 360 darjah di sebuah tempat | **Perjalanan** (T). Ini bukan Zero. |
| Kerusel slide mendatar | **Kerangka** (F) |
| Kotak lampu imej untuk klik untuk memperbesar | **Galeri** (G) |
| Pemakanan geser menegak bervertikal skrin penuh | **Roll** (R) |
| Persembahan slide show | **Dek** (D) |
| Cerita interaktif dengan dialog bercabang | **Cerita** (S) |
| Senarai yang dapat dicari, berpasangan dari JSON | **Indeks** (I) |
| Carta | **Hasil** (Y) |
| Cara untuk melihat atau mengedit struktur JSON sebagai grafik | **Terbuka** (U) |
| Pengiraan terbalik, penjadwal atau jam | **Epoch** (E) |
| Sebuah kedai yang memeriksa melalui WhatsApp | **Beli** (B) |
| Widget sembang, skrip atau disokong AI | **Chatbot** (C) |
| Soalan atau penilaian | **Kuis** (Q) |
| Beberapa halaman dalam tab dalam satu shell | **Kumpulan** (H) |
| Lapangan permainan kod hidup | **Satu** (O) |
| Mengedit imej | **Fotobooth** (P) |
| Lukisan, perancangan atau papan putih dengan tangan bebas | **Papan Putih** (W) |
| Pemodelan 3D | **Kompor** (K) |
| Satu yang boleh berjalan 3D/WebXR avatar | **Ayat** (V) |
| A 2D tile/grid permainan atau teka-teki | **Pengalaman** (X) |

<a id="shared-conventions"></a>
## Perhimpunan bersama

Peraturan ini berlaku untuk setiap pustaka kecuali `SKILLS.md` sendiri mengatakan sebaliknya.

<a id="workflow"></a>
### Aliran kerja

- Setiap pustaka mempunyai repositori Git sendiri (`github.com/a-hakim/senangwebs-<name>`). Kerja, menjalankan arahan dan melakukan di dalam repositori itu, satu repositori pada satu masa.
- Sebelum mengedit, baca `README.md`, `package.json` dan fail sumber yang akan anda sentuh. Cocok dengan gaya yang ada. Pustaka tidak menggunakan kerangka kerja. Kebanyakan ditulis dalam vanilla JS; Zero dan Satu ditulis dalam TypeScript.
- Cabang lalai berbeza: beberapa repositori menggunakan `main` dan lain-lain menggunakan `master`. GitHub link di titik katalog di sebelah kanan.

<a id="compatibility"></a>
### Kompatibiliti

- Simpan API yang didokumentasikan backwards compatible: atribut HTML, tanda tangan kaedah, nama eksport, nama acara, kelas CSS dan nama fail dist.
- Apabila API awam atau tingkah laku berubah, mengemas kini `README.md` dan `SKILLS.md` pustaka itu juga, dan simpan contoh-contoh yang dapat disalin-diletakkan.

<a id="build-and-release"></a>
### Membina dan melepaskan

- `dist/` adalah artefak yang diterbitkan. Jalankan `npm run build` selepas sebarang perubahan sumber atau CSS.
- Beberapa pustaka juga mempunyai cek pakej seperti `check:package`, `verify:package`, `test:package` atau `npm pack --dry-run`. Putar mereka apabila anda menyentuh titik kemasukan atau `package.json`.
- Jangan pernah menerbitkan ke npm secara automatik.

<a id="testing"></a>
### Ujian

- **Tanya sebelum menjalankan ujian unit** dalam mana-mana pustaka, kecuali pengguna telah membenarkan pada sesi ini. Ini termasuk skrip yang memanggil ujian, seperti `prepublishOnly`, `check` atau `release`. Setiap `SKILLS.md` berakhir dengan peraturan ini.
- Jalankan arahan di bahagian **Validation** `SKILLS.md` pustaka.
- Periksa pustaka penggambaran dengan mata dalam penyemak imbas, kerana pembinaan yang berlalu tidak membuktikan mereka menggambar apa-apa:
  - Kompor (kanvas WebGL)
  - Fotobooth dan Whiteboard (2D kanvas)
  - Tour dan Ayat (A-Frame adegan)
  - Satu (preview iframe dan konsol)
  - Roll (pemainan video dan sentuhan)

<a id="security"></a>
### Keselamatan

- Membina DOM dinamik dengan `createElement` / `textContent`, dan gunakan pendengar terdelegasi bukannya pengendali dalam talian.
- Pilihan yang menerima HTML (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`, Jot status atribut, dan sebagainya) mengambil kandungan yang dipercayai sahaja. Teks biasa adalah default selamat.
- Deck dan Chatbot membersihkan HTML dengan DOMPurify. Simpan di tempatnya.
- Hanya membenarkan URL `http`/`https` di mana data pengguna menjadi pautan (lihat Buy's `isSafeUrl()`).
- Simpan kunci API sebenar di pelayan (Chatbot).

<a id="lifecycle"></a>
### Kitaran hayat

- Kebanyakan pustaka auto-initialize dari mereka `data-sw*` Container di DOM siap. Untuk kandungan yang ditambahkan kemudian, gunakan `refresh()` / `init()` / `autoInit()` untuk memindai semula laman.
- `destroy()` mesti mengeluarkan setiap pendengar, pengendali, pemerhati, bingkai animasi dan sumber WebGL contoh yang dibuat. Di mana pustaka mendokumentasikannya, `destroy()` adalah idempotent dan elemen boleh dimulakan semula selepas itu.

<a id="shared-dependency"></a>
### Pergantungan bersama

- Ikon datang dari `@bookklik/senangstart-icons`. Beli dan Gallery menyalin beberapa ikon yang mereka gunakan ke sumber mereka sendiri, dan Kiln, Satu, Photobooth, Tour dan Whiteboard bergantung pada pakej atau bungklingnya. Simpan atribusi apabila anda menambah ikon.

<a id="known-quirks"></a>
## Keanehan yang diketahui

Jangan keluarkan ini. Mereka adalah tingkah laku yang didokumentasikan, dan beberapa hanya wujud sehingga kod lama terus berfungsi.

- **Pengalaman** membaca sifat grid dan kedudukannya sebagai `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` dan `data-swx-size` daripada 1.0.4. Yang lebih tua `data-swc-*` ejaan (Perifiks Chatbot) masih dibaca untuk keserasian ke belakang. Tulis `data-swx-*` dalam tanda baru, dan membaca konteks sebelum anda menganggap lama `data-swc-*` Atribut milik Chatbot.
- **Papan Putih** bermula dengan `SWW.init()`. Global huruf kecil `sww` adalah alias dari `SWW` disimpan untuk kod yang lebih lama.
- **Sifar** mendefinisikan global `SWZ` (pengeluar) dari 0.9.4, dan eksport `SWZ` sebagai nama alias `SenangWebsZero`. Ruang nama global yang lebih lama `swz` (`new swz.SenangWebsZero()`) masih berfungsi. File terakhirnya adalah `swz.umd.js`.
- **Beli** mencipta satu contoh bersama secara automatik. Dari 1.4.1, panggil kaedahnya melalui `SWB` global (`SWB.refresh()`, `SWB.addToCart()`, ...), dan mendapatkan contoh itu sendiri dengan `SWB.getInstance()`. Kes ini juga dinyatakan sebagai `window.swb`, jadi lebih tua `window.swb.refresh()` Kod masih berfungsi.
- **Verse** merekodkan komponen A-Frame `data-swv-player`, yang anda configure dengan sintaks sifat A-Freme, bukan atribut data berasingan.
- **Perjalanan** dan **Chatbot** menggunakan pembina dengan ruang nama: `SWT.Tour` dan `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## Format SKILLS.md

`SKILLS.md` setiap pustaka mengikuti susun atur yang sama, supaya ejen boleh mencari maklumat yang sama di tempat yang sama.

1. **Bahan depan** dengan tepat `name` (`senangwebs-<name>`), `description` (satu ayat), `version` (mestilah sama `package.json`) dan `package`.
2. **Title**: `# SenangWebs <Name> (SW<Letter>)`.
3. **`## Quick Reference`**: peluru `Purpose`, `Entry` (sumber → fail yang diterbitkan), `Global`, `Types` (hanya apabila pengisytiharan dihantar), `Dependencies` (waktu berjalan) dan `Scripts` (setiap skrip dalam `package.json`, mengikut urutan). Pilihan `Node.js (development)` Peluru itu terakhir.
4. **`## Workflow`**: bermula dengan "Berkerja dari akar repositori. " Ia menamakan prefiks CSS dan, dalam tebal, semakan visual mana-mana yang diperlukan pustaka. Ia tidak mengandungi laluan fail tempatan.
5. **`## HTML Data Attributes`**: hanya apabila pustaka membaca `data-sw<letter>-*` sifat.
6. **`## JavaScript API`**, dengan `###` Bahagian kecil seperti Kaedah, Acara, Pilihan atau Kitaran Kehidupan.
7. Bahagian khusus pustaka pilihan seperti Kawalan atau model data, diletakkan di sini.
8. **`## Focus Areas`**, maka **`## Implementation Guidance`**.
9. **`## Validation`** terakhir: blok perintah `bash`, nota di mana skrip menjalankan ujian unit, dan baris penutup ini:
   > Tanya pengguna sebelum menjalankan sebarang ujian unit, termasuk skrip yang menjalankan mereka, kecuali mereka telah membenarkan dalam sesi ini.

<a id="maintaining-this-index"></a>
## Menjaga indeks ini

Apabila anda menambah, menukar nama atau pensiun pustaka:

1. Tambah atau mengemas kini barisnya dalam [katalog](#library-catalog), dengan cawangan GitHub yang betul, dan dalam [Pilih mengikut tugas](#choose-by-task).
2. Pastikan pustaka mempunyai `SKILLS.md` pada akarnya yang mengikuti format [SKILLS.md](#skillsmd-format).
3. Simpan nombor versi dalam `SKILLS.md` setiap pustaka sendiri, bukan di sini, supaya indeks ini tidak tersesat.
