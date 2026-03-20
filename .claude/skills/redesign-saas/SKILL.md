---
name: redesign-saas
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with vertical sidebar navigation, consistent spacing, and a polished professional look. Use this skill when the user wants to modernize or redesign the app layout.
---

# SaaS UI Redesign Skill

This skill transforms a Vue 3 application from a horizontal top-nav layout into a modern SaaS-style interface with a vertical sidebar, consistent design tokens, and polished professional styling.

## Mandatory Delegation Rule

**You MUST delegate ALL .vue file creation and modification to the `vue-expert` subagent.** Do not edit .vue files directly. Provide the vue-expert agent with:
1. The exact file path to create/modify
2. The full design spec from this skill
3. The current file contents (or tell it to read the file)

## Redesign Scope

The redesign touches these files (in order):

1. **`client/src/App.vue`** — Layout shell: replace top-nav with sidebar + top bar
2. **`client/src/components/FilterBar.vue`** — Move into the top bar area
3. **Individual view files** — Adjust any view-specific layout assumptions
4. **`client/src/components/ProfileMenu.vue`** — Relocate to sidebar footer
5. **`client/src/components/LanguageSwitcher.vue`** — Relocate to sidebar or top bar

## Architecture: Target Layout

```
┌──────────────────────────────────────────────────┐
│ ┌─────────┐ ┌──────────────────────────────────┐ │
│ │         │ │  Top Bar (FilterBar + actions)    │ │
│ │         │ ├──────────────────────────────────┤ │
│ │ Sidebar │ │                                  │ │
│ │  240px  │ │   <router-view />                │ │
│ │  fixed  │ │   (scrollable content area)      │ │
│ │         │ │                                  │ │
│ │         │ │                                  │ │
│ │         │ │                                  │ │
│ ├─────────┤ │                                  │ │
│ │ Profile │ │                                  │ │
│ └─────────┘ └──────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

### Structural HTML (App.vue template target)

```html
<div class="app-layout">
  <!-- Sidebar -->
  <aside class="sidebar">
    <div class="sidebar-header">
      <h1 class="sidebar-logo">{{ t('nav.companyName') }}</h1>
      <span class="sidebar-subtitle">{{ t('nav.subtitle') }}</span>
    </div>

    <nav class="sidebar-nav">
      <router-link v-for="link in navLinks" :key="link.path"
        :to="link.path"
        :class="['nav-item', { active: $route.path === link.path }]">
        <span class="nav-icon"><!-- SVG icon --></span>
        <span class="nav-label">{{ link.label }}</span>
      </router-link>
    </nav>

    <div class="sidebar-footer">
      <LanguageSwitcher />
      <ProfileMenu ... />
    </div>
  </aside>

  <!-- Main area -->
  <div class="main-area">
    <header class="top-bar">
      <FilterBar />
      <!-- Optional: breadcrumb, search, notifications -->
    </header>

    <main class="content-area">
      <router-view />
    </main>
  </div>
</div>
```

## Design Tokens

Use CSS custom properties on `:root` for consistency. Every color, spacing, and radius value should come from these tokens.

```css
:root {
  /* Sidebar */
  --sidebar-width: 240px;
  --sidebar-bg: #0f172a;
  --sidebar-text: #94a3b8;
  --sidebar-text-hover: #e2e8f0;
  --sidebar-active-bg: rgba(59, 130, 246, 0.15);
  --sidebar-active-text: #3b82f6;
  --sidebar-border: rgba(255, 255, 255, 0.06);

  /* Top bar */
  --topbar-height: 56px;
  --topbar-bg: #ffffff;
  --topbar-border: #e2e8f0;

  /* Content area */
  --content-bg: #f8fafc;
  --content-padding: 1.5rem;
  --content-max-width: 1400px;

  /* Cards */
  --card-bg: #ffffff;
  --card-border: #e2e8f0;
  --card-radius: 10px;
  --card-padding: 1.25rem;
  --card-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);

  /* Typography */
  --font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-muted: #64748b;
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 0.938rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;

  /* Spacing scale */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;

  /* Status colors (keep existing) */
  --color-success: #059669;
  --color-success-bg: #d1fae5;
  --color-warning: #ea580c;
  --color-warning-bg: #fed7aa;
  --color-danger: #dc2626;
  --color-danger-bg: #fecaca;
  --color-info: #2563eb;
  --color-info-bg: #dbeafe;

  /* Interactive */
  --color-primary: #3b82f6;
  --color-primary-hover: #2563eb;
  --color-primary-light: #eff6ff;
  --transition-fast: 0.15s ease;
  --transition-normal: 0.2s ease;
}
```

## Sidebar Specification

### Dimensions & Layout
- Width: `240px`, fixed position, full viewport height
- Background: `var(--sidebar-bg)` (#0f172a dark slate)
- Display: flex, flex-direction: column

### Sidebar Header
- Padding: `1.5rem`
- Logo: font-size `1.25rem`, font-weight 700, color `#ffffff`
- Subtitle: font-size `0.75rem`, color `var(--sidebar-text)`, margin-top `0.25rem`
- Bottom border: `1px solid var(--sidebar-border)`

### Navigation Items
- Padding: `0.5rem 1rem` (section), items stacked vertically
- Each nav-item: `display: flex`, `align-items: center`, `gap: 0.75rem`
- Padding per item: `0.625rem 1rem`
- Border-radius: `8px`
- Font-size: `var(--text-sm)`, font-weight: 500
- Default color: `var(--sidebar-text)`
- Hover: `color: var(--sidebar-text-hover)`, `background: rgba(255, 255, 255, 0.04)`
- Active: `color: var(--sidebar-active-text)`, `background: var(--sidebar-active-bg)`

### Navigation Icons
Each nav item must have an inline SVG icon (20x20, stroke-based, 1.5px stroke). Use these icons:

| Route | Label | Icon description |
|-------|-------|-----------------|
| `/` | Overview | Grid/dashboard (4 squares) |
| `/inventory` | Inventory | Box/package |
| `/orders` | Orders | Clipboard with list |
| `/spending` | Finance | Dollar sign in circle |
| `/demand` | Demand Forecast | Trending-up line chart |
| `/restocking` | Restocking | Refresh/rotate arrows |
| `/reports` | Reports | Bar chart |

Use `currentColor` for stroke so the color inherits from the parent nav-item state.

### Sidebar Footer
- Margin-top: auto (pushes to bottom)
- Padding: `1rem 1.5rem`
- Border-top: `1px solid var(--sidebar-border)`
- Contains: LanguageSwitcher and ProfileMenu
- ProfileMenu should show avatar + name + role in a compact row

## Top Bar Specification

- Height: `var(--topbar-height)` (56px)
- Background: `var(--topbar-bg)` (white)
- Border-bottom: `1px solid var(--topbar-border)`
- Display: flex, align-items: center
- Padding: `0 var(--content-padding)`
- Contains the FilterBar component (adapted to horizontal compact layout)
- Position: sticky, top: 0, z-index: 50

## Content Area Specification

- Margin-left: `var(--sidebar-width)` (pushed right by sidebar)
- Background: `var(--content-bg)`
- Min-height: `100vh`
- Padding: `var(--content-padding)`
- The `<main>` inside should have `max-width: var(--content-max-width)` and be centered

## Global Style Updates

### Cards
Update the existing `.card` class to use tokens:
```css
.card {
  background: var(--card-bg);
  border-radius: var(--card-radius);
  padding: var(--card-padding);
  border: 1px solid var(--card-border);
  box-shadow: var(--card-shadow);
  margin-bottom: var(--space-5);
}
```

### Stat Cards
Keep the existing `.stats-grid` but ensure consistent gap: `var(--space-5)`

### Tables
- Keep existing table styles
- Ensure `th` uses `var(--text-xs)` and `td` uses `var(--text-sm)`

### Page Headers
```css
.page-header {
  margin-bottom: var(--space-6);
}
.page-header h2 {
  font-size: var(--text-2xl);
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.025em;
}
.page-header p {
  color: var(--text-muted);
  font-size: var(--text-sm);
  margin-top: var(--space-1);
}
```

## Step-by-Step Execution Plan

### Step 1: Update App.vue (delegate to vue-expert)
1. Replace the `<template>` with the sidebar + main-area layout structure
2. Replace `<style>` section: remove `.top-nav`, `.nav-container`, `.nav-tabs` styles; add sidebar, top-bar, content-area, and design token CSS
3. Keep ALL script logic unchanged (tasks, profile, etc.)
4. Add `navLinks` computed array in setup() that maps routes to labels
5. Add inline SVG icons for each nav item
6. Move ProfileMenu and LanguageSwitcher into sidebar footer

### Step 2: Update FilterBar.vue (delegate to vue-expert)
1. Adapt to fit horizontally in the top bar (compact layout)
2. Reduce vertical padding, use smaller font sizes
3. Ensure dropdowns don't overflow the top bar

### Step 3: Verify each view (delegate to vue-expert)
1. Check that page-header, stats-grid, card, table styles still render correctly
2. Adjust any hardcoded max-width or padding that conflicts with the new layout
3. No view should set its own background color on the outermost div

### Step 4: Test with Playwright
After all changes, use Playwright MCP tools to:
1. Navigate to each route and take a screenshot
2. Verify sidebar highlights the correct active route
3. Verify filters in the top bar still work
4. Verify modals (profile, tasks) still open correctly

## Rules

- **DO NOT remove any existing functionality** — this is purely a layout/styling change
- **DO NOT change any `<script>` logic** unless required by the template restructuring (e.g., adding navLinks)
- **Keep all existing CSS class names** that views depend on (.card, .card-header, .badge, .stats-grid, etc.) — only update their values to use design tokens
- **Use CSS custom properties** everywhere — no hardcoded color or spacing values in new code
- **Preserve responsive behavior** — sidebar can collapse to icons-only on small screens (optional enhancement)
- **No emojis** in the UI
- **Test against running app** at http://localhost:3000 after changes
