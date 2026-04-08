# Design System Specification: The Architectural Sentinel

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"Architectural Precision."** In the high-stakes world of web hosting, users seek the equilibrium between immovable stability and cutting-edge velocity. We move beyond the "generic tech dashboard" by utilizing a layout strategy inspired by modern architectural blueprints—where space is as functional as the structures themselves.

This system rejects the cluttered "boxed-in" aesthetic. Instead, we embrace **Intentional Asymmetry** and **Tonal Layering**. By using generous white space and overlapping container elements, we create a sense of depth and sophistication. The UI doesn't just display data; it curates an environment of absolute reliability and high-tech elegance.

---

## 2. Colors: Tonal Depth & The "No-Line" Rule
The palette is rooted in a spectrum of deep blues and slate grays, engineered to feel secure and authoritative.

### The "No-Line" Rule
**Borders are an admission of failure in layout.** To achieve a high-end editorial feel, designers are prohibited from using 1px solid strokes to define sections. Instead, boundaries are created through:
*   **Background Shifts:** Transitioning from `surface` to `surface-container-low`.
*   **Tonal Transitions:** Using `surface-container-highest` to anchor a sidebar against a `surface-bright` main stage.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of frosted glass and heavy vellum.
*   **The Foundation:** Use `background` (#f7f9fb) for the lowest level.
*   **The Content Blocks:** Use `surface-container-lowest` (#ffffff) for primary cards to make them feel "lifted" against the slightly cooler background.
*   **The Functional Insets:** Use `surface-container-high` (#e6e8ea) for nested elements like code snippets or server logs to create an "etched" look.

### The "Glass & Gradient" Rule
Standard flat colors feel static. To inject "soul," apply a subtle **Signature Gradient** to Primary CTAs and Hero sections, transitioning from `primary` (#003fb1) to `primary-container` (#1a56db) at a 135-degree angle. For floating navigation or modal overlays, apply **Glassmorphism**: `surface-container-lowest` at 80% opacity with a `24px` backdrop-blur.

---

## 3. Typography: Editorial Authority
We use a dual-font strategy to balance technical readability with premium branding.

*   **Display & Headlines (Manrope):** This geometric sans-serif serves as our architectural anchor. Use `display-lg` (3.5rem) with tight letter-spacing (-0.02em) for hero headlines to convey power.
*   **Body & Labels (Inter):** The industry standard for legibility. Inter’s tall x-height ensures that complex server data (IP addresses, status logs) remains readable even at `body-sm` (0.75rem).
*   **Hierarchy as Identity:** Use high contrast in scale. Pair a `headline-lg` title with `label-md` uppercase sub-headers in `secondary` (#515f74) to create an editorial, "magazine" feel for technical documentation.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows often look "dirty" on clean, high-tech interfaces. We prioritize **Tonal Layering** over shadows.

*   **The Layering Principle:** Instead of a shadow, place a `surface-container-lowest` card on a `surface-container-low` background. The subtle 2% shift in brightness provides all the separation required.
*   **Ambient Shadows:** When a float is required (e.g., a dropdown or floating action button), use a "Long-Soft" shadow: `0px 20px 40px rgba(25, 28, 30, 0.06)`. The shadow must use the `on-surface` color (#191c1e) at a very low opacity to mimic natural light.
*   **The "Ghost Border":** If accessibility requires a border, use `outline-variant` (#c3c5d7) at **15% opacity**. It should be felt, not seen.

---

## 5. Components: Precision Primitives

### Buttons: The Tactile Command
*   **Primary:** Gradient fill (`primary` to `primary-container`), `md` (0.75rem) roundedness, and a subtle white inner-glow (1px, 10% opacity) on the top edge for a "3D glass" feel.
*   **Secondary:** No background. Use a `surface-container-high` background on hover. No borders.

### Cards: The Floating Module
*   Forbid dividers. Use `title-sm` typography and `1.5rem` (xl) padding to create internal hierarchy. All cards must use `lg` (1rem) corner radius for a contemporary, friendly-yet-professional mobile feel.

### Status Indicators (High-Tech Accents)
*   **Active (Green):** Use `tertiary` (#005438) text on `tertiary-fixed` (#6ffbbe) background chips.
*   **Pending (Orange/Warning):** Use a vibrant orange accent (derived from custom secondary tones) to ensure visual tension against the blue-slate palette.
*   **Animation:** Status indicators should have a soft "breathing" pulse animation (opacity shift 100% -> 70%) to signify live monitoring.

### Input Fields: The Minimalist Entry
*   Remove the "box" look. Use a `surface-container-low` background with a bottom-only 2px accent in `primary` that activates only on focus.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical spacing. A wider left margin on a text block creates a premium, editorial look.
*   **Do** use `on-surface-variant` for secondary text to maintain a soft contrast ratio that reduces eye strain.
*   **Do** embrace the `xl` (1.5rem) roundedness for large containers to soften the "industrial" feel of server data.

### Don’t:
*   **Don’t** use 100% black text. Always use `on-background` (#191c1e) to keep the palette sophisticated.
*   **Don’t** use dividers or lines to separate list items. Use vertical white space and subtle background alternates (`surface` vs `surface-container-low`).
*   **Don’t** use standard "Blue" links. Use `primary` (#003fb1) with a thick, 30% opacity underline for a custom, intentional feel.