# Requirements: Two-Player Mode

## 1. Overview

Mengubah Palm Catch Game dari single-player menjadi two-player competitive mode dimana dua pemain dapat bermain secara bersamaan menggunakan tangan kiri dan kanan mereka, dengan game berakhir ketika salah satu pemain mencapai score 15.

## 2. User Stories

### 2.1 Dual Hand Detection
Sebagai pemain, saya ingin game dapat mendeteksi dua tangan secara bersamaan (tangan kiri dan kanan) sehingga dua orang dapat bermain bersama.

**Acceptance Criteria:**
- MediaPipe Hand Landmarker dikonfigurasi untuk mendeteksi 2 tangan (`numHands: 2`)
- Tangan kiri diidentifikasi sebagai Player 1 (posisi x < 0.5 setelah mirror)
- Tangan kanan diidentifikasi sebagai Player 2 (posisi x >= 0.5 setelah mirror)
- Setiap tangan memiliki palm position tracking terpisah (palm1X/Y dan palm2X/Y)

### 2.2 Separate Score Tracking
Sebagai pemain, saya ingin melihat score terpisah untuk Player 1 dan Player 2 sehingga saya tahu siapa yang unggul.

**Acceptance Criteria:**
- UI menampilkan dua score terpisah dengan label "Player 1 (Kiri)" dan "Player 2 (Kanan)"
- Score Player 1 bertambah ketika objek tertangkap oleh tangan kiri
- Score Player 2 bertambah ketika objek tertangkap oleh tangan kanan
- Score ditampilkan secara real-time saat bertambah

### 2.3 Visual Differentiation
Sebagai pemain, saya ingin dapat membedakan visual antara Player 1 dan Player 2 sehingga saya tahu tangan mana yang saya kontrol.

**Acceptance Criteria:**
- Player 1 memiliki palm indicator berwarna merah
- Player 2 memiliki palm indicator berwarna biru
- Hand skeleton Player 1 ditampilkan dengan titik-titik merah
- Hand skeleton Player 2 ditampilkan dengan titik-titik biru

### 2.4 Win Condition
Sebagai pemain, saya ingin game berhenti ketika salah satu pemain mencapai score 15 dan menampilkan pemenang.

**Acceptance Criteria:**
- Game berhenti ketika Player 1 atau Player 2 mencapai score 15
- Pesan "Player X Menang!" ditampilkan di tengah layar
- Score akhir pemenang ditampilkan dalam pesan kemenangan
- Objek berhenti spawn setelah game berakhir
- Draw loop berhenti setelah game berakhir

### 2.5 Independent Collision Detection
Sebagai pemain, saya ingin setiap pemain dapat menangkap objek secara independen tanpa konflik.

**Acceptance Criteria:**
- Collision detection dilakukan terpisah untuk Player 1 dan Player 2
- Objek yang tertangkap oleh salah satu player langsung dihapus
- Hanya satu player yang mendapat point per objek (first come first served)
- Sound effect diputar ketika salah satu player menangkap objek

## 3. Technical Constraints

- Tech stack tidak berubah (HTML/CSS/JS dengan MediaPipe)
- Tetap menggunakan single-file application pattern
- Tidak ada unit test yang dibuat
- Menggunakan MediaPipe Tasks Vision v0.10.3
- Game container tetap 800x600px

## 4. Non-Functional Requirements

### 4.1 Performance
- Hand detection tetap berjalan smooth dengan 2 tangan
- Frame rate tidak menurun signifikan dibanding single-player mode

### 4.2 Usability
- Label player jelas dan mudah dipahami (Kiri/Kanan)
- Warna indicator kontras dan mudah dibedakan (merah vs biru)
- Game over message jelas dan informatif

## 5. Out of Scope

- Restart game functionality
- Pause/resume functionality
- Difficulty levels
- Leaderboard atau score history
- Customizable win score
- Sound effects yang berbeda per player
