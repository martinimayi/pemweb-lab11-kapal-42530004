# Tactical Naval Combat (Praktikum Pemrograman Web - Pertemuan 11)

Game pertempuran kapal laut (*Battleship*) berbasis peramban melawan Bot AI yang dibangun menggunakan **Vanilla JavaScript (ES6+)** dan **Manipulasi DOM Dinamis** tanpa pustaka eksternal.

**Identitas Mahasiswa:**
- **Nama:** Ni Wayan Jati Martini
- **NIM:** 42530004
- **Topik:** Eksplorasi ES6+ & Manipulasi DOM Dinamis

## Fitur Utama
- **Papan Lautan Dinamis 8×8:** Dibangkitkan secara dinamis di memori menggunakan `DocumentFragment` dan `replaceChildren()`.
- **Penempatan Kapal Acak:** 4 unit kapal (total 11 petak: Kapal Induk 4, Kapal Penjelajah 3, Kapal Perusak 2, Kapal Selam 2) ditempatkan secara acak tanpa bertumpuk.
- **Event Delegation & Bot AI:** Penanganan klik efisien pada papan musuh dengan jeda berpikir Bot AI sebesar 700ms.
- **Log Pertempuran Real-Time:** Mencatat setiap tembakan secara aman menggunakan `textContent` (mencegah XSS).
- **Custom Modal:** Menampilkan dialog kemenangan/kekalahan menggunakan HTML/CSS dan `classList` (tanpa `alert()` atau `confirm()`).
- **Lab Challenge (Statistik Akurasi Real-Time):** Menampilkan total tembakan pemain dan persentase akurasi yang diperbarui otomatis setiap giliran.

## Cara Bermain
1. Buka file `index.html` di peramban (atau melalui Live Server).
2. Klik salah satu kotak biru pada papan kanan (**Radar Musuh / Bot AI**) untuk menembak.
3. Jika **HIT**, kotak berubah merah dengan efek ledakan; jika **MISS**, kotak berubah gelap dengan cipratan air.
4. Bot AI akan membalas tembakan secara otomatis setelah 0,7 detik.
5. Hancurkan seluruh **11 petak** kapal musuh terlebih dahulu untuk memenangkan permainan.

## Kredit & Sumber Aset Gambar
- `assets/images/ship-player.png`: [Battleship icons created by wanicon - Flaticon](https://www.flaticon.com/free-icons/battleship)
- `assets/images/explosion.png`: [Bomb icons created by Ylivdesign - Flaticon](https://www.flaticon.com/free-icons/bomb)
- `assets/images/splash.png`: [Water icons created by Magnific - Flaticon](https://www.flaticon.com/free-icons/water)