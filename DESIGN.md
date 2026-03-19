# Design System: The Artisanal Minimalist

## 1. Overview & Creative North Star
**The Creative North Star: "The Digital Kiln"**

This design system is not a template; it is a digital extension of the pottery studio’s physical craft. It rejects the clinical rigidity of modern SaaS interfaces in favor of **Organic Tactility**. We treat the screen as a slab of damp clay—pliant, textured, and deeply human.

To move beyond "standard" UI, this system utilizes **Intentional Asymmetry**. Hero layouts should avoid centered, balanced blocks. Instead, use the `20` and `24` spacing tokens to push content into "editorial" positions, allowing white space to act as a physical breath. We do not use lines to separate ideas; we use the weight of the objects themselves.

---

## 2. Colors & Surface Philosophy
The palette is derived from the raw materials of the craft: iron-rich earth, silica sand, and botanical glazes.

*   **Primary (`#944222`):** Terracotta. Used for intentional focus and "kiln-fired" CTAs.
*   **Secondary (`#6b5c4c`):** Raw Umber. Used for grounding elements and supporting information.
*   **Tertiary (`#575c49`):** Moss. A breath of organic life for accents and success states.
*   **Neutral Foundation:** `surface` (`#fcf9f4`) is our primary "Sand" canvas.

### The "No-Line" Rule
**Explicit Instruction:** You are prohibited from using 1px solid borders to define sections. Content separation must be achieved through **Chroma-Shifting**. 
*   Place a `surface-container-low` section against a `surface` background to denote a transition.
*   For high-priority content blocks, use a subtle shift from `surface` to `surface-bright`.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked ceramic plates.
1.  **Base:** `surface`
2.  **Sectioning:** `surface-container-low` (`#f6f3ee`)
3.  **Interactive Elements:** `surface-container` (`#f0ede9`)
4.  **Floating High-Detail:** `surface-container-highest` (`#e5e2dd`)

### The Glass & Gradient Rule
To prevent the UI from feeling "flat" or "cheap," apply a `40%` opacity to `surface-tint` for glassmorphic overlays in mobile navigation or modal backdrops. Use a linear gradient from `primary` to `primary-container` on major CTAs to simulate the depth of a glazed surface.

---

## 3. Typography: The Editorial Voice
Our typography creates a dialogue between the tradition of the serif and the utility of the sans-serif.

*   **Display & Headlines (Noto Serif):** These are your "statement glazes." Use `display-lg` (3.5rem) with negative letter-spacing (-0.02em) for hero titles. The serif should feel authoritative yet warm.
*   **Body & Titles (Manrope):** This is the "functional clay." Manrope’s geometric but soft curves provide high readability. Use `body-lg` (1rem) for descriptions to maintain an airy, premium feel.
*   **Labels:** Use `label-md` in all-caps with a `0.1rem` letter-spacing for a "stamped" artisanal effect, mimicking a potter's mark.

---

## 4. Elevation & Depth
In this system, elevation is **felt**, not seen through harsh shadows.

*   **Tonal Layering:** Depth is achieved by "stacking." A `surface-container-lowest` card placed on a `surface-container` background creates an "inset" look without a single pixel of drop shadow.
*   **Ambient Shadows:** If a floating element (like a shopping cart or drawer) requires a shadow, use a `24px` blur with a `4%` opacity of the `on-surface` color. It should look like a soft shadow cast by a window's morning light.
*   **The "Ghost Border" Fallback:** If a container needs definition (e.g., an input field), use `outline-variant` at `20%` opacity. 100% opacity borders are strictly forbidden.

---

## 5. Components

### Buttons: The "Glaze" Elements
*   **Primary:** Background `primary`, text `on-primary`. Shape: `xl` (0.75rem) roundedness. No border.
*   **Secondary:** Background `secondary-container`, text `on-secondary-container`. Use for "View Gallery" or "Learn More."
*   **Tertiary:** No background. Underline using a 2px `surface-tint` bar with `1.5` spacing from the text.

### Inputs & Text Areas
*   Use `surface-container-low` as the background.
*   No bottom border. Instead, use a subtle `outline-variant` at 20% opacity.
*   Focus state: Background shifts to `surface-bright`, and the left edge gains a 3px `primary` accent bar.

### Cards & Lists: The "No-Divider" Mandate
*   **Forbid dividers.** To separate list items, use `3` (1rem) of vertical whitespace. 
*   **The "Stitched" List:** For product lists, use alternating backgrounds (`surface` to `surface-container-low`) to create a rhythmic, woven appearance.
*   **Cards:** Use `lg` (0.5rem) corners. Content inside cards should follow a `4` (1.4rem) internal padding rule.

### Custom Component: The "Process Stepper"
A vertical line using `outline-variant` (10% opacity) with `tertiary` (Moss) dots to indicate steps in a pottery workshop or shipping process. It should look like a delicate vine.

---

## 6. Do’s and Don'ts

### Do:
*   **Embrace Asymmetry:** Align a headline to the left and the body text to the far right of the grid to create "tension."
*   **Use Large Margins:** Use `16` (5.5rem) and `20` (7rem) spacing tokens for top/bottom section padding.
*   **Tonal Transitions:** Use background color shifts to guide the user’s eye down the page.

### Don't:
*   **Don't use pure black:** Use `charcoal` (`on-background`) for text; it is softer on the eye.
*   **Don't use 1px borders:** They break the "organic" feel and make the site look like a bootstrap template.
*   **Don't center everything:** Centered layouts feel static. This system is about the movement of hands on clay.
*   **Don't use harsh animations:** Transitions should be `300ms` with a "cubic-bezier(0.4, 0, 0.2, 1)" easing to mimic a slow, deliberate movement.