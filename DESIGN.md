# Design System Strategy: The Digital Wholesale Curator

## 1. Overview & Creative North Star
The wholesale environment is traditionally cluttered and high-friction. This design system departs from the "industrial spreadsheet" aesthetic to embrace the **"Digital Curator"** North Star. 

We are not building a simple database; we are building a premium, editorial tool for high-volume commerce. The system breaks the standard "out-of-the-box" look by utilizing intentional white space, exaggerated typography scales, and a departure from traditional borders. It feels like a high-end catalog but functions with the speed of a professional terminal. We prioritize clarity through "Negative Space as Structure," using the absence of lines to define the presence of intent.

---

## 2. Colors: Tonal Depth & The "No-Line" Rule
The palette is a sophisticated range of neutrals designed to make product imagery—the true hero of the experience—vibrate with clarity.

### The "No-Line" Rule
**Explicit Instruction:** Use of 1px solid borders for sectioning or containment is strictly prohibited. Boundaries must be defined solely through background color shifts.
*   **Example:** A `surface-container-low` (#f2f4f4) section sitting directly on a `surface` (#f9f9f9) background.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper. Depth is achieved by nesting surface tokens:
*   **Base:** `surface` (#f9f9f9)
*   **Lower Tier:** `surface-container-low` (#f2f4f4) for global background containers.
*   **Elevated Tier:** `surface-container-lowest` (#ffffff) for primary interactive cards. This creates a natural "lift" without visual noise.

### The "Glass & Gradient" Rule
To elevate the interface beyond a flat grid, use Glassmorphism for floating navigation or filter bars:
*   **Token:** `surface` at 80% opacity with a `20px` backdrop-blur.
*   **Signature Textures:** For primary CTAs, move beyond flat hex codes. Apply a subtle linear gradient from `primary` (#5d5e61) to `primary-dim` (#515255) to provide a "weighted," professional feel.

---

## 3. Typography: Editorial Authority
We use a high-contrast typographic pairing to signal both modernity and reliability.

*   **Display & Headlines (Plus Jakarta Sans):** These are your "Editorial Anchors." They should be bold and oversized. The `display-lg` (3.5rem) should be used sparingly for hero categories, while `headline-sm` (1.5rem) provides clear entry points into product grids.
*   **Body & Titles (Inter):** Chosen for its exceptional legibility in fast-paced environments. `body-md` (0.875rem) is the workhorse for product specifications and pricing.
*   **Visual Hierarchy:** Use `on-surface-variant` (#5a6061) for secondary metadata (like "SKU" or "In Stock") to keep the user's eye focused on the primary `on-surface` (#2d3435) price and title.

---

## 4. Elevation & Depth: Tonal Layering
Traditional shadows are a last resort. We prioritize **Tonal Layering** to convey hierarchy.

*   **The Layering Principle:** Place a `surface-container-lowest` (#ffffff) card on a `surface-container-low` (#f2f4f4) background. The 3% difference in luminance is enough to define the shape without "heavying" the layout.
*   **Ambient Shadows:** For high-priority floating elements (like a "Quick Add" FAB), use an extra-diffused shadow: `box-shadow: 0px 12px 32px rgba(45, 52, 53, 0.06)`. Note the tint: we use a low-opacity version of the `on-surface` color, never pure black.
*   **The "Ghost Border" Fallback:** If accessibility requires a container boundary, use the `outline-variant` token (#adb3b4) at **10% opacity**. It should be felt, not seen.

---

## 5. Components: Professional Primitives

### Cards
*   **Constraint:** Zero borders. 
*   **Styling:** Use `surface-container-lowest` (#ffffff) with a `DEFAULT` (0.5rem) corner radius. 
*   **Editorial Touch:** Images should occupy at least 60% of the card area, using `aspect-ratio: 1/1` for products and `16/9` for category banners.

### Buttons
*   **Primary:** Linear gradient (Primary to Primary-Dim), `full` rounded corners (Pill shape), and `on-primary` text.
*   **Secondary:** `surface-container-highest` background with `on-surface` text. No border.

### Chips (Category/Filter)
*   As seen in the reference imagery, use pill-shaped (`full` roundedness) chips. 
*   **Inactive:** `surface-container-high` (#e4e9ea).
*   **Active:** `primary` (#5d5e61) with `on-primary` text.

### Input Fields
*   **Styling:** Soft-filled backgrounds using `surface-container-low`. 
*   **Active State:** Transition background to `surface-container-highest`. Use the `primary` color only for the cursor (caret) and a subtle 1px "Ghost Border" at 20% opacity.

### Lists & Dividers
*   **Strict Rule:** No horizontal lines. Separate list items using the `spacing scale` (minimum 1.5rem) or alternating tonal backgrounds for dense data sets.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** prioritize high-quality product photography with neutral backgrounds.
*   **Do** use asymmetrical layouts (e.g., a large 2-column card followed by a 3-column grid) to keep the wholesale experience from feeling like a rigid table.
*   **Do** use `Noto Sans Georgian` specifically for localized content, ensuring it maintains the same weight and optical sizing as `Inter`.

### Don’t:
*   **Don’t** use high-contrast borders (e.g., #000 1px). It clutters the interface and increases cognitive load.
*   **Don’t** use standard drop shadows. If it looks like a "Material Design 1" card, it is too heavy.
*   **Don’t** crowd the interface. Wholesale users need speed, but speed comes from *clarity*, not high density.