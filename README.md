

# Simulasi 3D Interaktif: Integral Lipat Tiga (Triple Integral)

Aplikasi web edukasi berbasis **Three.js** untuk membantu mahasiswa S1 Matematika memahami hubungan antara **geometri bangun ruang 3D**, **proyeksi daerah**, **urutan dan batas integrasi**, serta **aproksimasi volume Riemann** secara visual dan interaktif.

🔗 **Live Demo:** [https://farz5432.github.io/visualisasi-3D-integral-lipat-3/]

<img width="1344" height="756" alt="Gemini_Generated_Image_0b7cd47bcdabfbbc" src="https://github.com/user-attachments/assets/6c293bdb-7d7d-44ab-b4df-422dc00d55f5" />

<!-- Opsional: ganti dengan GIF pendek saat memutar kamera atau animasi ray sweep -->

---

## Gambaran Produk

Pada materi Kalkulus Peubah Banyak, mahasiswa sering kesulitan membayangkan bagaimana pertidaksamaan batas integral diterjemahkan ke bentuk 3D—apalagi saat urutan integrasi dibalik atau sistem koordinat diubah.

Proyek ini hadir sebagai media belajar bergaya GeoGebra 3D yang dikemas dalam **satu file HTML mandiri** sehingga ringan, mudah dibagikan, dan langsung dapat dibuka lewat browser desktop maupun perangkat seluler tanpa instalasi *build tool* atau *backend*.

### Fokus Pembelajaran
- **Visualisasi Geometri Langsung:** Menghubungkan daerah ruang 3D dengan proyeksi 2D serta notasi integral secara konsisten menggunakan pewarnaan yang seragam.
- **Pembelajaran Bertahap (6 Tahap):** Mulai dari pengenalan koordinat dan soal, pembentukan bangun ruang, proyeksi daerah, penentuan batas integrasi, penyusunan notasi integral lipat tiga, hingga kesimpulan visual.
- **Eksplorasi Mandiri:** Pengguna bebas memutar objek, mengubah urutan integrasi, menggeser kolom penusuk (*ray sweep*), menguji partisi hingga resolusi tinggi, hingga memasukkan fungsi kustom sendiri.

---

## Fitur Utama

- **7 Preset Bangun Ruang & Mode Fungsi Kustom:** Menyediakan 7 bangun ruang kalkulus klasik serta input fungsi buatan sendiri dengan *recursive descent parser* yang aman (tanpa `eval` atau `new Function`).
- **6 Urutan Integrasi Kartesius:** Mendukung perpindahan urutan `dz dy dx`, `dz dx dy`, `dy dx dz`, `dy dz dx`, `dx dy dz`, dan `dx dz dy`—lengkap dengan perpindahan otomatis bayangan proyeksi ke bidang $xy$, $xz$, atau $yz$ serta catatan pemecahan daerah ($\int + \int$).
- **Jarum / Kolom Penusuk (*Ray/Column Sweep*):** Menampilkan kolom yang menembus bangun ruang (mendukung multi-segmen untuk bangun berlubang) beserta animasi *sweep* otomatis untuk memperlihatkan alasan geometris batas terdalam hingga terluar.
- **Perbandingan Sistem Koordinat (Kartesius / Tabung / Bola):** Versi ringan untuk membandingkan elemen volume balok ($dx\,dy\,dz$) terhadap elemen volume melengkung tabung ($r\,dr\,d\theta\,dz$) dan bola ($\rho^2 \sin\phi\,d\rho\,d\phi\,d\theta$).
- **Partisi Riemann Beresolusi Tinggi (hingga $N = 50$):** Dirender menggunakan `THREE.InstancedMesh` dengan *surface voxel culling* agar tetap mulus, dilengkapi:
  - Pilihan titik sampel: *Lower Sum*, *Midpoint*, dan *Upper Sum*
  - Mode tampilan: *Surface* (kulit luar) dan *Cutaway* (potongan dalam)
  - Ringkasan metrik real-time: $\Delta V$, jumlah sel aktif, volume aproksimasi, volume eksak (untuk preset), dan galat relatif
  - Grafik konvergensi galat (Canvas 2D) yang dapat dilipat (*collapsible*)
- **Kustomisasi Tampilan & Tema:** Tersedia **Tema Gelap & Terang** yang menyinkronkan antarmuka dan scene 3D, serta **5 pemilih warna** (Isi Bangun, Atap, Alas, Proyeksi, Kolom/Partisi) lengkap dengan pengaturan transparansi dan *swatch* cepat.
- **Responsif Lintas Perangkat:** Tata letak 2 kolom pada layar desktop dan panel *drawer / bottom sheet* yang ramah sentuhan pada tablet maupun HP.

---

## Teknologi yang Digunakan

- **HTML5 & CSS3** (*CSS Custom Properties*, tata letak responsif tanpa framework CSS eksternal)
- **JavaScript (ES Modules)**
- **Three.js `0.170.0` & `OrbitControls`** (dimuat via `importmap` jsDelivr CDN)
- **HTML5 Canvas 2D** (grafik konvergensi galat)

---

## Cara Menjalankan

### 1. Lewat Browser Secara Lokal
Karena file menggunakan ES Modules (`importmap`), jalankan melalui server lokal agar tidak terkendala kebijakan browser (serta pastikan terhubung internet untuk memuat Three.js dari CDN):

```bash
git clone (https://farz5432.github.io/visualisasi-3D-integral-lipat-3/)
cd simulasi-integral-lipat-tiga
python3 -m http.server 8000
```

Kemudian buka `http://localhost:8000/simulasi_integral_lipat_tiga.html` di browser. *(Anda juga dapat memakai ekstensi Live Server di VS Code.)*

### 2. Publikasi dengan GitHub Pages
1. Buka tab **Settings → Pages** pada repositori GitHub Anda.
2. Pilih sumber branch `main` dan folder `/ (root)`.
3. Ubah nama file menjadi `index.html` (atau akses langsung melalui `/simulasi_integral_lipat_tiga.html`).

---

## Struktur Proyek

```text
.
├── simulasi_integral_lipat_tiga.html   # Aplikasi simulasi mandiri (HTML, CSS, JS, Three.js)
├── docs/
│   └── screenshot-utama.png            # Tangkapan layar / GIF demo (opsional)
├── LICENSE                             # Lisensi proyek (mis. MIT)
└── README.md                           # Dokumentasi proyek
```

---

## Catatan Penggunaan & Keterbatasan

- Mode **Koordinat Tabung & Bola** menggunakan pendekatan ringan yang difokuskan pada visualisasi grid, rumus preset terkait, dan perbandingan elemen volume $dV$.
- Pada mode **Fungsi Kustom**, batas analitis penuh berlaku untuk proyeksi bidang $xy$ (`dz dy dx` & `dz dx dy`), sedangkan proyeksi ke bidang $xz$/$yz$ divisualisasikan secara numerik.

---

## Lisensi

Dirilis di bawah lisensi [MIT License](LICENSE).
