# Centre Setup & Radius Controls (`proj/TS5968`)

## How Choosing or Editing Location Updates the Map
- **Text Location Editing (`#locationInput` + `#updateBtn`):** Typing or editing a location name updates `state.name`, resolves known zone coordinates (`North`, `Central`, `East`, `South`), moves `#centrePin` and `#coverageCircle` to `(x, y)` on the SVG map, and updates `#mapLabel` and `#statusBanner`.
- **Quick Zone Presets (`.preset-btn`):** Tapping any preset highlights the active zone, updates the text input, and shifts the centre marker and 8–10 km coverage circle on the map.
- **Direct Map Tap / Drag (`#simMap`):** Tapping or dragging anywhere on the `SIMULATED SCHEMATIC MAP` computes `(x, y)` via Pointer Events (`pointerdown` / `pointermove`), updates `#locationInput`, and redraws the centre pin and boundary circle live.

## Phone Usability & Mobile Controls
- **Responsive Portrait Layout:** Single-column `max-width: 480px` container fits phone viewports with zero horizontal scrolling.
- **44px Touch Targets:** Inputs, buttons, preset grid buttons, and the 8–10 km range slider use `min-height: 42px–44px` for thumb-friendly tapping.
- **Mobile Keyboard & Touch Safety:** Uses `font-size: 16px` on inputs to prevent mobile browser auto-zoom and `touch-action: none` on the map SVG so finger drags move the pin smoothly without scrolling the page.
