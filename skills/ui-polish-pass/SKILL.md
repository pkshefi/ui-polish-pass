---
name: ui-polish-pass
description: "Run a structured two-phase visual audit across any codebase, then apply approved fixes. Style only, never logic. Use for design consistency, spacing, typography, color contrast, motion, and hover state reviews."
argument-hint: "[project path or name]"
---

# UI Polish Pass

Two-phase visual audit. Phase 1 audits and waits for scope approval. Phase 2 implements. Never touches logic, props, or data flow.

## Process

1. Identify the project from `$ARGUMENTS` or by asking. Read its `CLAUDE.md` and any client context to understand what not to change. Intentional aesthetics such as flat or brutalist design must not receive hover lifts or deep shadows.
2. Scan the codebase for CSS, module, token, global, and component files. Note the styling approach: CSS Modules, Tailwind, styled-components, or plain CSS.
3. Run the audit across the ten categories below. Output a structured report per finding:

```
[CATEGORY] File: path/to/file - Line: XX
Problem: what is wrong
Fix: what to do
Priority: HIGH / MEDIUM / LOW
```

Mark any finding that conflicts with the project's stated design philosophy as `SKIP - reason`.

4. Present the full report grouped by priority. Do not write code yet.
5. Wait for approval. Ask which priorities to implement: all HIGH, HIGH+MEDIUM, or a specific subset.
6. Consolidate tokens first. Add or update `tokens.css`, `variables.css`, or `theme.ts` before component files so components can reference new tokens immediately.
7. Apply approved fixes. For each change, state the file and reason, make the edit, and note cascading files.
8. Verify visually with a screenshot and computed-style inspection tool. Confirm token resolution.
9. Check reduced motion. Confirm new animations follow the guard pattern below. Toggle macOS Reduce Motion and spot-check.
10. Report skipped items and why.

## Audit categories

### 1. Design tokens

Hardcoded hex values, magic pixel sizes, arbitrary `z-index` numbers, ad-hoc shadows, off-scale spacing. Flag if no central token file exists. Token system should cover duration, easing, radius, shadow, spacing, z-index, and semantic state colors.

### 2. Typography

Body font below 16px, line height outside 1.4 to 1.8, line length outside 60 to 75ch, headings missing `text-wrap: balance`, paragraphs missing `text-wrap: pretty`, no font smoothing on body, fixed `px` font sizes instead of `rem`, dynamic numbers missing `font-variant-numeric: tabular-nums`, `font-display: swap` missing from `@font-face`.

### 3. Color and contrast

Text below WCAG AA, 4.5:1 normal and 3:1 large. Too-light placeholders. Solid borders where layered shadows work better. Images missing an inner outline overlay. Inconsistent accent use across interactive elements.

### 4. Spacing and layout

Values off the 4px scale, broken concentric radius, touch targets under 44 by 44px, text containers without a max width, inconsistent gaps in flex and grid layouts.

### 5. Transitions and animations

`transition: all`, keyframes used for hover or toggle states, interactive durations above 400ms, missing easing, no stagger on multi-item entrances, abrupt icon swaps, animating width, height, top, left, or margin.

### 6. Accessibility and motion

Animations without `prefers-reduced-motion`, nuclear `*` animation removal, missing `:focus-visible`, `:focus` used instead of `:focus-visible`, missing cursor on clickable non-buttons, missing `cursor: not-allowed` on disabled elements, missing ARIA live regions on toasts and counters.

### 7. Loading and feedback states

Full-page spinners where skeletons preserve layout, buttons without loading or disabled state, no success or error feedback after submit, blank empty states, skeleton shapes that do not match content.

### 8. Micro-interactions and hover states

Clickable elements with no hover feedback, icon-only buttons without tooltips, modals appearing instantly, browser-default focus styles, missing CTA lift on hover. Skip lift and depth for flat or brutalist designs.

### 9. Shadows and depth

Single-layer flat shadows, opaque shadow colors, no elevation differentiation between tooltip, card, and modal, no hover shadow deepening on interactive cards. Use `--shadow-xs` through `--shadow-xl` with rgba only.

### 10. Scrolling and page-level polish

Missing `scroll-behavior: smooth` with a reduced-motion guard, unstyled browser scrollbars, instant route transitions, sticky headers without `backdrop-filter: blur()`, no page-entry animation.

## Guardrails

Check project philosophy first. Read `CLAUDE.md` before flagging categories 8 and 9. When in doubt, mark SKIP.

CSS Modules keyframe scoping: CSS Modules hashes animation names in `.module.css` files. Keyframes in `globals.css` keep their original names, so the names never match and the animation silently fails. Define keyframes locally in the same module file that references them.

`animation-fill-mode: both` on entrances holds the hidden state before the delay, preventing a flash of visible content.

Prefer opacity-only cascades for card lists. Reserve translateY for single focal-point entrances such as modals and sheets.

Layout shift from client state: when a component reads localStorage or cookies in `useEffect` and renders above other content, use `useLayoutEffect` instead. Add a 300 to 400ms delay to content below to mask hydration gaps.

```js
const useIsomorphicLayoutEffect =
  typeof window !== 'undefined' ? useLayoutEffect : useEffect;
```

Hover states on dense lists: background color only, no transform or shadow.

Reduced motion always needs a fallback, not just a guard:

```css
@media (prefers-reduced-motion: no-preference) {
  .el { animation: fadeIn 450ms var(--ease-out-expo) both; }
}
@media (prefers-reduced-motion: reduce) {
  .el { animation: fadeIn 150ms ease both; }
}
```

Stagger pattern:

```css
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
@media (prefers-reduced-motion: no-preference) {
  .card { animation: fadeIn 450ms var(--ease-out-expo) both; }
  .card:nth-child(1) { animation-delay: 0ms; }
  .card:nth-child(2) { animation-delay: 20ms; }
  .card:nth-child(3) { animation-delay: 40ms; }
}
@media (prefers-reduced-motion: reduce) {
  .card { animation: fadeIn 150ms ease both; }
}
```

Transition scope:

```css
/* Good */
transition: background-color 150ms ease, box-shadow 150ms ease;
/* Bad */
transition: all 200ms ease;
```

## Rules

- Only change visual style code. Never change component logic, props, or data flow.
- Present the full audit and wait for scope approval before writing.
- Token changes go before component changes.
- Animate only `transform` and `opacity`.
- Specify exact transition properties.
- Keyframes must be local to the module file that uses them.
- Every new animation needs a reduced-motion fallback.
- Mark philosophy conflicts as SKIP with a reason.

## Verification

1. Screenshot the main surface and share it.
2. Inspect computed styles on changed elements to confirm tokens resolved.
3. Check `getComputedStyle(el).animationName` for a scoped hash without a matching keyframe.
4. Toggle macOS Reduce Motion and confirm fallbacks fire.
5. Tab through the page and confirm `:focus-visible` rings appear on every interactive element.
