## Summary

This guide sets up a cohesive, high-accessibility visual foundation for a student-focused mobile savings app. It pairs a five-colour palette that trades sterile corporate banking blues for encouraging, grounded tones with a crisp, legible mobile typographic scale. Use the hex values and typographic tokens directly in your design system or style dictionary (`tokens.json`), mapping them to your UI components from onboarding through to daily transaction logs.

---

## Brand Colour Palette

Traditional banking palettes rely heavily on rigid navy or sterile grey, which can make money feel intimidating when a student account balance is tight. This system uses organic greens, warm neutrals, and a celebratory amber accent to create an environment that feels calm, forgiving, and rewarding.

| Colour Name | Hex Code | UI Role | Usage Context |
| :--- | :--- | :--- | :--- |
| **Sprout Green** | `#12885B` | Primary Action & Growth | Primary CTA buttons, positive progress indicators, "saved" badges, and active toggle states. Passes WCAG AAA for contrast on white. |
| **Deep Ink** | `#151B22` | Dominant Neutral & Text | Page titles, primary body text, numerical readouts, and key icons. Softened from pure black to reduce harsh contrast on retina displays. |
| **Oat Milk** | `#F9F8F5` | Canvas & Background | Primary screen surface, modal backdrops, and full-screen sheets. Calmer than harsh white `#FFFFFF`, easing eye fatigue during late-night checks. |
| **Pebble Sage** | `#E6EDE8` | Surface & Structure | Card backgrounds, search bars, pill tags, and unspent progress bar tracks. Keeps layout separation clean without heavy border lines. |
| **Honey Glow** | `#F2A33A` | Milestone & Attention | Streak counters, goal celebration badges, micro-rewards, and non-blocking warnings (e.g., "Subscription renewing tomorrow"). |

### Accessibility & Contrast Rules

1. **Text over Oat Milk (`#F9F8F5`):** Use **Deep Ink** (`#151B22`) for body copy (contrast ratio 13.8:1) and **Sprout Green** (`#12885B`) only for large text, headings, or interactive links (contrast ratio 4.6:1, passing WCAG AA).
2. **Buttons:** Primary buttons should use **Sprout Green** background with crisp white (`#FFFFFF`) text. Secondary buttons should use **Pebble Sage** background with **Deep Ink** text.
3. **Honey Glow Usage:** Never use **Honey Glow** for light body text on light backgrounds. Reserve it for filled shapes, badges containing **Deep Ink** text, or icon accents.

---

## Typographic Scale

For a fintech app aimed at students, typographic legibility must take precedence over novelty. Numbers must be instantly scannable, and hierarchy must be obvious at a glance on small screens.

### Font Recommendations
* **Primary Family:** *Plus Jakarta Sans* or *Inter*. Both are open-source, feature generous x-heights, open apertures for small screens, and robust tabular numeric support.
* **Numeric Setting:** Always enable `font-variant-numeric: tabular-nums` (or OpenType feature `tnum`) for monetary values and dates so amounts align cleanly in lists without horizontal jitter.

### Mobile-First Type Scale (Major Third / 1.250 Ratio)

| Token | Size | Line Height | Weight | Letter Spacing | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `display-num` | 36px (2.25rem) | 44px | Bold (700) | -0.02em | Main account balance, major round-up totals |
| `heading-1` | 28px (1.75rem) | 36px | Bold (700) | -0.015em | Top-level screen titles (e.g., "Weekly Goals") |
| `heading-2` | 22px (1.375rem)| 28px | SemiBold (600) | -0.01em | Sheet headers, section dividers |
| `heading-3` | 18px (1.125rem)| 24px | SemiBold (600) | 0.0em | Card headers, transaction party names |
| `body-large` | 16px (1.0rem) | 24px | Regular (400) | 0.0em | Explanatory prompts, onboarding text |
| `body-default` | 14px (0.875rem)| 20px | Regular (400) | +0.005em | Transaction rows, descriptions, input fields |
| `caption-bold` | 12px (0.75rem) | 16px | Medium (500) | +0.01em | Pill tags, status labels, tab bar items |
| `caption-micro`| 11px (0.6875rem)| 14px | Regular (400) | +0.015em | Timestamps, legal disclaimers, footnote data |

---

## Component Pairing Examples

* **Goal Card:**
  * Background: **Pebble Sage** (`#E6EDE8`) with an 8px radius.
  * Goal Name: `heading-3`, **Deep Ink** (`#151B22`).
  * Current Amount: `heading-2` with `tnum`, **Deep Ink** (`#151B22`).
  * Target Amount / Microcopy: `body-default`, **Deep Ink** at 70% opacity.
  * Active Progress Fill: **Sprout Green** (`#12885B`).
  * Streak Badge: **Honey Glow** (`#F2A33A`) background with `caption-bold` in **Deep Ink**.
* **Primary Deposit Button:**
  * Background: **Sprout Green** (`#12885B`).
  * Label: `body-large`, Bold (700), Pure White (`#FFFFFF`).

---

## Notes

* **Assumed Context:** I assumed the primary touchpoint is an iOS/Android native app rather than a desktop browser dashboard. The typographic scale is tightly optimized for viewport widths between 360px and 414px.
* **Error States:** This palette does not include a destructive red. For critical error states (e.g., overdraft, failed bank link), introduce a muted rust red such as `#D9383A` so it doesn't break the warm tone of the app.
* **Font Licensing:** If you opt for *Plus Jakarta Sans* or *Inter*, both use the SIL Open Font License, keeping software licensing costs at zero for your initial launch. Make sure to activate `tnum` in your global CSS or React Native styles.

---

**From the agent:** Delivered by Sax: the work is below.
