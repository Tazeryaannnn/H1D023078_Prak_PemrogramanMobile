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

### Screenshot Pertemuan 1

*(Gunakan screenshot Pertemuan 1 yang sudah ada sebelumnya di repositori ini.)*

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
| ![Pertemuan 2 - Basic Info](screenshots/pertemuan2_basic_info.png) | ![Pertemuan 2 - Hubungi Kami](screenshots/pertemuan2_hubungi_kami.png) |

## Pertemuan 3 — Dynamic Lists with Lazy Layouts

### Penjelasan Kode

1. **Model Data (`data/model/Category.kt` & `data/model/Product.kt`):** Menggunakan Kotlin `data class` dengan *Null Safety* (`String?`, `Int?`, `Category?`) untuk struktur data kategori dan produk.
2. **Data Dummy (`data/dummy/DummyData.kt`):** Membuat objek singleton `DummyData` berisi 3 kategori (*Makanan*, *Minuman*, *Kerajinan*) dan 15 produk UMKM lokal.
3. **Komponen Item (`ui/screen/DaftarProductScreen.kt`):**
   * `ProductItemCard`: Kartu produk (`Card`) berisi gambar rasio `1:1`, *badge* kategori di `Alignment.TopEnd`, nama produk, dan harga.
   * `CategoryItem`: Kartu kategori yang warna latar dan teksnya berubah dinamis sesuai status `isSelected`.
4. **Lazy Layouts (`LazyRow` & `LazyVerticalGrid`):** `LazyRow` untuk daftar kategori horizontal dan `LazyVerticalGrid(GridCells.Fixed(2))` untuk daftar produk 2 kolom yang terfilter berdasarkan kategori aktif, disertai umpan balik `Toast` saat kartu diklik.
5. **Pratinjau `@Preview`:** Menambahkan `@Preview` untuk `ProductItemCard`, `CategoryItem` tepat di tengah layar, serta pratinjau `DaftarProdukScreen` mode **Light & Dark Theme**.
6. **Launcher Activity (`HomeActivity.kt` & `AndroidManifest.xml`):** Menjadikan `HomeActivity` sebagai *Launcher Activity* utama dan menghapus `intent-filter` `MAIN`/`LAUNCHER` dari `MainActivity`.

### Screenshot Pertemuan 3

| Daftar Produk (Light Theme) | Daftar Produk (Dark Theme) | Preview Kategori |
| :---: | :---: | :---: |
| ![Pertemuan 3 - Light Theme](screenshots/pertemuan3_light.png) | ![Pertemuan 3 - Dark Theme](screenshots/pertemuan3_dark.png) | ![Pertemuan 3 - Preview Kategori](screenshots/pertemuan3_preview_kategori.png) |
