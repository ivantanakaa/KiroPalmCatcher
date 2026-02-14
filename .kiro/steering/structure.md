---
inclusion: always
---

# Project Structure

## Directory Layout

```
/
├── index.html          # Main game file (single-file application)
├── README.md           # Project documentation (Indonesian)
├── .gitignore          # Git ignore rules
└── assets/             # Game assets
    ├── gambar/         # Image assets for falling objects
    │   ├── 1.png
    │   └── 2.png
    └── sound/          # Audio files for catch events
        ├── 1.mp3
        ├── 2.mp3
        └── 3.mp3
```

## Architecture Pattern

**Single-file application** - All HTML, CSS, and JavaScript contained in `index.html`.

### Code Organization (within index.html)

1. **HTML Structure** - Minimal markup with game container
2. **CSS Styles** - Embedded `<style>` block with game styling
3. **JavaScript Module** - ES module with sections:
   - Setup & Configuration
   - Asset Management (images, sounds)
   - Game Logic (object spawning, collision detection)
   - Camera Integration
   - MediaPipe Hand Detection
   - Rendering Loop
   - Detection Loop

## Asset Conventions

- **Images**: PNG format in `assets/gambar/`
- **Sounds**: MP3 format in `assets/sound/`
- Assets referenced by relative paths
- Images preloaded into cache array
- Sounds loaded on-demand via Audio API

## Styling Conventions

- Dark theme (`background: #111`)
- Cyan/teal accent color (`#00ffcc`)
- Absolute positioning for layered elements (video, canvas, UI)
- Mirrored video using `transform: scaleX(-1)`
- Fixed game container size: 800x600px

## Code Conventions

- camelCase for JavaScript variables
- Inline comments for major sections
- Async/await for asynchronous operations
- No external JavaScript files - all code in single module
