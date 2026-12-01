---
name: ui-libraries
description: Vetted ready-made web UI libraries with verdicts, weight and stack fit - primitives (Base UI, Radix), toasts (Sonner), drawers (Vaul), ⌘K menus (cmdk), animated numbers (NumberFlow), OTP inputs, charts, drag and drop, virtualization, motion, and copy-paste catalogs (shadcn/ui, Magic UI, Aceternity, 21st.dev, RareUI, Beautiful UI). Use in any project before writing or picking a web UI component - dialog, popover, menu, select, combobox, tabs, toast, sheet or drawer, command palette, counter, OTP field, chart, sortable or long list, page animation - and when the user asks which library to use.
---

# Ready-made web UI libraries

Facts checked on 2026-11-10 against the npm registry and GitHub. Weights are gzip of an esm.sh bundle with React external: an upper bound, since your bundler tree-shakes. Before installing, read the current latest version from the registry; a pick that went stale since then gets re-checked, not trusted.

Base list: Emil Kowalski's `pick-ui-library` (github.com/emilkowalski/skills), extended with our own checks.

## Before you pick

1. Read the stack first: `package.json`, the project's `CLAUDE.md`, how it styles (Tailwind, CSS Modules with tokens, a UI kit like Chakra, Astro without React) and what animates it.
2. The installed UI kit covers it: use the kit. Chakra v3 ships dialog, drawer, menu, tabs and toaster; adding Base UI or Sonner next to it doubles focus and Escape handling.
3. A working, tested in-house component stays. Take the library for a new component, or when the in-house one keeps breaking.
4. Name one library and its weight. Weight matters in a constrained webview (Telegram mini-app) and on landings; it barely matters in a desktop admin.
5. A library that brings a second styling layer (Tailwind into a non-Tailwind app) or a second animation engine (motion next to GSAP) costs more than it saves. Say so and pick the headless option.

## Picks

| Task | Pick | Facts | Use it like this |
|---|---|---|---|
| Accessible primitives: dialog, alert dialog, popover, menu, select, combobox, autocomplete, tabs, tooltip, number field, OTP, drawer, toast | **Base UI** `@base-ui/react` | 1.9.0, 2026-10-09, monthly releases, MIT, React 17-19. Dialog ~24, Drawer ~38, Menu ~61 KB gz | Unstyled; style state through `data-open`, `data-starting-style`, `data-ending-style` in your own CSS. Hook its popups into any existing layer, Escape or hotkey stack. One primitive layer per app: Base UI, not Radix beside it. |
| Toasts | **Sonner** `sonner` | 2.0.8, 2026-08-09, 0 deps, MIT, ~10 KB gz | `<Toaster unstyled>` and your own CSS when the app has tokens and two themes; default look is fine in a throwaway app. Skip it when the kit has a toaster. |
| ⌘K command palette | **cmdk** | 1.1.1, 2025-03-14, finished API, MIT, ~15 KB gz incl. Radix Dialog | Desktop and keyboard UIs only. Put `Command` inside your own dialog. |
| Animated numbers | **NumberFlow** `@number-flow/react`, `number-flow` | 0.6.2, 2026-07-18, pre-1.0, MIT, ~7 KB gz | Rolls only changed digits, formats via `Intl.NumberFormat` (pass `locales`, `format`), honours reduced motion by itself. Vanilla web component for Astro or no framework. Digits live in shadow DOM: jsdom text queries miss them. Web twin of SwiftUI `.contentTransition(.numericText())`. |
| OTP / verification code input | **input-otp** | 1.5.0, 2026-08-18, MIT, ~4 KB gz | Or Base UI `OTPField` when Base UI is already in. |
| Bottom sheet / drawer | **Base UI Drawer** | stable since Base UI 1.3.0 (2026-03) | Not Vaul: its README says the repo is unmaintained, last release 1.1.2 on 2024-12-14. Vaul's easing `cubic-bezier(0.32, 0.72, 0, 1)` remains a good iOS-like sheet curve. |
| Springs, layout and exit animation, gestures | **motion** (`motion/react`) | 14.12.0, MIT, ~88 KB gz whole; `LazyMotion` + `m` cut it | Only when the project has no animation engine. CSS transitions for hovers and fades. |
| Charts | **recharts**; live streams: **Liveline** | recharts 3.10.1, ~160 KB gz upper bound, lazy-load it. Liveline 0.0.7, early | |
| Drag and drop | **dnd kit** | `@dnd-kit/core` 6.3.1 has no release since 2024-12; `@dnd-kit/react` 0.5.3 (2026-10) is the new pre-1.0 API | One simple reorder: Pointer Events by hand is cheaper. |
| Long lists, big tables | **react-virtuoso** | 4.18.21, 2026-11-09, ~20 KB gz | |
| State / class names | **zustand** 5.1, **clsx** 2.1 | zustand ~0.4 KB gz | `cva` only for Tailwind variants. |
| Dark mode without flash | **next-themes** 0.4.6 | Next.js only, 2025-03 | Elsewhere: an inline boot script that sets the theme before paint. |
| Code highlight, OG images, globe, animated text, tweak panels | **shiki** 4.6, **satori** 0.63 (MPL-2.0), **cobe** 2.0, **torph** 0.1 (early), **leva** 0.10 or **dialkit** 2.2 | | |

## Copy-paste catalogs

- **shadcn/ui** (CLI `shadcn` 4.23.0, MIT): copies component code into the repo. Built on Base UI, Radix or React Aria plus Tailwind v4 and `cn`. The default for a new React + Tailwind project; pick its Base UI flavour. In a non-Tailwind app shadcn adds nothing over Base UI itself.
- **Magic UI** (free MIT, Pro $199 once), **Aceternity UI** (118+ free, Pro paid), **RareUI** (free, one author, Tailwind 3 config + Framer Motion): animated landing effects on React + Tailwind + motion, installed through the shadcn registry or their CLI. Fit for marketing pages in Tailwind projects. Elsewhere: visual reference, rebuild the effect in CSS.
- **21st.dev**: marketplace of 12,000+ community components in shadcn registry format, Tailwind; free 2 copies a day, paid from $6 a month; CLI and MCP. Quality and license differ per author: read the code and the license before copying.
- **Beautiful UI**: copy-paste primitives for AI chat interfaces (loaders, insight cards), MIT, very early (docs returned 404 on 2026-11-10).
- An Astro or static site takes no React island for one effect: `react-dom` alone is ~60 KB gz.

## By stack

- **React + Tailwind** (Next, Vite): shadcn/ui on Base UI, Sonner, cmdk, NumberFlow; catalogs for landing effects.
- **React + CSS Modules + design tokens** (Sisterra webapp, admin-ui): Base UI, Sonner `unstyled`, cmdk, NumberFlow. No Tailwind catalogs; the existing animation engine (GSAP) stays.
- **Chakra UI v3** (PanDev sites and backoffice): Chakra's own dialog, drawer, menu, toaster; add cmdk and NumberFlow only. framer-motion is already there.
- **Astro** (Sisterra landing, paulinee-atelier): CSS and framework-free web components (`number-flow`); catalogs as reference.
- **iOS / SwiftUI**: system components fill these roles - `.sheet` + `presentationDetents` (drawer), `Menu` and `confirmationDialog` (menus), `.searchable` (palette), `.contentTransition(.numericText())` (numbers). iOS has no system toast.
