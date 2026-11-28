# Audit SOP CS — Kubah Emas (v1, versi uji coba)

App audit manual percakapan WhatsApp CS. Satu pengguna (Manager), **tanpa login dan tanpa kunci akses**.

## PERINGATAN
Siapa pun yang punya alamat `/exec` Apps Script bisa membaca dan menulis data audit, termasuk nama dan nomor pelanggan. Jangan bagikan alamat itu. Ini hanya untuk uji coba. Sebelum dipakai CS lain, pasang login.

## Langkah 1 — Google Sheet + Apps Script (Sheet BARU, bukan Sheet Tanya Beli)
1. Buat Google Sheet baru, beri nama bebas (mis. "Audit SOP CS").
2. Extensions > Apps Script. Hapus isi default, tempel seluruh isi `AuditSOP_AppsScript.gs`, simpan.
3. Pilih fungsi `setupAwal`, klik Run, setujui izin. Ini membuat tab Config, CS, Populasi, Sampel, Audit, Perbaikan, Riwayat dan mengisi pengaturan awal.
4. Deploy > New deployment > Web app. Execute as: **Me**. Who has access: **Anyone**. Deploy, salin alamat yang berakhiran `/exec`.

Setiap kali isi `.gs` berubah, buat **New version** pada deployment (Manage deployments > Edit > Version: New version).

## Langkah 2 — Taruh app di GitHub Pages
1. Upload ke repo: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.
2. Aktifkan Pages (Settings > Pages > branch main, root).
3. Buka alamat Pages, tempel alamat `/exec` di layar "Sambungkan" (sekali per perangkat). Atau kirim alamat `/exec` ke developer supaya ditanam ke dalam `index.html`.
4. Tiap kali `index.html` diganti, naikkan nama cache di `sw.js` (`audit-sop-v1` jadi `v2`, dst), upload ulang, lalu tutup app sepenuhnya dan buka lagi.

## Langkah 3 — Isi awal
- Pengaturan: ganti nama CS contoh "Mbak Tri", tambah CS lain, cek jam kerja, tanggal libur, batas respons, persen sampel.
- Mulai Audit: isi jumlah pelanggan unik per CS untuk tanggal percakapan yang diperiksa, buat nomor sampel.
- Uji coba awal: 5 chat dulu, catat waktu isi (kartu "Uji coba 5 chat" di Pengaturan).

## Yang perlu persetujuan Manager
- Teks rubrik tiap butir (T / TR / BW) masih draf.
- Butir E4 "Konsultasi dan perhitungan material gratis" ditaruh di kelompok E setelah E3. Total jadi 18 butir.
