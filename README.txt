PORTOFOLIO UMAR ROSYID

Struktur:
- index.html
- assets/css/style.css
- assets/js/main.js
- assets/img/profile.jpeg (masukkan foto profil Anda dengan nama ini)

Cara menjalankan:
1. Ekstrak folder portfolio-umar.
2. Masukkan foto profil ke assets/img/ dan beri nama profile.jpeg.
3. Buka folder dengan VS Code, lalu jalankan index.html menggunakan Live Server.
4. Untuk publikasi, unggah folder ini ke repository GitHub dan import repository ke Vercel.

Supabase:
- File JavaScript sudah menggunakan URL dan publishable key yang Anda berikan.
- Pastikan tabel `messages` tersedia dengan kolom: id, name, email, message, created_at.
- Atur Row Level Security (RLS) dan policy insert/select sesuai kebutuhan. Jangan menonaktifkan RLS hanya agar form berjalan.
- Jika policy atau struktur tabel belum sesuai, daftar pesan dan pengiriman ke database tidak akan berfungsi.

Catatan:
- Desain terang asli dipertahankan. Ditambahkan aturan warna dark mode agar tombol tema juga bekerja.
- Navigasi mobile diselaraskan dengan class `active` yang sudah dipakai CSS.
- Foto asli tidak disertakan karena file foto belum diunggah dalam percakapan ini.
