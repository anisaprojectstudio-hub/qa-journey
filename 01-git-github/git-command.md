## Git Dasar

| **Command Git** | **Fungsi** | **Contoh Penggunaan di Terminal** | **Command untuk Mengembalikan** |
| --- | --- | --- | --- |
| `git init` | Membuat repository Git baru di dalam folder proyek. | `git init` | Tidak diperlukan. Jika ingin menghapus repository lokal, hapus folder .git. |
| .git | Folder .git yang dibuat oleh Git untuk menyimpan riwayat dan konfigurasi repository. | Tidak ada. | Tidak berlaku. |
| `git status` | Melihat kondisi repository, seperti file baru, file yang berubah, dan file yang sudah masuk staging area. | `git status` | Tidak diperlukan karena hanya menampilkan informasi. |
| `git add` | Memasukkan perubahan file ke staging area sebelum disimpan sebagai commit. | `git add index.html` atau `git add .` | `git restore --staged <nama_file>` |
| `git commit` | Menyimpan perubahan yang sudah masuk staging area ke dalam riwayat repository. | `git commit -m "Menambahkan halaman utama"` | `git reset` atau `git revert`, tergantung kondisi commit. |
| `git diff` | Melihat perbedaan atau perubahan kode yang belum dimasukkan ke staging area. | `git diff` | Tidak diperlukan. Gunakan git restore `<nama_file>` jika ingin membatalkan perubahan. |
| `git clean -f` | Menghapus file baru yang belum dilacak (untracked files) dari repository. | `git clean -f` | Tidak dapat dikembalikan melalui Git. File yang terhapus berpotensi hilang permanen. |
| `git restore <nama_file>` | Mengembalikan file ke kondisi sebelumnya dan membatalkan perubahan yang belum di-commit. | `git restore index.html` | Tidak dapat dikembalikan melalui Git setelah perubahan dibuang. |
| `git restore --staged <nama_file>` | Mengeluarkan file dari staging area tanpa menghapus perubahan yang sudah dibuat pada file tersebut. | `git restore --staged index.html` | `git add index.html` |
| `git log` | Melihat daftar riwayat commit, termasuk informasi pembuat, tanggal, dan pesan commit. | `git log` | Tidak diperlukan. |
| `git log --oneline` | Menampilkan riwayat commit dalam bentuk satu baris agar lebih ringkas. | `git log --oneline` | Tidak diperlukan. |
| `git log --oneline --graph` | Menampilkan riwayat commit secara ringkas dengan visualisasi percabangan branch. | `git log --oneline --graph` | Tidak diperlukan. |
| `git show <hash>` | Melihat detail sebuah commit, termasuk perubahan file yang terdapat di dalamnya. | `git show a1b2c3d` | Tidak diperlukan. |
| `git diff <hash1> <hash2>` | Membandingkan perubahan antara dua commit untuk mengetahui perbedaan kode. | `git diff a1b2c3d e4f5g6h` | Tidak diperlukan karena hanya membandingkan. |
| `git difftool <hash1> <hash2>` | Membandingkan dua commit menggunakan aplikasi pembanding kode (diff tool) yang sudah dikonfigurasi. | `git difftool a1b2c3d e4f5g6h` | Tidak diperlukan. |
| Rename file | Mengubah nama file. Git akan mendeteksi perubahan nama berdasarkan perbedaan kondisi file. | `git mv lama.html baru.html` | `git mv baru.html lama.html` |
| `git reset --soft <hash>` | Memindahkan posisi HEAD ke commit tertentu tanpa menghapus perubahan. Perubahan dari commit yang dibatalkan tetap berada di staging area. | `git reset --soft a1b2c3d` | `git reset --soft <hash_sebelumnya>` jika ingin mengembalikan posisi HEAD. |
| `git reset --mixed <hash>` | Memindahkan HEAD ke commit tertentu dan mengeluarkan perubahan dari staging area, tetapi perubahan file tetap ada di folder kerja. | `git reset --mixed a1b2c3d` | `git add .` untuk memasukkan kembali perubahan ke staging area. |
| `git reset --hard <hash>` | Memindahkan HEAD ke commit tertentu sekaligus menghapus perubahan pada staging area dan working directory. Berisiko menyebabkan kehilangan perubahan. | `git reset --hard a1b2c3d` | Pemulihan mungkin dilakukan melalui `git reflog`, tetapi tidak dijamin. |
| `git commit --amend` | Memperbaiki commit terakhir, misalnya mengubah pesan commit atau menambahkan perubahan yang tertinggal. | `git commit --amend -m "Memperbaiki halaman utama"` | Tidak ada pembatalan otomatis. Gunakan `git reflog` untuk membantu pemulihan jika diperlukan. |
| `git checkout <hash> -- <nama_file>` | Mengambil versi file dari commit tertentu dan menerapkannya ke working directory saat ini. | `git checkout a1b2c3d -- index.html` | `git restore index.html` jika ingin membatalkan perubahan yang belum di-commit. |
| `git checkout <hash>` | Berpindah ke commit tertentu untuk melihat kondisi repository pada versi tersebut (detached HEAD). | `git checkout a1b2c3d` | `git checkout <nama_branch>` |
| `git checkout <nama_branch>` | Berpindah dari satu branch ke branch lainnya. | `git checkout main` | `git checkout <nama_branch_sebelumnya>` |
| `git branch --show-current` | Melihat nama branch yang sedang digunakan saat ini. | `git branch --show-current` | Tidak diperlukan. |
| `git revert <hash>` | Membatalkan perubahan dari commit tertentu dengan membuat commit baru yang berisi kebalikan perubahan tersebut. | `git revert a1b2c3d` | `git revert <hash_commit_revert>` untuk membatalkan efek revert. |
| .gitignore | File konfigurasi untuk menentukan file atau folder yang tidak ingin dilacak oleh Git. | Buat file .gitignore, kemudian isi dengan pola seperti node_modules/ atau .env. | Hapus pola dari .gitignore jika ingin Git melacak file tersebut. |
| `git blame <nama_file>` | Melihat siapa yang terakhir mengubah setiap baris kode, termasuk informasi commit dan pembuatnya. | `git blame index.html` | Tidak diperlukan. |

## Git Branch

| **Command Git** | **Fungsi** | **Contoh Penggunaan di Terminal** |
| --- | --- | --- |
| `git branch <nama_branch_baru>` | Membuat branch baru tanpa berpindah dari branch yang sedang digunakan. | `git branch feature-login` |
| `git branch --list / git branch` | Menampilkan daftar branch yang tersedia di repository. Branch yang sedang aktif ditandai dengan tanda *. | `git branch --list` |
| `git switch <nama_branch>` / `git checkout <nama_branch>` | Berpindah dari branch saat ini ke branch lain. | `git switch feature-login` |
| `git branch -m <nama_branch_baru>` | Mengubah nama branch yang sedang aktif. | `git branch -m feature-auth` |
| `git branch -d <nama_branch>` | Menghapus branch lokal yang sudah berhasil digabungkan (merged). | `git branch -d feature-login` |
| `git branch -D <nama_branch>` | Menghapus branch lokal secara paksa, termasuk branch yang belum di-merge. Berhati-hatilah karena perubahan yang belum digabungkan bisa hilang dari branch tersebut. | `git branch -D feature-login` |
| `git merge <nama_branch>` | Menggabungkan perubahan dari branch yang disebutkan ke branch yang sedang aktif. | `git switch main` kemudian `git merge feature-login` |
| `git merge --abort` | Membatalkan proses merge yang sedang berlangsung, misalnya ketika terjadi konflik dan ingin kembali ke kondisi sebelum merge. | `git merge --abort` |
| `git cherry-pick <commit_id>` | Mengambil perubahan dari commit tertentu dan menerapkannya ke branch yang sedang aktif tanpa harus menggabungkan seluruh branch. | `git cherry-pick a1b2c3d` |

## Git Remote

| **Command di Git** | **Fungsi** | **Contoh Penggunaan di Terminal** |
| --- | --- | --- |
| `git remote add <nama_remote> <url_repository>` | Menambahkan alamat repository remote (misalnya GitHub) ke repository lokal. | `git remote add origin https://github.com/user/project.git` |
| `git remote` | Melihat daftar nama remote yang terhubung dengan repository lokal. | `git remote` |
| `git remote -v` | Melihat daftar remote beserta URL untuk mengambil (fetch) dan mengirim (push) perubahan. | `git remote -v` |
| `git remote get-url <nama_remote>` | Melihat alamat URL dari remote tertentu. | `git remote get-url origin` |
| `git remote rm <nama_remote>` | Menghapus hubungan antara repository lokal dengan remote tertentu. Tidak menghapus repository di GitHub. | `git remote rm origin` |
| `git push <nama_remote> <local_branch>` | Mengirim perubahan dari branch lokal ke branch remote dengan nama yang sama. | `git push origin main` |
| `git push <nama_remote> <local_branch>:<remote_branch>` | Mengirim perubahan dari branch lokal ke branch remote dengan nama yang ditentukan, meskipun namanya berbeda. | `git push origin feature-login:development` |
| `git push origin --all` | Mengirim seluruh branch lokal ke repository remote. | `git push origin --all` |
| `git push --delete <nama_remote> <nama_branch>` | Menghapus branch yang ada di repository remote tanpa menghapus branch lokal. | `git push --delete origin feature-login` |
| `git clone <url_remote_repo>` | Menyalin repository remote ke komputer lokal, termasuk riwayat commit dan konfigurasi Git. Nama folder mengikuti nama repository. | `git clone https://github.com/user/project.git` |
| `git clone <url_remote_repo> <nama_folder>` | Menyalin repository remote ke komputer lokal dengan menentukan nama folder sendiri. | `git clone https://github.com/user/project.git proyek-baru` |