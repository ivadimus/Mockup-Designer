# Mockup Builder

Build app and game mockups on your phone, link screens into a flow, play it, and export to Figma.

**Open it:** https://ivadimus.github.io/mockup-designer/
On iPhone, open it in Safari and tap Share → Add to Home Screen to run it full screen and offline.

## What it does
- Portrait (390×844) or landscape (844×390) canvas
- Shape library: rectangles, circles, pills and organic shapes (scallop, clover, drop, blob, squircle, sparkle), plus buttons, cards, search, tab bar, progress, status bar
- Tap to select, drag to move, handles to resize, snapping guides, pinch zoom, undo/redo
- Screens linked by tap targets, with a Play mode to try the flow
- Built-in assistant with offline quick commands in English or Russian ("move right 20", "bigger 30%", "color red", "center", "add 3 buttons at bottom"). Type `help` in the assistant for the full list. When opened inside claude.ai, Claude AI is available as a second mode.
- Export: copy or download SVG of a screen or the whole flow (paste into Figma with Cmd/Ctrl+V), or download the project as JSON

## Files
Everything is static: `index.html` (the whole app), `manifest.webmanifest`, `sw.js` (offline cache), `icons/`.
Projects are stored in the browser's local storage on each device.
