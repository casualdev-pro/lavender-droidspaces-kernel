# San-Kernel (Redmi Note 7 / `lavender`) untuk DroidSpaces

Repositori ini berisi konfigurasi dan workflow **GitHub Actions** untuk meng-compile ulang **San-Kernel (Linux 4.19 Non-GKI)** dengan seluruh fitur kernel yang dibutuhkan oleh [DroidSpaces](https://github.com/ravindu644/Droidspaces-OSS).

## Cara Pakai

1. **Buat repositori baru di GitHub** (misalnya `lavender-droidspaces-kernel`).
2. **Push seluruh isi folder ini** ke repositori GitHub tersebut:
   ```bash
   git init
   git add .
   git commit -m "Add DroidSpaces kernel config and GitHub Actions workflow"
   git branch -M main
   git remote add origin https://github.com/<USERNAME_GITHUB_ANDA>/lavender-droidspaces-kernel.git
   git push -u origin main
   ```
3. Buka repositori Anda di browser, masuk ke tab **Actions**:
   - Workflow **Build Lavender Kernel for DroidSpaces** akan otomatis berjalan (atau bisa dijalankan manual lewat tombol **Run workflow**).
   - Tunggu proses compile selesai (sekitar 5–10 menit).
4. Setelah selesai (centang hijau), buka hasil run tersebut lalu download artifact **`San-Kernel-Lavender-DroidSpaces`** (berisi `San-Kernel-Lavender-DroidSpaces.zip`).

## Cara Flash ke Redmi Note 7 (`lavender`)

> **Penting:** Selalu **backup partisi `boot` (dan `dtbo` jika ada)** terlebih dahulu lewat TWRP/OrangeFox atau `dd` sebelum flashing!

1. Copy `San-Kernel-Lavender-DroidSpaces.zip` ke HP.
2. Flash melalui **Custom Recovery** (TWRP / OrangeFox) atau aplikasi **Franco Kernel Manager / Horizon Kernel Flasher**.
3. Jika Anda memakai **Magisk**, biasanya AnyKernel3 tetap mempertahankan ramdisk Magisk. Namun jika root hilang setelah reboot, cukup patch ulang `boot.img` atau flash ulang Magisk.
4. Setelah reboot ke Android, cek di aplikasi DroidSpaces atau via `adb shell zcat /proc/config.gz | grep -E "SYSVIPC|PID_NS|DEVTMPFS|CGROUP_DEVICE"` untuk memastikan semua config sudah `=y`.
