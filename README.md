# KANCUT — A Little Year to Remember

Isi folder: `index.html` (semua CSS/JS), `firebase-rules.json`, `foto1.jpg`–`foto5.jpg` (Beila, Natt, Paul, Ashter, Kian), `lagu1.mp3`.

## 1. Konfigurasi Firebase
1. Firebase Console → **Authentication → Sign-in method**: aktifkan *Email/Password*. Lima akun (`beila@`, `natt@`, `paul@`, `ashter@`, `kian@kancut.id`) sudah ada; jangan ada registrasi publik (website memang tidak punya).
2. **Realtime Database**: pastikan database dibuat.
3. **Realtime Database → Rules**: tempel isi `firebase-rules.json` → **Publish**. Rules: default read/write `false`, hanya 5 UID, owner = UID Kian, surat & hadiah dibaca hanya jika `now >=` jadwal (jam server), anggota hanya mengubah entri milik sendiri, nama/UID divalidasi dari `auth.uid`. Tidak ada `.read`/`.write` di `/kancut`.
4. **Authentication → Settings → Authorized domains**: tambahkan domain hosting kamu.
5. **PENTING — login pertama sebagai Kian** (`kian@kancut.id`): website otomatis mengisi data awal (jadwal, surat Christmas & New Year, hadiah, pengaturan). Sebelum ini, anggota lain akan melihat surat tetap terkunci (aman).

## 2. Foto & lagu
Taruh `foto1.jpg`…`foto5.jpg` dan `lagu1.mp3` satu folder dengan `index.html`. Musik tidak autoplay; gunakan tombol Play/Pause dan slider volume. Musik berlanjut saat pindah halaman (website satu halaman).

## 3. Deploy
Firebase Hosting (`firebase init hosting`, public dir = folder ini, `firebase deploy`), Netlify (drag & drop folder), atau GitHub Pages. Pakai HTTPS. Modul JS tidak jalan dari `file://` — uji lewat hosting atau `python3 -m http.server`.

## 4. Mengubah isi
Owner's Corner (hanya Kian): overview, Letters for Aa (baca, balas, tandai dibaca, hapus), edit surat & hadiah Christmas/New Year (`{nick}` = panggilan, `{close}` = penutup), jadwal (WIB), pengaturan situs & fitur, daftar member. Kian bisa mengedit/menghapus semua kenangan, wish, dan guestbook dari halamannya.

## 5. Pengujian
- Login lima akun; email/password salah → pesan ramah; tanpa login tidak ada konten.
- Kian: tab *Owner's Corner* muncul. Anggota lain: tab tidak ada, dan DB menolak penulisan ke settings/christmas/newYear/ownerReplies.
- Sebelum jadwal: countdown + amplop tersegel; coba ubah jam perangkat — rules tetap menolak baca. Uji cepat: di Owner's Corner → Schedule, set Christmas ke beberapa menit ke depan lalu tunggu.
- Sesudah jadwal: surat menyesuaikan panggilan (dedek / bang natt / bang paul / ashterr / aa), hadiah terbuka.
- Anggota kirim *Write a Letter Back to Aa* → Kian baca & balas → anggota lihat balasan di *My Letters*. Anggota hanya melihat percakapan sendiri.
- Memories, Wish Jar, Guestbook: tambah, edit, hapus milik sendiri; milik orang lain tidak bisa.
