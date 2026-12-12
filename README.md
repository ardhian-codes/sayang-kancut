# KANCUT — A Little Year to Remember

Isi folder: `index.html` (semua CSS/JS + foto + lagu, ±3,8 MB), `firebase-rules.json`, `readme.md`.

## 1. Konfigurasi Firebase
1. Firebase Console → **Authentication → Sign-in method**: aktifkan *Email/Password*. Lima akun (`beila@`, `natt@`, `paul@`, `ashter@`, `kian@kancut.id`) sudah ada; jangan ada registrasi publik (website memang tidak punya).
2. **Realtime Database**: pastikan database dibuat.
3. **Realtime Database → Rules**: tempel isi `firebase-rules.json` → **Publish**. Rules: default read/write `false`, hanya 5 UID, owner = UID Kian, surat & hadiah dibaca hanya jika `now >=` jadwal (jam server), anggota hanya mengubah entri milik sendiri, nama/UID divalidasi dari `auth.uid`. Tidak ada `.read`/`.write` di `/kancut`.
4. **Authentication → Settings → Authorized domains**: tambahkan domain hosting kamu.
5. **PENTING — login pertama sebagai Kian** (`kian@kancut.id`): website otomatis mengisi data awal (jadwal, surat Christmas & New Year, hadiah, pengaturan). Sebelum ini, anggota lain akan melihat surat tetap terkunci (aman).

## 2. Foto & lagu
Tidak perlu folder assets. `foto1.jpg`–`foto5.jpg` (diperkecil) dan `lagu1.mp3` (di-encode ulang 56 kbps mono, ±2,5 MB) sudah **tertanam di dalam `index.html`** (blok `window.A` di baris paling bawah). Cukup upload satu file ini. Musik tidak autoplay, ada Play/Pause + volume, dan lanjut saat pindah halaman.

## 3. Deploy
Firebase Hosting (`firebase init hosting`, public dir = folder ini, `firebase deploy`), Netlify (drag & drop folder), atau GitHub Pages. Pakai HTTPS. Modul JS tidak jalan dari `file://` — uji lewat hosting atau `python3 -m http.server`.

## 4. Tampilan Admin vs Anggota
- **Kian (admin)** otomatis masuk ke *Owner's Desk* (tampilan berbeda, menu samping): Overview + aktivitas, Letters for Aa (baca/balas/tandai dibaca/hapus), editor Christmas dan New Year (surat, hadiah, isi time capsule + preview sebagai tiap anggota + status siapa sudah membuka, bisa dilihat sebelum jadwal), Memory Archive/Wish Jar/Guestbook (edit & hapus semua), Schedule, Website Settings, Members.
- **Anggota** masuk ke tampilan scrapbook: Cover, Christmas, New Year, Memories, Wish Jar, Guestbook, My Letters.
- Semua teks panjang (surat, time capsule, hadiah) diedit lewat web di Owner's Desk, tidak perlu menyentuh HTML. Tombol *Reset ke teks bawaan* tersedia.

## 5. Pengujian
- Login lima akun; email/password salah → pesan ramah; tanpa login tidak ada konten.
- Kian: tab *Owner's Corner* muncul. Anggota lain: tab tidak ada, dan DB menolak penulisan ke settings/christmas/newYear/ownerReplies.
- Sebelum jadwal: countdown + amplop tersegel; coba ubah jam perangkat — rules tetap menolak baca. Uji cepat: di Owner's Corner → Schedule, set Christmas ke beberapa menit ke depan lalu tunggu.
- Sesudah jadwal: surat menyesuaikan panggilan (dedek / bang natt / bang paul / ashterr / aa), hadiah terbuka.
- Anggota kirim *Write a Letter Back to Aa* → Kian baca & balas → anggota lihat balasan di *My Letters*. Anggota hanya melihat percakapan sendiri.
- Memories, Wish Jar, Guestbook: tambah, edit, hapus milik sendiri; milik orang lain tidak bisa.
