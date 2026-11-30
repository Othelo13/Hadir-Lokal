# Finalisasi Modul Izin & Sakit — Hadir-Lokal

> **Tanggal dokumentasi:** 30 November 2026  
> **Lingkup:** pengembangan dan UAT lokal (belum untuk produksi)  
> **Repository:** `Othelo13/Hadir-Lokal`  
> **Branch pengembangan:** `feature/daily-attendance-ui`  
> **Baseline aplikasi yang diuji:** `2671f69530c1655a664489953b96ebaba3cd5c23`  
> **Status:** fungsi dan antarmuka modul **lulus UAT lokal menurut laporan penguji**; verifikasi otomatis **236/236 lulus**, typecheck dan build lulus.  
> **Batas keputusan:** tidak melakukan merge ke `main`, tidak deployment produksi, dan tidak mengganti database lokal.

Dokumen ini menggabungkan implementasi yang terverifikasi pada baseline di atas dengan hasil UAT manual yang dilaporkan selama pengembangan. Status **lulus UAT lokal** tidak boleh ditafsirkan sebagai persetujuan audit keamanan, privasi, atau kesiapan deployment publik.

## 1. Ruang lingkup dan tujuan

Modul memungkinkan anggota magang mengajukan **Izin** atau **Sakit**, mengikuti status keputusan admin, membatalkan pengajuan yang masih menunggu, dan mengakses lampiran pendukung. Admin dapat melihat seluruh pengajuan, meninjau serta memutuskan pengajuan, membatalkan persetujuan, dan memeriksa bukti lampiran. Pengajuan yang disetujui terintegrasi dengan perhitungan Rekap Absensi.

Tidak termasuk ruang lingkup modul: pembayaran, notifikasi eksternal, unggah banyak lampiran per pengajuan, pemindaian antivirus, kebijakan retensi otomatis, atau publikasi sistem.

### 1.1 Status dan label aplikasi

| Status penyimpanan | Label UI | Makna |
| --- | --- | --- |
| `pending` | Menunggu persetujuan | Dikirim anggota, belum diputuskan admin |
| `approved` | Disetujui | Izin/Sakit disahkan admin untuk hari kerja efektif |
| `rejected` | Ditolak | Admin menolak dengan alasan |
| `cancelled` | Dibatalkan | Pemilik membatalkan saat pending, atau admin membatalkan status yang diperbolehkan |

Jenis pengajuan internal: `leave` (Izin) dan `sick` (Sakit).

## 2. Alur pengguna dan antarmuka

### 2.1 Anggota magang

1. Login sebagai anggota aktif dan buka menu **Izin & Sakit**.
2. Klik **Ajukan izin/sakit**, pilih jenis, tanggal mulai–selesai, dan masukkan alasan.
3. Opsional: pilih satu file JPG/JPEG, PNG, atau PDF maksimal **5 MiB**; nama file terpilih dapat dilihat dan lampiran dapat dihapus sebelum mengirim.
4. Klik **Kirim pengajuan**. Pengajuan baru berstatus **Menunggu persetujuan**.
5. Pantau daftar riwayat, filter status, dan buka detail dengan mengeklik seluruh baris (juga mendukung Enter/Space).
6. Dalam detail modal tersedia jenis, status, periode, jumlah hari kerja efektif, alasan, riwayat status, dan lampiran untuk diunduh jika ada.
7. Anggota pemilik dapat **membatalkan** pengajuan yang masih `pending`; anggota **tidak** dapat menyetujui/menolak atau membatalkan pengajuan yang sudah `approved`.

### 2.2 Admin

1. Login sebagai admin aktif dan buka **Izin & Sakit**.
2. Tinjau daftar seluruh anggota, filter status, segarkan data, dan pilih baris pengajuan untuk membuka modal.
3. Modal menampilkan identitas pemohon (snapshot nama/email), periode, status, jumlah hari kerja efektif, alasan, catatan admin, dan riwayat.
4. Jika `pending`, admin dapat **Setujui** atau **Tolak**. Form alasan penolakan baru ditampilkan setelah memilih **Tolak**; alasan 5–500 karakter wajib sebelum konfirmasi.
5. Jika `approved`, admin dapat **Batalkan persetujuan** dengan alasan wajib 5–500 karakter.
6. Lampiran dapat diunduh; pada akun admin, JPG/PNG ditampilkan dalam pratinjau gambar, PDF dalam pratinjau tersemat. URL pratinjau `blob:` sementara dibersihkan setelah detail ditutup.
7. Detail berbentuk modal responsif: latar belakang tidak dapat digulir ketika modal aktif, Escape/backdrop dapat menutupnya saat tidak sibuk, dan fokus keyboard dikelola di dalam modal.

**Catatan API vs UI:** backend juga mengizinkan admin membatalkan `pending` dengan alasan, tetapi kontrol admin yang tersedia pada modal `pending` hanya **Setujui/Tolak**. Jangan menyatakan bahwa tombol pembatalan pending untuk admin sudah tersedia di UI.

## 3. Aturan bisnis yang berlaku

| Area | Aturan implementasi |
| --- | --- |
| Pemohon | Hanya anggota `employee` aktif dengan sesi sah; identitas selalu dari server |
| Rentang tanggal | Tanggal lampau, sekarang, dan mendatang diperbolehkan; tidak ada batas mundur 3 hari |
| Batas rentang | Maksimum **366 hari kalender inklusif** per pengajuan sebagai pembatas teknis; bukan 31 hari |
| Hari kerja | Minimal satu hari dalam rentang harus termasuk hari kerja pada konfigurasi kantor saat pengajuan; jumlah efektif hanya menghitung hari kerja |
| Alasan pengajuan | Wajib, **5–500 karakter** setelah trim |
| Lampiran | Maksimal satu, opsional, JPG/JPEG/PNG/PDF, maksimal **5 MiB (5.242.880 byte)** |
| Konflik | Hari kerja dengan pengajuan aktif lain/ reservasi aktif atau catatan absensi aktif tidak dapat dipakai untuk pengajuan baru |
| Saat pending | Reservasi tanggal dibuat, namun **tidak** langsung dihitung sebagai Izin/Sakit disetujui; pencatatan kehadiran masih memungkinkan dengan aturan absensi lainnya |
| Persetujuan admin | Hanya `pending` → `approved`; pemeriksaan ulang hak akun, reservasi, dan absensi dilakukan secara atomik |
| Penolakan admin | `pending` → `rejected` dengan alasan wajib; reservasi dilepas dan pengajuan tetap ada di riwayat |
| Pembatalan anggota | `pending` → `cancelled` oleh pemilik |
| Pembatalan admin | `pending` atau `approved` → `cancelled` dengan alasan wajib; reservasi dilepas |
| Status akhir | `rejected` dan `cancelled` tidak dapat diubah menjadi `approved` melalui transisi yang ada |
| Integrasi absensi | `approved` memblokir penyimpanan absensi pada tanggal efektif; persetujuan gagal jika telah ada catatan absensi aktif |
| Riwayat | Perubahan status diaudit secara append-only; penolakan/pembatalan tidak menghapus bukti sejarah |

**Detail kalender:** hari kerja efektif dihitung berdasarkan snapshot hari kerja saat permohonan dibuat. Rentang kalender tidak boleh terbalik. Perhitungan *tidak hadir* pada rekap hanya dilakukan untuk hari kerja yang telah selesai dan mempunyai cakupan historis yang dapat diverifikasi; hari ini, tanggal mendatang, dan hari sebelum cakupan migrasi tidak boleh otomatis dianggap mangkir.

## 4. Integrasi Rekap Absensi

- Hanya permohonan dengan status `approved` pada hari kerja efektif yang berkontribusi pada kategori **Izin** atau **Sakit**.
- Permohonan `pending`, `rejected`, dan `cancelled` tetap merupakan bukti riwayat, **bukan** Izin/Sakit yang sah dalam angka rekap.
- Setelah pembatalan persetujuan, hitungan rekap diperbarui berdasarkan status terkini, tanpa menghapus riwayat persetujuan/pembatalan.
- Rekap per anggota menyajikan empat kategori tampilan utama: **Hadir, Tidak hadir, Izin, Sakit**. Kondisi pending/tinjauan tidak boleh diam-diam dihitung sebagai hadir atau tidak hadir.
- Detail harian dapat memuat status pengajuan beserta riwayatnya; alasan dan berkas medis tidak ditambahkan ke ekspor default.

## 5. Penyimpanan, API, dan kontrol keamanan

### 5.1 Penyimpanan

- Database lokal **SQLite** menyimpan pengajuan, tanggal efektif, reservasi, lampiran (metadata dan BLOB), serta riwayat audit.
- Pengajuan, lampiran, tanggal efektif, reservasi, dan audit ditulis dalam transaksi `BEGIN IMMEDIATE` yang sama; kesalahan membatalkan seluruh perubahan.
- Lampiran memiliki metadata ukuran, tipe MIME, dan checksum SHA-256. File tetap tersedia untuk audit setelah penolakan atau pembatalan.
- Pengembalian konten lampiran tidak mengungkap path penyimpanan ke klien.

### 5.2 Endpoint utama

Semua melalui `/api/app?action=...`, dengan sesi dan pembatasan peran.

| Method | Action | Fungsi |
| --- | --- | --- |
| GET | `absence-list` | Daftar, filter, dan pagination; anggota hanya melihat miliknya |
| GET | `absence-detail` | Detail, tanggal efektif, audit, metadata lampiran |
| GET | `absence-attachment` | Unduh byte lampiran hanya untuk pemilik/admin yang berwenang |
| POST | `absence-submit` | Kirim pengajuan; data pemohon ditetapkan server |
| POST | `absence-approve` | Persetujuan admin |
| POST | `absence-reject` | Penolakan admin |
| POST | `absence-cancel` | Pembatalan sesuai peran/status |

- API menolak metode tidak sesuai, akses tanpa autentikasi, dan akses detail/lampiran pengguna lain.
- Upload memvalidasi ekstensi, MIME, encoding base64, batas ukuran, dan struktur dasar JPEG/PNG/PDF.
- Unduhan memakai `Cache-Control: private, no-store`, `nosniff`, checksum/ukuran, dan `Content-Disposition: attachment`.
- Pratinjau admin mengambil respons terautentikasi, memeriksa ukuran serta tanda format byte, membangun `Blob` sementara, lalu menampilkan gambar atau PDF. Kebijakan halaman hanya mengizinkan `frame-src blob:` untuk pratinjau PDF.
- **Batasan keamanan:** validasi struktur dasar tidak setara dengan pemindaian malware atau pengurai PDF/PNG yang menyeluruh. Lampiran kesehatan berpotensi sensitif; kebijakan retensi, akses backup, dan scanning perlu ditetapkan sebelum produksi.

## 6. Matriks UAT manual — hasil yang dilaporkan

Pengujian dilakukan pada lingkungan lokal dan database yang sama. Hasil di bawah adalah **konfirmasi penguji lewat percakapan/screenshot**, bukan sertifikasi pentest atau uji produksi independen.

| ID | Kasus pengujian | Hasil |
| --- | --- | --- |
| UAT-01 | Anggota mengirim Izin/Sakit, status awal pending muncul | **Lulus** |
| UAT-02 | Admin menyetujui, status anggota berubah, riwayat tersimpan | **Lulus** |
| UAT-03 | Admin menolak dengan alasan, status ditolak terlihat anggota | **Lulus** |
| UAT-04 | Anggota membatalkan pending; status dibatalkan dan tetap berjejak | **Lulus** |
| UAT-05 | Admin membatalkan approved dengan alasan; audit dipertahankan | **Lulus** |
| UAT-06 | Persetujuan Izin tercermin pada Rekap Absensi dan detail harian | **Lulus** |
| UAT-07 | Pembatalan approved mengubah hitungan rekap tanpa menghapus bukti | **Lulus** |
| UAT-08 | Upload dan pratinjau **JPEG** serta unduh | **Lulus** |
| UAT-09 | Upload dan pratinjau **PNG** serta unduh | **Lulus** |
| UAT-10 | Upload dan pratinjau **PDF** tersemat pada modal admin | **Lulus** |
| UAT-11 | Ekstensi/format tidak didukung ditolak | **Lulus** |
| UAT-12 | Lampiran di atas 5 MiB ditolak | **Lulus** |
| UAT-13 | Akses lampiran antaranggota dibatasi | **Lulus** |
| UAT-14 | Audit visual/fungsional modul dan antarmuka aplikasi | **Lulus menurut penguji** |

**Keterangan:** beberapa kasus UAT memiliki bukti tangkapan layar, sedangkan sebagian lainnya dilaporkan sukses secara langsung oleh penguji. Tidak disertakan data pribadi, nama pemohon nyata, maupun berkas lampiran di repository.

## 7. Hasil verifikasi otomatis — 30 November 2026

Penguji menjalankan di Windows PowerShell pada checkout lokal:

```powershell
npm run test:security
npx tsc --noEmit --noUncheckedSideEffectImports
npm run build
```

| Pemeriksaan | Hasil |
| --- | --- |
| `npm run test:security` | **236 tes, 236 lulus, 0 gagal, 0 dilewati** |
| `npx tsc --noEmit --noUncheckedSideEffectImports` | **Lulus**, tidak mengeluarkan error |
| `npm run build` | **Lulus**, Vite 8.3.5, 2.043 modul ditransformasi, ~1,16 detik |
| Build artifact | `dist/index.html`, `dist/assets/*.css`, `dist/assets/*.js` |

Pengujian mencakup autentikasi, batas unggah, hak akses, validasi tipe file, transaksi atomik, *race conditions*, log audit, integrasi kehadiran, rekap, dan kasus regresi UI. CI commit baseline `2671f69` juga berhasil pada [GitHub Actions](https://github.com/Othelo13/Hadir-Lokal/actions/runs/45785172858).

**Catatan:** kesuksesan unit/integration test dan build tidak menggantikan pengujian browser aktual, backup/restore produksi, peninjauan privasi, atau pengujian beban pada deployment target.

## 8. Catatan masalah: IDM dan pratinjau PDF

### Gejala yang diamati
- Semula pratinjau admin gagal dengan pesan **"Format lampiran dari server tidak sesuai."**
- Setelah pembaruan frontend commit `2671f69`, pesan berubah menjadi **"Ukuran lampiran dari server tidak sesuai."**
- Pada mesin uji, unduhan menggunakan Internet Download Manager (**IDM**) menghasilkan file PDF sekitar **76,7 KB** yang bisa dibuka, sedangkan unduhan browser tanpa IDM sempat menghasilkan file **0 byte**.
- Penguji tidak berhasil mempertahankan IDM dalam keadaan nonaktif. Setelah IDM **di-uninstall**, PDF berhasil tampil langsung di pratinjau modal admin; screenshot memperlihatkan satu halaman yang terbaca.

### Kesimpulan dan tindakan
Hasil tersebut **kuat mengindikasikan interaksi IDM/integrasi browser dengan alur download/pratinjau** sebagai faktor lingkungan. Penyebab mekanisme internal IDM tidak dibuktikan melalui rekaman respons HTTP, sehingga **jangan mengklaim akar masalah tingkat protokol sudah terverifikasi**.

- **Status UAT:** PDF lulus setelah kondisi lingkungan diubah; tidak diperlukan perubahan kode tambahan.
- **Tindakan bila muncul kembali:** bandingkan browser/profil tanpa ekstensi pengunduh, cek respons `absence-attachment` di Network (status, ukuran, MIME), dan bandingkan byte file; jangan menghilangkan validasi ukuran/format demi menyembunyikan error.
- **Catatan kompatibilitas:** versi/konfigurasi IDM tertentu dan browser lain belum dinyatakan kompatibel secara menyeluruh.

## 9. Batasan, risiko lanjutan, dan keputusan rilis

**Telah diselesaikan untuk lingkup lokal:** alur Izin & Sakit, transisi status yang diotorisasi, lampiran privat JPG/PNG/PDF, recap terintegrasi, audit lokal, UAT visual, dan pemeriksaan otomatis.

**Perlu dilakukan sebelum deployment produksi (tidak termasuk sign-off ini):**
1. Menetapkan **kebijakan retensi dan penghapusan** dokumen kesehatan/lampiran, tata kelola akses dan perlindungan backup SQLite.
2. Menilai pemindaian malware, pembatasan unggah/ingress, dan risiko file PDF/PNG berbahaya sebelum digunakan oleh organisasi.
3. Menjalankan uji **backup/restore**, kontrol sesi dan HTTPS pada target hosting, serta evaluasi performa dan penyimpanan.
4. Menjalankan smoke test kompatibilitas browser/ekstensi, kamera/QR pada perangkat target, serta peninjauan keamanan operasional yang relevan.
5. Memutuskan strategi rilis melalui review terpisah; **jangan merge ke `main` atau deploy** berdasarkan laporan UAT lokal ini saja.

### Baseline dan perubahan aman

- **Baseline implementasi:** `2671f69` (bukan commit penambahan dokumentasi).
- **Branch pengembangan yang dipertahankan:** `feature/daily-attendance-ui`.
- **Database:** tetap menggunakan SQLite lokal yang telah dipakai untuk UAT; tidak dibuat database baru dan tidak dilakukan migrasi manual oleh dokumentasi ini.
- **Status pengembangan:** modul **selesai untuk lingkup UAT lokal**, tidak ada perubahan aplikasi tambahan yang dibutuhkan berdasarkan pengujian terakhir.
- **Catatan histori:** dokumen milestone lama seperti `docs/absence-attachments.md` memuat keterbatasan tahap awal (misalnya belum ada pratinjau inline). Untuk perilaku pada baseline saat ini, gunakan dokumen final ini bersama kode pada baseline.

## 10. Referensi implementasi

| Area | Lokasi |
| --- | --- |
| Antarmuka, upload, modal, aksi admin/anggota | `src/AbsenceRequests.tsx`, `src/absence-requests.css` |
| Validasi byte pratinjau | `src/attachment-preview.ts` |
| Aturan kalender dan transisi | `server/absence-policy.mjs` |
| Transaksi dan reservasi | `server/absence-service.mjs` |
| API dan cakupan akses | `server/absence-api.mjs` |
| Upload, unduh, hashing lampiran | `server/absence-attachment.mjs` |
| HTTP server, header CSP | `server/index.mjs` |
| Integrasi rekap dan detail | `server/member-recap.mjs`, `server/daily-recap-detail.mjs` |
| Pengujian keamanan, API, lampiran, dan UI | `tests/absence-*.test.mjs`, `tests/attachment-preview.test.mjs` |
| Catatan API/milestone rinci | `docs/absence-api.md`, `docs/absence-transactions.md`, `docs/absence-concurrency.md`, `docs/attendance-integration.md` |

---

**Pernyataan final:** UAT lokal dan regresi untuk modul Izin & Sakit **dinyatakan selesai berdasarkan bukti pengujian yang tersedia** pada 30 November 2026. Keputusan merge, rilis publik, dan pemenuhan syarat operasional/privasi **belum diberikan**.
