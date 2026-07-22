# 🎵 Gamelan AR - Web Augmented Reality untuk Pembelajaran Alat Musik Gamelan

![Gamelan](https://img.shields.io/badge/Gamelan-AR-blue)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green)
![Node](https://img.shields.io/badge/Node-20.x-success)

**Aplikasi Web Augmented Reality (WebAR) interaktif untuk mengenalkan alat musik gamelan kepada siswa Sekolah Dasar.**

## 📖 Daftar Isi
- [Fitur Utama](#fitur-utama)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Quick Start](#quick-start)
- [Instalasi](#instalasi)
- [Cara Penggunaan](#cara-penggunaan)
- [Deployment](#deployment)
- [Struktur Proyek](#struktur-proyek)
- [Dokumentasi](#dokumentasi)
- [Troubleshooting](#troubleshooting)
- [Kontribusi](#kontribusi)

## ✨ Fitur Utama

✅ **Marker-based AR Detection** - Deteksi gambar alat musik dari majalah/printout  
✅ **3D Model Interactive** - Model 3D berputar otomatis dengan lighting realistis  
✅ **Audio Real-time** - Putar suara asli setiap alat musik gamelan  
✅ **Informasi Edukatif** - Detail lengkap: cara bermain, fungsi, bahan, penggunaan  
✅ **Haptic Feedback** - Getaran saat marker terdeteksi  
✅ **Mobile-Optimized** - Responsive design untuk berbagai ukuran layar  
✅ **Offline Compatible** - Asset tersimpan lokal, minimal bandwidth  
✅ **Multi-Device** - Desktop, tablet, dan smartphone support  

## 🛠 Teknologi yang Digunakan

| Layer | Teknologi | Versi | Fungsi |
|-------|-----------|-------|--------|
| **Build Tool** | Vite | 8.1.1 | Fast bundling & development |
| **3D Graphics** | Three.js | 0.152.2 | WebGL 3D rendering |
| **AR Engine** | MindAR | 1.2.5 | Image-based marker detection |
| **Runtime** | Node.js | 20.x | Development environment |
| **Styling** | CSS3 | - | Responsive design |
| **Language** | JavaScript (ES6+) | - | Application logic |

## 🚀 Quick Start

```bash
# 1. Clone repository
git clone https://github.com/raffael25/website-AR-alat-musik.git
cd website-AR-alat-musik

# 2. Install dependencies
npm install

# 3. Jalankan development server
npm run dev

# 4. Buka di browser
# Desktop: http://localhost:5173/
# Mobile (WiFi lokal): http://[YOUR_IP]:5173/
```

Untuk akses publik, gunakan ngrok:
```bash
npm install -g ngrok
ngrok http 5173
```

## 📦 Instalasi Detail

### Requirement
- **Node.js**: v20.x atau lebih tinggi
- **npm**: 9.x atau lebih tinggi
- **Browser**: Chrome, Firefox, Safari, atau Edge (dengan WebGL support)
- **Mobile**: iOS 12+ atau Android dengan Chrome/Firefox

### Langkah Instalasi

1. **Clone Repository**
   ```bash
   git clone https://github.com/raffael25/website-AR-alat-musik.git
   cd website-AR-alat-musik
   ```

2. **Verify Node.js**
   ```bash
   node --version  # v20.x.x
   npm --version   # 9.x.x+
   ```

3. **Install Dependencies**
   ```bash
   npm install
   ```

4. **Verify Installation**
   ```bash
   npm list mind-ar three vite
   ```

## 🎮 Cara Penggunaan

### Mode Development

```bash
npm run dev
```

Server akan berjalan di `http://localhost:5173/` dengan auto-reload saat ada perubahan file.

### Alur Penggunaan Aplikasi

1. **Home Screen**
   - Klik **"🎬 Mulai Scan AR"** untuk mulai
   - Akses informasi via tombol: About, Guide, Learning, Developer

2. **AR Scanning**
   - Izinkan akses kamera
   - Arahkan camera ke gambar alat musik
   - Tunggu deteksi (~1-2 detik)

3. **Model Display**
   - Model 3D muncul di atas marker
   - Info panel menampilkan detail alat musik
   - Dengarkan audio suara instrumen

4. **Interaksi**
   - Tekan tombol **Audio** untuk putar suara
   - Klik **Detail** untuk informasi lengkap
   - Swipe atau scroll untuk baca detail info

5. **Kembali**
   - Tekan tombol **← Kembali** untuk exit AR
   - Atau arahkan camera away dari marker

### Alat Musik yang Tersedia

| No | Alat Musik | Deskripsi |
|-------|-----------|-----------|
| 1 | 🥁 **Kendang** | Alat musik ritmis pengatur tempo |
| 2 | 🎹 **Demung** | Pembawa melodi pokok (nada rendah) |
| 3 | 🎹 **Saron** | Pengisi melodi utama (nada sedang) |
| + | ... | *Dan alat musik gamelan lainnya* |

## 🌐 Deployment

### Option 1: GitHub Pages (Recommended - Free & Automatic)

1. **Setup Workflow**
   - File `.github/workflows/deploy-pages.yml` sudah ter-setup
   - Setiap push ke `master` akan auto-deploy

2. **Verify Deployment**
   - Settings → Pages → Check status
   - URL: `https://raffael25.github.io/website-AR-alat-musik/`

3. **Custom Domain** (opsional)
   - Settings → Pages → Custom domain
   - Update DNS records sesuai instruksi GitHub

### Option 2: Netlify

1. **Connect Repository**
   - Buka https://netlify.com
   - Login/Sign up
   - Click "New site from Git"
   - Select GitHub repository

2. **Configure Build**
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Click Deploy

3. **Auto-Deployment**
   - Setiap push otomatis build & deploy

### Option 3: Self-Hosted Server

1. **Build for Production**
   ```bash
   npm run build
   ```

2. **Deploy Folder `dist/`**
   - Upload ke web server
   - Configure untuk SPA routing (rewrite to index.html)

3. **HTTPS Required**
   - Camera API memerlukan HTTPS
   - Use Let's Encrypt untuk SSL gratis

### Build Optimization

```bash
npm run build  # Optimize & minimize code
npm run preview  # Test production build locally
```

## 📁 Struktur Proyek

```
gamelan-ar-main/
├── 📄 index.html              # HTML entry point
├── 📄 package.json            # Dependencies & scripts
├── 📄 README.md               # File ini
├── 📄 dokumentasi.txt         # Dokumentasi lengkap
├── 📄 struktur.txt            # Penjelasan struktur
│
├── 📁 public/                 # Static assets (tidak di-bundle)
│   └── assets/
│       ├── models/            # 3D models (.glb)
│       ├── audio/             # Audio files (.mp3)
│       ├── targets/           # AR marker database
│       │   └── targets.mind   # MindAR target file
│       └── foto_untuk_scan/   # Sample marker images
│
├── 📁 src/                    # Source code
│   ├── main.js                # Entry point
│   ├── App.js                 # Main app logic
│   ├── style.css              # Global styles
│   ├── ar/                    # AR modules
│   │   ├── ARManager.js       # Scene & camera management
│   │   ├── ModelManager.js    # 3D model loading
│   │   └── AudioManager.js    # Audio playback
│   ├── data/
│   │   └── MarkerData.js      # Marker metadata
│   └── ui/                    # UI components
│       ├── Home.js
│       ├── AROverlay.js
│       ├── InfoPanel.js
│       ├── Loading.js
│       └── Modal.js
│
├── 📁 dist/                   # Build output (production)
├── 📁 node_modules/           # Dependencies (auto-generated)
└── 📁 .github/
    └── workflows/
        └── deploy-pages.yml   # GitHub Actions CI/CD
```

Penjelasan lengkap: Lihat [struktur.txt](struktur.txt)

## 📚 Dokumentasi

### File Dokumentasi Tersedia

| File | Konten |
|------|--------|
| [dokumentasi.txt](dokumentasi.txt) | Dokumentasi lengkap (1500+ baris) |
| [struktur.txt](struktur.txt) | Penjelasan struktur file |
| [README.md](README.md) | File ini - Quick reference |

### Di dalam dokumentasi.txt:

✓ **Latar Belakang** - Konteks & motivasi proyek  
✓ **Tujuan Proyek** - Target edukatif, teknologi, sosial  
✓ **Alat & Bahan** - Hardware, software, konten  
✓ **Teknologi Lengkap** - Stack & arsitektur detail  
✓ **Panduan Penggunaan** - Step-by-step guide  
✓ **14 Masalah & Solusi** - Troubleshooting comprehensive  

Baca: `dokumentasi.txt`

## ✅ Troubleshooting

### Camera tidak terdeteksi
```
✗ Camera permission denied
  → Check browser settings: Settings > Privacy > Camera
  → Enable camera access untuk localhost
  → Restart browser

✗ Camera tidak available
  → Check perangkat punya camera
  → Test di browser lain
```

### Marker tidak terdeteksi
```
✗ Marker detection failed
  → Pastikan gambar marker jelas (bukan blur)
  → Coba dekat/jauh camera ke marker
  → Pastikan lighting cukup terang
  → Check apakah marker ada di targets.mind
  → Cek console (F12 > Console) untuk error
```

### Performance lambat
```
✗ FPS drop / stuttering
  → Close other apps untuk free memory
  → Reduce browser tabs
  → Disable auto-rotate di code jika perlu
  → Check Network tab untuk slow asset loading
  → Upgrade device atau browser version
```

### Audio tidak terdengar
```
✗ No sound output
  → Check device volume
  → Check browser audio permissions
  → Test audio di browser's developer tools
  → Check file exists: /assets/audio/[instrumen].mp3
```

Troubleshooting lengkap: Lihat [dokumentasi.txt](dokumentasi.txt) - Bagian 6

## 🤝 Kontribusi

Kami menerima kontribusi! Berikut cara:

1. **Fork Repository**
   ```bash
   # Klik Fork button di GitHub
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/nama-fitur
   ```

3. **Commit Changes**
   ```bash
   git commit -m "Add: Deskripsi fitur"
   ```

4. **Push to Branch**
   ```bash
   git push origin feature/nama-fitur
   ```

5. **Open Pull Request**
   - Jelaskan perubahan di PR description

### Fitur yang Bisa Dikembangkan

- ☐ Multi-language support (EN, ID, dll)
- ☐ User-generated markers
- ☐ Gamification (quiz, achievements)
- ☐ Cloud storage untuk marker
- ☐ PWA features
- ☐ Advanced analytics

## 📄 License

MIT License - Bebas digunakan untuk tujuan apapun (komersial/non-komersial)

## 👨‍💻 Pengembang

**Rafaela Nadianti**
- Program Studi: Informatika
- Institusi: [Sesuaikan sesuai institusi Anda]
- Project: Skripsi - Gamelan AR WebAR Application

## 📞 Support & Feedback

- 🐛 **Report Bug**: Buka issue di [GitHub Issues](https://github.com/raffael25/website-AR-alat-musik/issues)
- 💡 **Suggest Feature**: Diskusi di [GitHub Discussions](https://github.com/raffael25/website-AR-alat-musik/discussions)
- 📧 **Email**: [Masukkan email Anda]

## 🔗 Links Berguna

- 📖 [MindAR Documentation](https://hiukim.github.io/mind-ar-js-doc/)
- 📖 [Three.js Documentation](https://threejs.org/docs/)
- 📖 [Vite Documentation](https://vitejs.dev/)
- 🚀 [GitHub Pages](https://pages.github.com/)
- 🌐 [Netlify](https://netlify.com)

## 📊 Project Stats

```
Total Size:        ~50MB (dengan node_modules)
Build Size:        ~300KB (dist folder)
Load Time:         ~2-3 seconds
Supported Targets: 14 Gamelan Instruments
Browser Support:   85%+ of modern browsers
Mobile Ready:      Yes (iOS 12+, Android)
```

---

**Last Updated**: 2026-07-22  
**Version**: 1.0.0  
**Status**: ✅ Active & Maintained

⭐ Jika proyek ini bermanfaat, jangan lupa star di GitHub!
