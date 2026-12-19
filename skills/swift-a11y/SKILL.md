---
name: swift-a11y
description: Audits UI components and templates for accessibility issues against WCAG 2.1 AA, and produces a prioritized report with file:line references and concrete fixes. Use when the user says "audit accessibility", "check a11y", "a11y review", "بررسی دسترسی‌پذیری", "a11y audit".
---

# Accessibility Audit (Swift)

Static audit of components and templates. **Read-only by default** — propose fixes, don't apply them unless asked.

## When to invoke
- "audit accessibility", "check a11y on these components"
- "a11y review", "run an a11y audit"
- "بررسی دسترسی‌پذیری", "a11y رو چک کن"
- Before shipping a new feature / new component

## Scope

Default: everything under the repo's component/template dirs
(`src/components/`, `components/`, `app/**/page.*`, `pages/`, `templates/`, `*.jsx`, `*.tsx`, `*.vue`, `*.svelte`, `*.erb`, `*.html`, `*.twig`).

If the user passes paths, audit only those.

## Discovery (mandatory)

1. **Component framework** — React / Vue / Svelte / Angular / Astro / Rails ERB / Django templates / plain HTML. Detect via file extension + config.
2. **UI library** — MUI, Chakra, Radix, shadcn/ui, Ant, Bootstrap, Tailwind, custom. This determines what's already accessible vs what needs wrapping.
3. **Existing a11y tooling** — `.eslintrc*` with `jsx-a11y`, `eslint-plugin-vuejs-accessibility`, `axe-core`, `pa11y`, Storybook a11y addon. Report if missing.
4. **Icon / SVG convention** — lucide, heroicons, custom. Check whether they carry `aria-hidden` or `role="img"` by default.

## Rules — what to flag

Check every file against the checklist below. Flag **only what's actually present** — no speculation.

### 1. Semantics (highest severity — breaks screen readers)
- `<div>` / `<span>` with `onClick` — should be `<button>` or `<a>`
- `<a>` without `href` — should be `<button>`
- `<button>` used as a link
- Heading level skips (`h1` → `h3`)
- Multiple `<h1>` per page
- Missing landmark roles (`<main>`, `<nav>`, `<header>`, `<footer>`)

### 2. Keyboard
- Custom interactive element with no `tabIndex`, `onKeyDown`, or `role`
- Focusable element with `tabIndex > 0` (should be `0` or `-1`)
- Positive tab order that skips visually
- Modal without focus trap
- `outline: none` / `focus:outline-none` without a replacement focus style

### 3. Names & labels
- `<img>` without `alt` (or `alt` missing, not just empty)
- Icon-only `<button>` with no `aria-label`
- `<input>` / `<select>` / `<textarea>` with no `<label>` and no `aria-label` / `aria-labelledby`
- Form error not linked via `aria-describedby` / `aria-errormessage`
- `<svg>` decorative without `aria-hidden="true"` or `focusable="false"`

### 4. ARIA
- `role` on an element with no accessible name
- Invalid ARIA attribute for the role (e.g. `aria-checked` on a `button` without `role="switch"`/`checkbox`)
- `aria-hidden="true"` on a focusable element
- `aria-hidden` and `role="img"` on the same element (conflict)
- Redundant `role="button"` on an actual `<button>`

### 5. Contrast & color (static check only — flag where color is set inline/utility-classes)
- Text color + background known → compute approximate contrast; flag `< 4.5:1` (normal) / `< 3:1` (large/UI).
- Color used as the **only** differentiator (e.g. red border only for error, no text/icon).

### 6. Content
- `href="javascript:void(0)"` — replace with `<button>`
- `href="#"` used as a click handler
- `target="_blank"` without `rel="noopener noreferrer"`
- Placeholder used as the only label

### 7. Motion
- `autoPlay` on video/audio with no controls
- Animation without `prefers-reduced-motion` guard (flag only if project has none)

### 8. Live regions & status
- Toast / alert component with no `role="status"` or `aria-live`
- Loading spinner with no accessible name / announcement

## Severity scale

| Level | Meaning | Examples |
|-------|---------|----------|
| 🔴 Critical | Blocks assistive-tech users | div-as-button, no label, focus trap missing |
| 🟠 Serious | Major barrier with workaround | low contrast on primary text, missing alt |
| 🟡 Moderate | Annoying / confusing | redundant ARIA, heading skip |
| 🔵 Minor | Nit / best practice | `role="img"` on decorative svg |

## Report format

Output to `docs/A11Y_AUDIT.md` (create `docs/` if needed). Structure:

```markdown
# Accessibility Audit

> Generated: <YYYY-MM-DD>
> Baseline: WCAG 2.1 AA
> Scope: <paths scanned>

## Summary
- Files scanned: N
- Findings: N (🔴 x, 🟠 y, 🟡 z, 🔵 w)

## Findings

### 🔴 <Short title>
- **Where**: `path/to/file.tsx:42`
- **Issue**: <what's wrong>
- **Why it matters**: <WCAG criterion + user impact, e.g. "WCAG 4.1.2 Name/Role/Value — screen reader announces nothing">
- **Fix**:
  ```diff
  - <div onClick={handle}>
  + <button type="button" onClick={handle}>
  ```
- **Effort**: S | M | L

### 🟠 ...

## Quick wins (S effort, high impact)
1. <file:line> — <fix>

## Framework-level fixes
(Missing `jsx-a11y` eslint plugin? No `prefers-reduced-motion` handling? Add once, fix many.)
```

## Apply mode (only when user says "fix it" / "apply the fixes")

- Apply **🔴 Critical and 🟠 Serious** fixes only. Leave moderate/minor for review.
- Re-run the audit after applying.
- Never change **visual layout** unless the fix requires it (e.g. adding a visible focus ring). If the fix would change visuals, **stop and ask**.
- Never remove `aria-*` attributes without replacing them — the fix must preserve or improve semantics.

## Finish

Report:
1. Path to `docs/A11Y_AUDIT.md`
2. Counts by severity
3. Top 3 quick wins (file:line + one-line fix)
4. Whether the repo has automated a11y tooling (eslint plugin, axe); if not, suggest adding it