<p align="center">
  <img src=".github/readme-logo.svg" alt="Marvella Finance Corporation" width="480">
</p>

<p align="center">
  <strong>Coming soon page for Marvella Finance Corporation</strong><br>
  <sub>Static · zero dependencies · one HTML file</sub>
</p>

---

## Overview

A calm, corporate holding page with subtle motion. Payment "rails" flow into a slowly turning wireframe globe. The text fades in, and a pulse marks *Launching soon*.

## Brand

| Token    | Hex       | Use                         |
| -------- | --------- | --------------------------- |
| Forest   | `#283313` | Logo, panel, primary        |
| Sage     | `#D5E6BC` | Rails, globe, favicon tile  |
| Ember    | `#DD7230` | Accents, moving packets     |
| Ink      | `#121211` | Body text                   |
| Paper    | `#F7F8F4` | Page background             |

**Typeface:** [Geist](https://vercel.com/font) and Geist Mono, loaded from Google Fonts.

## Files

```
index.html            Page, styles, and animation (inline)
logo.svg              Horizontal logo (outlined)
favicon.svg           Favicon for modern browsers
favicon-32.png        Favicon fallback for older browsers
apple-touch-icon.png  iOS home screen icon (180×180)
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy

Upload all files to the same folder on any static host, such as GitHub Pages, Vercel, Netlify or S3.

## Accessibility

- Honours `prefers-reduced-motion`. All animation stops for visitors who ask for less motion.
- The layout is responsive. On small screens the animated panel moves above the text.

---

<p align="center"><sub>© Marvella Finance Corporation. All rights reserved.</sub></p>
