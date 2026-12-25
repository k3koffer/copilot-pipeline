---
name: vue-sfc
description: Use ONLY when creating or modifying Vue SFC (resources/js/**/*.vue). Governs script setup conventions and strict Tailwind v4 styling architecture.
---

# VUE 3 & TAILWIND SFC STANDARDS

## 1. Component Script

- Strictly `<script setup lang="ts">`.
- Compiler macros (`defineProps`, `defineEmits`) are global — NEVER import them.
- Prefer `ref()` for state. Keep component logic minimal; extract domain logic to composables.

## 2. Layout vs Styling (Strict Separation)

- **Positioning & Coordinates:** MUST ALWAYS stay directly in the element's `class` attribute. NEVER move to `<style>`:
  `flex`, `grid`, `inline-*`, `hidden`, `relative`, `absolute`, `fixed`, `sticky`, `inset-*`, `top/left/right/bottom-*`, `z-*`, `items-*`, `justify-*`, `gap-*`, `col-span-*`, `w-*`, `h-*`, `overflow-*`.

## 3. Threshold Rule (< 10 vs ≥ 10 Classes)

- **< 10 utilities:** Write all classes inline in the `class` attribute.
- **≥ 10 utilities:**
  1. Keep positioning/layout classes (Section 2) inline in `class`.
  2. Extract decorative classes (colors, typography, shadows, borders) into a semantic class name.
  3. Define that class in `<style scoped>` using **standard CSS** (variables allowed).
  4. ⛔ STRICTLY FORBIDDEN: Do NOT use `@apply`.

## 4. Design Tokens & Anti-Patterns

- ⛔ NO arbitrary bracket values (`bg-[#...]`, `w-[320px]`, `p-[15px]`).
- ✅ ALWAYS use semantic `@theme` tokens (`bg-brand`, `text-muted`, `rounded-card`, `shadow-soft`).
- ⛔ NO external `.css` files per component. Global tokens live exclusively in `app.css`.
