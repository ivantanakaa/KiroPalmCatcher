# Kiro Palm Catch Game 🎮🖐️

**Palm Catch Game** adalah game interaktif berbasis web yang menggunakan **kamera** dan **hand tracking** untuk menangkap objek yang jatuh. Pemain menggunakan tangan mereka di depan kamera untuk "menangkap" gambar yang muncul, dan setiap tangkapan akan menambah skor. Game ini memanfaatkan **MediaPipe Hand Landmarker** untuk mendeteksi posisi telapak tangan secara real-time.

---

## Demo

> Gunakan browser modern (Chrome / Edge) dengan akses kamera.  
> Pastikan mengizinkan kamera agar game berjalan.

---

## Fitur

- Deteksi **telapak tangan secara real-time** menggunakan MediaPipe.
- Objek yang muncul secara acak dengan gambar dan suara.
- **Skor real-time** ditampilkan di layar.
- Efek visual: lingkaran merah menunjukkan posisi telapak tangan dan titik-titik tulang tangan.
- Mendukung **video mirrored** agar gerakan tangan sesuai dengan tampilan di layar.

---

## Struktur Proyek
## Cara Menjalankan

1. Clone repository ini atau unduh sebagai ZIP.
2. Buka file `index.html` di browser modern yang mendukung ES Modules.
3. Izinkan akses kamera saat diminta.
4. Gerakkan tangan Anda di depan kamera untuk menangkap objek.

---

## Teknologi yang Digunakan

- **HTML, CSS, JavaScript** – Front-end game.
- **MediaPipe Tasks Vision** – Hand Landmarker untuk deteksi tangan.
- **Canvas API** – Rendering objek dan efek visual.
- **Web Audio API** – Memutar suara ketika objek ditangkap.

---

## Cara Kerja

1. Kamera menangkap video real-time.
2. MediaPipe mendeteksi posisi telapak tangan.
3. Objek muncul secara acak dari atas layar.
4. Jika objek berada dalam radius telapak tangan, skor bertambah dan suara diputar.
5. Objek yang tidak tertangkap akan hilang di bawah layar.

---

## Kontribusi

Proyek ini bersifat open-source. Anda dapat:

- Menambahkan lebih banyak **gambar** dan **suara**.
- Menyesuaikan **ukuran dan kecepatan objek**.
- Meningkatkan UI atau menambahkan fitur baru.

---

## Lisensi

MIT License © 2026
