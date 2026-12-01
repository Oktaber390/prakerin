# SIPRAKERIN

Sistem Absensi & Laporan Harian Praktik Kerja Lapangan (Prakerin) untuk siswa di **UIN Siber Syekh Nurjati Cirebon**.

Format Daftar Hadir dan Laporan Berkala mengikuti buku prakerin yang dipakai di lapangan.

## Fitur

### Siswa
- Login dengan NIS dan kata sandi (akun dibuat otomatis saat pertama masuk)
- Absen datang dan pulang dengan jam WIB otomatis
- Keterangan: Offline, Online, Izin, Sakit
- Laporan harian: tanggal, divisi/tempat kegiatan, jenis pekerjaan, jam mulai dan selesai
- Dashboard ringkasan: hari hadir, jumlah laporan, riwayat terakhir
- Rekap Daftar Hadir dan Laporan Berkala, cetak/PDF, dan unduh CSV

### Admin
- Login admin
- Dashboard: jumlah siswa, hadir hari ini, laporan menunggu, kehadiran 7 hari, grafik batang
- Data siswa beserta jumlah hadir dan laporan
- Verifikasi laporan (beri atau batalkan paraf pembimbing)
- Rekap seluruh siswa atau per siswa, cetak/PDF, dan CSV

## Struktur Berkas

```
sipraKerin/
├── index.html   # seluruh aplikasi (HTML + CSS + JavaScript)
└── README.md    # dokumentasi ini
```

## Cara Menjalankan

1. Simpan `index.html` dan `README.md` dalam satu folder.
2. Buka folder di Antigravity (**File → Open Folder**).
3. Jalankan salah satu:
   - Ekstensi **Live Server** (klik kanan `index.html` → *Open with Live Server*), atau
   - Klik dua kali `index.html` untuk membukanya di browser, atau
   - Minta agent: *"Jalankan index.html di browser."*

Tidak perlu instalasi, build, atau internet.

## Akun Bawaan

| Peran | Username | Kata sandi |
|-------|----------|------------|
| Admin | `admin`  | `admin123` |
| Siswa | NIS      | dibuat sendiri saat pertama masuk (minimal 4 karakter) |

> **Ganti kata sandi admin** di `index.html`, pada baris `const ADMIN={u:'admin',p:'admin123'};`.

## Model Data

Data disimpan di `localStorage` browser dengan awalan `sp_`.

| Koleksi | ID dokumen | Isi |
|---------|-----------|-----|
| `profiles` | `nis_<NIS>` | `nama, nis, komp, tempat, pemb` |
| `att` | `nis_<NIS>_<YYYY-MM-DD>` | `uid, date, ket, in, out` |
| `rep` | acak | `uid, date, div, job, from, to, ok` |
| `acc` | `<NIS>` | hash SHA-256 kata sandi |

## Batasan Versi Ini

- Data hanya tersimpan di **satu browser pada satu perangkat**, sehingga admin tidak bisa melihat data siswa yang absen di perangkat lain.
- Kata sandi admin tertulis di dalam kode sumber, jadi bisa dibaca siapa pun yang membuka berkas.
- Tidak ada validasi lokasi atau foto saat absen.

## Rencana Pengembangan

1. **Backend dan database bersama** (Firebase, Supabase, atau PHP + MySQL) agar semua siswa dan admin memakai data yang sama.
2. Autentikasi server dengan peran (admin, pembimbing, siswa).
3. Paraf tanda tangan digital (coretan) pada absensi dan laporan.
4. Foto bukti kegiatan dan validasi lokasi absen (geolocation).
5. Peran terpisah untuk pembimbing lapangan dan guru pembimbing.
6. Ekspor rekap ke PDF dengan kop surat dan format buku prakerin.

## Prompt untuk Agent Antigravity (Migrasi ke Backend)

Salin teks berikut ke agent:

```text
Saya punya aplikasi SIPRAKERIN satu file (index.html) untuk absensi dan laporan
harian siswa prakerin. Saat ini data disimpan di localStorage melalui fungsi mkdb().

Tugas:
1. Pertahankan tampilan dan fitur yang ada.
2. Ganti mkdb() dengan koneksi ke Supabase (atau Firebase) dengan API yang sama:
   collection(c).onSnapshot(cb), collection(c).add(data),
   doc("c/id").set/update/delete.
3. Ganti login lokal dengan autentikasi server. Peran: admin dan siswa.
4. Tambahkan aturan akses: siswa hanya boleh menulis data miliknya sendiri,
   admin boleh membaca semua dan mengubah status persetujuan laporan (ok).
5. Pindahkan kredensial admin dari kode ke sistem autentikasi.
6. Buat petunjuk deploy singkat di README.md.
```
