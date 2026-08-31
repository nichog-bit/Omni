# Omni Desktop (Electron wrapper)

Ini adalah pembungkus Electron untuk `Omni_Suite_V6.html` supaya bisa jadi
aplikasi desktop native di **Mac** dan **Windows**. Semua modul (Inventory
Count, Cash Count, Review Draft, Materialitas, dll.) sudah ter-embed di dalam
satu file HTML tersebut, jadi tidak perlu file tambahan — cukup dibungkus.

## Struktur folder

```
omni-desktop/
├── main.js           # entry point Electron (buka window + load app/index.html)
├── package.json       # config app + electron-builder (target dmg/nsis/dll)
├── app/
│   └── index.html     # salinan dari Omni_Suite_V6.html (jangan diedit manual,
│                       # cukup timpa file ini kalau ada versi baru)
└── build/              # taruh ikon aplikasi di sini (lihat bagian Ikon)
```

## 0. Cara termudah: build otomatis lewat GitHub Actions (tidak perlu Mac fisik / Terminal)

Sudah disiapkan workflow di `.github/workflows/build.yml` yang otomatis build
`.dmg` (Mac, universal Intel+Apple Silicon) **dan** installer `.exe`
(Windows) sekaligus, tanpa kamu perlu install Node.js atau buka Terminal
sama sekali — semua proses jalan di server GitHub.

**Langkah-langkah (sekali setup):**

1. Buat akun GitHub kalau belum punya (gratis) di [github.com](https://github.com).
2. Buat repository baru (bisa **Private** kalau tidak mau publik), misal
   nama `omni-desktop`.
3. Upload seluruh isi folder `omni-desktop` ini ke repo tersebut. Cara
   termudah tanpa command line: di halaman repo GitHub, klik
   **Add file → Upload files**, lalu drag semua isi folder (termasuk folder
   tersembunyi `.github` — kalau website tidak menerima drag folder,
   pakai [GitHub Desktop](https://desktop.github.com) yang punya tombol
   klik biasa).
4. Setelah upload selesai, buka tab **Actions** di repo tersebut. Workflow
   "Build Omni Desktop" akan otomatis jalan (atau klik **Run workflow**
   kalau belum jalan otomatis).
5. Tunggu sekitar 5–10 menit sampai muncul tanda centang hijau.
6. Klik workflow run yang selesai tadi → scroll ke bagian **Artifacts** di
   bawah → download **Omni-macOS** (isinya `.dmg`) dan **Omni-Windows**
   (isinya `.exe`).
7. Setiap kali ada revisi ke `app/index.html`, upload ulang file itu ke
   repo (replace), workflow akan build ulang otomatis dan hasil baru
   tersedia di tab Actions.

Setelah ini di-setup sekali, ke depannya update `.dmg`/`.exe` tinggal ganti
file HTML di repo — tidak perlu ulangi setup apa pun.

---

## Alternatif: build manual di komputer sendiri

Kalau punya akses ke Mac/Windows langsung dan familiar Terminal, ini opsi
lebih cepat untuk sekali coba.



Butuh [Node.js](https://nodejs.org) terpasang (versi 18+ disarankan).

```bash
cd omni-desktop
npm install
npm start
```

Ini akan membuka Omni dalam window desktop biasa (belum jadi installer).
Cocok untuk mengecek semua fitur (upload Excel, export xlsx/PDF, dark mode,
dll.) berjalan normal sebelum build installer.

## 2. Ikon aplikasi

Sudah disediakan di folder `build/` (dibuat dari logo/favicon Omni yang ada
di file HTML aslinya):
- `icon.icns` — untuk Mac
- `icon.ico` — untuk Windows
- `icon.png` — untuk Linux/fallback

Tidak perlu langkah tambahan. Kalau nanti mau ganti dengan logo lain, tinggal
timpa ketiga file ini (ukuran sumber idealnya 1024×1024 PNG sebelum
dikonversi).

## 3. Build installer

**Penting soal platform:** `dmg` (Mac) hanya bisa di-build di macOS.
`.exe`/nsis (Windows) idealnya di-build di Windows, tapi electron-builder
juga bisa cross-build dari Mac/Linux dengan sedikit setup tambahan (Wine).
Cara paling aman: build Mac di Mac, build Windows di Windows/CI.

```bash
# Di Mac, untuk hasil .dmg dan .zip:
npm run dist:mac

# Di Windows, untuk hasil installer .exe dan versi portable:
npm run dist:win

# Kalau mau coba build keduanya sekaligus dari satu mesin (perlu setup Wine di Mac/Linux):
npm run dist:all
```

Hasil installer akan muncul di folder `release/`.

## 4. Update ke versi Omni yang lebih baru

Kalau ada revisi baru dari `Omni_Suite_V6.html`, tinggal timpa file di
`app/index.html` dengan versi barunya, lalu build ulang. Tidak perlu ubah
`main.js` atau `package.json` kecuali menambah fitur native (misalnya save
file langsung ke disk tanpa dialog browser, auto-update, dsb.).

## Catatan teknis

- Aplikasi ini murni HTML/CSS/JS + `localStorage`, jadi berjalan identik di
  Electron seperti di browser — termasuk export ke Excel/PDF (lewat
  download dialog bawaan Electron) dan dark mode.
- Link/tombol yang membuka tab baru otomatis diarahkan ke browser default
  OS (bukan window Electron baru) lewat `setWindowOpenHandler` di `main.js`.
- Kalau nanti mau tambah fitur native (auto-update, simpan file langsung ke
  folder klien tanpa dialog, dsb.), itu perlu kode tambahan di `main.js` —
  tinggal bilang saja.
