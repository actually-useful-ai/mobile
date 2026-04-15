---
name: responsive
description: "Mobile-first responsive design, PWA patterns, Core Web Vitals, touch accessibility. Reviews and improves frontend code for cross-device compatibility."
allowed-tools: Read, Grep, Glob, Bash, Agent
---

# Responsive

Review and fix frontend code for mobile-first responsive design, performance, and touch accessibility.

## What to Do

When given a path, scan it for responsive issues. When given no path, check recent git changes. Evaluate against the checklist below and report findings grouped by severity (critical / should-fix / suggestion). Always show the fix, not just the problem.

## Responsive Layout

**Mobile-first breakpoints** (min-width, progressive enhancement):
- Base: mobile (<640px)
- `sm`: 640px (tablet portrait)
- `md`: 768px (tablet landscape)
- `lg`: 1024px (desktop)
- `xl`: 1280px+ (large)

**Tailwind prefixes**: `sm:`, `md:`, `lg:`, `xl:` -- always mobile-first, never `max-width`.

**Layout patterns**:
- `grid-template-columns: repeat(auto-fill, minmax(280px, 1fr))` for responsive grids
- Flexbox with `flex-wrap: wrap` and `gap` for toolbars/nav
- `min-width: 0` on flex children to prevent blowout
- Container queries (`container-type: inline-size`) for component-level responsiveness

**Fluid sizing**: `clamp()` for typography and spacing:
```css
font-size: clamp(1rem, 2.5vw, 1.125rem);
padding: clamp(1rem, 3vw, 2rem);
```

## Touch & Interaction

- **Touch targets**: 44x44px minimum, 48x48px on mobile. Flag anything smaller.
- **Input types**: Use `type="email"`, `type="tel"`, `type="url"` to trigger correct virtual keyboard.
- **Labels**: Always visible -- never placeholder-only. `aria-required="true"` on required fields.
- **Safe areas**: `padding: env(safe-area-inset-bottom)` for notched devices.
- **Navigation**: Bottom nav or hamburger on mobile; ensure open/close states are clear.
- **Focus**: `:focus-visible` with `outline: 2px solid` + `outline-offset: 2px`. No outline removal without replacement.

## Motion & Animation

- **MANDATORY**: `prefers-reduced-motion` media query on every animation:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```
- Only animate `transform` and `opacity` (GPU-accelerated). Flag `width`/`height`/`top`/`left` animations.
- Durations: feedback 100-200ms, transitions 200-400ms, attention 300-500ms. Flag anything >600ms.
- Framer Motion: use `useReducedMotion()` hook; provide instant fallbacks.

## Core Web Vitals

| Metric | Target | What to check |
|--------|--------|---------------|
| LCP | <2.5s | Hero image has `fetchpriority="high"`, `loading="eager"`, preload link |
| CLS | <0.1 | Images have `width`/`height` or `aspect-ratio`; no unsized dynamic content |
| INP | <200ms | No heavy computation in event handlers; debounce search/filter inputs |

**Images**: `srcset` + `sizes` for responsive images. Prefer AVIF/WebP with `<picture>` fallback. `loading="lazy"` on below-fold images.

**Fonts**: `font-display: swap` on all `@font-face`. Preload critical fonts with `<link rel="preload" as="font" crossorigin>`.

**Bundles**: Route-based code splitting with `lazy()` + `<Suspense>`. Import specific functions, not entire libraries. Check with `npx vite-bundle-visualizer`.

## PWA Essentials

Flag if missing from any web app:

**Viewport meta** (required):
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

**Theme color**:
```html
<meta name="theme-color" content="#ffffff" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#111827" media="(prefers-color-scheme: dark)">
```

**Manifest** (for installable apps):
```json
{
  "name": "App Name",
  "short_name": "App",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#3b82f6",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

**Service worker**: For offline support, register in entry point. Cache app shell and critical assets.

**Native packaging**: Capacitor for iOS/Android wrapping, TWA (Trusted Web Activity) for Play Store.

## Review Checklist

When scanning code, check each item. Report only failures:

- [ ] Mobile-first breakpoints (no `max-width` media queries)
- [ ] No horizontal scroll at 320px viewport
- [ ] Touch targets >= 44px
- [ ] `prefers-reduced-motion` handled
- [ ] Images have dimensions or aspect-ratio
- [ ] Images use `loading="lazy"` (below-fold) or `fetchpriority="high"` (hero)
- [ ] Fonts use `font-display: swap`
- [ ] Viewport meta tag present
- [ ] `:focus-visible` styles on interactive elements
- [ ] Form inputs use correct `type` attribute
- [ ] No layout-triggering animations (width, height, top, left)
- [ ] Code splitting on routes
