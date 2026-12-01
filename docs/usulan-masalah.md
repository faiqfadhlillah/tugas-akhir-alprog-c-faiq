Usulan Masalah: Pengelola Daftar Rencana Belanja Mingguan

1. Masalah & Calon Pengguna

Saat belanja mingguan, pengeluaran sering melewati anggaran karena estimasi biaya per item dan akumulasinya tidak terpantau sejak awal. Selain itu, barang kebutuhan wajib sering bercampur dengan barang tambahan/keinginan, dan pencarian barang tertentu menyulitkan ketika daftar sudah panjang. Calon pengguna adalah mahasiswa atau seseorang yang mengatur kebutuhan harian/mingguan secara mandiri dengan anggaran yang terbatas.

2. Bukti Konteks

Berdasarkan masalah pribadi saat menyusun daftar belanja mingguan, catatan belanja sering dibuat tidak berurutan sehingga potensi melebihi anggaran baru terlihat saat dihitung belakangan, dan tingkat prioritas item belum dipilah dengan jelas.

3. Solusi & Batasan

- Solusi berupa program terminal bahasa C untuk mengelola daftar belanja mingguan: menambah item, melihat daftar beserta subtotal dan total estimasi, menghitung rekap anggaran serta status/prioritas, mengurutkan item, dan mencari item.
- Batasan: Berjalan di terminal tanpa database, harga berupa estimasi input pengguna (bukan harga pasar realtime), dan difokuskan hanya pada satu siklus belanja mingguan.

4. Rencana Data, Sorting, dan Searching

- Data: Array ItemBelanja berkapasitas maksimal 100 item (dengan 5 data contoh simulasi), berisi nama, kategori, prioritas (1–3), jumlah, estimasi harga satuan, dan status beli.
- Sorting: Algoritma pengurutan menggunakan Bubble Sort berdasarkan prioritas (1-3).
- Searching: Algoritma pencarian menggunakan Linear Search berdasarkan nama barang.
