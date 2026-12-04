# TypoPaint

An interactive web app that turns any uploaded image into a colorful letter painting. Move your cursor over the canvas to smoothly scramble the letters with layered physics, and watch them spring back into place.

## Features

- **Image to Letter Painting**: Upload any image or drag and drop it anywhere on the screen.
- **Layered Scramble Physics**:
  - **Layered Swirl**: Inner core scatters outward while the middle layer swirls and outer letters ripple.
  - **Ripple Wave**: Smooth radial wave distortion.
  - **Vortex**: Swirling vortex pull around the cursor.
- **Customizable Controls**:
  - **Density**: Adjust letter size and grid detail.
  - **Brightness**: Tune color vibrancy against the pure `#000000` background.
  - **Scramble Size**: Control the cursor interaction radius.
  - **Letters**: Choose between `A-Z Letters`, `ASCII (@#%*+=-.)`, or your own `Custom Text`.
  - **Neon Glow**: Toggle subtle neon glow on the letters.
- **Wave Burst & Export**: Trigger a full-canvas wave burst or save your painting as a PNG.

## Usage

Open `index.html` directly in any modern browser, or serve it locally:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.
