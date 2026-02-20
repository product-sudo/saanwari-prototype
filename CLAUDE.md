# CLAUDE.md — Saanwari Prototype

## Project Overview

This is a **mobile-first HTML prototype** for a video streaming platform experience. It simulates the consumption/detail page for the show/film "Saanwari" on [STAGE](https://stage.in), a regional Indian content platform. The prototype demonstrates a Netflix-style UI with integrated paywall/subscription flows.

**No build system. No dependencies. No backend.** The entire app is a single `index.html` file.

---

## Repository Structure

```
saanwari-prototype/
├── index.html                               # The entire application (HTML + CSS + JS)
├── CLAUDE.md                                # This file
│
├── Media Assets (Video)
│   ├── RJ_Saanwari_Kinnarbyte_9x16.mp4     # 9:16 vertical video (portrait)
│   ├── RJ_Sanwari_Baanjh_SingleClipAd_1x1.mp4  # 1:1 square video
│   └── RJ_Sanwari_Baanjh_SingleClipAd_9x16.mp4 # 9:16 vertical video
│
└── Image Assets (PNG)
    ├── saanwari-cast.png                    # Main cast image
    ├── bhairon-cast.png                     # Supporting cast
    ├── bhanwar-cast.png                     # Supporting cast
    ├── clip1.png / clip2.png / clip3.png    # Clip thumbnail images
    ├── interview1.png / interview2.png / interview3.png  # Interview thumbnails
    ├── neeraj-chopra.png                    # Celebrity promo image (paywall)
    ├── TNPL_₹199_eng_new.png               # Subscription pricing banner
    ├── Consumption Screen - Movie.png       # Reference screenshot
    └── Screenshot 2026-01-13 at 5.22.54 PM.png  # Reference screenshot
```

---

## Architecture

### Single-File Application

Everything lives in `index.html`:
- **Lines 1–~50**: HTML `<head>` (meta, viewport, Google Fonts import)
- **Lines ~50–~1100**: Embedded `<style>` block (all CSS)
- **Lines ~1100–~1500**: HTML `<body>` (all markup)
- **Last ~120 lines**: Embedded `<script>` block (all JavaScript)

### Layout Sections (top to bottom)

1. **Video Section** — Hero area with a video player, progress bar, skip button
2. **Content Section** — Title, metadata (year/genre/type), primary CTA, synopsis, action bar
3. **Clips Section** — Horizontal scroll carousel of short clips
4. **Cast Section** — Horizontal scroll carousel of circular cast avatars
5. **Interviews Section** — Horizontal scroll carousel of interview thumbnails
6. **Trust Section** — Subscription benefits list with 7-day free trial CTA
7. **Similar Movies Section** — Horizontal scroll carousel of related content
8. **Sticky CTA** — Fixed "Start Watching" button that appears on scroll
9. **Video Overlay Modal** — Full-screen video player, triggered on clip/video clicks
10. **Paywall Overlay Modal** — Subscription prompt with trial offer

---

## CSS Architecture

### Design Tokens (CSS Custom Properties)

```css
--bg-primary: #0a0a0a       /* Page background */
--bg-secondary: #111111     /* Section background */
--bg-card: #1a1a1a          /* Card/carousel item background */
--text-primary: #ffffff
--text-secondary: #b3b3b3
--text-muted: #666666
--accent-red: #e50914       /* Netflix-style red accent */
--button-bg: #f5f5f5
--button-text: #0a0a0a
```

### Design Principles
- **Mobile-first**: Max width 430px (iPhone-sized), centered on larger screens
- **Dark theme**: Near-black backgrounds, white text
- **Touch-friendly**: Large tap targets, swipe gestures
- **External font**: Bricolage Grotesque (Google Fonts, weights 400/500/600/700)

### Key Animations
- `fadeIn` (0.2s ease) — Overlay backdrop appearance
- `scaleIn` (0.25s ease) — Video modal entrance (scale + translate)
- `scaleOut` (0.2s ease) — Video modal exit

---

## JavaScript Patterns

All JS is inline at the bottom of `index.html`. No framework, no modules.

### Functions

| Function | Description |
|---|---|
| `playVideo(src, title, desc, badge)` | Opens the video overlay modal with given video source and metadata |
| `closeVideo()` | Closes video overlay, plays exit animation, resets video |
| `openPaywall()` | Opens the subscription paywall overlay |
| `closePaywall()` | Closes the paywall overlay |
| `startTrial()` | Handles trial CTA click — shows a success/confirmation state |

### Event Patterns

- **Intersection Observer** — Watches the primary CTA button; shows/hides the sticky bottom CTA based on scroll position
- **Touch events** — `touchstart` / `touchmove` / `touchend` on the video modal container for swipe-down-to-close gesture
- **Click handlers** — Inline `onclick` attributes on HTML elements (not addEventListener)

### State
No state library. State is managed by directly toggling CSS classes and `display` styles on DOM elements.

---

## External Resources

### CDN / Fonts
- Google Fonts: `https://fonts.googleapis.com/css2?family=Bricolage+Grotesque`

### Media CDN (stage.in)
Images pulled from the STAGE media CDN:
- `https://media.stage.in/episode/horizontal/large/...`
- `https://media.stage.in/episode/vertical/small/...`
- `https://media.stage.in/show/vertical/small/...`

### Character Links (stage.in)
- `https://characters4.stage.in/?series=sanwri&character=sanwri`
- `https://characters4.stage.in/?series=sanwri&character=bhanwar`
- `https://characters4.stage.in/?series=sanwri&character=bhairo`

---

## Development Workflow

### Running Locally

No build step required. Serve `index.html` with any static server:

```bash
# Python
python3 -m http.server 8080

# Node (if npx available)
npx serve .

# Or just open directly in browser
open index.html
```

### Making Changes

1. Edit `index.html` directly
2. Refresh browser to see changes
3. Test on a mobile viewport (430px width) using browser DevTools device emulation

### No Linting / No Tests

This project has no linting configuration, no test framework, and no CI/CD pipeline. Changes are verified by visual inspection in a browser.

---

## Conventions for AI Assistants

### What to Edit
- **All changes go in `index.html`** — there is no other source file
- CSS lives in the `<style>` block near the top of the file
- JavaScript lives in the `<script>` block at the bottom
- HTML markup is in the `<body>`

### What NOT to Do
- Do not introduce a build system (webpack, vite, etc.) unless explicitly requested
- Do not split into separate CSS/JS files unless explicitly requested
- Do not add a package.json or npm dependencies
- Do not create additional HTML pages — this is intentionally a single-page prototype
- Do not add TypeScript

### Editing Style
- Maintain the existing inline `onclick` pattern for event handlers
- Keep CSS variables for all colors — do not hardcode hex values inline
- Maintain mobile-first max-width of 430px
- Preserve the dark theme aesthetic

### Content Notes
- "Saanwari" is the show/film title (sometimes spelled "Sanwari" in filenames — both are used)
- The platform is STAGE (stage.in), a regional Indian streaming platform
- Pricing shown is in Indian Rupees (₹)
- The paywall offers a ₹1 trial vs ₹199/month pricing

---

## Git

- **Remote**: `http://local_proxy@127.0.0.1:38198/git/product-sudo/saanwari-prototype`
- **Primary branch**: `main` (or `master`)
- **Working branch convention**: `claude/<session-id>` for AI-assisted changes
