# Chatbot LIMA KM

**LIMA KM (Layanan Informasi Mandiri KPPN Madiun)** adalah chatbot WhatsApp yang membantu Satuan Kerja (Satker) memperoleh informasi layanan perbendaharaan secara mandiri, cepat, dan tanpa biaya tambahan. Chatbot dibangun dengan **n8n** (low-code workflow automation) dan **WhatsApp Cloud API** dari Meta.

Proyek ini dikembangkan sebagai Capstone Design Program Studi S1 Sistem Informasi, Fakultas Teknik, Universitas Negeri Surabaya (2026), bekerja sama dengan KPPN Madiun.

## Latar Belakang

KPPN Madiun melayani Satker di lima wilayah (Kota Madiun, Kabupaten Madiun, Magetan, Ngawi, dan Ponorogo). Pertanyaan rutin tentang persyaratan layanan dan format administratif sebelumnya dijawab langsung oleh petugas. LIMA KM menyediakan kanal informasi mandiri melalui WhatsApp agar Satker dapat memperoleh jawaban tanpa menunggu petugas.

## Fitur

- Menu utama interaktif dengan 5 pilihan, dipilih dengan mengetik angka.
- **Jenis Layanan**: persyaratan dan format blanko berbagai layanan (SKPP, SPM, koreksi SPM, koreksi penerimaan negara, penyesuaian pagu, retur SP2D, SP2HL, MPHL-BJS, pendaftaran kontrak).
- **Reminder To Do List**: daftar kewajiban Satker per periode (bulanan, triwulanan, insidental, semester).
- **Informasi KPPN Madiun**: informasi kehadiran pegawai (PIAWAI), profil, dan media sosial.
- **Live Chat dan Konsultasi Hai CSO**: tautan dan nomor layanan CSO.
- **Pengaduan**: nomor, email, dan tautan kanal pengaduan resmi.
- Navigasi kembali: ketik `0` untuk kembali ke menu utama.
- Input yang tidak dikenali diarahkan kembali ke menu utama.

## Arsitektur

```
Pengguna WhatsApp -> WhatsApp Cloud API -> ngrok -> n8n (Webhook -> If -> Switch -> Edit Fields -> Send message) -> WhatsApp Cloud API -> Pengguna
```

Workflow terdiri dari 29 node: 2 Webhook (verifikasi GET dan penerimaan pesan POST), 1 Respond to Webhook, 1 If, 1 Switch (22 aturan menu + 1 fallback), 23 Edit Fields (teks balasan), dan 1 node WhatsApp (Send message).

## Struktur Repositori

```
.
├── README.md
└── workflow/
    └── LIMA_KM.json     # workflow n8n hasil ekspor
```

## Cara Menjalankan

1. Pasang dan jalankan **n8n** pada komputer penyelenggara.
2. Siapkan akun **Meta for Developers**, aplikasi WhatsApp Cloud API, dan nomor WhatsApp khusus chatbot.
3. Aktifkan **ngrok** untuk mengekspos n8n, lalu daftarkan Callback URL webhook pada dasbor Meta. Perbarui Callback URL bila alamat ngrok berubah.
4. Impor `workflow/LIMA_KM.json` ke n8n.
5. Buat kredensial WhatsApp Cloud API pada n8n dan hubungkan dengan node **Send message**. Isi `Phone Number ID` dengan milik nomor Anda.
6. Pada kedua node Webhook, sesuaikan `path` dengan alamat webhook Anda.
7. Publikasikan workflow (Publish), lalu kirim pesan ke nomor chatbot.

## Catatan Keamanan

- Repositori ini tidak memuat token akses maupun kredensial. `Phone Number ID` dan path webhook pada berkas workflow sudah diganti dengan placeholder.
- Endpoint verifikasi webhook pada versi ini mengembalikan `hub.challenge` tanpa membandingkan `hub.verify_token` di dalam workflow. Pemeriksaan token dapat ditambahkan sebagai pengembangan lanjutan.
- Riwayat eksekusi n8n memuat nomor WhatsApp pengguna. Atur masa simpan eksekusi sesuai kebutuhan.

## Status Konten

Submenu **Monitoring dan Evaluasi Kinerja** (kode 11) masih menampilkan pesan "Menunggu data dari unit" karena menunggu data dari unit terkait.

## Lisensi dan Penggunaan

Workflow digunakan untuk keperluan internal KPPN Madiun menggunakan n8n edisi komunitas (self-hosted). Silakan menambahkan berkas lisensi sesuai kebutuhan.

## Tim

Tim Capstone Design S1 Sistem Informasi, Universitas Negeri Surabaya. 
