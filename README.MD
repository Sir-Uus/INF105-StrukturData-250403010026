# Praktikum 09 - Binary Tree Kustom & Traversal (DFS & BFS)

## Identitas Mahasiswa

- **Nama** : Muhammad Firdaus
- **NIM** : 250403010026
- **Kelas** : B

---

## Pertanyaan Analisis 1: Kategori Pohon

![Hasil Tugas 1](./img/tugas_1.png)

Tree tersebut tidak termasuk dalam kategori full, Complete, perfect, skewed Binary Tree karena karena terdapat parent (C) yang child kiri nya kosong sedangkan child kanan nya terisi kalau misal child kanan nya kosong dan child kiri nya terisi maka dapat disebut complete binary tree karena harus dari kiri ke kanan.

## Pertanyaan Analisis 2: Mengapa Post-Order, bukan Pre-Order

![Hasil Tugas 2](./img/tugas_2.png)

Karena dengan post order mengecek dulu sub folder nya baru ke induk, untuk penjumlahan
menggunakan post folder karena menghitung dulu size sub foldernya baru nanti hasilnya menjadi size milik folder induk, dan untuk penghapusan isinya harus dihapus dahulu lebih dahulu baru induknya makanya menggunakan post order karna menjamin anak diproses dahulu baru induk

## Pertanyaan Analisis 3: Rekonstruksi dari Pre-Order dan Post-Order

![Hasil Tugas 3](./img/tugas_3.png)

tidak selalu. Pre-Order dan Post-Order hanya memberi tahu siapa root dan urutan relatif simpul, tetapi tidak menunjukkan batas antara subtree kiri dan kanan. Jika sebuah simpul hanya punya satu anak, tidak bisa dibedakan apakah anak itu berada di kiri atau kanan. In-Order-lah yang memberi batas tersebut, karena root berada di tengah antara subtree kiri dan kanan

## Tugas 4: Unittest

![Hasil Tugas 4](./img/tugas_4.png)
