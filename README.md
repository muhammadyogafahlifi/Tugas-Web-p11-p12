# Tugas P11–12: Portal Prodi

## Konsep
1. **`h-100` dan `mt-auto`:** `h-100` menyamakan tinggi card dalam satu baris. `mt-auto` pada card flex-column menempelkan tombol di bagian bawah agar sejajar.
2. **Menutup modal:** ikon ×, tombol ber-`data-bs-dismiss`, klik area gelap, atau Esc. Dua yang terakhir dimatikan dengan `data-bs-backdrop="static"` dan `data-bs-keyboard="false"`.
3. **`event.relatedTarget`:** memberi tahu tombol mana yang membuka modal, jadi isi satu modal bisa disesuaikan dengan baris yang dipilih.
4. **`offcanvas` vs `offcanvas-lg`:** pada 375 px sama-sama berupa panel tersembunyi. Pada 1280 px hanya `offcanvas-lg` yang berubah menjadi sidebar tetap.
5. **Sidebar hanya navigasi:** supaya menu tidak tercampur dengan alat kerja halaman, dan konten mendapat ruang lebih luas.
6. **`input` vs `change`:** `input` bereaksi setiap nilai berubah saat mengetik, `change` baru setelah perubahan selesai (misalnya pindah fokus).
7. **Pemilihan pesan:** toast untuk kabar singkat ("Data tersimpan"), alert untuk kesalahan yang harus diperbaiki ("NIM sudah terdaftar"), modal untuk keputusan ("Hapus data ini?").

## Praktik
Card Mahasiswa Terbaru, tombol Detail (`modal-lg`), pencarian NIM/Nama, dan filter status.

## Hasil
![Desktop](screenshot-desktop.png)
![Ponsel](screenshot-ponsel.png)
