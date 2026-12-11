# PORTOFOLIO INDIVIDU - PROYEK AKHIR SISTEM OPERASI

## 1. Identitas Mahasiswa dan Proyek
- Nama Lengkap: Kenny Tanna Haholongan Pandia
- NIM: 2510512027
- Kelas / Kelompok: PBI - Kelompok 05
- Peran: Anggota 5 (Sinkronisasi Konkurensi, Pelaporan, dan Isolasi Docker Read-Only)
- Judul Proyek: Pilihan 5A - Sistem Otomasi Backup dan Pemulihan Data Linux

## 2. Asal Proyek dan Daftar Anggota Kelompok
- URL Repository Utama Kelompok: https://github.com/Adissosis/final-project-so-group5
- Daftar Anggota Kelompok 05:
  1. Adis Fawaz Guspandi (2510512055) - Anggota 1: Validasi sumber dan parameter (`scripts/01_validate.sh`)
  2. Hafiz Muhammad Shahzaib (2510512901) - Anggota 2: Pembuatan arsip `.tar.gz` dan izin berkas (`scripts/02_archive.sh`)
  3. Zaidan Rasyid Prihantoro (2510512088) - Anggota 3: Pembuatan dan verifikasi checksum SHA-256 (`scripts/03_verify.sh`)
  4. Edwardus Jonathan Immanuel (2510512113) - Anggota 4: Pemulihan data (*restore*) ke direktori uji (`scripts/04_restore.sh`)
  5. Kenny Tanna Haholongan Pandia (2510512027) - Anggota 5: Sinkronisasi `flock`, logging, pelaporan, dan Docker (`scripts/05_manager.sh`)

## 3. Kontribusi Pribadi
1. Kontrol Konkurensi (`flock -n`): Mengimplementasikan penguncian eksklusif non-blocking pada `scripts/05_manager.sh` menggunakan *file descriptor* `200` pada `/tmp/backup_5a.lock` agar eksekusi ganda langsung ditolak dengan `exit 6` tanpa merusak arsip atau laporan bersama.
2. Orkestrasi Alur Backup Terpadu: Menghubungkan `01_validate.sh`, `02_archive.sh`, dan `03_verify.sh` (`generate` serta `check`) secara berurutan sambil meneruskan kode keluar (*exit code*) masing-masing modul (`2`, `3`, `4`).
3. Pembuatan Laporan Operasional Otomatis: Menghasilkan dan memperbarui `output/laporan.txt` berisi waktu eksekusi, user, PID, direktori sumber, nama arsip, ukuran arsip, checksum SHA-256, status verifikasi, dan riwayat arsip di direktori tujuan.
4. Verifikasi Docker Bind Mount Read-Only: Menguji pembacaan laporan secara terisolasi melalui container `alpine:3.20` (`--mount type=bind,src="$(pwd)/output",dst=/data,readonly`), membuktikan izin baca berhasil (`exit 0`), percobaan tulis ditolak (`exit 1`), dan `sha256sum` host tetap identik.
5. Pengujian Integrasi & Konkurensi H-7: Menjalankan dan merekam bukti terminal nyata untuk konflik lock `flock` (`exit 6`) serta isolasi Docker *read-only* ke dalam `evidence/bukti_05_lock_docker.txt`.
6. Penulisan & Penyusunan Laporan Akhir: Menulis Chapter III (`3.5a–3.5c` serta `3.5d` bersama Adis), Chapter IV (`4.3`), Chapter V (`TC-05` serta `TC-06` bersama Adis), dan menyusun Chapter VIII (*References* dan *Appendices* A–D).

## 4. Bukti Kontribusi Git
- Commit Pembuatan Script: https://github.com/Adissosis/final-project-so-group5/commit/3c31db5
- Commit Pengubahan Nama Script: https://github.com/Adissosis/final-project-so-group5/commit/5884255
- Commit Bukti Uji H-7: https://github.com/Adissosis/final-project-so-group5/commit/598091d dan https://github.com/Adissosis/final-project-so-group5/commit/f5ab260
- URL Berkas Script: https://github.com/Adissosis/final-project-so-group5/blob/main/scripts/05_manager.sh
- Referensi Integrasi Utama (`main`): `17331c6` (`Adding the right Final Project Report.` — termasuk `docs/Final_Report_OS_5A_PBI_Group05.pdf`)
- Berkas Bukti: `scripts/05_manager.sh`, `evidence/bukti_05_lock_docker.txt`, `output/laporan.txt`

## 5. Skenario Pengujian Individu (Positif dan Negatif)

### A. Skenario Positif (+)
- Tujuan: Memastikan alur backup tunggal berjalan normal (`exit 0`), menghasilkan `output/laporan.txt`, serta memastikan container Docker `alpine:3.20` dapat membaca `/data/laporan.txt` melalui *bind mount read-only* (`exit 0`).
- Prasyarat: `./tests/setup_dummy.sh` telah menyiapkan 3 berkas di `tests/data_dummy`, `/tmp/backup_5a.lock` tidak sedang dikunci proses lain, dan image Docker `alpine:3.20` sudah tersedia di VM Ubuntu.
- Perintah Uji:

```bash
./scripts/05_manager.sh tests/data_dummy backups
echo $?
sha256sum output/laporan.txt
sudo docker run --rm --mount type=bind,src="$(pwd)/output",dst=/data,readonly alpine:3.20 cat /data/laporan.txt
echo $?
```

- Hasil Aktual: Proses 1 (`User:kenny`, `PID:2268`) berhasil memperoleh lock `flock`, membuat `backups/backup_20261208_183805.tar.gz` (`4.0K`, SHA-256 `d216ac91727e6ac4ba95ee83ce78eb6e7dcc9bde0297b288705d3f0811a64d19`), lolos verifikasi (`PID:2337`), memperbarui `output/laporan.txt`, dan selesai dengan `exit 0`. Container Docker `cat /data/laporan.txt` menampilkan isi laporan lengkap dengan `exit 0`.

### B. Skenario Negatif (-)
- Tujuan: Memastikan eksekusi backup ganda ditolak seketika (`exit 6`) dan percobaan penulisan dari dalam container Docker melalui *mount read-only* ditolak (`exit 1`) tanpa mengubah checksum laporan di host.
- Prasyarat: Proses 1 sedang menjalankan `./scripts/05_manager.sh tests/data_dummy backups 8 &` sambil memegang FD `200` pada `/tmp/backup_5a.lock`, dan `sha256sum output/laporan.txt` host sudah dicatat sebelumnya.
- Perintah Uji:

```bash
./scripts/05_manager.sh tests/data_dummy backups 8 &
PID1=$!
sleep 2
./scripts/05_manager.sh tests/data_dummy backups 0
echo $?
wait $PID1
sudo docker run --rm --mount type=bind,src="$(pwd)/output",dst=/data,readonly alpine:3.20 sh -c 'echo "uji perubahan" >> /data/laporan.txt'
echo $?
sha256sum output/laporan.txt
```

- Hasil Aktual: Proses 2 (`User:kenny`, `PID:2286`) mencatat `[ERROR] Lock Conflict: Another backup process is already running! Duplicate execution rejected.` dan keluar dengan `exit 6` sementara Proses 1 (`PID:2268`) selesai normal dengan `exit 0`. Percobaan tulis di Docker gagal dengan pesan `sh: can't create /data/laporan.txt: Read-only file system` (`exit 1`), dan nilai `sha256sum output/laporan.txt` sebelum dan sesudah uji tetap identik (`24a6a798034d5be74d3a580cc84098e131e57d34b9fe3c7077251f1d71522331`).

## 6. Analisis Konsep Sistem Operasi
1. Ruang Lingkup Penjadwalan (*Honest Boundary*): `scripts/05_manager.sh` menjalankan modul secara berurutan di lapisan aplikasi dan tidak mengubah *CPU scheduler* kernel Linux (CFS/EEVDF). Kernel Linux tetap mengatur pembagian waktu CPU antara shell induk dan proses anak (`tar`, `gzip`, `sha256sum`, `flock`).
2. Sinkronisasi dan *Critical Section* (`flock`): Direktori `backups/` dan berkas `output/laporan.txt` merupakan *critical section* bersama karena penulisan ulang (`cat << EOF > "$REPORT_FILE"`) secara bersamaan dapat memicu *race condition*. Pengikatan FD `200` ke `/tmp/backup_5a.lock` dengan `flock -n 200` menjaga *mutual exclusion* tanpa *busy-waiting*, dan kernel otomatis melepas FD `200` saat proses selesai.
3. Pencegahan *Deadlock* melalui Desain (4 Kondisi Coffman): Sistem ini bukan *deadlock detector* di runtime, melainkan mencegah *deadlock* secara struktural. Kondisi *Mutual Exclusion* berlaku pada `/tmp/backup_5a.lock`, sedangkan *Hold and Wait* dan *Circular Wait* dihilangkan karena hanya satu lock yang pernah diminta dengan mode non-blocking `-n` (`exit 6` seketika saat bentrok).
4. Container *Bind Mount Read-Only* (`alpine:3.20`): *Image* (`alpine:3.20`) adalah template sistem berkas statis, sedangkan `docker run --rm` menjalankan *container* terisolasi sementara dan langsung menghapusnya setelah keluar. Flag `readonly` pada *bind mount* `output/` ke `/data` membuat lapisan VFS kernel Linux menolak penulisan (`EROFS`, `exit 1`). Hal ini membuktikan penegakan *read-only* pada *bind mount* tersebut, bukan pengamanan container secara menyeluruh.

## 7. Kendala Teknis dan Solusi
1. Berkas Bukti Belum Ada Saat Commit: Perintah `git add evidence/bukti_05_lock_docker.txt` sempat gagal (`fatal: pathspec ... did not match any files`) karena output terminal belum direkam ke berkas. Diatasi dengan menyegarkan `sudo -v`, membuat folder `evidence/`, dan merekam seluruh blok uji `flock` + Docker langsung melalui `2>&1 | tee evidence/bukti_05_lock_docker.txt`.
2. Penolakan Autentikasi Password GitHub HTTPS: Push dari VM Ubuntu gagal dengan pesan `Password authentication is not supported for Git operations`. Diatasi dengan membuat *Personal Access Token* GitHub (izin `repo`) dan menyimpannya lewat `git config --global credential.helper store`.
3. Reproduksi Konflik Lock Secara Deterministik: Backup data dummy normal selesai kurang dari satu detik sehingga tabrakan proses sulit diuji manual. Diatasi dengan menambahkan parameter opsional `SIMULATE_DELAY` (`$3`) pada `05_manager.sh` agar Proses 1 menahan FD `200` selama 8 detik sementara Proses 2 menguji penolakan `flock -n` (`exit 6`).

## 8. Refleksi Pembelajaran
1. Materi yang Dikuasai: Penguncian berkas berbasis *file descriptor* (`exec 200>"$LOCK_FILE"`, `flock -n 200`), analisis pencegahan *deadlock* Coffman, propagasi *exit code* antar modul Bash, isolasi *bind mount read-only* Docker, dan alur kerja kolaborasi Git.
2. Materi Selanjutnya untuk Dipelajari: Penjadwalan otomatis menggunakan `systemd` timer atau `cron` dengan notifikasi *lock-timeout*, penerapan *rootless* Docker dengan profil `seccomp`/`AppArmor`, serta pengujian regresi otomatis untuk *shell script*.
