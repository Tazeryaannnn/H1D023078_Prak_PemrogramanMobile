# Praktikum Pemrograman Mobile — Aplikasi Jualkeun (UMKM Purbalingga)

## Identitas

* **Nama:** Ridho Tajrian Bintang
* **NIM:** H1D023078
* **Shift Awal:** F
* **Shift Akhir:** D
* **Package Name:** `com.pemmob.ridhotajrian`

## Pertemuan 1 — Inisialisasi Project Android & Dasar Jetpack Compose

### Penjelasan Kode

1. **Inisialisasi Proyek & Icon Aplikasi:** Membuat proyek Android dengan template *Empty Activity* (Jetpack Compose) menggunakan `package com.pemmob.ridhotajrian` dan mengganti launcher icon melalui *Resource Manager → Image Asset*.
2. **Fungsi `@Composable LayoutTentangJualan()` (`MainActivity.kt`):** Menyusun tampilan tentang aplikasi Jualkeun menggunakan `Column`, `Box` (`CircleShape`), `Text`, `Spacer`, dan `Row` dengan `Modifier.weight(1f)` serta `Modifier.weight(2f)`.
3. **Lifecycle `onCreate()`:** Mengaktifkan `enableEdgeToEdge()` dan merender UI di dalam blok `setContent { JualanTheme { Scaffold { ... } } }`.

### 
<img width="268" height="312" alt="WhatsApp Image 2026-12-04 at 04 15 46" src="https://github.com/user-attachments/assets/b8f86967-0363-4996-a043-8ce37d0520a7" />
<img width="610" height="1356" alt="WhatsApp Image 2026-12-04 at 04 15 46(1)" src="https://github.com/user-attachments/assets/1be2bab0-fd5d-4a0e-bfff-5e7d7c2d888a" />


## Pertemuan 2 — Material Design 3: Components & Forms

### Penjelasan Kode

1. **Konfigurasi Warna (`ui/theme/Color.kt`):** Mendefinisikan palet warna identitas aplikasi (`Primary #3AA34B`, `PrimaryVariant #0F8B88`, `Secondary #76BA43`, `Background #F5F5F5`, `Surface #FFFFFF`).
2. **Konfigurasi Tema & Dynamic Color (`ui/theme/Theme.kt`):** Memetakan warna ke `DarkColorScheme` dan `LightColorScheme`, serta mengatur `dynamicColor = false` pada `JualanTheme` agar warna *brand* tetap konsisten.
3. **Konfigurasi Tipografi (`ui/theme/Type.kt`):** Mengatur gaya teks terpusat (`headlineMedium`, `titleLarge`, `bodyLarge`, `bodyMedium`, `labelLarge`) menggunakan `FontFamily.SansSerif` dengan satuan `sp`.
4. **Halaman Tentang Aplikasi (`ui/screen/BasicInfoScreen.kt`):** Memindahkan konten Pertemuan 1 ke screen terpisah dengan `Scaffold`, `TopAppBar` (`info_icon`), logo aplikasi (`R.mipmap.ic_launcher_foreground`), `Card` deskripsi & misi, serta tombol **Hubungi Kami**.
5. **Halaman Form & Snackbar (`ui/screen/HubungiKamiScreen.kt`):** Membangun formulir dengan `OutlinedTextField` (Email & Pesan), tombol kembali `navController?.popBackStack()`, serta `SnackbarHostState` dan `rememberCoroutineScope()` untuk menampilkan `"Pesan Terkirim"` saat tombol diklik.
6. **Navigasi Halaman (`MainActivity.kt`):** Menambahkan dependensi Navigation Compose dan menghubungkan rute `"basic_info"` serta `"form_screen"` di dalam `NavHost`.

### Screenshot Pertemuan 2

| Halaman Tentang Jualkeun | Halaman Hubungi Kami & Snackbar |
| :---: | :---: |
| ![Pertemuan 2 - Basic Info](<img width="610" height="1356" alt="WhatsApp Image 2026-12-04 at 03 59 52" src="https://github.com/user-attachments/assets/2a102973-f7b1-4403-bebe-dbb9e446859e" />
) | ![Pertemuan 2 - Hubungi Kami](<img width="1220" height="2712" alt="WhatsApp Image 2026-12-04 at 03 59 53" src="https://github.com/user-attachments/assets/fc753cc7-48ef-406e-9e1d-2c887b4033c8" />
) |
