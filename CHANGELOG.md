# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.8.0]
### Added
- Migrated backend from Firebase to Supabase (Postgres + Row Level Security)
- Added `src/lib/supabase.ts` client configuration
- Added `src/lib/supabase-service.ts` data service layer
- Added `supabase/migrations/20260619000000_initial_schema.sql` for database schema

### Changed
- Replaced Firebase Auth with Supabase Auth
- Replaced Firestore data operations with Supabase Postgres queries
- Updated `package.json` dependencies: removed `firebase`, added `@supabase/supabase-js`
- Updated `env.ts` to validate `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- Updated all openspec documentation to reference Supabase instead of Firebase/Firestore

### Removed
- Removed `src/lib/firebase.ts`
- Removed `src/lib/firebase-service.ts`
- Removed `firestore.rules` (replaced by Supabase RLS policies)

## [3.7.0]
### Added
- Added `ComparePanel.tsx` for side-by-side configuration comparison
- Added `CostBreakdownChart.tsx` for visual cost analysis
- Added `onboarding-guide.md` prototype documentation

### Changed
- Updated `BUILD_LIST.tsx` to support component comparison
- Improved `SummaryPanel.tsx` with enhanced cost and weight display
- Updated component detail modal with richer specification display

## [3.6.0]
### Added
- Added complete light/dark mode theming support with CSS variables
- Added `ThemeToggle.tsx` component for theme switching
- Added dark mode gradient mesh background
- Added `Footer.tsx` component with version number display

### Changed
- Updated Tailwind config with `darkMode: 'class'` for next-themes compatibility
- Refactored color system to use CSS variables for theme switching
- Updated `providers.tsx` to use next-themes ThemeProvider
- Unified version numbers across all code files to v3.6.0

### Fixed
- Fixed light/dark mode toggle not working properly
- Fixed color inconsistencies between light and dark modes

## [3.5.0]
### Added
- Added Footer component with version number display
- Added complete light/dark mode theming support
- Added CSS variables for theming system
- Added dark mode gradient mesh background

### Changed
- Updated Tailwind config with darkMode: 'class' for next-themes compatibility
- Refactored color system to use CSS variables for theme switching
- Updated gradient-mesh and noise-bg utilities for light mode compatibility
- Updated Navbar styling for better dark mode support
- Updated providers.tsx to use next-themes ThemeProvider
- Updated openspec documentation to reflect latest changes

### Fixed
- Fixed light/dark mode toggle not working properly
- Fixed color inconsistencies between light and dark modes

## [3.4.1]
### Added
- Added component detail modal with i18n support
- Added new translation keys for component details and reviews
- Created modular data structure in `src/lib/data/` directory

### Changed
- Refactored `mock-data.ts` into modular structure:
  - `src/lib/data/component-details.ts` - Detailed component information
  - `src/lib/data/component-alternatives.ts` - Component alternatives
  - `src/lib/data/index.ts` - Exports
- Updated `ComponentDetailModal.tsx` to use i18n translations
- Updated `BuildList.tsx` to use i18n translations
- Fixed TypeScript type issues in `firebase-service.ts` (replaced `any` with proper types)
- Updated `README.md` and `README_EN.md` directory structure documentation
- Updated `openspec/SPEC.md` to reflect current project structure
- Updated `openspec/PROJECT_GUIDELINES.md` (removed Angular references)
- Updated `openspec/architecture/data-flow.md` (removed Angular references)
- Updated UI component inventory in `openspec/SPEC.md`

### Fixed
- Removed hardcoded English text from `ComponentDetailModal.tsx`
- Added missing i18n translation keys for component detail page
- Fixed `any` type usage in `firebase-service.ts` for better type safety

## [3.4.0]
### Changed
- Unified version numbers across all code files to v3.4.0.
- Simplified file header format from "重构版本 vX.Y.Z" to "vX.Y.Z".
- Updated package.json version to 3.4.0.
- Updated APP_INFO version constant to 3.4.0.

## [3.3.0]
### Changed
- Restructured project to feature-based architecture.
- Moved core services to `src/app/core/services/`.
- Moved state management to `src/app/core/stores/`.
- Moved models to `src/app/core/models/`.
- Moved constants to `src/app/core/constants/`.
- Created feature modules for configurator and navbar.
- Added backward-compatible alias files for old import paths.

## [3.2.0]
### Added
- New SVG logo and favicon with bicycle frame geometry design.
- Component selector modal dialog for editing bike parts.
- Notification system with toast-style notifications.
- Confirm dialog service for user confirmation prompts.
- Loading indicator component for async operations.
- ConfigStore and ConfigService for centralized state management.
- Routing system with /config/:id route for sharing builds.
- Enhanced type definitions with complete JSDoc comments.

## [3.1.1]
### Fixed
- Synchronized version numbers across SPEC.md and index.html title tag.

## [3.1.0]
### Added
- Created `app.constants.ts` to separate logic from default data arrays.
- Implemented language toggle within navigation UI.

## [3.0.0]
### Added
- Integrated Three.js 3D model visualizer in the preview component replacing the SVG mock.
- Full Firebase configurations library: save, view, edit, and delete functions.
- Centralized component database via Firestore instead of local constants.

## [2.0.0]
### Changed
- Refactored components to fully embrace Angular v21 Zoneless pattern.
- Extracted strings to i18n service supporting English and Chinese.
- Injected semantic DOM IDs for core containers matching conventions.
- Included comprehensive JSON-LD structure in document header.
- Updated to latest architectural specification standard.

## [1.0.0]
### Added
- Initial setup of Veloform Bike Configurator.
- Firebase integration for cloud configurations sync.
- Tailwind CSS Sophisticated Dark themed interface.
- Responsive layout with Sidebar, Preview Canvas, and Configuration List.
- Support for Road, MTB, and Fold categories.
