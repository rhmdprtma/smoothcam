<div align="center">

<img src="icon.jpg" width="120" alt="SmoothCam" style="border-radius:28px">

# SmoothCam

**Kamera web yang jernih, halus, dan elegan.**
Ungu kehitaman, sentuhan biru, dan efek gesture tangan.

*by Tama-ID*

![HTML5](https://img.shields.io/badge/HTML5-a855f7?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-6366f1?style=for-the-badge&logo=javascript&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Ready-7c3aed?style=for-the-badge)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-4f46e5?style=for-the-badge)

</div>

---

## ✦ Tentang

SmoothCam adalah aplikasi kamera berbasis web dalam satu file HTML. Tanpa instalasi, tanpa build. Buka di browser, tambahkan ke layar utama, dan pakai seperti aplikasi biasa.

Tujuannya sederhana: memaksimalkan apa yang bisa diberikan kamera perangkatmu, dengan tampilan yang bersih dan gerakan yang halus.

## ✦ Fitur

**Kamera**
- Resolusi hingga 4K dan 60 fps (sesuai kemampuan perangkat)
- Kamera depan dan belakang
- Fokus, exposure, dan white balance otomatis kontinu
- Zoom 0,6x sampai 5x dengan transisi halus
- Flash (torch) pada perangkat yang mendukung

**Foto dan Video**
- Foto resolusi penuh, JPEG kualitas 95%
- Rekam video dengan audio
- Rasio 3:4, 9:16, dan 1:1
- Timer 3 dan 10 detik
- Galeri bawaan: lihat, putar, simpan, dan hapus

**Gaya Foto**

| Gaya | Karakter |
|---|---|
| Standar | Natural, sedikit lebih hidup |
| Vivid | Warna pekat dan kontras tinggi |
| Hangat | Nuansa keemasan |
| Dramatis | Kontras kuat |
| Dramatis Dingin | Kontras kuat, nuansa biru |
| Dramatis Hangat | Kontras kuat, nuansa jingga |
| Hitam Putih | Monokrom bersih |

**Alat Bantu**
- Slider exposure dan ketajaman
- Grid komposisi dan indikator level
- Mode glass yang bisa dimatikan agar lebih ringan

**Efek Gesture** (MediaPipe Hands)

| Gesture | Efek |
|---|---|
| 👍👍 Dua jempol naik | Kembang api |
| 👎👎 Dua jempol turun | Hujan |
| ✌️✌️ Dua peace | Confetti |
| 🤘🤘 Dua rock | Laser |
| 👍☝️ Jempol dan telunjuk | Hati ungu |

Ketuk layar dua kali untuk mencoba efek acak.

## ✦ Cara Pakai

1. Buka tautan GitHub Pages repo ini di browser (wajib **https**).
2. Ketuk **TAP UNTUK MULAI** dan izinkan kamera serta mikrofon.
3. Tambahkan ke layar utama:
   - **iPhone (Safari):** Share → Add to Home Screen
   - **Android (Chrome):** Menu ⋮ → Install app

### Jalankan lokal

```bash
git clone https://github.com/USERNAME/smoothcam.git
cd smoothcam
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## ✦ Struktur

```
smoothcam/
├── index.html       Aplikasi lengkap (HTML, CSS, JS)
├── manifest.json    Konfigurasi PWA
├── icon.jpg         Ikon aplikasi
└── README.md
```

## ✦ Kompatibilitas

| Fitur | Chrome Android | Safari iOS | Desktop |
|---|:---:|:---:|:---:|
| Kamera, foto, video | ✓ | ✓ | ✓ |
| Zoom hardware | ✓ | digital | tergantung kamera |
| Flash (torch) | ✓ | ✗ | ✗ |
| Filter tersimpan di hasil | ✓ | ✗ | ✓ |
| Efek gesture | ✓ | ✓ | ✓ |

> Kualitas gambar akhir tetap ditentukan oleh sensor dan lensa perangkat. SmoothCam memaksimalkan pengaturannya, bukan menggantikan hardware.

## ✦ Rencana

- [ ] Rendering filter lewat WebGL (hasil simpanan sama dengan tampilan, termasuk di iPhone)
- [ ] Mode Portrait dengan blur latar
- [ ] Simpan langsung ke Foto lewat menu Share

## ✦ Catatan Teknis

- Berjalan sepenuhnya di browser. Foto dan video disimpan di perangkat (IndexedDB), tidak dikirim ke server mana pun.
- Pendeteksian gesture memakai [MediaPipe Hands](https://github.com/google-ai-edge/mediapipe) yang dimuat dari CDN.

---

<div align="center">

Dibuat dengan ♥ oleh **Tama-ID**

</div>
