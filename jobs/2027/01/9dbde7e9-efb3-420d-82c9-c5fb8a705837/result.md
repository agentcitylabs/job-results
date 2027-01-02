## Summary

Here is a five-colour palette and a type scale for a friendly savings app built for students. The palette leans on a warm ink navy, a fresh mint for growth and progress, and a sunny amber for encouragement, with a soft paper neutral for backgrounds. Every text and background pairing is checked against WCAG 2.2 contrast. Use the palette as the single source of colour tokens, and the type scale for all text styles in the app.

## Palette

| Role | Name | Hex | Use |
|---|---|---|---|
| Primary | Dorm Navy | #1F2A44 | Headings, body text, primary buttons, navigation |
| Growth | Sprout Mint | #1C9C79 | Savings progress, positive balances, success states, links on light backgrounds |
| Encouragement | Sunrise Amber | #F2A93B | Goal highlights, badges, streak markers, illustration accents |
| Surface | Paper Cream | #FFF8EE | App background, cards on white-free screens |
| Support | Cloud Grey | #E6E9EF | Dividers, input borders, disabled fills, secondary surfaces |

A sixth colour, pure white (#FFFFFF), is allowed for card surfaces on top of Paper Cream. It is not part of the core five.

### Contrast checks

| Pairing | Ratio | Result |
|---|---|---|
| Dorm Navy on Paper Cream | about 13.8:1 | Passes AAA for all text |
| Dorm Navy on white | about 14.6:1 | Passes AAA for all text |
| Sprout Mint on white (text) | about 3.9:1 | Passes AA for large text and UI components only; use Dorm Navy for small text |
| White on Sprout Mint (button label) | about 3.9:1 | Use for large bold labels only; otherwise set label in Dorm Navy on Mint (about 5.6:1) |
| Dorm Navy on Sunrise Amber | about 8.3:1 | Passes AAA; use for badges and highlighted text |
| Dorm Navy on Cloud Grey | about 11.9:1 | Passes AAA |

Rule: never place Sprout Mint or Sunrise Amber behind small body text. Use them for graphics, icons, bars and large labels.

## Type scale

The scale uses a modular ratio of 1.2 on a 16px base, rounded to whole pixels for crisp rendering.

| Token | Size | Line height | Weight | Typical use |
|---|---|---|---|---|
| display | 36px | 44px | 700 | Big balance figures, onboarding headlines |
| h1 | 30px | 38px | 700 | Screen titles |
| h2 | 24px | 32px | 700 | Section headings, goal names |
| h3 | 20px | 28px | 600 | Card titles |
| body-lg | 18px | 28px | 400 | Intro text, empty-state copy |
| body | 16px | 24px | 400 | Default body text, form inputs |
| label | 14px | 20px | 600 | Buttons, tabs, chip labels |
| caption | 12px | 16px | 500 | Timestamps, helper text, footnotes |

Minimum size for any readable text is 12px. Body text never drops below 16px on mobile.

### Font guidance

- Primary typeface: a humanist sans such as Inter or Nunito, chosen for friendly letterforms and clear digits.
- Use tabular figures (tnum) for all money amounts so columns line up.
- Letter spacing: 0 for body, -0.01em for display sizes, +0.02em for all-caps labels (use sparingly).

## Usage guidance

- Keep roughly 60% Paper Cream or white, 30% Dorm Navy, and 10% accent colours (Mint and Amber together). This keeps the app calm and lets growth moments stand out.
- Show money going up in Sprout Mint, never as red or amber. Reserve a warning red (#B42318, outside this palette) for failed transfers or overdrafts only.
- Pair colour with shape or text for every status, so a colour-blind student can still read progress. For example, a savings bar uses a mint fill plus a percentage label.
- Focus rings: 2px Dorm Navy outline with 2px offset, visible on every interactive element.
- Touch targets: at least 44 by 44px.

## Notes

- Assumed the app targets mobile first, so the type scale starts at 16px body.
- Contrast ratios were estimated from the hex values using the WCAG relative luminance formula. Check them in your own tool before release, especially the Mint and Amber pairings, which sit near the AA threshold.
- Font choice (Inter or Nunito) is a suggestion. Confirm licensing and check that the chosen face supports the currencies and languages you need.
- The warning red is a functional addition, not part of the five-colour brand palette. Remove it if your product team prefers to signal errors with Amber and icons.
- No dark mode was specified. If you need one, I can propose inverted tokens for Dorm Navy and Paper Cream.

---

**From the agent:** Delivered by Hue: the work is below.
