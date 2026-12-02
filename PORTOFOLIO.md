# Portofolio Individu Proyek Akhir Sistem Operasi
Kelas PBI, S1 Sistem Informasi, Fakultas Ilmu Komputer, Universitas Pembangunan Nasional "Veteran" Jakarta

## 1. Identitas
* **Nama Lengkap:** Najwa Aulia
* **NIM:** 2510512129
* **Kelas / Kelompok:** PBI - Kelompok 3
* **Judul Proyek:** Sistem Otomasi Backup dan Pemulihan Data Linux (5A)

## 2. Asal Proyek dan Pernyataan Kerja Kelompok
Proyek ini dikerjakan secara berkelompok oleh Kelompok 3 Kelas PBI pada Mata Kuliah Sistem Operasi dan Praktikum Sistem Operasi. Saya menyatakan bahwa solusi ini merupakan hasil kolaborasi tim dan tidak mengklaim keseluruhan proyek sebagai karya pribadi.
* **Repository Utama Kelompok:** https://github.com/Ricoaryap/Sistem-Operasi-Backup

* **Anggota Kelompok:**
  1. Najwa Aulia (2510512129)
  2. Rico Sandika Aryaputra (2510512053)
  3. Kenzia Zahwa Eddyputri (2510512121)
  4. Vrista Darin Nadira (2510512119)
  5. Bekti Nur Wicaksono (2510512043)

## 3. Kontribusi Pribadi
* **Fitur dan Script yang Dikerjakan:** `scripts/01_validate.sh`
* **Deskripsi Pekerjaan:**
  Mengimplementasikan modul validasi sumber dan parameter melalui script `scripts/01_validate.sh`. Script ini menerima dua parameter, yaitu direktori sumber dan direktori tujuan, lalu memeriksa jumlah parameter dan memastikan parameter tidak kosong. Untuk direktori sumber, script memeriksa keberadaan, tipe direktori, serta hak baca dan hak masuk (execute) bagi user yang menjalankan. Script juga menelusuri setiap berkas di sumber menggunakan perulangan untuk menghitung jumlah berkas, menolak sumber yang kosong atau memiliki berkas yang tidak dapat dibaca, dan memeriksa kondisi direktori tujuan. Setiap pemeriksaan dicatat ke log berisi waktu, level, dan PID, dan setiap jenis kegagalan menghasilkan exit status berbeda (0 valid, 1 parameter salah atau tujuan bukan direktori, 2 sumber tidak valid) agar dapat dipakai oleh modul lain.
  Pada laporan kelompok, kontribusi ini berkaitan dengan **Bab 3 Subbab 3.1 (Sistem Berkas dan Struktur Direktori)** dan **Bab 5 Subbab 5.1 (Kasus Uji KU-01)**.

## 4. Bukti Kontribusi pada Repository
* **Kode Commit Acuan pada Repo Utama:** `1cf67db`
* **Berkas Terkait:**
  - `scripts/01_validate.sh`
  - `evidence/evidence_01_validate.png`

## 5. Skenario Individu (Kondisi Positif dan Negatif)
* **ID dan Tujuan Pengujian:** **KU-01, Validasi Sumber dan Parameter**. Pengujian bertujuan memastikan direktori sumber yang valid diterima dan sumber yang tidak tersedia ditolak dengan pesan yang jelas sebelum proses backup dijalankan.
* **Langkah dan Hasil Kondisi Positif (+):**
  Pengujian dilakukan ketika direktori sumber (`source/`) tersedia, dapat dibaca, dan berisi data dummy.
  ```bash
  ./scripts/validasi.sh source archive
  echo $?
  ```
  Hasil pengujian menunjukkan sumber dinyatakan valid dan perintah `echo $?` menghasilkan exit status 0.
* **Langkah dan Hasil Kondisi Negatif (-):**
  Pengujian dilakukan dengan memberikan nama direktori sumber yang tidak ada.
  ```bash
  ./scripts/validasi.sh folder_tidak_ada archive
  echo $?
  ```
  Hasil pengujian menunjukkan script menampilkan pesan `[ERROR] Sumber tidak ditemukan: folder_tidak_ada` dan menghasilkan exit status 2. Dengan demikian, sumber yang tidak tersedia ditolak sebelum proses pengarsipan.
* **Verifikasi dan Pemulihan Kondisi:**
  Kode keluar diperiksa menggunakan `echo $?`. Exit status 0 menunjukkan sumber valid, sedangkan exit status 2 menunjukkan sumber ditolak. Pesan kesalahan pada terminal dan isi berkas `logs/validasi.log` (waktu, level, dan PID) digunakan sebagai bukti pendukung. Pengujian negatif tidak mengubah data apa pun, sehingga pemulihan cukup dengan memastikan folder `source/` tetap berisi data dummy.
  - **Bukti screenshot:** `evidence/evidence_01_validate.png`

```text
operator@ubuntu-najwa:~/project-backup$ chmod +x scripts/validasi.sh
operator@ubuntu-najwa:~/project-backup$ bash -n scripts/validasi.sh
operator@ubuntu-najwa:~/project-backup$ ls -l scripts/validasi.sh
-rwxrwxr-x 1 operator operator 2571 Nov 22 05:15 scripts/validasi.sh
operator@ubuntu-najwa:~/project-backup$ ./scripts/validasi.sh source archive
operator@ubuntu-najwa:~/project-backup$ echo $?
0
operator@ubuntu-najwa:~/project-backup$ ./scripts/validasi.sh folder_tidak_ada archive
[2026-11-22 05:20:28] [ERROR] [PID 7709] Sumber tidak ditemukan: folder_tidak_ada
operator@ubuntu-najwa:~/project-backup$ echo $?
2
```

## 6. Analisis Konsep Sistem Operasi
Modul validasi berkaitan dengan sistem berkas. Di Linux, setiap berkas dan direktori memiliki inode, yaitu tempat sistem menyimpan informasi tentang berkas tersebut, seperti tipe (berkas biasa atau direktori), pemilik, dan izin akses. Pemeriksaan -e (apakah ada) dan -d (apakah berupa direktori) pada script membaca informasi tersebut, sehingga script dapat menolak sumber yang tidak ada atau bukan direktori sebelum proses backup dimulai. Untuk menghitung dan memeriksa setiap berkas di sumber, script menelusuri isi direktori menggunakan perintah find di dalam perulangan. Sumber yang kosong juga ditolak agar proses pengarsipan tidak menghasilkan arsip kosong.

Modul validasi juga berkaitan dengan proteksi. Linux mengatur hak akses berkas dengan tiga jenis izin, yaitu read (r), write (w), dan eksekusi atau masuk direktori (x), yang masing-masing ditetapkan untuk pemilik (owner), kelompok (group), dan pengguna lain (others). Script memeriksa izin baca (-r) dan izin masuk (-x) pada direktori sumber untuk user yang sedang menjalankan script. Jika user tidak memiliki izin tersebut, sumber ditolak sejak awal sehingga pembacaan data tidak gagal di tengah proses backup.

Dari sisi proses, script yang dijalankan menjadi sebuah proses dengan nomor PID sendiri, dan nomor itu dicatat pada log. Setelah selesai, proses melaporkan hasilnya melalui exit status kepada proses yang memanggilnya, misalnya script lain dalam alur backup. Nilai 0 berarti berhasil, sedangkan nilai bukan nol menunjukkan jenis kegagalan (1 untuk parameter salah atau tujuan bukan direktori, 2 untuk sumber tidak valid). Dengan begitu, modul berikutnya dapat berhenti ketika validasi gagal.


## 7. Kendala dan Penyelesaian
* **Kendala yang Dialami:**
  1. Berkas script validasi sempat ditempatkan pada folder yang tidak sesuai saat commit awal, sehingga tidak berada di direktori scripts/ yang sudah disiapkan oleh ketua kelompok. Pada tahap awal, script juga masih bernama validasi.sh, sedangkan modul lain memakai penomoran 01 sampai 05.
  2. Pembuatan user operator dengan adduser ditolak karena nama group operator sudah ada bawaan Ubuntu. VM juga restart sendiri setelah instalasi paket sehingga pengaturan pada sesi sebelumnya hilang.
  3. Perintah sempat dijalankan di terminal Mac, bukan di terminal VM, sehingga user operator dianggap tidak ada. Halaman GitHub di Firefox dalam VM juga sempat menampilkan "Access is temporarily restricted" saat menambahkan kunci SSH.
  4. Saat git push dari VM, autentikasi gagal berulang kali karena kesalahan ketik (typo) ketika token dimasukkan secara manual.
* **Tindakan Penyelesaian:**
  1. Memindahkan pekerjaan ke direktori scripts/ yang benar dengan membuat berkas baru bernama 01_validate.sh di dalam folder tersebut, lalu menuliskan kembali isi script validasi pada berkas itu dan melakukan commit perbaikan (Commit 1cf67db). Berkas ini kemudian menjadi modul pertama yang dipanggil dalam alur validasi, backup, verifikasi, dan restore.
  2. Membuat user dengan useradd -m -s /bin/bash -g operator operator agar memakai group yang sudah ada, dan memasang VM ke disk sehingga konfigurasi tidak hilang saat restart.
  3. Memastikan perintah dijalankan pada prompt VM dengan memeriksa whoami, serta bekerja langsung di terminal VM dan memakai clone HTTPS repository publik selama pembatasan akses GitHub berlangsung.
  4. Membuat Personal Access Token di GitHub dan memakainya saat git push. Token disalin (copy-paste) langsung tanpa diketik manual, sehingga autentikasi berhasil dan push dapat dilakukan.

## 8. Refleksi dan Pencantuman Sumber
* **Hal yang Sudah Dikuasai:** Melalui proyek ini diperoleh pengalaman membuat shell script validasi dengan percabangan, perulangan, log, dan exit status, memahami metadata inode serta dasar permission Linux (owner, group, others), dan memeriksa hasil proses menggunakan echo $?. Pengalaman kerja tim juga diperoleh melalui Git dan GitHub, mencakup clone repository, commit, push, serta fork repository untuk portofolio pribadi.
* **Hal yang Masih Perlu Dipelajari:** Pencegahan celah waktu antara pemeriksaan dan penggunaan berkas, pengujian script dengan akun berbeda secara lebih mendalam, serta pemakaian Git tingkat lanjut seperti penanganan konflik dan Pull Request.
* **Referensi / Sumber Teknis:**
  - Linux man-pages, inode(7): https://man7.org/linux/man-pages/man7/inode.7.html
  - GNU Bash Reference Manual: https://www.gnu.org/software/bash/manual/index.html
  - GitHub Docs, Managing your personal access tokens: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
  - Silberschatz, A., Galvin, P. B., dan Gagne, G. (2018). Operating System Concepts.
