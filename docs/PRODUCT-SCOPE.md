# PSP.ID — Product Scope & Paket Fitur

Dokumen ini menjadi acuan implementasi produk. Referensi konsep: Pilihin, dengan identitas, alur, dan fitur PSP.ID sendiri. Jangan menyalin merek, aset, teks, atau tampilan persis milik produk lain.

## Prinsip
- Fitur inti harus benar-benar berfungsi sebelum dipasarkan.
- Mobile-first, cepat, aksesibel, dan privat secara default.
- Google Drive adalah sumber foto opsional; PSP.ID juga dapat menyediakan storage sendiri pada tahap berikutnya.
- AI hanya memberi rekomendasi yang dapat ditinjau dan diubah fotografer. Tidak menghapus foto otomatis.
- Repository, source code, dan detail teknis GitHub tidak ditampilkan di website publik.

## Peta modul produk

### 1. Impor & penyimpanan
- Hubungkan Google melalui OAuth; jangan meminta password Google.
- Pilih folder melalui Google Picker dan baca hanya file/folder yang diizinkan.
- Sinkronkan metadata dan thumbnail; tangani token kedaluwarsa dan pencabutan izin.
- Opsi upload/storage PSP.ID pada fase terpisah.
- Jangan membuat foto atau folder klien dapat diakses publik secara default.

### 2. Manajemen proyek
- Buat proyek, kategori pekerjaan, nama klien, tanggal, status, tenggat, dan catatan.
- Folder/album per proyek, pencarian, filter, pengurutan, arsip, dan riwayat aktivitas.
- Status alur: Draft → Culling → Menunggu pilihan → Editing → Siap dikirim → Selesai.

### 3. Galeri & client proofing
- Tampilan grid, masonry/filmstrip, satu foto (single view), slideshow, dan swipe di HP.
- Zoom, full-screen, navigasi keyboard, metadata yang aman, dan thumbnail adaptif.
- Favorit/seleksi, komentar per foto, catatan umum, batas jumlah pilihan, dan tenggat.
- Link privat dengan kode akses opsional, masa berlaku, dan pencabutan akses.
- Simpan pilihan otomatis dan tampilkan status sinkronisasi.

### 4. Operasi batch
- Pilih banyak foto sekaligus.
- Batch favorit/tolak/tinjau, tag, pindah kategori, watermark preview, unduh pilihan, dan ekspor daftar nama file.
- Tampilkan progres, antrean, hasil sukses/gagal per item, dan opsi coba ulang.
- Operasi destruktif harus memerlukan konfirmasi; jangan menghapus file sumber Drive.

### 5. Culling & bantuan AI
- Analisis blur/fokus, mata tertutup, exposure, kemiripan/duplikat, dan burst bila data mendukung.
- Kelompok hasil: Direkomendasikan, Perlu Ditinjau, dan Kurang Direkomendasikan.
- Berikan alasan/indikator dan kontrol untuk mengubah hasil.
- Mulai dari pemrosesan thumbnail/proxy; evaluasi biaya, privasi, dan akurasi sebelum analisis skala besar.

### 6. Delivery
- Galeri hasil final, unduh satuan atau batch, pilihan resolusi, watermark preview, masa berlaku tautan, dan log unduhan.
- Hak unduh dapat diatur per proyek/klien.
- Jangan pernah menganggap link privat galeri otomatis mengubah izin folder Google Drive.

### 7. Operasional studio
- CRM klien, kalender/booking, daftar pekerjaan, invoice, status pembayaran, template pesan, dan laporan.
- Fitur keuangan hanya pencatatan; integrasi pembayaran dilakukan setelah kebutuhan dan penyedia diputuskan.

### 8. Album & output
- Pilih foto untuk album, susun urutan, layout dasar, catatan revisi, dan ekspor daftar pilihan.
- Integrasi Lightroom/Capture One dimulai dengan ekspor CSV/daftar nama file; integrasi langsung tahap lanjutan.

## Konsep tampilan dan mode
- Dashboard fotografer: ringkasan proyek, pekerjaan tertunda, dan aktivitas terbaru.
- Galeri klien: bersih, cepat, fokus pada foto dan pemilihan.
- View modes: Grid, List/Detail, Single/Loupe, Compare, Swipe, Slideshow.
- Batch toolbar muncul saat beberapa foto dipilih.
- Process center: antrean impor, thumbnail, analisis, ekspor, dan delivery; tampilkan progres dan error yang dapat ditindaklanjuti.

## Kebijakan akses dan biaya

**Semua fitur PSP.ID gratis. Tidak ada paket berbayar, paywall, atau fitur yang dikunci berdasarkan langganan.** Setiap akun memperoleh akses ke seluruh kemampuan produk setelah fitur tersebut tersedia dan memenuhi syarat keamanan.

Untuk menjaga layanan tetap berkelanjutan, PSP.ID boleh menerapkan batas penggunaan yang wajar dan transparan, bukan mengunci fitur. Contohnya:
- Kuota penyimpanan dan transfer data yang jelas.
- Batas ukuran atau jumlah file per proses agar layanan stabil.
- Antrean pemrosesan AI dan batas pemakaian yang adil.
- Peringatan sebelum kuota tercapai, informasi penggunaan, dan opsi pengelolaan file.

Batas tersebut harus ditetapkan berdasarkan biaya infrastruktur yang nyata, ditampilkan dengan jelas, dan tidak boleh diam-diam menghapus foto atau mengurangi hak akses pengguna terhadap file sumbernya. Jangan menjanjikan kapasitas tanpa batas sebelum biaya storage, bandwidth, dan AI diketahui.

## Urutan implementasi

1. Fondasi aplikasi: routing, desain responsif, autentikasi, role fotografer/klien.
2. Database proyek, galeri, foto, pilihan, komentar, dan izin akses.
3. Google Drive OAuth + folder picker + thumbnail + sinkronisasi aman.
4. Galeri klien: grid, single view, swipe, compare, slideshow, batas pilihan, komentar.
5. Batch actions, ekspor pilihan, dan notifikasi.
6. Delivery privat dan kontrol unduh.
7. Process center dan culling berbantuan AI.
8. CRM, booking, invoice, album, dan analitik.

1. Fondasi aplikasi: routing, desain responsif, autentikasi, role fotografer/klien.
2. Database proyek, galeri, foto, pilihan, komentar, dan izin akses.
3. Google Drive OAuth + folder picker + thumbnail + sinkronisasi aman.
4. Galeri klien: grid, single view, swipe, batas pilihan, komentar.
5. Batch actions, ekspor pilihan, dan notifikasi.
6. Delivery privat dan kontrol unduh.
7. Process center dan culling berbantuan AI.
8. CRM, booking, invoice, album, analitik, paket dan billing.

## Kriteria penerimaan
Sebuah fitur baru dianggap selesai hanya jika alur utamanya dapat digunakan, diuji di HP dan desktop, punya penanganan error/loading/empty state, menjaga privasi, dan tidak hanya berupa tombol atau tampilan dummy.
