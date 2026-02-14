---
inclusion: always
---

# Technology Stack

## Core Technologies

- **HTML5** - Structure and markup
- **CSS3** - Styling with modern features (flexbox, transforms, animations)
- **JavaScript (ES Modules)** - Game logic and interactivity
- **Canvas API** - Rendering game objects and visual effects
- **Web Audio API** - Sound playback for game events

## External Libraries

- **MediaPipe Tasks Vision** (v0.10.3) - Hand Landmarker for real-time hand detection
  - CDN: `https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.3`
  - Model: Hand Landmarker (float16)

## Build System

This is a **zero-build** project - no compilation or bundling required.

## Running the Project

1. Open `index.html` directly in a modern browser
2. Allow camera access when prompted
3. No server required (can run from file:// protocol, though https:// recommended for camera access)

## Browser Requirements

- ES Module support
- getUserMedia API (camera access)
- Canvas 2D context
- Web Audio API
- Recommended: Chrome or Edge (latest versions)

## Development Notes

- Uses ES6+ features (async/await, arrow functions, template literals)
- All dependencies loaded via CDN (no npm/package.json)
- Assets loaded dynamically at runtime
