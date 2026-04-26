# Vue Image Gallery

A reusable image component built in Vue 3 that handles loading states with shimmer skeletons and smooth fade-in transitions.

---

## Setup

```bash
cd vue-image-app
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## What this project demonstrates

### Props
The `AppImage` component is written once and used three times in `App.vue`, each time receiving different data via props — a different image URL, label, caption, and height. Props are how Vue components accept data from the outside, the same way a function accepts arguments.

### Loading states
Images don't arrive instantly. While a photo is fetching, the component shows an animated shimmer skeleton in its place. Once the image loads, it fades in smoothly using a CSS opacity transition. If the image fails to load, an error state is shown instead.

### Reusable components
Because `AppImage` is driven entirely by props, it can display any image in any layout without changing its internal code.

---

## Project structure

```
vue-image-app/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.js              # App entry point
    ├── App.vue              # Root — uses AppImage three times
    └── components/
        └── AppImage.vue     # The reusable image component
```

---

## AppImage props

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `src` | String | Yes | — | The image URL |
| `alt` | String | No | `'Image'` | Alt text for accessibility |
| `label` | String | No | `''` | Location or category label |
| `caption` | String | No | `''` | Descriptive text shown on hover |
| `height` | String | No | `'280px'` | Fixed height of the image |
| `borderRadius` | String | No | `'12px'` | Corner rounding |

---

## Loading state behaviour

| State | What the user sees |
|---|---|
| Loading | Animated shimmer (dark gradient sweeping left to right) |
| Loaded | Image fades in over 0.7 seconds; hover reveals the caption |
| Error | Icon and "Couldn't load" message |

A small status indicator below each image updates in real time: **Loading…** → **✓ Loaded** or **Failed**.

---

## Stack

| Tool | Purpose |
|---|---|
| Vue 3 | Component framework |
| Vite 5 | Build tool and dev server |
| Google Fonts | Fraunces (display) + DM Sans (body) |