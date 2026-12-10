# codepall.github.io

Situs pribadi Codepall yang di-hosting lewat **GitHub Pages**
(repo `<username>.github.io`, branch `main`).

Live di: https://codepall.github.io/

## ⚠️ Aturan penting sebelum mengedit

**Setiap file `.html` di repo ini adalah URL publik yang kemungkinan sudah
tersebar** (dibagikan ke teman/grup, bookmark, dll), misalnya:

- `exam.html` → `https://codepall.github.io/exam.html`
- `ngl/index.html` → `https://codepall.github.io/ngl/`

Karena itu:

- **Jangan rename / pindahkan file halaman publik** tanpa membuat file
  pengganti (redirect) di nama lama — link lama akan 404.
- Jangan hapus `google01d2b7e86095e2c0.html` — itu file verifikasi Google
  Search Console, bukan halaman.
- Folder `main/` (halaman "Aditz store") dan `marson.html`/`marson.jpg`
  adalah halaman publik lama — biarkan apa adanya kecuali diminta diubah.

## Daftar halaman

| File | URL | Keterangan |
| --- | --- | --- |
| `index.html` | `/` | Beranda |
| `cek-khodam.html`, `custom-khodam.html` | `/cek-khodam.html` | Cek khodam |
| `topupml.html` | `/topupml.html` | Halaman top up palsu (parodi) |
| `drive.html` | `/drive.html` | Online drive tanpa login |
| `SoPPs.html` | `/SoPPs.html` | Downloader game PPSSPP |
| `ipa.html`, `ipa2026.html` | `/ipa.html` | Catatan/latihan IPA |
| `dynamic.html` | `/dynamic.html` | Listrik dinamis |
| `ppkn2026.html`, `ppkn/` | `/ppkn2026.html`, `/ppkn/` | Materi/latihan PPkn |
| `exam.html` | `/exam.html` | Pusat latihan soal SAS ganjil kelas 9 |
| `8des2026.html`, `9des2026.html` | `/8des2026.html`, `/9des2026.html` | Latihan soal tanggal tsb. |
| `ngl/` | `/ngl/` | Spam NGL |
| `nik/` | `/nik/` | Parser NIK |
| `osis/`, `osis2/` | `/osis/`, `/osis2/` | Essay & formulir OSIS |
| `ujian/` | `/ujian/` | Kumpulan file soal ujian |
| `7c.html` | `/7c.html` | Halaman kelas 7C versi lama (statis) |
| `marson.html` | `/marson.html` | Halaman gambar `marson.jpg` |
| `main/` | `/main/` | Halaman "Aditz store" (lama) |
| `termux/dexmode.zip` | `/termux/dexmode.zip` | File unduhan |
| `limas.pdf`, `Data Siswa SMPN 2 Blitar *.pdf` | `/*.pdf` | File PDF (nama mengandung spasi — URL-nya perlu di-encode `%20`) |

## Folder `7c/` (web kelas, Vite + React)

- `7c/src/`, `7c/public/`, `7c/index.html` — **source code** aplikasi.
- `7c/dist/` — **hasil build** (`npm run build`). Isinya otomatis
  menyalin semua aset dari `public/`, jadi duplikasi file antara
  `dist/` dan `public/` itu normal. Jangan edit file di `dist/` secara
  manual — edit source-nya lalu build ulang.
- Konfigurasi Firebase ada di `7c/src/firebase.js`. File itu memang
  ter-commit (config Firebase web bukan secret), tapi tetap jangan
  taruh kunci rahasia apa pun di repo publik ini.

## Menambah halaman baru

1. Buat file `.html` baru (di root untuk halaman tunggal, atau folder
   baru berisi `index.html` untuk halaman multi-file).
2. Pakai link **relatif** antarhalaman (mis. `href="exam.html"`,
   `src="me.jpg"`) supaya halaman tetap jalan saat di-preview lokal.
3. Tambahkan entri di tabel daftar halaman di README ini.
4. Commit & push ke `main` — GitHub Pages akan deploy otomatis.

## Catatan lain

- Tidak ada `_config.yml`/`CNAME`: situs murni HTML statis di domain
  default `codepall.github.io`.
- `404.html` adalah halaman yang ditampilkan GitHub Pages saat URL
  tidak ditemukan.
- File berukuran besar (PDF siswa ±12 MB & ±3 MB, `main/scare.mp3`)
  masih di bawah batas GitHub Pages (file maks. 25 MB), tapi sebaiknya
  tidak menambah file besar baru ke repo ini.
