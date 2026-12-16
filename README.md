# Panel Studio 3D — Resource Model

Repo ini menyimpan model untuk aplikasi Panel Studio 3D (preview warna).
Tombol **Update Model** di aplikasi membaca `manifest.json` di repo ini,
lalu mengunduh model terbaru.

## Struktur

- `manifest.json` — daftar model yang tersedia di aplikasi.
- `models/<NamaModel>/panel.stl.gz.b64` — file panel (STL terkompres).
- `models/<NamaModel>/text.stl.gz.b64` — file text (STL terkompres).

## Menambah model baru

Cara paling gampang: bilang ke Muse "tambah model <nama>" sambil
menyiapkan `panel.stl` dan `text.stl` dari Fusion (origin yang sama).
Muse yang mengunggah ke repo ini dan memperbarui `manifest.json`.
Setelah itu customer cukup klik **Update Model** di aplikasinya.
