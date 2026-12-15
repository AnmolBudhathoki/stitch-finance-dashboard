---
name: Luminous Midnight Finance
colors:
  surface: '#0d1322'
  surface-dim: '#0d1322'
  surface-bright: '#33394a'
  surface-container-lowest: '#080e1d'
  surface-container-low: '#151b2b'
  surface-container: '#191f2f'
  surface-container-high: '#242a3a'
  surface-container-highest: '#2f3445'
  on-surface: '#dde2f8'
  on-surface-variant: '#bbcabf'
  inverse-surface: '#dde2f8'
  inverse-on-surface: '#2a3040'
  outline: '#86948a'
  outline-variant: '#3c4a42'
  surface-tint: '#4edea3'
  primary: '#4edea3'
  on-primary: '#003824'
  primary-container: '#10b981'
  on-primary-container: '#00422b'
  inverse-primary: '#006c49'
  secondary: '#bdc2ff'
  on-secondary: '#131e8c'
  secondary-container: '#2f3aa3'
  on-secondary-container: '#a8afff'
  tertiary: '#f9bd22'
  on-tertiary: '#402d00'
  tertiary-container: '#ce9a00'
  on-tertiary-container: '#4a3500'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#6ffbbe'
  primary-fixed-dim: '#4edea3'
  on-primary-fixed: '#002113'
  on-primary-fixed-variant: '#005236'
  secondary-fixed: '#e0e0ff'
  secondary-fixed-dim: '#bdc2ff'
  on-secondary-fixed: '#000767'
  on-secondary-fixed-variant: '#2f3aa3'
  tertiary-fixed: '#ffdf9f'
  tertiary-fixed-dim: '#f9bd22'
  on-tertiary-fixed: '#261a00'
  on-tertiary-fixed-variant: '#5c4300'
  background: '#0d1322'
  on-background: '#dde2f8'
  surface-variant: '#2f3445'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 26px
  title-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.06em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  gutter: 1.25rem
  margin: 1.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style

This design system establishes a calm, high-clarity personal finance experience tailored for digitally fluent individuals who value both analytical precision and atmospheric visual polish. It transforms everyday financial tracking—monitoring balances, cash flow, savings goals, and spending categories—into an approachable, reassuring ritual rather than a sterile spreadsheet exercise.

The visual language blends **Glassmorphism** with **Modern Minimalism**:
- **Atmospheric Depth:** A deep midnight navy-to-teal canvas (`#0B1120` to `#0E2431`) anchored by subtle, diffused emerald and indigo ambient glow orbs creates a sense of quiet focus.
- **Translucent Layering:** Frosted glassmorphic cards (`rgba(22, 33, 52, 0.65)` with `16px` backdrop blur and hairline `1px` translucent borders) float above the atmospheric background, establishing clear spatial hierarchy without heavy drop shadows.
- **Crisp Data Legibility:** High-contrast white typography, tabular numeric alignment for currency values, and purposeful semantic gradients ensure that financial metrics remain immediately scannable.

## Colors

The color palette is built for a dark-mode-first environment, pairing a deep midnight-to-teal atmospheric base with luminous, high-contrast accents that communicate financial health at a glance.

- **Canvas & Surfaces:** The primary background transitions from deep midnight navy (`#0B1120`) to dark teal (`#0E2431`), accented by subtle, blurred ambient orbs in emerald and indigo. Elevated containers use translucent dark slate (`rgba(22, 33, 52, 0.65)`) with a `1px solid rgba(255, 255, 255, 0.08)` border.
- **Primary (`#10B981`):** Emerald green, often paired in a gradient with Mint (`#2DD4BF`), represents positive financial momentum—active navigation states, income figures, savings progress rings, and upward trend badges.
- **Secondary (`#818CF8`):** Periwinkle/Violet, paired with `#A78BFA`, is used for expense tracking, comparative chart series, and secondary category badges.
- **Tertiary & Category Accents:** Warm Amber (`#FBBF24`) and Soft Coral/Pink (`#F472B6`) provide distinct, harmonious highlights for spending categories such as Transport and Health, while Sky Blue (`#38BDF8`) supports Housing and Software tags.
- **Text & Iconography:** Primary text and currency figures use crisp `#FFFFFF` for maximum contrast. Secondary labels, dates, and muted metadata use `#94A3B8` (Slate 400).

## Typography

The typographic hierarchy pairs **Plus Jakarta Sans** for welcoming, geometric headlines and prominent currency totals with **Inter** for crisp, utilitarian body copy, table rows, and micro-labels.

- **Tabular Numbers:** All currency amounts, percentages, and axis ticks (`$24,580.00`, `+12.6%`, `-$86.40`) must apply `font-variant-numeric: tabular-nums` so columns of figures align vertically without horizontal jitter.
- **Greeting & Page Titles:** Use `headline-lg` or `headline-md` in `Plus Jakarta Sans` with tight negative tracking (`-0.015em` to `-0.02em`) for a refined, modern feel.
- **Overlines & Status:** Uppercase section kickers (e.g., `PERSONAL FINANCE`) use `label-sm` with `0.06em` letter spacing in muted slate (`#94A3B8`).
- **Responsive Scaling:** On mobile viewports, large balance figures scale down from `display-lg` (`36px`) to `display-lg-mobile` (`28px`) to preserve breathing room inside compact glass cards.

## Layout & Spacing

The application uses a **12-column fluid grid** anchored by a fixed `72px` left vertical navigation rail on desktop and tablet viewports, paired with a compact top status header.

- **Navigation Rail & Header:** The `72px` left rail houses 6 vertically stacked icon buttons with generous touch targets (`44px × 44px`). The top header displays ambient status indicators (temperature, humidity, connection state) on the left and notification/profile actions on the right.
- **Grid Rhythm:** Content cards sit within a fluid 12-column grid using a `20px` (`1.25rem`) gutter and `24px` (`1.5rem`) outer canvas margins.
  - **KPI Row:** Spans 12 columns, split into a 6-column primary Total Balance card and two 3-column Income and Expenses cards.
  - **Analytics Row:** Splits into a 7-column Monthly Overview bar chart and a 5-column stack containing Savings Goal and My Cards.
  - **Category Strip:** Displays 5 equal-width category cards in a horizontal flex/grid row.
  - **Transactions:** Full-width 12-column glass container at the base of the dashboard.
- **Responsive Adaptation:**
  - **Desktop (`>= 1024px`):** Full 12-column layout with the `72px` left rail.
  - **Tablet (`768px – 1023px`):** KPI and Analytics rows reflow into 2-column or stacked 12-column pairs; the 5-card category strip wraps into a 3+2 grid or horizontal scroll.
  - **Mobile (`< 768px`):** The `72px` left rail converts into a fixed bottom navigation bar. Outer margins tighten to `16px` (`1rem`), and all dashboard cards stack into a single column.

## Elevation & Depth

Visual hierarchy is achieved through **Glassmorphism** and **Tonal Layering** rather than heavy drop shadows.

- **Translucent Glass Surfaces:** Primary cards use `rgba(22, 33, 52, 0.65)` with `backdrop-filter: blur(16px)` and a crisp `1px solid rgba(255, 255, 255, 0.08)` hairline border. This allows the deep midnight-to-teal gradient and ambient emerald/indigo glow orbs to softly bleed through.
- **Active & Highlighted States:** Selected cards (such as the active Shopping category card) or primary balance containers introduce a subtle internal emerald-to-teal gradient wash (`rgba(16, 185, 129, 0.15)`) and a slightly brighter border (`rgba(45, 212, 191, 0.35)`) to signal focus.
- **Ambient Glows:** Diffused, low-opacity radial gradients (`#10B981` and `#818CF8` at `12%–18%` opacity with large blur radii) sit behind the glass layer to create depth without distracting from foreground data.

## Shapes

The design system adopts a **Pill-shaped (`3`)** geometry that softens the technical precision of financial data, making the interface feel approachable and fluid.

- **Cards & Containers:** Primary glassmorphic dashboard cards use `20px` (`1.25rem`) to `24px` (`1.5rem`) corner radii, maintaining a consistent, generous curvature across KPI, chart, and transaction containers.
- **Buttons, Badges & Pills:** Status badges (e.g., `+8.4%`, `Food`, `Income`), date selectors (`Nov 2026`), and primary action buttons use full pill rounding (`9999px` / `rounded-xl`).
- **Icon Containers & Progress Bars:** Category icon badges use `12px`–`16px` rounded squares, while progress bars, chart bars, and circular ring caps use fully rounded ends.

## Components

All components inherit the translucent dark glassmorphic surface, `1px` hairline borders, and pill-shaped geometry.

- **Buttons & Navigation Icons:**
  - **Rail Icon Buttons:** `44px × 44px` rounded-square (`14px` radius) targets. Inactive icons use `#94A3B8`; the active state features an emerald-to-teal gradient fill (`#10B981` to `#2DD4BF`) with a subtle outer glow and `#FFFFFF` icon.
  - **Dropdown & Utility Buttons:** Translucent pill containers (`rgba(22, 33, 52, 0.75)`) with `1px solid rgba(255, 255, 255, 0.1)` borders and `14px` Inter Medium text.
- **Cards (KPI, Category & Chart):**
  - Standard glass surface (`rgba(22, 33, 52, 0.65)`, `blur(16px)`, `20px` radius).
  - **Total Balance Card:** Features an organic emerald-to-teal wave graphic in the lower-right corner, `36px` bold tabular currency, and a pill-shaped emerald trend badge.
  - **Category Cards:** Vertical stack with a `40px` tinted icon badge, category title, currency total, and a slim `4px` rounded progress bar at the bottom.
- **Chips & Category Badges:**
  - Compact pill-shaped tags (`padding: 4px 12px`, `12px` Medium). Semantic fills use `15%–20%` opacity of the category color (Emerald for Income, Sky Blue for Transport, Violet for Software) paired with bright, high-contrast text.
- **Lists (Recent Transactions):**
  - Clean horizontal rows separated by subtle `1px solid rgba(255, 255, 255, 0.06)` dividers. Each row pairs a `40px` tinted icon container, two-line title/date stack, right-aligned tabular currency (`+$7,450.00` in `#10B981` for income, `-$86.40` in `#FFFFFF` for expenses), and a trailing category chip.
- **Input Fields:**
  - Dark translucent fills (`rgba(15, 23, 42, 0.6)`) with `1px solid rgba(255, 255, 255, 0.1)` borders, `12px`–`16px` radius, and an emerald (`#10B981`) focus ring.
- **Checkboxes & Radio Buttons:**
  - `20px` controls with `6px` radius (checkbox) or full circle (radio), `1.5px` slate border when unchecked, and an emerald-to-teal gradient fill with a crisp white checkmark when selected.
- **Data Visualization (Charts & Rings):**
  - **Grouped Bar Charts:** Rounded-top vertical bars (`6px` radius) with vertical emerald-to-mint gradients for Income and violet-to-periwinkle gradients for Expenses.
  - **Progress Rings:** `8px`–`10px` stroke width with rounded caps, an emerald-to-mint gradient active arc, and a `rgba(255, 255, 255, 0.08)` track.