# Blok Family Medicine · Ranger HQ

Halaman indeks untuk rangkuman kuliah Blok Family Medicine, Semester 7.
Dibuat oleh Ranger HQ.

Halaman ini membantu menemukan rangkuman dengan cepat dan menentukan kuliah mana yang perlu didahulukan, berdasarkan blueprint soal ujian blok.

## Fitur

- **Empat cara melihat kuliah**: berdasarkan topik besar, prioritas soal, pekan, atau dosen pengampu.
- **Prioritas dari blueprint**: kuliah dengan 8 soal ditandai prioritas tinggi, 7 soal prioritas sedang, dan 4 soal lebih ringan. Total blok ini 100 soal dari 15 kuliah.
- **Pencarian**: menyaring judul kuliah dan nama dosen.
- **Penanda sudah dibaca**: centang di tiap kartu, lengkap dengan hitungan progres. Tanda disimpan di browser masing-masing pengguna (localStorage), jadi tidak dibagikan antar orang atau antar perangkat, dan akan hilang jika data browser dihapus.
- **Satu berkas, tanpa instalasi**: hanya HTML, CSS, dan JavaScript biasa, tanpa framework atau proses build.

## Struktur Folder

```
.
├── index.html                 # halaman indeks
├── <berkas rangkuman>.html    # satu berkas per kuliah
├── README.md
├── LICENSE
└── .gitignore
```

Berkas rangkuman harus berada di folder yang sama dengan `index.html`, karena link ditulis relatif.

## Menambahkan atau Mengubah Link Rangkuman

Buka `index.html`, cari bagian `var LINKS` di awal script, lalu isi dengan format `nomor kuliah: "nama file",`:

```js
var LINKS = {
  1: "Lingkup Kedokteran Keluarga - dr Yusuf.html",
  2: "Status Klinis - dr Harti.html",
};
```

Nomor mengikuti nomor kuliah pada blueprint soal. Kuliah yang belum punya link otomatis tampil dengan label "rangkuman segera". Nama file harus persis sama, termasuk huruf besar-kecil, karena GitHub membedakannya. Edit sebaiknya memakai editor kode seperti VS Code supaya tanda kutip tidak berubah menjadi kutip melengkung.

## Deploy dengan GitHub Pages

1. Buat repositori baru di GitHub, lalu unggah semua berkas, termasuk berkas rangkuman.
2. Buka **Settings → Pages**.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Simpan. Setelah beberapa menit, halaman bisa diakses di `https://<username>.github.io/<nama-repo>/`.

Jika halaman belum berubah setelah pembaruan, refresh keras dengan `Cmd + Shift + R` (Mac) atau `Ctrl + Shift + R` (Windows).

## Catatan Konten

Materi di dalam rangkuman bersumber dari kuliah Blok Family Medicine, Fakultas Kedokteran UMS, dan hak atas isi kuliah tetap pada para dosen pengampu. Rangkuman ini dibuat untuk keperluan belajar bersama dan bukan pengganti materi resmi atau panduan blok.

## Lisensi

Kode halaman indeks dirilis di bawah [Lisensi MIT](LICENSE). Lisensi ini mencakup kode halaman saja, bukan materi kuliah.
