# Veloform Component Library Specification

> **Path**: `/prototype/shadcn/component-library.md`
> **Version**: v3.8.0
> **Updated**: 2026-06-17

---

## Component Hierarchy

```
Components
├── L1: Foundation (shadcn/ui primitives)
│   ├── Button, Input, Card, Badge, Toast
│   ├── Dialog, Sheet, AlertDialog
│   ├── Tabs, Tooltip, DropdownMenu
│   ├── Select, Checkbox, Switch, Slider, RadioGroup
│   ├── Progress, ScrollArea, Accordion, Avatar, Separator
│   └── Label, Textarea, Popover, Alert, Skeleton
├── L2: Composite (shadcn + custom composition)
│   ├── Form (Label + Input + ErrorMessage)
│   ├── DataTable (Table + Pagination + Sorting)
│   ├── CommandPalette (Command + Dialog)
│   └── FilterBar (Input + Select + Badge)
├── L3: Business (Veloform domain-specific)
│   ├── BikeTypeSelector
│   ├── ComponentSelector
│   ├── BuildList
│   ├── SummaryPanel
│   ├── CostBreakdownChart
│   ├── RecommendedConfigs
│   ├── ComparePanel
│   ├── ShareModal
│   └── OnboardingGuide
└── L4: Sections (Page-level sections)
    ├── HeroSection
    ├── FeaturesSection
    ├── PricingSection
    └── CTASection
```

---

## L1: Foundation Components

### Button

**Source**: `shadcn/ui` + `@base-ui/react/button`

**Variants**:

| Variant | Class | Usage |
|---------|-------|-------|
| `default` | `bg-primary text-primary-foreground` | Primary actions |
| `gradient` | `bg-gradient-to-r from-[#0071E3] via-[#34C759] to-[#AF52DE]` | Hero CTAs, premium actions |
| `outline` | `border-border bg-background` | Secondary actions |
| `secondary` | `bg-surface-tertiary text-foreground` | Tertiary actions |
| `ghost` | `hover:bg-muted` | Navigation links |
| `destructive` | `bg-destructive/10 text-destructive` | Danger actions |
| `link` | `text-primary underline-offset-4` | Text links |

**Sizes**:

| Size | Height | Padding | Usage |
|------|--------|--------|-------|
| `xs` | 28px | 8px | Dense UI, tags |
| `sm` | 36px | 12px | Compact forms |
| `default` | 40px | 20px | Standard buttons |
| `lg` | 48px | 24px | Hero CTAs |
| `icon` | 40px | 0 | Icon-only buttons |

**Code Example**:

```tsx
import { Button } from '@/components/ui/button';

<Button variant="gradient" size="lg">
  开始配置
</Button>

<Button variant="outline" size="sm">
  取消
</Button>

<Button variant="ghost" size="icon">
  <Settings className="h-4 w-4" />
</Button>
```

---

### Card

**Source**: `shadcn/ui` + custom extensions

**Structure**:

```tsx
<Card>
  <CardHeader>
    <CardTitle>配置清单</CardTitle>
    <CardDescription>6 个组件</CardDescription>
  </CardHeader>
  <CardContent>
    {/* Component list */}
  </CardContent>
  <CardFooter>
    <Button>保存</Button>
  </CardFooter>
</Card>
```

**Variants**:

| Variant | Border | Shadow | Background | Usage |
|---------|--------|--------|-----------|-------|
| `default` | 1px `--border-light` | `--shadow-sm` | `--bg-secondary` | Standard cards |
| `elevated` | 1px `--border-light` | `--shadow-md` | `--bg-primary` | Featured content |
| `interactive` | 2px transparent | `--shadow-sm` | `--bg-secondary` | Hoverable cards |
| `active` | 2px `--primary` | `--shadow-glow` | `--bg-primary` | Selected state |

**Hover States**:
- Interactive: `hover:border-primary/30 hover:shadow-md hover:-translate-y-0.5`
- Transition: `300ms cubic-bezier(0.4, 0, 0.2, 1)`

---

### Input

**Source**: `shadcn/ui`

**States**:

| State | Border | Ring | Background |
|-------|--------|------|-----------|
| Default | `--border` | none | `--bg-primary` |
| Focus | `--primary` | `ring-2 ring-primary/20` | `--bg-primary` |
| Error | `--destructive` | `ring-2 ring-destructive/20` | `--bg-primary` |
| Disabled | `--border` | none | `--muted` |
| Read-only | `--border` | none | `--secondary` |

**Code Example**:

```tsx
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';

<div className="space-y-2">
  <Label htmlFor="configName">配置名称</Label>
  <Input id="configName" placeholder="我的公路车" />
  <p className="text-sm text-muted-foreground">给你的配置起个名字</p>
</div>
```

---

### Badge

**Source**: `shadcn/ui`

**Variants**:

| Variant | Background | Text | Usage |
|---------|-----------|------|-------|
| `default` | `--primary` | `--primary-foreground` | Primary tags |
| `secondary` | `--secondary` | `--secondary-foreground` | Neutral tags |
| `outline` | transparent | `--foreground` | Bordered tags |
| `accent` | `rgba(52,199,89,0.1)` | `--accent` | Success tags |
| `destructive` | `rgba(255,59,48,0.1)` | `--destructive` | Error tags |

---

### Dialog / Modal

**Source**: `shadcn/ui` + `@radix-ui/react-dialog`

**Anatomy**:

```tsx
<Dialog>
  <DialogTrigger asChild>
    <Button>打开</Button>
  </DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>选择组件</DialogTitle>
      <DialogDescription>从下方选项中选择一个组件</DialogDescription>
    </DialogHeader>
    <DialogBody>{/* Options */}</DialogBody>
    <DialogFooter>
      <Button variant="outline">取消</Button>
      <Button>确认</Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

**Animation**:
- Overlay: `fadeIn 200ms`
- Content: `scaleIn 300ms cubic-bezier(0.34, 1.56, 0.64, 1)`
- Exit: reverse animations

---

### Toast (Sonner)

**Source**: `sonner` + shadcn wrapper

**Types**:

| Type | Icon | Duration | Position |
|------|------|----------|----------|
| Success | `CheckCircle2` | 4000ms | top-right |
| Error | `XCircle` | 6000ms | top-right |
| Warning | `AlertTriangle` | 5000ms | top-right |
| Info | `Info` | 4000ms | top-right |

**Code Example**:

```tsx
import { toast } from 'sonner';

toast.success('配置已保存', {
  description: '你的公路车配置已保存到云端',
  action: { label: '查看', onClick: () => router.push('/library') }
});
```

---

### Tabs

**Source**: `shadcn/ui` + `@radix-ui/react-tabs`

**Variants**:

| Variant | Style |
|---------|-------|
| `default` | Underline indicator |
| `pills` | Pill-shaped active tab |
| `segmented` | iOS-style segmented control |

---

### Tooltip

**Source**: `shadcn/ui` + `@radix-ui/react-tooltip`

**Delay**: 300ms enter, 0ms leave
**Animation**: `fadeIn 150ms`

---

### Select

**Source**: `shadcn/ui` + `@radix-ui/react-select`

**Anatomy**:

```tsx
<Select>
  <SelectTrigger className="w-[240px]">
    <SelectValue placeholder="选择组件" />
  </SelectTrigger>
  <SelectContent>
    <SelectGroup>
      <SelectLabel>传动系统</SelectLabel>
      <SelectItem value="d1">Shimano Dura-Ace</SelectItem>
      <SelectItem value="d2">SRAM Red AXS</SelectItem>
    </SelectGroup>
  </SelectContent>
</Select>
```

---

## L2: Composite Components

### Form

**Composition**: Label + Input + ErrorMessage + HelperText

```tsx
interface FormFieldProps {
  label: string;
  name: string;
  type?: 'text' | 'email' | 'password' | 'number';
  placeholder?: string;
  helperText?: string;
  error?: string;
  required?: boolean;
  disabled?: boolean;
}

function FormField({ label, name, error, helperText, ...props }: FormFieldProps) {
  return (
    <div className="space-y-2">
      <Label htmlFor={name} className={error ? 'text-destructive' : ''}>
        {label}
        {props.required && <span className="text-destructive ml-1">*</span>}
      </Label>
      <Input id={name} name={name} aria-invalid={!!error} {...props} />
      {error && <p className="text-sm text-destructive">{error}</p>}
      {helperText && !error && <p className="text-sm text-muted-foreground">{helperText}</p>}
    </div>
  );
}
```

---

### DataTable

**Composition**: Table + Pagination + Sorting + Filtering

**Features**:
- Sortable headers with click indicator
- Row hover highlight
- Pagination with "Showing X of Y"
- Column visibility toggle
- Empty state with illustration

---

## L3: Business Components

### BikeTypeSelector

**Props**:

```tsx
interface BikeTypeSelectorProps {
  activeType: BikeType;
  onTypeChange: (type: BikeType) => void;
}
```

**Structure**:
- 3-column grid (1-column mobile)
- Each card: icon, title, description, active indicator
- Animation: `whileHover={{ scale: 1.02, y: -4 }}`, `whileTap={{ scale: 0.98 }}`
- Active state: gradient border + glow shadow + top accent line

**Code**:

```tsx
export function BikeTypeSelector({ activeType, onTypeChange }: BikeTypeSelectorProps) {
  const types: BikeType[] = ['Road', 'MTB', 'Fold'];
  const info = { Road: { icon: Wind, label: '公路车', desc: '...', gradient: 'from-blue-500 to-cyan-400' }, ... };
  
  return (
    <div className="grid grid-cols-1 sm:grid-cols-3 gap-4" role="tablist">
      {types.map((type) => (
        <motion.button
          key={type}
          onClick={() => onTypeChange(type)}
          className={cn(
            'relative p-6 rounded-2xl text-left border-2 transition-all',
            activeType === type
              ? 'border-primary shadow-glow bg-primary/5'
              : 'border-border-light hover:border-primary/30 bg-secondary'
          )}
          whileHover={{ scale: 1.02, y: -4 }}
          whileTap={{ scale: 0.98 }}
        >
          <div className={cn('w-14 h-14 rounded-xl flex items-center justify-center mb-4',
            activeType === type ? 'bg-primary text-white' : 'bg-muted text-muted-foreground'
          )}>
            <info[type].icon className="w-7 h-7" />
          </div>
          <h3 className="text-xl font-bold">{info[type].label}</h3>
          <p className="text-sm text-muted-foreground mt-1">{info[type].desc}</p>
        </motion.button>
      ))}
    </div>
  );
}
```

---

### BuildList

**Props**:

```tsx
interface BuildListProps {
  components: ConfigComponent[];
  onSelectComponent: (category: string) => void;
}
```

**Structure**:
- Card container with header (title + count)
- Vertical list of component items
- Each item: icon, name, brand, price, chevron
- Progress bar at bottom
- Empty state when no components

**Item Animation**:
- Stagger entrance: `delay: index * 0.05`
- Hover: border color change + subtle shadow
- Active: primary border + ring

---

### SummaryPanel

**Props**:

```tsx
interface SummaryPanelProps {
  configName: string;
  totalPrice: number;
  totalWeight: number;
  progress: number; // 0-100
  onSave: () => void;
  onShare: () => void;
}
```

**Structure**:
- Sticky positioning (top: 80px)
- Config name display
- 2-column stats grid (price + weight)
- Progress bar with percentage
- Action buttons (Save + Share)
- Price uses tabular-nums for alignment

---

### ComponentSelector (Modal)

**Props**:

```tsx
interface ComponentSelectorProps {
  category: string;
  options: ComponentOption[];
  selectedId: string;
  onSelect: (id: string) => void;
  onClose: () => void;
}
```

**Structure**:
- Dialog overlay with blur backdrop
- Title: "选择{category}"
- Scrollable option list
- Each option: radio-style check + name + brand + specs + price
- Selected state: primary border + tinted background

---

### CostBreakdownChart

**Props**:

```tsx
interface CostBreakdownChartProps {
  components: { name: string; price: number; category: string }[];
}
```

**Structure**:
- Horizontal bar chart or donut chart
- Color-coded by category
- Hover shows exact price and percentage
- Total displayed in center (donut) or top (bar)

---

### RecommendedConfigs

**Props**:

```tsx
interface RecommendedConfigsProps {
  configs: RecommendedConfiguration[];
  onSelect: (config: RecommendedConfiguration) => void;
}
```

**Structure**:
- 2-column grid (1-column mobile)
- Each card: tags, name, description, price/weight meta
- Hover: lift + shadow increase
- Tags: primary/accent/secondary variants

---

### ShareModal

**Props**:

```tsx
interface ShareModalProps {
  configId: string;
  configName: string;
  isOpen: boolean;
  onClose: () => void;
}
```

**Structure**:
- Dialog with share options
- Copy link button with feedback
- Social share buttons (if applicable)
- QR code option (future)
- Shareable URL preview

---

### OnboardingGuide

**Props**:

```tsx
interface OnboardingGuideProps {
  onComplete: () => void;
  onSkip: () => void;
}
```

**Structure**:
- Multi-step carousel
- Each step: illustration, title, description
- Step indicators (dots)
- Skip and Next/Complete buttons
- LocalStorage persistence of completion state

---

## L4: Page Sections

### HeroSection

**Layout**:
- Full-width gradient background
- Centered text content
- Badge above title
- Title with gradient text highlight
- Subtitle paragraph
- CTA button group (primary + secondary)
- Decorative illustration/animation below

**Responsive**:
- Mobile: smaller title, stacked CTAs
- Desktop: larger title, side-by-side CTAs

---

### FeaturesSection

**Layout**:
- 3-column grid of feature cards
- Each card: icon, title, description
- Cards have subtle background and hover lift

---

### PricingSection

**Layout**:
- 3-tier pricing cards
- Middle card highlighted (elevated + primary accent)
- Each card: tier name, price, features list, CTA button

---

## Component Mapping to shadcn/ui

| Veloform Component | shadcn/ui Source | Customization |
|-------------------|------------------|---------------|
| Button | `@base-ui/react/button` + CVA | Added gradient variant, glow shadow |
| Card | `@radix-ui/react-card` | Added interactive/active variants |
| Dialog | `@radix-ui/react-dialog` | Custom animation, blur backdrop |
| Input | `@radix-ui/react-input` | Apple-style focus ring |
| Select | `@radix-ui/react-select` | Custom styling |
| Tabs | `@radix-ui/react-tabs` | Pill variant added |
| Tooltip | `@radix-ui/react-tooltip` | Custom delay |
| Toast | `sonner` | Position top-right |
| Badge | Custom | Added accent variant |
| Skeleton | `@radix-ui/react-skeleton` | Custom shimmer |

---

**Path**: `/prototype/shadcn/component-library.md`
**Version**: v3.8.0
**Last Updated**: 2026-06-17
