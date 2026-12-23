# RuangTKA SD/MI

Buka index.html di browser. Pastikan semua berkas dari paket-1.js sampai paket-8.js berada di folder yang sama. Tidak memerlukan proses build. Untuk GitHub Pages, unggah isi folder ini ke root repositori. Pilih Settings → Pages → Deploy from a branch → main → / (root) dan Save.

Paket 2–5 berisi soal orisinal yang disusun untuk latihan dengan tingkat kesulitan bertahap. Buka langsung paket tertentu lewat parameter ?paket=2 hingga ?paket=5. Paket 1–5 masing-masing berisi 20 soal Matematika dan 20 soal Bahasa Indonesia.

## Bahasa Indonesia SD

Paket 6 adalah lembar jawab dengan kunci 30 contoh Pusmendik. Buka [naskah sumber](https://pusmendik.kemendikdasmen.go.id/tka/kerangka/sd/?jenis=mata-pelajaran-wajib&mapel=bahasa-indonesia) untuk melihat teks, soal, gambar, dan pilihan lengkap. Pratinjau memerlukan izin penyematan dari situs sumber. Pertanyaan ringkas dan pembahasan ditulis untuk latihan. Urutan A–D mengikuti urutan tampilan naskah, termasuk pilihan tanpa huruf. Bila contoh sumber diperbarui, cocokkan lagi nomor dan kunci. Penilaian adalah persentase latihan, bukan nilai TKA resmi.

Paket 7 dan 8 masing-masing berisi sepuluh bacaan orisinal dengan tiga butir per bacaan. Setiap paket memiliki 16 PG, 6 pilihan jamak dan 8 kategori. Kode B dan S pada kategori menandai pilihan pertama dan kedua di labels. Pembahasan dan riwayat memakai label yang sama.

## Menambah paket

1. Salin paket-5.js menjadi paket-9.js. Ganti id dengan sd-9-v1 dan name dengan Paket 9. ID harus unik agar data latihan tidak tertukar.
2. Ganti level, source, questions, blocks serta images. Tambahkan baris <script src="paket-9.js"></script> sesudah pemuatan paket-8.js di index.html dan sebelum skrip utama. Pemilih paket akan terisi otomatis.
3. Setiap soal memakai subject untuk mata pelajaran, p untuk pertanyaan, o untuk daftar opsi, e untuk pembahasan, k untuk kunci, img untuk nomor gambar, dan read untuk menampilkan gambar bacaan dalam ukuran besar. images memetakan nomor ke daftar URL gambar. Gunakan nomor gambar yang sama untuk bacaan bersama. Untuk stimulus teks, grafik, dan tabel, isi block dengan kunci HTML tepercaya pada blocks seperti di Paket 5. Jika tanpa stimulus, gunakan block bernilai null dan hapus img.
4. t bernilai 0 untuk satu jawaban (misalnya B), 1 untuk beberapa pilihan (misalnya ACD dalam urutan alfabet), atau 2 untuk tiga pernyataan (misalnya BSB untuk Benar, Salah, Benar). Gunakan maksimal empat opsi. Isikan hanya data tepercaya.
5. Uji soal, kunci, dan riwayat. Ubah versi id bila mengganti urutan atau kunci soal.

## Penilaian

Setiap nomor berbobot sama dan harus dijawab tepat seluruhnya. Nilai adalah persentase nomor yang benar. Untuk Paket 1, kunci dan pembahasan adalah hasil analisis, tidak disediakan sebagai kunci resmi di PDF. Nomor 1–20 di setiap paket memakai dua paragraf cerita pada story dan pertanyaan akhir pada p. Konteks Matematika Paket 1 dikembangkan dari PDF. Nomor 20 memakai A dan D karena satuan luas dan keliling berbeda. Nomor 39 dan 40 menguji pemahaman infografik sesuai konteks bacaan.

Data disimpan di localStorage masing-masing browser dan perangkat, tanpa akun atau server. Riwayat menyimpan 20 percobaan terakhir tiap paket. Web statis ini ditujukan untuk latihan mandiri karena kunci bisa dilihat di kode sumber.

Sumber Paket 1 berupa Try Out TKA SD, SMP Islam Al Hadi Mojolaban, 2026. Ilustrasi dan bacaan berasal dari dokumen tersebut.
