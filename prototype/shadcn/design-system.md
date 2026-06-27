# Veloform shadcn/ui Design System

> **Path**: `/prototype/shadcn/design-system.md`
> **Version**: v3.8.0
> **Updated**: 2026-06-17

---

## Design Philosophy

Veloform's design system follows **Apple Human Interface Guidelines** principles combined with **shadcn/ui** component patterns. The system prioritizes clarity, depth, and motion to create a premium, tool-like product experience.

### Core Principles

| Principle | Description |
|-----------|-------------|
| **Clarity** | Text is legible, icons are precise, adornments are subtle and appropriate |
| **Depth** | Visual layers and realistic motion convey hierarchy and understanding |
| **Motion** | Content is responsive and fluid, providing meaningful feedback |
| **Minimalism** | Every element serves a purpose; remove what does not add value |
| **Consistency** | Unified patterns across all platforms and breakpoints |

---

## Color System

### Core Tokens (CSS Variables)

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--background` | `#ffffff` | `#000000` | Primary background |
| `--foreground` | `#1d1d1f` | `#ffffff` | Primary text |
| `--primary` | `#0071e3` | `#0a84ff` | Primary actions, links |
| `--primary-foreground` | `#ffffff` | `#ffffff` | Text on primary |
| `--primary-hover` | `#0077ed` | `#409cff` | Primary hover state |
| `--primary-pressed` | `#0051d5` | `#0051d5` | Primary pressed state |
| `--accent` | `#34c759` | `#30d158` | Success, positive feedback |
| `--accent-foreground` | `#ffffff` | `#ffffff` | Text on accent |
| `--secondary` | `#f5f5f7` | `#1c1c1e` | Secondary backgrounds |
| `--secondary-foreground` | `#1d1d1f` | `#ffffff` | Text on secondary |
| `--muted` | `#f5f5f7` | `#1c1c1e` | Muted backgrounds |
| `--muted-foreground` | `#6e6e73` | `#8e8e93` | Secondary text |
| `--destructive` | `#ff3b30` | `#ff453a` | Errors, destructive actions |
| `--destructive-foreground` | `#ffffff` | `#ffffff` | Text on destructive |
| `--warning` | `#ff9500` | `#ff9f0a` | Warnings |
| `--border` | `#d2d2d7` | `#3a3a3c` | Borders |
| `--border-light` | `rgba(0,0,0,0.06)` | `rgba(255,255,255,0.08)` | Subtle borders |
| `--input` | `#e5e5ea` | `#3a3a3c` | Input backgrounds |
| `--ring` | `#0071e3` | `#0a84ff` | Focus rings |
| `--radius` | `0.75rem` | `0.75rem` | Base border radius |

### Primary Color Scale

| Step | Hex | Usage |
|------|-----|-------|
| 50 | `#f0f7ff` | Lightest tint |
| 100 | `#e0ebff` | Hover backgrounds |
| 200 | `#b3d4ff` | Light borders |
| 300 | `#80b8ff` | Disabled states |
| 400 | `#4d9fff` | Light accents |
| 500 | `#0071e3` | **Primary** |
| 600 | `#0077ed` | Hover |
| 700 | `#0051d5` | Pressed |
| 800 | `#003eaa` | Darker accents |
| 900 | `#002c7a` | Darkest |
| 950 | `#001a4d` | Near-black |

### Gradients

| Name | Definition | Usage |
|------|-----------|-------|
| **Brand** | `linear-gradient(135deg, #0071e3, #34c759)` | Hero accents, CTAs |
| **Brand Extended** | `linear-gradient(135deg, #0071e3, #34c759, #af52de)` | Text gradients, decorative |
| **Glow** | `radial-gradient(circle, rgba(0,113,227,0.15), transparent)` | Ambient backgrounds |

---

## Typography System

### Font Family

```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
--font-display: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-mono: 'SF Mono', 'Fira Code', 'Monaco', monospace;
```

### Type Scale

| Token | Size | Line Height | Letter Spacing | Weight | Usage |
|-------|------|-------------|----------------|--------|-------|
| `text-xs` | 12px | 16px | 0.01em | 400 | Captions, labels |
| `text-sm` | 14px | 20px | 0 | 400 | Body secondary |
| `text-base` | 16px | 24px | -0.01em | 400 | Body primary |
| `text-lg` | 18px | 28px | -0.02em | 500 | Lead paragraphs |
| `text-xl` | 20px | 30px | -0.02em | 600 | Card titles |
| `text-2xl` | 24px | 32px | -0.02em | 700 | Section titles |
| `text-3xl` | 30px | 36px | -0.03em | 700 | Large headings |
| `text-4xl` | 36px | 40px | -0.03em | 700 | Hero headings |
| `text-5xl` | 48px | 52px | -0.04em | 700 | Display text |

### Font Weight Mapping

| Token | Weight | Usage |
|-------|--------|-------|
| `font-normal` | 400 | Body text |
| `font-medium` | 500 | Emphasis, labels |
| `font-semibold` | 600 | Titles, buttons |
| `font-bold` | 700 | Headings, prices |

---

## Spacing System

### 4px Grid Base

| Token | Rem | Px | Tailwind | Usage |
|-------|-----|-----|----------|-------|
| `space-1` | 0.25rem | 4px | `p-1`, `m-1` | Micro spacing |
| `space-2` | 0.5rem | 8px | `p-2`, `m-2` | Tight spacing |
| `space-3` | 0.75rem | 12px | `p-3`, `m-3` | Default padding |
| `space-4` | 1rem | 16px | `p-4`, `m-4` | Component padding |
| `space-5` | 1.25rem | 20px | `p-5`, `m-5` | Card padding |
| `space-6` | 1.5rem | 24px | `p-6`, `m-6` | Section padding |
| `space-8` | 2rem | 32px | `p-8`, `m-8` | Large gaps |
| `space-10` | 2.5rem | 40px | `p-10`, `m-10` | Section gaps |
| `space-12` | 3rem | 48px | `p-12`, `m-12` | Major sections |
| `space-16` | 4rem | 64px | `p-16`, `m-16` | Page sections |
| `space-20` | 5rem | 80px | `p-20`, `m-20` | Hero spacing |

### Container Spacing

| Breakpoint | Horizontal Padding |
|------------|-------------------|
| Mobile (<640px) | 16px (1rem) |
| Tablet (640px+) | 24px (1.5rem) |
| Desktop (1024px+) | 32px (2rem) |
| Wide (1280px+) | 48px (3rem) |

---

## Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 8px | Small elements, inputs |
| `--radius-md` | 12px | Cards, buttons, panels |
| `--radius-lg` | 16px | Large cards, modals |
| `--radius-xl` | 24px | Hero images, feature cards |
| `--radius-full` | 9999px | Pills, avatars, badges |

---

## Shadow System

| Token | Definition | Usage |
|-------|-----------|-------|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.04), 0 1px 3px rgba(0,0,0,0.02)` | Subtle elevation |
| `--shadow-md` | `0 4px 12px rgba(0,0,0,0.06), 0 2px 4px rgba(0,0,0,0.04)` | Cards, dropdowns |
| `--shadow-lg` | `0 12px 32px rgba(0,0,0,0.08), 0 4px 8px rgba(0,0,0,0.04)` | Modals, popovers |
| `--shadow-glow` | `0 8px 32px rgba(0,113,227,0.20)` | Primary CTAs, active states |
| `--shadow-dark-sm` | `0 1px 2px rgba(0,0,0,0.2), 0 1px 3px rgba(0,0,0,0.15)` | Dark mode subtle |
| `--shadow-dark-md` | `0 4px 12px rgba(0,0,0,0.25), 0 2px 4px rgba(0,0,0,0.15)` | Dark mode cards |
| `--shadow-dark-lg` | `0 12px 32px rgba(0,0,0,0.35), 0 4px 8px rgba(0,0,0,0.2)` | Dark mode modals |

---

## Motion System

### Timing Tokens

| Token | Duration | Usage |
|-------|----------|-------|
| `--duration-fast` | 150ms | Hover states, micro-interactions |
| `--duration-normal` | 300ms | Transitions, state changes |
| `--duration-slow` | 500ms | Page transitions, large movements |
| `--duration-page` | 700ms | Hero animations, entrance effects |

### Easing Curves

| Token | Value | Usage |
|-------|-------|-------|
| `--ease-standard` | `cubic-bezier(0.4, 0, 0.2, 1)` | Default transitions |
| `--ease-spring` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Bouncy interactions |
| `--ease-decelerate` | `cubic-bezier(0, 0, 0.2, 1)` | Entrance animations |
| `--ease-accelerate` | `cubic-bezier(0.4, 0, 1, 1)` | Exit animations |

### Framer Motion Presets

```typescript
// Standard fade-in-up
const fadeInUp = {
  initial: { opacity: 0, y: 20 },
  animate: { opacity: 1, y: 0 },
  transition: { duration: 0.6, ease: [0.4, 0, 0.2, 1] }
};

// Scale-in (for modals, cards)
const scaleIn = {
  initial: { opacity: 0, scale: 0.96 },
  animate: { opacity: 1, scale: 1 },
  transition: { duration: 0.4, ease: [0.34, 1.56, 0.64, 1] }
};

// Stagger children
const stagger = {
  animate: { transition: { staggerChildren: 0.1 } }
};

// Slide-in from right (mobile menu)
const slideInRight = {
  initial: { x: '100%' },
  animate: { x: 0 },
  exit: { x: '100%' },
  transition: { duration: 0.3, ease: [0.4, 0, 0.2, 1] }
};
```

### CSS Animation Keyframes

```css
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes scaleIn {
  from { opacity: 0; transform: scale(0.96); }
  to { opacity: 1; transform: scale(1); }
}

@keyframes slideInRight {
  from { opacity: 0; transform: translateX(20px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-6px); }
}

@keyframes gradientShift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
```

---

## Icon System

### Library: Lucide React

All icons use **Lucide React** (`lucide-react`) for consistency and tree-shaking.

### Size Scale

| Size | Px | Usage |
|------|-----|-------|
| `xs` | 12px | Inline text, dense UI |
| `sm` | 16px | Buttons, list items |
| `md` | 20px | Navigation, toolbars |
| `lg` | 24px | Feature icons, empty states |
| `xl` | 32px | Hero icons, illustrations |

### Semantic Icon Mapping

| Concept | Icon | Lucide Name |
|---------|------|-------------|
| Bike/Road | 🚴 | `Bike` |
| Speed | ⚡ | `Zap` |
| Mountain | ⛰️ | `Mountain` |
| Wind | 💨 | `Wind` |
| Save | 💾 | `Save` |
| Share | 🔗 | `Share2` |
| User | 👤 | `User` |
| Settings | ⚙️ | `Settings` |
| Moon | 🌙 | `Moon` |
| Sun | ☀️ | `Sun` |
| Check | ✓ | `Check` |
| Close | ✕ | `X` |
| Chevron Right | › | `ChevronRight` |
| Menu | ☰ | `Menu` |
| Search | 🔍 | `Search` |
| Alert | ⚠️ | `AlertTriangle` |
| Info | ℹ️ | `Info` |
| Success | ✓ | `CheckCircle2` |
| Error | ✕ | `XCircle` |

---

## Utility Classes

### Custom CSS Utilities

```css
/* Gradient text */
.gradient-text {
  background: linear-gradient(135deg, var(--color-primary), var(--color-accent));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* Gradient button */
.btn-gradient {
  background: linear-gradient(135deg, var(--color-primary), var(--color-accent));
  color: white;
  box-shadow: var(--shadow-glow);
}

/* Glassmorphism */
.glass {
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: saturate(180%) blur(20px);
  -webkit-backdrop-filter: saturate(180%) blur(20px);
}

[data-theme="dark"] .glass {
  background: rgba(0, 0, 0, 0.72);
}

/* Touch target (minimum 44px) */
.touch-target {
  min-width: 44px;
  min-height: 44px;
}

/* Gradient border */
.gradient-border {
  position: relative;
  background: linear-gradient(var(--bg-primary), var(--bg-primary)) padding-box,
    linear-gradient(135deg, var(--color-primary), var(--color-accent)) border-box;
  border: 2px solid transparent;
}

/* Animated background */
.animate-gradient-shift {
  background-size: 200% 200%;
  animation: gradientShift 8s ease infinite;
}
```

---

## Responsive Breakpoints

| Breakpoint | Width | Layout Strategy |
|------------|-------|-----------------|
| `sm` | ≥ 640px | 2-column grids, expanded nav |
| `md` | ≥ 768px | Sidebar layouts, larger padding |
| `lg` | ≥ 1024px | 3-column layouts, full navigation |
| `xl` | ≥ 1280px | Max-width containers, 4-column grids |
| `2xl` | ≥ 1536px | Ultra-wide optimizations |

### Mobile-First Approach

All styles are written for mobile by default, then enhanced for larger screens:

```css
/* Mobile base */
.component { padding: 16px; }

/* Tablet+ */
@media (min-width: 768px) {
  .component { padding: 24px; }
}

/* Desktop+ */
@media (min-width: 1024px) {
  .component { padding: 32px; }
}
```

---

## Accessibility

### WCAG 2.1 AA Compliance

| Requirement | Implementation |
|-------------|---------------|
| Color contrast | Text ≥ 4.5:1, Large text ≥ 3:1 |
| Focus indicators | `ring-2 ring-primary ring-offset-2` |
| Touch targets | Minimum 44×44px |
| Reduced motion | `@media (prefers-reduced-motion: reduce)` |
| Screen readers | Semantic HTML, ARIA labels |
| Keyboard nav | Tab order, Enter/Space activation, Escape to close |

### Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

---

## Dark Mode

Dark mode is implemented via `data-theme="dark"` attribute on `<html>` or `<body>`, controlled by `next-themes`.

### Switching Strategy

```typescript
// Uses next-themes
import { useTheme } from 'next-themes';

function ThemeToggle() {
  const { theme, setTheme } = useTheme();
  return (
    <button onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}>
      {theme === 'dark' ? <Sun /> : <Moon />}
    </button>
  );
}
```

---

**Path**: `/prototype/shadcn/design-system.md`
**Version**: v3.8.0
**Last Updated**: 2026-06-17
