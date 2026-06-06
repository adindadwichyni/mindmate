# MindMate - Dokumentasi Sistem

MindMate adalah platform kesehatan mental berbasis Laravel 11 untuk mahasiswa.

## Daftar Pengguna & Role

| Email | Nama | Role | Status |
|---|---|---|---|
| `admin@mindmate.com` | Admin MindMate | admin | aktif |
| `dindadelrey@gmail.com` | Adinda | admin | aktif |
| `konselor@mindmate.com` | Adinda Dwi C | konselor | linked ke profil `Adinda Dwi C, M.Psi.` (tersedia) |
| `konselor2@mindmate.com` | Alya Wirdi K | konselor | linked ke profil `Alya Wirdi K, S.Psi., M.A.` (tersedia) |
| `user@mindmate.com` | Mahasiswa A | user | aktif |
| `user2@mindmate.com` | Mahasiswa B | user | aktif |

## Role & Hak Akses

- **admin**: Akses penuh ke semua bagian admin panel (dashboard, counselors, bookings, chat, users)
- **konselor**: Akses ke konselor center (dashboard, bookings, chat, profil) untuk manajemen reservasi dan chat dengan user
- **user**: Akses ke user center (dashboard, bookings, chat, profil) untuk booking konselor dan chat

## Fitur Utama

### Admin Panel
- Dashboard: statistik sistem (jumlah user, konselor, booking)
- Manajemen Konselor: CRUD profil konselor
- Manajemen Booking: lihat dan update status semua booking
- Manajemen Chat: lihat semua percakapan (user ↔ admin)
- Manajemen User: lihat, edit, dan hapus semua akun user

### Konselor Center
- Dashboard: statistik konselor (booking pending/confirmed, chat aktif)
- Manajemen Reservasi: lihat booking konselor, terima/tolak booking
- Chat: percakapan dengan user, tutup/buka kembali percakapan
- Profil: update status ketersediaan konselor

### User Center
- Dashboard: riwayat booking dan stats
- Reservasi: booking konselor, lihat status booking
- Chat: percakapan dengan konselor
- Profil: edit informasi akun

## Alur Booking
1. User booking konselor → status `pending`
2. Admin/konselor terima booking → status jadi `confirmed` → **chat otomatis dibuka**
3. User & konselor chat → konselor bisa tutup percakapan
4. Konselor buka kembali percakapan → chat aktif lagi