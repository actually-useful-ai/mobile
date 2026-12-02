# mobile

A Claude Code plugin that reviews and fixes frontend code for mobile-first responsive design, Core Web Vitals, touch accessibility, and PWA readiness.

## Install

```bash
claude plugin marketplace add actually-useful-ai/mobile
claude plugin install mobile@actually-useful-ai-mobile
```

## Usage

```
/mobile                    # Review recent git changes
/mobile src/               # Review a directory
/mobile components/Nav.tsx # Review a specific file
```

## What It Checks

**Layout** -- Mobile-first breakpoints, CSS Grid/Flexbox patterns, container queries, fluid `clamp()` sizing, no horizontal scroll at 320px.

**Touch & Interaction** -- Touch targets (44px minimum), correct input types for virtual keyboards, visible labels, safe area padding for notched devices, focus-visible styles.

**Motion** -- `prefers-reduced-motion` media query on every animation (mandatory), GPU-accelerated properties only (transform/opacity), sensible durations.

**Core Web Vitals** -- LCP optimization (preload hero images, fetchpriority), CLS prevention (image dimensions, aspect-ratio), INP (debounced handlers, no main-thread blocking).

**Images** -- `srcset`/`sizes` for responsive images, lazy loading below the fold, AVIF/WebP with fallbacks.

**Fonts** -- `font-display: swap`, preload critical fonts.

**Bundles** -- Route-based code splitting, tree shaking, specific imports over barrel imports.

**PWA** -- Viewport meta tag, theme-color, manifest.json template, service worker registration, native packaging overview (Capacitor, TWA).

## Example Queries

```
/mobile src/components/
```
> Reviews all components for responsive issues -- touch targets, breakpoints, image sizing, motion accessibility.

```
/mobile app/layout.tsx
```
> Checks the root layout for viewport meta, theme-color, font loading strategy, and CLS risks.

## Development and Limits

Edit the Markdown files directly. There is no build step, dependency installation, or test suite. The plugin requires Claude Code and provides review instructions; it does not run browser tests or measure Core Web Vitals.

## License

MIT. See [LICENSE](LICENSE).

Copyright (c) 2026 Luke Steuber
