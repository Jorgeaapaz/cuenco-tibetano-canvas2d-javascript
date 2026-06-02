# Cuenco Tibetano Canvas2D JavaScript

A **Vanilla JavaScript HTML5 Canvas2D** interactive web app that renders a Tibetan singing bowl image and plays a chakra sound with a water-ripple animation on every user click.

---

## Features Implemented

### 1. Canvas Background Rendering
Draws a full-bleed PNG image onto a 400×300 `<canvas>` element on every animation frame, with a radial vignette overlay applied on top for depth.

### 2. Click-to-Strike Audio
Plays `chakra-5-bowl-39233.mp3` on every canvas click. If the sound is already playing, `currentTime` is reset to `0` before calling `.play()` so the bowl always strikes from the beginning regardless of playback state.

### 3. Pond Ripple Animation
Each click spawns a ripple object at the click coordinates. The animation loop expands 5 concentric rings outward at 1.6 px/frame, fading in opacity as they grow, simulating a stone dropped in water. Multiple ripples coexist independently.

### 4. Window Sizing
On load, `window.resizeTo()` targets a content area of 420×320 px (canvas + 10 px padding per side), compensating for browser chrome with `outerWidth − innerWidth`.

---

## Project Structure

```
cuencoTibetano/
├── index.html                          # Main entry point — canvas, styles, all JS logic
├── img/
│   └── cuenco_tibetano_florvida.png    # Background image drawn to canvas each frame
└── resources/
    └── chakra-5-bowl-39233.mp3         # Audio struck on every canvas click
```

---

## Design Patterns / Architecture

- **Animation Loop** — A single `requestAnimationFrame` loop owns all rendering: clears the canvas, redraws the background image, applies the vignette, then iterates the live ripple array to update positions and draw rings. No external libraries or build steps.
- **Event-Driven Interaction** — A `click` listener on the canvas element appends a new ripple object and restarts audio; the loop consumes and ages ripples independently, keeping input and rendering fully decoupled.
- **Particle-style State Array** — Ripples are plain objects `{ x, y, radius, alpha }` pushed into an array on click and spliced out when fully faded, a lightweight alternative to a class hierarchy.

---

## How It Works

On page load the background image is drawn once and the animation loop starts. Each click adds a ripple to a shared array and resets the audio to `currentTime = 0` before playing. Every frame the loop grows each ripple's radius and recalculates its alpha until it reaches zero, at which point the ripple is removed.

```javascript
// Add a new ripple on click, restart audio
canvas.addEventListener('click', (e) => {
  const rect = canvas.getBoundingClientRect();
  ripples.push({ x: e.clientX - rect.left, y: e.clientY - rect.top, radius: 0, alpha: 1 });
  audio.currentTime = 0;
  audio.play().catch(() => {});
});

// Each frame: grow and fade every ripple
function updateRipples() {
  for (let i = ripples.length - 1; i >= 0; i--) {
    ripples[i].radius += 1.6;
    ripples[i].alpha = Math.max(0, 1 - ripples[i].radius / MAX_RADIUS);
    if (ripples[i].alpha <= 0) ripples.splice(i, 1);
  }
}
```

---

## Getting Started

**Prerequisites**
- Any modern browser (Chrome 90+, Firefox 88+, Edge 90+)
- A local HTTP server to avoid CORS issues with local file assets

**Clone**
```bash
git clone https://github.com/Jorgeaapaz/cuenco-tibetano-canvas2d-javascript.git
cd cuenco-tibetano-canvas2d-javascript
```

**Run**
```bash
# Option A — Python (no install required on most systems)
python -m http.server 8080
# Then open http://localhost:8080

# Option B — Node.js npx
npx serve .
# Then open the printed local URL
```

> **Note:** Opening `index.html` directly via `file://` may block audio or image loading in some browsers due to CORS policy. Using a local server is recommended.

---

## Example Interaction

| Action | Result |
|--------|--------|
| Open the page | 420×320 window with the Tibetan bowl image and vignette |
| Click anywhere on canvas | Chakra sound plays from the beginning; ripple rings expand from click point |
| Click again while sound plays | Sound restarts immediately; a second independent ripple spawns |
| Click rapidly multiple times | Multiple ripple sets coexist and fade independently |
