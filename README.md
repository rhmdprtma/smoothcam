# 📸 SmoothCam by Tama-ID

> Kamera web super smooth 60fps, dengan Gesture Reaction, Cinematic Filter, dan Zoom Halus — dengan gaya **Ungu Kehitaman + Biru**.

![SmoothCam](icon.jpg)

**Live Demo:** https://rhmdprtma.github.io/smoothcam/

**Dibuat oleh:** [Tama-ID](https://github.com/rhmdprtma)

---

## ✨ Fitur Utama

### 🎥 Kamera Smooth 60fps
- Resolusi HD 1080p, request 60fps
- Transisi filter halus 0.6 detik, gak patah-patah
- Zoom smooth pake teknik Lerp, gak loncat

### 🔍 Zoom Halus
- `0,6x` - Ultra Wide
- `1x` - Normal
- `2x` - Zoom
- `3x` - Zoom Jauh
- `5x` - Super Zoom

### 🎨 Photographic Styles (Persis iPhone)
- **Standar** - Natural
- **Vivid** - Warna ngejreng
- **Hangat** - Tone hangat
- **Dramatis** - Kontras tinggi
- **Dramatis Dingin** - Dingin kebiruan
- **Dramatis Hangat** - Hangat kecoklatan

### ✋ Gesture Reaction (Tanpa Pencet Tombol!)
Cukup kasih gesture ke kamera, efek langsung muncul:

| Gesture | Efek |
| :--- | :--- |
| 👍👍 2 Jempol Atas | 🎆 Kembang Api |
| 👎👎 2 Jempol Bawah | 🌧️ Hujan + Awan |
| ✌️✌️ 2 Peace | 🎉 Confetti |
| 🤘🤘 2 Rock | 🔦 Laser Ungu Biru |
| 🫰 Love / Heart | 💜 Hati Ungu Melayang |
| 🖕 Jari Tengah | 😡 Emoji Marah |

### 🎬 Cinematic Mode
- **Exposure** - Atur terang gelap `-2 EV` sampe `+2 EV`
- **Depth** - Atur blur `f/1.0` sampe `f/10`
- **AI Smooth** - Penghalus wajah

### 🛠️ Tools Lengkap
- FLASH
- EIS / Stabilizer
- ASPECT - 3:4
- QUALITY - 4K
- EXPOSURE
- GRID
- TIMER
- LEVEL
- GLASS

### 📱 Mode Kamera
- **VIDEO** - Mode video
- **PHOTO** - Mode foto + Live Photo
- **PORTRAIT** - Mode portrait

---

## 🚀 Cara Pakai

### 1. Buka di HP (Paling Gampang)
1. Buka link ini di browser HP lu: https://rhmdprtma.github.io/smoothcam/
2. Pencet **TAP UNTUK MULAI**
3. Izinkan akses kamera
4. Udah, langsung bisa foto + gesture!

### 2. Install Jadi APK (PWA)
**Di Android (Chrome):**
1. Buka link di atas
2. Pencet titik 3 > **Install app** / **Add to Home screen**
3. Icon **SmoothCam** bakal muncul di home screen lu

**Di iPhone (Safari):**
1. Buka link di atas
2. Pencet tombol **Share** > **Add to Home Screen**
3. Icon **SmoothCam** bakal muncul, bisa dibuka full screen tanpa address bar

### 3. Jalanin di Laptop (Local)
```bash
# Clone repo
git clone https://github.com/rhmdprtma/smoothcam.git
cd smoothcam

# Jalanin pake server lokal (kamera butuh https / localhost)
npx serve .
# atau
python -m http.server 8000
```
Terus buka http://localhost:8000

⚠️ Kamera gak bakal jalan kalo lu buka file-nya langsung dobel klik (file://). Harus lewat https atau localhost.



### 📁 Struktur File
smoothcam/
├── index.html Kode utama aplikasi - HTML + CSS + JS
├── manifest.json Manifest PWA - biar bisa di-install jadi APK
├── icon.jpg Icon SmoothCam - Ungu Kehitaman + Biru
└── README.md File ini

*🎨 Desain*

 •  Warna Utama: Ungu Kehitaman #08000f
 
 •  Aksen 1: Ungu #a855f7
 
 •  Aksen 2: Biru #6366f1
 
 •  Font: Inter (kayak iPhone)
 
 •  Icon: Kamera + Tulisan SmoothCam, glow ungu biru



*🛠️ Teknologi Yang Dipake*

 •  HTML5 + CSS3 + JavaScript - Tanpa framework, ringan

 •  MediaPipe Hands - Buat deteksi gesture tangan real-time
 
 •  Canvas 2D + requestAnimationFrame - Buat animasi efek 60fps
 
 •  PWA Manifest - Biar bisa di-install kayak APK
 
 •  GitHub Pages - Buat hosting gratis

*🔮 Rencana Update Selanjutnya*

 •  [ ] Download foto langsung ke galeri

 •  [ ] Rekam video + simpan .mp4
 
 •  [ ] Ganti kamera depan / belakang beneran
 
 •  [ ] Portrait blur beneran pake AI
 
 •  [ ] Beauty filter
 
 •  [ ] Timer 3 detik
 
 •  [ ] Build APK .apk beneran pake PWABuilder



*👨‍💻 Tentang Pembuat*

SmoothCam by Tama-ID

 •  GitHub: @rhmdprtma
 •  Project: SmoothCam
 •  Tahun: 2026

Dibuat untuk kalian yang suka foto-foto smooth tanpa ribet.



*📄 Lisensi*

Free buat dipake, diedit, dan dibagikan. Kalo lu pake, jangan lupa kasih kredit SmoothCam by Tama-ID ya bung! 🙏



⭐ Kalo Suka, Kasih Star Ya Bung!
