# Design: Two-Player Mode

## 1. Architecture Overview

Two-player mode diimplementasikan dengan memperluas sistem deteksi tangan dari 1 menjadi 2 tangan, menambahkan state management untuk dua player, dan mengimplementasikan win condition logic. Semua perubahan dilakukan dalam single-file application (`index.html`).

## 2. Component Design

### 2.1 State Management

**Player State Variables:**
```javascript
let score1 = 0;           // Player 1 score
let score2 = 0;           // Player 2 score
let palm1X = null;        // Player 1 palm X position
let palm1Y = null;        // Player 1 palm Y position
let palm2X = null;        // Player 2 palm X position
let palm2Y = null;        // Player 2 palm Y position
let gameActive = true;    // Game state flag
const winScore = 15;      // Win condition threshold
```

**Rationale:** Memisahkan state untuk setiap player memungkinkan tracking independen dan collision detection terpisah.

### 2.2 UI Components

**Score Display Structure:**
```html
<div id="score">
  <div class="player-score">
    <div class="player-label">Player 1 (Kiri)</div>
    <div id="score1">0</div>
  </div>
  <div class="player-score">
    <div class="player-label">Player 2 (Kanan)</div>
    <div id="score2">0</div>
  </div>
</div>
```

**Game Over Overlay:**
```html
<div id="gameOver"></div>
```

**CSS Styling:**
- Flexbox layout untuk score display dengan gap 30px
- Game over overlay dengan position absolute, centered
- Display none by default, shown on game end

### 2.3 Hand Detection Logic

**MediaPipe Configuration:**
```javascript
numHands: 2  // Changed from 1 to 2
```

**Hand Assignment Algorithm:**
```
For each detected hand:
  Calculate average X position of all landmarks
  If avgX < 0.5 (after mirror):
    Assign to Player 1 (left hand)
  Else:
    Assign to Player 2 (right hand)
```

**Rationale:** Menggunakan posisi X rata-rata untuk membedakan tangan kiri dan kanan. Setelah video mirroring, tangan kiri berada di sisi kiri layar (x < 0.5).

### 2.4 Collision Detection

**Algorithm:**
```
For each falling object:
  1. Check collision with Player 1 palm
     - Calculate distance: d1 = hypot(obj.x - palm1X, obj.y - palm1Y)
     - If d1 < (obj.size/2 + palmRadius):
       - Increment score1
       - Play sound
       - Remove object
       - Check win condition for Player 1
       - Return (prevent double scoring)
  
  2. Check collision with Player 2 palm
     - Calculate distance: d2 = hypot(obj.x - palm2X, obj.y - palm2Y)
     - If d2 < (obj.size/2 + palmRadius):
       - Increment score2
       - Play sound
       - Remove object
       - Check win condition for Player 2
       - Return
  
  3. Remove object if out of bounds (y > canvas.height + 50)
```

**Rationale:** Sequential checking dengan early return memastikan hanya satu player yang mendapat point per objek.

### 2.5 Visual Differentiation

**Player 1 (Red):**
- Palm indicator: `strokeStyle = "red"`
- Hand skeleton: `fillStyle = "red"`

**Player 2 (Blue):**
- Palm indicator: `strokeStyle = "blue"`
- Hand skeleton: `fillStyle = "blue"`

**Rationale:** Warna kontras (merah vs biru) memudahkan pemain membedakan tangan mereka.

### 2.6 Game Flow Control

**Win Condition Check:**
```javascript
function endGame(winner) {
  gameActive = false;
  gameOverText.innerText = `Player ${winner} Menang!\nScore: ${winner === 1 ? score1 : score2}`;
  gameOverText.style.display = "block";
}
```

**Game Loop Guards:**
```javascript
// In draw():
if(!gameActive) return;

// In spawn interval:
if(!gameActive) return;
```

**Rationale:** Flag `gameActive` menghentikan semua game logic ketika game berakhir.

## 3. Data Flow

```
Camera Feed
    ↓
MediaPipe Hand Landmarker (numHands: 2)
    ↓
Hand Detection Results
    ↓
Hand Assignment (left/right based on X position)
    ↓
Palm Position Calculation (palm1X/Y, palm2X/Y)
    ↓
Collision Detection (sequential per player)
    ↓
Score Update + Win Check
    ↓
UI Update / Game End
```

## 4. Algorithm Details

### 4.1 Palm Position Calculation

```javascript
const palmIdx = [0, 5, 9, 13];  // Wrist, thumb base, index base, pinky base
palmX = average((1 - landmark[i].x) * canvas.width) for i in palmIdx
palmY = average(landmark[i].y * canvas.height) for i in palmIdx
```

**Rationale:** Menggunakan 4 landmark key untuk stabilitas tracking. Mirror transform (1 - x) untuk match video display.

### 4.2 Hand Skeleton Rendering

```javascript
For each landmark in hand:
  Draw circle at ((1-landmark.x) * width, landmark.y * height)
  Radius: 4px
  Color: red (Player 1) or blue (Player 2)
```

## 5. Edge Cases

### 5.1 Single Hand Detected
- Hanya player dengan tangan terdeteksi yang dapat menangkap objek
- Player lain memiliki palm position = null

### 5.2 No Hands Detected
- Both palm positions set to null
- Objects continue falling but cannot be caught

### 5.3 Simultaneous Win
- Tidak mungkin karena collision detection sequential dengan early return
- Player yang dicek pertama (Player 1) akan menang jika keduanya mencapai 15 di frame yang sama

### 5.4 Hand Position Ambiguity
- Jika kedua tangan berada di sisi yang sama, assignment berdasarkan avgX tetap konsisten
- MediaPipe mengembalikan hands dalam order yang konsisten per frame

## 6. Performance Considerations

### 6.1 Detection Loop
- Tetap menggunakan `requestAnimationFrame` untuk smooth 60fps
- MediaPipe `detectForVideo` optimized untuk real-time processing

### 6.2 Rendering
- Canvas cleared setiap frame dengan `clearRect`
- Hand skeleton rendering: 21 landmarks × 2 hands = 42 circles per frame
- Minimal performance impact

### 6.3 Collision Detection
- O(n) complexity where n = number of falling objects
- Early return prevents unnecessary checks
- Typical n < 20 objects on screen

## 7. Testing Strategy

**Manual Testing Checklist:**
- [ ] Dua tangan terdeteksi dengan warna berbeda
- [ ] Score bertambah untuk player yang benar saat menangkap objek
- [ ] Game berhenti saat salah satu player mencapai 15
- [ ] Pesan kemenangan menampilkan player dan score yang benar
- [ ] Tidak ada double scoring pada satu objek
- [ ] Visual indicators (lingkaran dan skeleton) muncul dengan benar
- [ ] Sound effect diputar saat objek tertangkap

## 8. Correctness Properties

### 8.1 Score Integrity
**Property:** Score hanya bertambah ketika collision terdeteksi dengan benar.

**Validates:** Requirements 2.2, 2.5

**Test Strategy:** Verify collision detection radius calculation dan ensure object removal setelah catch.

### 8.2 Win Condition Accuracy
**Property:** Game berakhir jika dan hanya jika salah satu player mencapai score >= 15.

**Validates:** Requirements 2.4

**Test Strategy:** Monitor gameActive flag dan verify endGame() dipanggil pada score threshold.

### 8.3 Player Assignment Consistency
**Property:** Tangan yang sama selalu di-assign ke player yang sama selama game session.

**Validates:** Requirements 2.1

**Test Strategy:** Verify hand assignment logic berdasarkan avgX position tetap konsisten.

### 8.4 Exclusive Object Capture
**Property:** Setiap objek hanya dapat ditangkap oleh maksimal satu player.

**Validates:** Requirements 2.5

**Test Strategy:** Verify early return dalam collision detection dan object removal setelah catch.

## 9. Implementation Notes

- Semua perubahan dilakukan dalam `index.html`
- Tidak ada file baru yang dibuat
- Tech stack tetap: HTML/CSS/JS + MediaPipe
- Backward compatible: Jika hanya 1 tangan terdeteksi, game tetap playable
- No external dependencies added

## 10. Future Enhancements (Out of Scope)

- Restart button untuk mulai game baru
- Configurable win score
- Best of 3 rounds
- Power-ups atau special objects
- Different difficulty levels
- Sound effects berbeda per player
