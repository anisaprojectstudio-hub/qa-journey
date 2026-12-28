## The Three States (Tiga Status Git)

Git memiliki tiga status utama tempat file berada selama proses pengelolaan perubahan di lokal:

```mermaid
flowchart LR
    WD["Working Directory<br/>(Modified)"] -->|"git add"| SA["Staging Area<br/>(Staged)"]
    SA -->|"git commit"| Repo[("Local Repository<br/>(Committed)")]
```

1. **Modified:** File telah diubah (ditambah, diedit, atau dihapus) di *Working Directory*, namun perubahannya belum ditandai maupun disimpan ke dalam riwayat *repository*.
2. **Staged:** File yang telah dimodifikasi sudah ditandai ke dalam *Staging Area* dan siap untuk disimpan pada *commit* berikutnya.
3. **Committed:** Perubahan telah tersimpan secara aman dan tercatat permanen di dalam database *Local Repository* beserta riwayat versinya.

---

## Git Workflow

Alur kerja standar pengelolaan perubahan pada repositori ini menggunakan pendekatan **Working Branch & Pull Request**:

```mermaid
flowchart LR
    A(["main"]) -->|"1. git checkout -b <tipe>/<deskripsi>"| B["Working Branch"]
    B -->|"2. Kerjakan perubahan & git commit"| C["Local Commit"]
    C -->|"3. git push origin <tipe>/<deskripsi>"| D["Remote Repository"]
    D -->|"4. Buat Pull Request (PR)"| E{"Review & Validasi"}
    E -->|"Perlu revisi"| B
    E -->|"Approved"| F["Merge ke main"]
    F --> A
```

### Aturan Penamaan Branch

Format penamaan menggunakan pola: `<tipe>/<deskripsi-singkat>` (gunakan huruf kecil semua dan pisahkan kata dengan tanda hubung `-`).

* **`feat/<deskripsi>`** : Penambahan fitur, konten, atau komponen baru (contoh: `feat/user-authentication`).
* **`fix/<deskripsi>`** : Perbaikan kesalahan, *bug*, atau masalah pada repositori (contoh: `fix/broken-link`).
* **`hotfix/<deskripsi>`** : Perbaikan darurat yang perlu segera diterapkan ke `main` (contoh: `hotfix/critical-crash`).
* **`docs/<deskripsi>`** : Penambahan atau pembaruan dokumentasi (contoh: `docs/git-workflow`).
* **`refactor/<deskripsi>`** : Penataan ulang struktur file atau kode tanpa mengubah fungsi/isi utama (contoh: `refactor/folder-structure`).
* **`test/<deskripsi>`** : Penambahan atau pembaruan pengujian maupun validasi (contoh: `test/login-validation`).
* **`chore/<deskripsi>`** : Pemeliharaan rutin, pembaruan konfigurasi, atau pengaturan repositori (contoh: `chore/update-gitignore`).

### Standar Pesan Commit (Conventional Commits)

Gunakan format `<tipe>: <deskripsi singkat>` dalam kalimat imperatif (kata kerja aktif) agar riwayat perubahan mudah dibaca:

* **`feat:`** Menambahkan hal baru *(contoh: `feat: add login validation flow`)*
* **`fix:`** Memperbaiki kesalahan *(contoh: `fix: resolve typo in workflow diagram`)*
* **`docs:`** Memperbarui dokumentasi *(contoh: `docs: update branch naming guidelines`)*
* **`refactor:`** Merapikan struktur tanpa mengubah fungsi *(contoh: `refactor: reorganize markdown sections`)*
* **`test:`** Menambah atau memperbaiki pengujian *(contoh: `test: add unit test for auth helper`)*
* **`chore:`** Perubahan konfigurasi atau pemeliharaan *(contoh: `chore: configure repository settings`)*

### Panduan Singkat Sebelum Merge (Pull Request Checklist)

* [ ] Branch lokal sudah disinkronkan dengan versi terbaru dari `main` (`git pull origin main`).
* [ ] Nama *branch* dan pesan *commit* sudah mengikuti aturan penamaan di atas.
* [ ] Seluruh perubahan sudah diperiksa dan bebas dari konflik (*merge conflict*).
* [ ] *Working branch* dihapus setelah proses *merge* selesai agar repositori tetap bersih.
