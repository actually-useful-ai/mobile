# responsive

Claude Code plugin for mobile-first responsive design review.

## Structure

```
.claude-plugin/          Plugin metadata
skills/responsive/
  SKILL.md               Consolidated responsive/mobile skill
commands/
  responsive.md          /responsive command entry point
```

## What It Covers

One command (`/responsive [path]`) that reviews frontend code against:

- **Layout**: Mobile-first breakpoints, CSS Grid/Flexbox, container queries, fluid typography
- **Touch**: 44px+ targets, input types, safe areas, navigation patterns
- **Motion**: `prefers-reduced-motion` enforcement, GPU-only animations, duration limits
- **Performance**: Core Web Vitals (LCP, CLS, INP), image optimization, font loading, code splitting
- **PWA**: Viewport meta, theme-color, manifest.json, service worker basics

## Development

Pure-markdown plugin. Edit the `.md` files directly. No build step, no dependencies.
