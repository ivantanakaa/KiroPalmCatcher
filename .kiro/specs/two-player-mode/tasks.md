# Tasks: Two-Player Mode

## Status Legend
- [ ] Not started
- [x] Completed
- [-] In progress
- [~] Queued

---

## 1. State Management Setup
**Status:** [x]
**Description:** Update game state variables to support two players

**Details:**
- Add score1 and score2 variables
- Add palm1X, palm1Y, palm2X, palm2Y variables
- Add gameActive flag
- Add winScore constant (15)
- Update DOM element references (score1Text, score2Text, gameOverText)

**Validates:** Requirements 2.1, 2.2

---

## 2. UI Component Updates
**Status:** [x]
**Description:** Modify HTML and CSS for two-player display

**Details:**
- Update score div to display two player scores
- Add player labels "Player 1 (Kiri)" and "Player 2 (Kanan)"
- Add gameOver div for win message
- Update CSS for flexbox score layout
- Add CSS for game over overlay styling

**Validates:** Requirements 2.2, 2.4

---

## 3. MediaPipe Configuration
**Status:** [x]
**Description:** Configure hand detection for two hands

**Details:**
- Change numHands from 1 to 2 in HandLandmarker options
- Ensure model can detect both hands simultaneously

**Validates:** Requirements 2.1

---

## 4. Hand Assignment Logic
**Status:** [x]
**Description:** Implement logic to assign detected hands to Player 1 and Player 2

**Details:**
- Calculate average X position for each detected hand
- Assign hand with avgX < 0.5 to Player 1 (left)
- Assign hand with avgX >= 0.5 to Player 2 (right)
- Handle cases where only one hand is detected
- Handle cases where no hands are detected

**Validates:** Requirements 2.1

---

## 5. Palm Position Tracking
**Status:** [x]
**Description:** Calculate and track palm positions for both players

**Details:**
- Calculate palm1X/Y from Player 1 hand landmarks
- Calculate palm2X/Y from Player 2 hand landmarks
- Use landmarks [0, 5, 9, 13] for palm center
- Apply mirror transform (1 - x) for X coordinates
- Set palm positions to null when hand not detected

**Validates:** Requirements 2.1

---

## 6. Visual Differentiation
**Status:** [x]
**Description:** Render different colors for each player's hand indicators

**Details:**
- Draw red palm circle for Player 1
- Draw blue palm circle for Player 2
- Draw red skeleton points for Player 1
- Draw blue skeleton points for Player 2
- Maintain 60px palm radius for both players

**Validates:** Requirements 2.3

---

## 7. Collision Detection - Player 1
**Status:** [x]
**Description:** Implement collision detection for Player 1

**Details:**
- Check distance between falling object and palm1 position
- Use hypot formula: d1 = Math.hypot(obj.x - palm1X, obj.y - palm1Y)
- Detect collision if d1 < (obj.size/2 + palmRadius)
- Increment score1 on collision
- Update score1Text display
- Play sound effect
- Remove caught object from array
- Return early to prevent double scoring

**Validates:** Requirements 2.2, 2.5

---

## 8. Collision Detection - Player 2
**Status:** [x]
**Description:** Implement collision detection for Player 2

**Details:**
- Check distance between falling object and palm2 position
- Use hypot formula: d2 = Math.hypot(obj.x - palm2X, obj.y - palm2Y)
- Detect collision if d2 < (obj.size/2 + palmRadius)
- Increment score2 on collision
- Update score2Text display
- Play sound effect
- Remove caught object from array
- Return early after processing

**Validates:** Requirements 2.2, 2.5

---

## 9. Win Condition Logic
**Status:** [x]
**Description:** Implement game end when a player reaches win score

**Details:**
- Check if score1 >= winScore after Player 1 catches object
- Check if score2 >= winScore after Player 2 catches object
- Call endGame(1) or endGame(2) with winner number
- Implement endGame() function to set gameActive = false
- Display win message with player number and final score
- Show gameOver overlay

**Validates:** Requirements 2.4

---

## 10. Game Flow Control
**Status:** [x]
**Description:** Stop game loops when game ends

**Details:**
- Add gameActive check in draw() function (return if false)
- Add gameActive check in object spawn interval (return if false)
- Ensure detection loop continues (for visual feedback)
- Prevent new objects from spawning after game end
- Stop rendering loop after game end

**Validates:** Requirements 2.4

---

## 11. Manual Testing
**Status:** [x]
**Description:** Verify all functionality works correctly

**Details:**
- Test with two hands detected simultaneously
- Verify correct score increment for each player
- Test win condition at score 15
- Verify win message displays correctly
- Test with only one hand detected
- Test with no hands detected
- Verify no double scoring occurs
- Check visual indicators (colors, circles, skeleton)
- Verify sound effects play on catch

**Validates:** All requirements

---

## Summary

**Total Tasks:** 11
**Completed:** 11
**In Progress:** 0
**Not Started:** 0

**Implementation Status:** ✅ Complete

All tasks have been implemented successfully. The two-player mode is fully functional with:
- Dual hand detection and tracking
- Separate score tracking for both players
- Visual differentiation (red vs blue)
- Win condition at score 15
- Independent collision detection
- Game flow control
