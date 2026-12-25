# RetroCore

**Power Up the Past.**

RetroCore adalah proyek aplikasi Android untuk menjalankan Windows awal dan MS-DOS lewat emulasi x86 (QEMU), tanpa root.

> **Status: alpha.** Aplikasi ini **belum bisa mem-boot sistem operasi apa pun** karena engine QEMU belum disertakan.

## Yang sudah ada

- Layar utama Jetpack Compose bertema Neon Midnight
- Daftar profil beserta pratinjau argumen QEMU
- Pembentuk argumen QEMU (jaringan dimatikan secara bawaan)
- Aturan perpindahan status VM
- Unit test dan workflow GitHub Actions untuk APK

| Profil | RAM bawaan |
|---|---|
| MS-DOS 6.22 | 16 MB |
| Windows 1.04 | 4 MB |
| Windows 2.11 | 8 MB |
| Windows 3.1 | 32 MB |
| Windows for Workgroups 3.11 | 64 MB |

## Rencana

- [ ] Fondasi, desain, logo, navigasi (sebagian selesai)
- [ ] Library VM, database, pembuatan VM
- [ ] Engine x86, BIOS, disk virtual, tampilan
- [ ] Keyboard, mouse, kontrol sentuh
- [ ] Media instalasi dan tukar file
- [ ] Pengaturan, tema, performa
- [ ] Snapshot, backup, ekspor dan impor
- [ ] Pengujian dan dokumentasi

## Membangun APK

Kode sumber saat ini tersimpan dalam `RetroCore-bagian1.zip`. Workflow akan mengekstraknya otomatis.

1. Buka tab **Actions**, pilih **Build APK**.
2. Ketuk **Run workflow**.
3. Setelah selesai, unduh artifact **RetroCore-debug** dan ekstrak.

## Pemasangan

- Perlu Android 8.0 atau lebih baru.
- Izinkan pemasangan dari sumber tidak dikenal.
- Ini build debug. Jika pemasangan versi baru gagal, hapus versi lama dulu.

## Batasan

- QEMU tidak mengemulasi CPU 8086/80286 maupun grafis CGA/EGA.
- Kompatibilitas Windows 1.x dan 2.x belum diuji.

## Media instalasi dan lisensi

RetroCore tidak menyertakan Windows atau DOS. Gunakan media instalasi yang Anda miliki secara sah.

Lisensi proyek belum ditentukan. QEMU berlisensi GPLv2, sehingga teks lisensi dan kode sumbernya wajib disertakan saat nanti dibundel.

## Pembuat

Yanzz ([@zayyanpranaja4-dev](https://github.com/zayyanpranaja4-dev))
