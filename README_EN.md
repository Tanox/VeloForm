# Veloform Bike Configurator

[中文版本 (Chinese Version)](./README.md) | [Project Specs](./docs/README.md) | [Prototype Guide](./docs/prototype-guide.md)

---

## Overview

Veloform is an advanced bicycle configurator built with Next.js, Tailwind CSS, and powered by Supabase. It allows users to browse and customize configuration lists for different types of bicycles, including Road, Mountain (MTB), and Folding bikes.

**Production URL**: [https://veloform.app](https://veloform.app)
**Repository**: [https://github.com/Tanox/VeloForm](https://github.com/Tanox/VeloForm)

---

## Core Features

- **Industrial Luxury Design**: Minimalist and restrained with generous whitespace, clear visual hierarchy, and a single Burnt Sienna brand color, paired with a system SF Pro font stack
- **Dual Theme Support**: Follows the system theme by default (`next-themes` `system`) with manual dark / light switching
- **Real-time Price & Weight Calculation**: Single calculation source in `src/lib/config-totals.ts`
- **Configuration Cloud Sync**: Supabase Postgres with Row Level Security, records isolated by `user_id`
- **Auto Merge on Sign-in**: Loads cloud builds after sign-in and merges them with local drafts by `updatedAt`; local-only drafts are never discarded
- **Bike Categorization**: Seamlessly switch between Road, MTB, and Folding bikes (shortcuts `1` / `2` / `3`)
- **Fully Responsive**: Mobile-first approach with uncompromising desktop aesthetics
- **Multilingual Support**: Built-in `en` / `zh-CN` / `ja` i18n; cycles from the navbar and persists the preference
- **Config Library Management**: Save, load, compare (up to 3), and delete personal builds
- **Smooth Animations**: Micro-interactions powered by Framer Motion, respecting `prefers-reduced-motion`
- **Performance Optimized**: Selective state subscription and `next/dynamic` code splitting for below-the-fold sections
- **Account & Cloud**: Navbar sign-in dialog supports email/password sign-in, sign-up, and sign-out (`src/lib/auth.ts` also exposes `loginWithGoogle`, not yet wired into the dialog); anonymous saves degrade to a clearly-labeled local draft
- **Share & Export**: Share dialog generates a zod-validated `?config=` link (UTF-8 base64 + `encodeURIComponent`) and exports JSON; opening the link restores the build and strips only the `config` parameter (other query params and hash are preserved)
- **Version History**: Up to 10 local snapshots that can be restored
- **Version Traceability**: The footer shows `V{version}· build {yymmddhhmm}`, injected at build time from the single `package.json` version source; no version is shown in the header

---

## Tech Stack

For complete tech stack documentation, see [Architecture Overview](./docs/architecture/overview.md).

| Technology               | Version  | Purpose                                   |
| ------------------------ | -------- | ----------------------------------------- |
| Next.js                  | v14.2.35 | App Router architecture                   |
| React                    | v18.2.0  | UI component library                      |
| TypeScript               | v5.x     | Type safety (strict)                      |
| Zustand                  | v4.5.0   | Global state management (persisted)       |
| zod                      | v4.4.3   | Runtime validation for saves & share links |
| Tailwind CSS             | v3.4.0   | Styling framework + CSS variable tokens   |
| @base-ui/react           | v1.9.0   | Unstyled UI primitives                    |
| Framer Motion            | v10.16.4 | Animations                                |
| Lucide React             | v0.294.0 | Icons                                     |
| next-themes / sonner     | v0.2.1 / v2.0.7 | Theme switching / toast notifications |
| Supabase JS              | v2.45.0  | Postgres database, Auth, RLS              |
| Vitest                   | v3.2.0   | Unit / component testing                  |

---

## Directory Structure

```
src/
├── app/                              # App Router route files
│   ├── layout.tsx                    # Root layout (ThemeProvider / SyncProvider / Toaster)
│   ├── page.tsx                      # Home / Configurator page
│   ├── providers.tsx                 # Global providers (theme + i18n init + ErrorBoundary)
│   ├── globals.css / whimsy.css      # Global style entry & delight styles
│   ├── styles/                       # Generated design token / preflight fragments
│   ├── error.tsx / loading.tsx / not-found.tsx
│   ├── about/ / faq/                 # About and FAQ pages
│   └── library/                      # Configuration library page
├── components/                       # UI components
│   ├── configurator/                 # BuildList, ComponentSelector, SummaryPanel, ComparePanel, ShareModal, VersionHistory...
│   ├── delight/                      # DelightLayer / DelightToast
│   ├── layout/                       # Navbar (+ MobileMenu/NavLinks), Footer, AuthModal, LanguageToggle, SyncProvider, ClientErrorBoundary
│   ├── onboarding/                   # OnboardingGuide and steps
│   ├── sections/                     # Hero / Features / Pricing / PlanCard / Cta
│   └── ui/                           # Shared UI kit (button, card, dialog, dropdown-menu/, select/, Modal, ThemeToggle...)
├── lib/                              # Core logic
│   ├── stores/                       # Zustand: config-store / config-ui-store / compare-store / user-store
│   ├── hooks/                        # useKeyboardShortcuts / use-shared-config / use-client-reduced-motion
│   ├── constants/                    # app.ts (constants & version) / defaults.ts (default builds per bike type)
│   ├── data/                         # component-alternatives.ts + component-details/
│   ├── i18n/                         # index.ts + en/zh-CN/ja aggregators + locales/{en,zh-CN,ja}/* + schema/* + types.ts
│   ├── auth.ts / auth-validators.ts  # Supabase Auth wrapper and input validation
│   ├── supabase.ts / supabase-service.ts # Client (safe fallback) and CRUD for configurations
│   ├── config-service.ts             # Save / delete / share / export orchestration
│   ├── config-sync.ts                # Merge local drafts and cloud builds by updatedAt
│   ├── config-totals.ts              # Single price / weight calculation source
│   ├── config-history.ts             # Local snapshots (max 10)
│   ├── shareable-config.ts           # Share link zod validation & encoding
│   ├── recommended-configs.ts / storage.ts / env.ts / version.ts / utils.ts / toast.ts / logger.ts
├── types/                            # TypeScript types
└── middleware.ts                     # Security headers (CSP / HSTS etc.)
supabase/migrations/                  # DB migrations (schema / RLS hardening / numeric precision)
scripts/                              # Maintenance scripts
prototype/                            # High-fidelity prototype (split into fragments)
docs/                                 # Specs, architecture, API, user and deployment docs (start at docs/README.md)
```

For detailed development guidelines, see [docs/PROJECT_GUIDELINES.md](docs/PROJECT_GUIDELINES.md).

---

## Quick Start

### Prerequisites

- Node.js 20 (`.nvmrc` = `20`, aligned with CI)
- npm (lockfile included)
- Supabase project (Postgres database + Auth + Row Level Security)

### Installation

1. **Clone the repository**:

   ```bash
   git clone https://github.com/Tanox/VeloForm.git
   cd VeloForm
   ```

2. **Install dependencies**:

   ```bash
   npm ci
   ```

3. **Configure environment variables**:

   ```bash
   cp .env.example .env
   # Edit .env and fill in your Supabase URL and anon key
   ```

   Required variables are `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`; leaving placeholders makes the app fall back to local-only mode. `APP_URL` and `SUPABASE_SERVICE_ROLE_KEY` in `.env.example` are reserved and not read by current code; `NEXT_PUBLIC_GA_MEASUREMENT_ID` is optional and only loads GA4 in production via `src/components/google-analytics.tsx` when the ID is valid — see [Environment Configuration](./docs/deployment/environments.md).

4. **Start development server**:

   ```bash
   npm run dev
   ```

5. **Open the app**:
   Visit `http://localhost:3000` in your browser

### Supabase Configuration

1. Go to [Supabase Dashboard](https://supabase.com/dashboard)
2. Create a new project
3. In the SQL Editor, run every migration under `supabase/migrations/` in filename order
4. Enable Email auth in **Authentication → Providers** (the `loginWithGoogle` helper exists in `src/lib/auth.ts` but is not wired into the dialog; enable Google only if you plan to use it)
5. Configure Site URL / Redirect URLs in **Authentication → URL Configuration**
6. Copy the Project URL and anon public key from **Project Settings → API** into `.env`

### Main Workflows

1. **Build a bike**: pick Road / MTB / Fold on the home page (shortcuts `1` / `2` / `3`), open a component from the build list and choose an alternative; cost and weight update live.
2. **Save a build**: click Save in the summary panel or press `S`. Guests (or unconfigured cloud) get a local draft with a hint; signed-in users write to Supabase and receive a cloud id. Press `R` to reset the current bike type to defaults.
3. **Library**: visit `/library` to review builds, compare up to 3, load one back into the configurator, or delete one.
4. **Share**: open Share from the summary panel to generate a `/?config=<encoded>` link and export JSON; recipients get the configuration restored automatically.
5. **Version history**: view up to 10 local snapshots and restore one to the current build.
6. **Sign in & sync**: email/password sign-in, sign-up, and sign-out via the navbar dialog. Cloud and local builds merge by `updatedAt`; local-only drafts are preserved.

See the [User Guide](./docs/user/user-guide.md), [Feature Modules](./docs/product/feature-modules.md) and [Installation Guide](./docs/deployment/installation.md) for details.

### FAQ

| Question                       | Short answer                                                                                                                        |
| :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| Do I need an account?          | No. Guests can configure, compute cost/weight, save locally, compare and share; only cloud sync requires sign-in.                   |
| Are the prices real?           | No. They are simulated build costs for comparison, not commercial quotes.                                                           |
| Which languages are supported? | `en` / `zh-CN` / `ja`, cycled from the navbar and persisted in the browser (`veloform-language`).                                   |
| Why is a share link invalid?   | Links contain an encoded config capped at 10,000 characters; truncation, edits or old versions fail validation. Generate a new one. |
| Can I lose my builds?          | Guest data lives in localStorage and is lost when browser data is cleared; signed-in builds are isolated by `user_id` in Supabase.  |
| Does it work offline?          | No full offline support; pages and cloud features need network access.                                                              |

More questions and troubleshooting: [FAQ & Troubleshooting](./docs/user/faq-troubleshooting.md).

---

## Available Scripts

| Command                      | Description                                        |
| ---------------------------- | -------------------------------------------------- |
| `npm run dev`                | Start development server (port 3000)               |
| `npm run build`              | Build for production (`.next/`)                    |
| `npm run build:tmp`          | Build into `.tmp/next/build`                       |
| `npm run start`              | Start production server                            |
| `npm run lint` / `lint:fix`  | Run ESLint / auto-fix                              |
| `npm run typecheck`          | TypeScript type check (`tsc --noEmit`)             |
| `npm run format` / `format:check` | Prettier format / check                       |
| `npm run test`               | Run unit tests (Vitest)                            |
| `npm run test:coverage`      | Run tests with coverage report                     |
| `npm run check`              | `typecheck` + `lint` + `test`                      |
| `npm run split:styles`       | Regenerate `src/app/styles/` fragments             |
| `npm run split:prototype`    | Regenerate `prototype/` fragments                  |
| `npm run clean:tmp`          | Clear `.tmp/` (keep the directory itself)          |

---

## Project Guidelines

For development conventions, branch and commit rules, testing requirements, and documentation policy, see:

- **[docs/README.md](./docs/README.md)** - Specifications index (start here)
- **[docs/PROJECT_GUIDELINES.md](./docs/PROJECT_GUIDELINES.md)** - Project development guidelines
- **[docs/design/ui-design-system.md](./docs/design/ui-design-system.md)** - UI Design System
- **[docs/prototype-guide.md](./docs/prototype-guide.md)** - Prototype documentation
- **[docs/design/design-review.md](./docs/design/design-review.md)** - Design Review (historical snapshot)

---

## Deployment

This project supports the following deployment platforms:

- **Vercel**: Recommended platform, zero-config automatic deployment
- **EdgeOne Pages**: Tencent Cloud edge deployment solution

For deployment guides, see [Environment Configuration](./docs/deployment/environments.md) and [Installation & Deployment Guide](./docs/deployment/installation.md).

---

## Contributing

Contributions are welcome! Please submit Issues and Pull Requests.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Create a Pull Request

Before submitting, please ensure:

- All tests pass (`npm run test`)
- Lint checks pass (`npm run lint`)
- Follow the [coding standards](./docs/development/coding-standards.md)

---

## License

MIT License — see [LICENSE](./LICENSE).

---

## Version

Current version: **v4.4.16**
Last updated: 2026-12-30

For detailed changelog, see [CHANGELOG.md](./CHANGELOG.md).
