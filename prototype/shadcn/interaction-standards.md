# Veloform Interaction Standards

> **Path**: `/prototype/shadcn/interaction-standards.md`
> **Version**: v3.8.0
> **Updated**: 2026-06-17

---

## Interaction Patterns

### Navigation Patterns

#### Primary Navigation (Navbar)

| State | Visual | Behavior |
|-------|--------|----------|
| Default | Transparent background | No shadow |
| Scrolled | `glass` effect (blur + semi-transparent) | Bottom border + subtle shadow |
| Mobile | Hamburger menu | Sheet slides from right |
| Active link | Text color `--text-primary`, subtle bg | No underline |
| Hover link | Text color `--text-primary`, `--bg-tertiary` bg | `y: -2px` transition |

#### Mobile Menu (Sheet)

- Open: Slide from right, `300ms`, `cubic-bezier(0.4, 0, 0.2, 1)`
- Overlay: Fade in, `200ms`
- Close: Slide right + fade overlay
- Focus trap: First focusable element auto-focused
- Escape key: Closes menu
- Backdrop click: Closes menu

#### Breadcrumb

```
Home > Library > My Road Build
```
- Separator: ChevronRight icon, 16px
- Active page: Bold, no link
- Previous pages: Link, hover underline

---

### Selection Patterns

#### Single Select (Bike Type)

- Cards in grid layout
- Active: Gradient border + glow shadow + filled icon
- Inactive: Light border + outlined icon
- Hover: Lift + border color change
- Transition: `300ms` all properties

#### Multi-Select (Component Comparison)

- Checkbox variant of cards
- Selected: Checkmark badge + primary border
- Max selection: 3 items (enforced)
- Overflow: Disable additional selection with toast

#### Toggle (Theme)

- Sun/Moon icon swap with rotation
- Animation: `rotate: -90° → 0°`, `150ms`
- Persistence: `localStorage` + `next-themes`

#### Slider (Price Range)

- Dual-handle range slider
- Track: `--bg-tertiary`
- Active track: `--primary`
- Handle: 20px circle, white with shadow
- Hover: Scale 1.1

---

### List Patterns

#### Filterable List (Build List)

- Real-time filter as user types
- Empty state: "No components match your search"
- Sort options: Price (low/high), Weight (light/heavy), Brand (A-Z)
- Active sort: ChevronUp/Down indicator

#### Paginated List (Configuration Library)

- 10 items per page
- Pagination: Previous + numbered + Next
- Active page: Primary background, white text
- Disabled: Opacity 0.5

#### Virtual List (Component Catalog)

- Windowing for large datasets (>50 items)
- Skeleton placeholder during scroll
- Smooth scroll with `scroll-behavior: smooth`

---

### Search Patterns

#### Real-Time Search

- Debounce: 300ms
- Minimum chars: 2
- Results: Dropdown with categories
- Highlight: Match text in primary color
- No results: "No results for 'X'" + suggestions

#### Command Palette (Cmd+K)

- Global shortcut: `Cmd+K` / `Ctrl+K`
- Modal: Centered, max-width 640px
- Input: Auto-focused
- Results: Grouped by category (Actions, Pages, Components)
- Navigation: Arrow keys + Enter to select
- Escape: Close

---

## Feedback Standards

### Hover Feedback

| Element | Hover Effect | Duration | Easing |
|---------|-------------|----------|--------|
| Button | `translateY(-1px)`, shadow increase | 150ms | ease-standard |
| Card | `translateY(-2px)`, border color change | 300ms | ease-standard |
| Link | Color change to `--text-primary` | 150ms | ease-standard |
| List item | Background tint, border color | 150ms | ease-standard |
| Icon button | Background fill, scale 1.05 | 150ms | ease-standard |

### Press Feedback

| Element | Press Effect | Duration |
|---------|-------------|----------|
| Button | `scale(0.98)`, darker background | 100ms |
| Card | `scale(0.995)` | 100ms |
| Icon button | `scale(0.95)` | 100ms |

### Focus Feedback

All interactive elements must have visible focus:

```css
:focus-visible {
  outline: 2px solid var(--primary);
  outline-offset: 2px;
  border-radius: 6px;
}
```

- Focus ring: 2px solid primary color
- Offset: 2px from element
- Border radius: Matches element or 6px minimum
- Exception: Inside modals use `ring-2 ring-primary ring-offset-2`

### Loading States

#### Skeleton Loading

```tsx
<Skeleton className="h-12 w-full rounded-xl" />
<Skeleton className="h-4 w-3/4 rounded-md" />
```

- Pulse animation: `opacity 0.5 → 1`, 2s, infinite
- Background: `--bg-tertiary`
- Border radius: Matches content shape

#### Spinner

- Size: 20px (inline), 40px (page)
- Color: `--primary`
- Animation: `rotate 360°`, 1s, linear, infinite
- Used: Button loading state, inline refresh

#### Progress Bar

- Track: `--bg-tertiary`, 4px height
- Fill: `linear-gradient(90deg, --primary, --accent)`
- Animation: Width transition, 500ms
- Used: Build progress, file upload

#### Button Loading State

```tsx
<Button disabled>
  <Loader2 className="mr-2 h-4 w-4 animate-spin" />
  保存中...
</Button>
```

- Disabled during loading
- Spinner replaces icon or appears left
- Text changes to action + "中..."

---

### Toast Notifications

#### Types & Usage

| Type | Trigger | Duration | Action |
|------|---------|----------|--------|
| Success | Config saved, action completed | 4000ms | Optional "查看" link |
| Error | API failure, validation error | 6000ms | "重试" action |
| Warning | Unsaved changes, limit reached | 5000ms | "了解" dismiss |
| Info | Tips, feature announcements | 4000ms | No action |

#### Positioning

- Desktop: `top-right`, 24px from edges
- Mobile: `top-center`, 16px from top, full-width minus 32px padding
- Stacking: 8px gap between toasts, max 3 visible

#### Animation

- Enter: `translateX(100%) → 0`, `300ms`, ease-decelerate
- Exit: `translateX(0) → 100%`, `200ms`, ease-accelerate
- Swipe: Dismiss on swipe right (mobile)

---

## Error Handling

### Input Validation

#### Inline Validation

- Trigger: On blur (not on every keystroke)
- Display: Red text below input, 13px
- Icon: `XCircle` left of error text
- Shake: Subtle horizontal shake on error (optional)

```tsx
<div className="space-y-2">
  <Label htmlFor="email">邮箱</Label>
  <Input id="email" aria-invalid={!!error} />
  {error && (
    <p className="text-sm text-destructive flex items-center gap-1">
      <XCircle className="h-3 w-3" />
      {error}
    </p>
  )}
</div>
```

#### Field-level Rules

| Field | Rules | Error Message |
|-------|-------|---------------|
| Config Name | 1-50 chars, alphanumeric | "名称必须为1-50个字符" |
| Email | Valid format | "请输入有效的邮箱地址" |
| Password | Min 8 chars, 1 uppercase, 1 number | "密码需至少8位，含大写字母和数字" |

### Network Errors

#### Retry Strategy

- First failure: Toast error with "重试" button
- Second failure: Toast with "重试" + "联系支持"
- Third failure: Inline error + disable feature
- Retry delay: Exponential backoff (1s, 2s, 4s)

#### Offline Detection

```tsx
const [isOnline, setIsOnline] = useState(navigator.onLine);

useEffect(() => {
  const handleOnline = () => setIsOnline(true);
  const handleOffline = () => setIsOnline(false);
  window.addEventListener('online', handleOnline);
  window.addEventListener('offline', handleOffline);
  return () => { ... };
}, []);
```

- Offline banner: Top of page, sticky, yellow background
- Message: "网络已断开，部分功能不可用"
- Reconnect: Auto-refresh when back online

### Error Boundaries

#### Global Error Boundary

```tsx
class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null };
  
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }
  
  render() {
    if (this.state.hasError) {
      return <FallbackUI error={this.state.error} />;
    }
    return this.props.children;
  }
}
```

#### Fallback UI

- Illustration: Broken bike icon
- Title: "出错了"
- Description: Generic error message (no stack trace in production)
- Actions: "刷新页面", "返回首页"
- Log: Error sent to logging service

---

## Empty States

### First Use Empty State

```
[Illustration: Empty bike frame]
还没有保存任何配置
开始配置你的第一辆自行车吧
[开始配置按钮]
```

- Illustration: 120px, muted color
- Title: 18px, bold, `--text-primary`
- Description: 14px, `--text-secondary`
- CTA: Primary button below

### Search No Results

```
[Search icon, 48px]
未找到 "Shimano" 相关组件
尝试其他关键词或清除筛选器
[清除筛选按钮]
```

### Permission Denied

```
[Lock icon, 48px]
需要登录才能保存配置
登录后你的配置将自动同步到云端
[登录按钮]
```

### Loading Empty State

- Skeleton cards (3 items)
- Shimmer animation
- Auto-replace with content when loaded

---

## Keyboard Shortcuts

### Global Shortcuts

| Shortcut | Action | Context |
|----------|--------|---------|
| `Cmd/Ctrl + K` | Open command palette | Global |
| `Esc` | Close modal/dropdown/menu | Global |
| `Cmd/Ctrl + S` | Save current config | Configurator page |
| `?` | Show keyboard shortcut help | Global |

### Form Shortcuts

| Shortcut | Action |
|----------|--------|
| `Tab` | Next field |
| `Shift + Tab` | Previous field |
| `Enter` | Submit form (if focused on submit button) |
| `Space` | Toggle checkbox/switch |
| `Arrow Up/Down` | Navigate select dropdown |

### Modal Shortcuts

| Shortcut | Action |
|----------|--------|
| `Esc` | Close modal |
| `Tab` | Cycle focus within modal (focus trap) |
| `Enter` | Activate focused button |

---

## Accessibility Standards

### WCAG 2.1 AA Checklist

#### Perceivable

- [ ] All images have alt text
- [ ] Color is not the only means of conveying information
- [ ] Text contrast ratio ≥ 4.5:1 (normal), ≥ 3:1 (large)
- [ ] UI components contrast ratio ≥ 3:1
- [ ] Text can be resized to 200% without loss of content

#### Operable

- [ ] All functionality available via keyboard
- [ ] No keyboard traps
- [ ] Skip links for main content
- [ ] Focus order is logical
- [ ] Focus is visible
- [ ] No seizure-inducing content (flashing ≤ 3Hz)

#### Understandable

- [ ] Language attribute set on `<html>`
- [ ] Form labels associated with inputs
- [ ] Error messages are descriptive
- [ ] Navigation is consistent

#### Robust

- [ ] Valid HTML markup
- [ ] ARIA roles used correctly
- [ ] Name, role, value exposed for custom components

### ARIA Patterns

#### Modal Dialog

```tsx
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">
  <h2 id="dialog-title">选择组件</h2>
  ...
</div>
```

#### Tabs

```tsx
<div role="tablist" aria-label="选择车型">
  <button role="tab" aria-selected="true" aria-controls="panel-road">
    公路车
  </button>
  <div role="tabpanel" id="panel-road" aria-labelledby="tab-road">
    ...
  </div>
</div>
```

#### Accordion

```tsx
<div className="accordion">
  <button aria-expanded={isOpen} aria-controls="section-1">
    传动系统
  </button>
  <div id="section-1" role="region" hidden={!isOpen}>
    ...
  </div>
</div>
```

### Screen Reader Support

#### Live Regions

```tsx
<div aria-live="polite" aria-atomic="true">
  {statusMessage}
</div>
```

- Toast announcements: `aria-live="polite"`
- Loading states: `aria-busy="true"`
- Route changes: Announce page title

#### Visually Hidden

```tsx
<span className="sr-only">加载中</span>
```

- Used for: Icon-only buttons, decorative icons, loading text

### Focus Management

#### Focus Trap (Modal)

```typescript
function useFocusTrap(isActive: boolean, containerRef: RefObject<HTMLElement>) {
  useEffect(() => {
    if (!isActive || !containerRef.current) return;
    const focusable = containerRef.current.querySelectorAll(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    );
    const first = focusable[0] as HTMLElement;
    const last = focusable[focusable.length - 1] as HTMLElement;
    first?.focus();
    // ... trap logic
  }, [isActive]);
}
```

#### Return Focus

- After modal closes: Return focus to trigger element
- After menu closes: Return focus to menu button
- After toast action: Focus on relevant element

---

## Motion & Animation

### Animation Guidelines

1. **Purposeful**: Every animation guides attention or provides feedback
2. **Performant**: Use `transform` and `opacity` only (GPU accelerated)
3. **Consistent**: Same easing curves and durations across the app
4. **Respectful**: Honor `prefers-reduced-motion`

### Common Animations

| Animation | Duration | Easing | Use Case |
|-----------|----------|--------|----------|
| Fade In | 300ms | ease-standard | Content appearance |
| Fade In Up | 400ms | ease-standard | Cards, sections |
| Scale In | 400ms | ease-spring | Modals, popovers |
| Slide In Right | 300ms | ease-standard | Mobile menu, sheets |
| Slide In Up | 400ms | ease-decelerate | Bottom sheets |
| Hover Lift | 300ms | ease-standard | Cards, buttons |
| Press Scale | 100ms | ease-standard | Buttons |
| Progress Fill | 500ms | ease-standard | Progress bars |
| Toast Enter | 300ms | ease-decelerate | Notifications |
| Toast Exit | 200ms | ease-accelerate | Notifications |
| Skeleton Shimmer | 2s | linear | Loading states |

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

All Framer Motion animations should check `useReducedMotion()`:

```tsx
import { useReducedMotion } from 'framer-motion';

function AnimatedComponent() {
  const shouldReduceMotion = useReducedMotion();
  return (
    <motion.div
      animate={shouldReduceMotion ? {} : { opacity: 1, y: 0 }}
    />
  );
}
```

---

**Path**: `/prototype/shadcn/interaction-standards.md`
**Version**: v3.8.0
**Last Updated**: 2026-06-17
